# Local Setup Guide
## Prerequisites
- Maven version >= 3.5.4
- Java 8
- MongoDB version >= 4.0.5

## Get Started
1. run the [init-script](https://github.com/dotterbear/service-overview/tree/master/init-scripts), it will clone the related projects

2. Go into the service-eureka-server project and execute following commands
```
mvn clean spring-boot:run -Dspring.profiles.active=dev
```
After the application started up, please check [Eureka server page](http://localhost:8761/) is on

3. Go into the service-config-server project and execute following commands
```
mvn clean spring-boot:run -Dspring.profiles.active=dev
```
After the application started up, please go to [Eureka server page](http://localhost:8761/) and check application is registered in Eureka

4. Start the MongoDB instance (to be completed)

5. Go into the service-rss-reader, service-jobad-reader, service-eureka-scheduler, service-zuul-server projects and repeat the steps of starting service-config-server