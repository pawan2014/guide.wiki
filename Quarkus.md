# Async
### supplyAsync(Supplier<U> supplier)

pass a Supplier as a task to supplyAsync() method. The task will be asynchronously completed running in ForkJoinPool.commonPool() by default and finally supplyAsync() will return new CompletableFuture with the value obtained by calling given Supplier. 
```
CompletableFuture<String> cf = CompletableFuture.supplyAsync(()-> "Hello World!");
System.out.println(cf.get()); 
```
# Configuration
override using system properties:
for a runner jar: 
`java -Dquarkus.datasource.password=youshallnotpass -jar target/myapp-runner.jar`
for a native executable: 
`./target/myapp-runner -Dquarkus.datasource.password=youshallnotpass`
using environment variables:
for a runner jar: 
`export QUARKUS_DATASOURCE_PASSWORD=youshallnotpass ; java -jar target/myapp-runner.jar`

# Build
```
mvnw clean package
mvnw clean package -Pnative

// Create config file
mvnw quarkus:generate-config
/mvnw quarkus:generate-config -Dfile=application.properties


```