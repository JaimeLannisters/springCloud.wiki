waring:
feign的自定义配置文件@FeignClient(name = "USER", configuration = Configuration1.class)
必须在不能被@SpringBootApplication扫描到 可以放到 @SpringBootApplication的上层目录



引入依赖
<dependency>
     <groupId>org.springframework.cloud</groupId>
     <artifactId>spring-cloud-starter-feign</artifactId>
 </dependency>
通过添加@configuration 添加自定义配置文件
//配置对应的配置文件
@FeignClient(name = "USER", configuration = Configuration1.class)
public interface UserFeignClient {
  //Feign 的使用方法   在自定义配置为使用fegin的原生语法
  @RequestLine("GET /simple/{id}")
  public User findById(@Param("id") Long id);
}
//不能被@springBootApplication 扫描到
//设置为使用feign的原生写法
@Configuration
public class Configuration1 {
  @Bean
  public Contract feignContract() {
    //配置为 feign 为默认的
    return new feign.Contract.Default();
  }
}




//默认写法 访问的是Eureka首页
如果填写url   name是必填的 否则服务器无法启动
@FeignClient(name = "xxxx", url = "http://localhost:8761/";, configuration = Configuration2.class)
public interface FeignClient2
{
    @RequestMapping(value = "/eureka/apps/{serviceName}")
    public String findServiceInfoFromEurekaByServiceName(@PathVariable("serviceName") String serviceName);
}

访问Eureka 报401错误 没有权限时  在config中添加
@Configuration
public class Configuration2 {
  @Bean
  public BasicAuthRequestInterceptor basicAuthRequestInterceptor() {
    return new BasicAuthRequestInterceptor("user", "123456");
  }
}


























