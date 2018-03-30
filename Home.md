# Welcome to the GearEE-Redis wiki!
## Base projection
The projection base on Spring data projection 
```xml
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-redis</artifactId>
</dependency>
```
As others Gear family projection, it is dependent by Gear core projection
```xml
<dependency>
  <groupId>com.github.Andy-Shao</groupId>
  <artifactId>Gear</artifactId>
</dependency>
```
## Why you need it ?
The key reason is that I want to support some functions which support for stateful distribution system. The function we support list is:
* distribution lock
* repeat check