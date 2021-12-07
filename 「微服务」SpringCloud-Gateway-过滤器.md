路由过滤器允许以某种方式修改传入的 HTTP 请求或传出的 HTTP 响应。

在 Gateway 中, Filter 的生命周期只有两个： “pre” 和 “post”。

1. PRE：这种过滤器在请求被路由之前调用。我们可利用这种过滤器实现身份验证、在集群中选择请求的微服务、记录调试信息等
2. POST：这种过滤器在路由到微服务以后执行。这种过滤器可用来为响应添加标准的 HTTP Header、收集统计信息和指标、将响应从微服务发送给客户端等。

根据 Filter 的作用范围可以分成两种：**GatewayFilter** 与 **GlobalFilter**。

- GatewayFilter：应用到单个路由或者一个分组的路由上。
- GlobalFilter：应用到所有的路由上。

### 局部过滤器

局部过滤器是针对单个路由的过滤器。

Spring Cloud Gateway 也提供了 31 种局部的内置 GatewayFilter 工厂。

由于数量较多，这里只列举部分内置局部过滤器进行展示。

[![QQ-20211207154229.png](https://i.postimg.cc/053p7HNV/QQ-20211207154229.png)](https://postimg.cc/Sj62hdC9)

```yaml
spring:
    gateway:
      # 默认过滤器（对所有route均生效）
      default-filters:
        - StripPrefix=1
        - name: Retry
          args:
            # 重试次数
            retries: 3
            # 遇到什么样的返回状态才重试，取值参考：org.springframework.http.HttpStatus
            statuses: BAD_GATEWAY
            # 那些类型的方法会才重试（GET、POST等）取值参考：org.springframework.http.HttpMethod
            methods: GET,POST
            # 遇到什么样的series值才重试，取值参考：org.springframework.http.HttpStatus.Series
            # SERVER_ERROR，值是 5，也就是 5XX（5 开头的状态码）
            series: SERVER_ERROR
            # 重试策略
            backoff:
              firstBackoff: 10ms
              maxBackoff: 50ms
              factor: 2
              basedOnPreviousValue: false
      routes:
        - id: uac
          uri: lb://uac
          filters:
            - name: RequestRateLimiter
              args:
                # 令牌桶的速度为每秒10个，相当于QPS
                redis-rate-limiter.replenishRate: 1
                # 桶内能装20个令牌,相当于峰值，要注意的是:第1秒从桶内能取20个,但是第2秒只能取到10个了,因为入桶速度是每秒10个
                redis-rate-limiter.burstCapacity: 2
                # 每个请求需要的令牌数
                redis-rate-limiter.requestedTokens: 1
                # 使用SpEL表达式从Spring容器中获取Bean对象
                key-resolver: "#{@pathKeyResolver}"
```

### 全局过滤器

全局过滤器作用于所有路由, 无需配置。通过全局过滤器可以实现对权限的统一校验，安全性验证等功能。

同样地，框架也内置了一些全局过滤器，它们都实现 **GlobalFilter** 和 **Ordered** 接口。有兴趣的读者可以自行查看 **GlobalFilter** 的实现类或浏览下文提供的官方文档获取详细信息。

这里我们主要演示自定义全局过滤器。

比如：我们在接受请求时需要验证 token。

由于是全局过滤器，因此无需修改配置文件，需要定义类实现 **GlobalFilter** 和 **Ordered** 接口。

```java
@Component
public class TokenGlobalFilter implements GlobalFilter, Ordered {

    @SneakyThrows
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getQueryParams().getFirst("token");
        if (token == null || token.length() == 0 || !token.equals("123456")) {
            System.out.println("鉴权失败");
            ServerHttpResponse response = exchange.getResponse();

            response.setStatusCode(HttpStatus.OK);
            response.getHeaders().add("Content-Type", "application/json;charset=UTF-8");

            // 鉴权失败，返回的数据结构
            Map<String, Object> map = new HashMap<>();
            map.put("code", HttpStatus.UNAUTHORIZED.value());
            map.put("message", HttpStatus.UNAUTHORIZED.getReasonPhrase());

            DataBuffer buffer = response.bufferFactory().wrap(new ObjectMapper().writeValueAsBytes(map));
            return response.writeWith(Flux.just(buffer));
        }

        return chain.filter(exchange);
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```

