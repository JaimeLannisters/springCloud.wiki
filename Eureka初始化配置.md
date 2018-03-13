如果是pom工程 可以再parent工程中 添加dependencyManagement 用来约束springclound版本  可以参照import scope
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>Camden.SR3</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>



Eureka配置

引入依赖
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-eureka-server</artifactId>
        </dependency>
        <!--Eureka 登录验证  只要引入这个包 就会有密码如果在properties中没有配置会生成默认密码 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>

properties 配置
server.port=8761
#配置Eureka为server
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
#配置往Eureka 注册的url
eureka.client.service-url.defaultZone=http://user:123456@localhost:8761/eureka
#Eureka 配置密码
security.basic.enabled=true
security.user.name=user
security.user.password=123456
#健康检查  单机无法测试
eureka.client.healthcheck.enabled=true

需要在启动类添加 @EnableEurekaServer   表明这是一个Eureka server
@SpringBootApplication
@EnableEurekaServer
public class EurekaApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaApplication.class, args);
    }
}


一些坑

只要引入security包 就会有密码 就算在properties文件中没有配置 也会有默认密码
 <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-security</artifactId>
</dependency>

































































































