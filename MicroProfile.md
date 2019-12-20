### Eclipse MicroProfile
As a developer you don't need to just learning new framework and tools because you want to move newer microservices baed architecture but rather utilizes the existing knowledge and experience you gained over the years with Java SE and EE development.
Eclipse MicroProfile is a collection of community-driven open source specifications that define an enterprise Java microservices platform. 

* Vendors, champions get together to form Eclipse MicroProfile project in June 2016
* Community-driven open source specifications that define an enterprise Java microservices platform
* Leveraging previous Java EE expertise to build microservices 

MicroProfile is designed to run enterprise applications with reliability, availability, scalability, and performance. It helps businesses achieve improved agility, faster time-to-market, higher development productivity, easier maintenance, continuous integration, and continuous deployment.	

### Vendor Implementation
* Red Hat - Thorntail
* IBM - WebSphere Liberty
* IBM - Open Liberty
* Payara Foundation - Payara Micro
* Payara Foundation - Payara Server

Each vendor implement there own implementation of the micro profile specification. They then can add there own bells and whistles vendors on top it.

### Benefits
* Builds upons Java constructs with little-to-no learning curve.
* Develop applications that run on multiple MicroProfile implementations
* Run by the community with no single vendor in control.
* Choose the implementation that works best for you

> Note that few of the common concerns that need to be addressed while building the microservice are part of the specification. Config, Fault tolerance, JWT propagation, Health Check, Metrics, Open Tracing , OpenAPI are all inbuilt and uses opensource framework

### What id the difference between Spring BOOT and Microprofile
one major difference is that Microprofile implements all the Java EE JSR where as spring use the equivalent implementation.
like 
```
 Spring MVC vrs                           | JAX-RS 
 Spring IoC &                             | DI vrs CDI 
 Spring Boot Config/Spring Cloud Config   | MicroProfile Config 
 Netflix Hystrix	                  | MicroProfile Fault Tolerance 
 Spring Cloud Security                    | MicroProfile JWT Propagation 
 Spring Boot Actuator                     | MicroProfile Health Check & Metrics 
```

Spring BOOT is a packages as Fat JARs	where as  micro profile as Thin/Skinny JARs. They can also be generated as exe native to the platform and can be run as a executable file.              

## Maven Commands
`
mvn liberty:run
mvn liberty:stop
# Start in Dev mode and listen for changes
mvn liberty:dev
`

## Docker Images
Both Open Liberty and WebSphere Liberty provide various base images that you can use as starting points for your Java-based microservices. There are images that use small footprints or OpenJ9 VMs
```
FROM open-liberty:microProfile\
COPY server.xml /config/\
ADD Sample1.war /config/dropins/
```

## Links
https://microprofile.io/
https://start.microprofile.io/