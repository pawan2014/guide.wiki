# Async
### supplyAsync(Supplier<U> supplier)

pass a Supplier as a task to supplyAsync() method. The task will be asynchronously completed running in ForkJoinPool.commonPool() by default and finally supplyAsync() will return new CompletableFuture with the value obtained by calling given Supplier. 
```
CompletableFuture<String> cf = CompletableFuture.supplyAsync(()-> "Hello World!");
System.out.println(cf.get()); 
```
# Cheat Sheet
(https://lordofthejars.github.io/quarkus-cheat-sheet/#_what_is_quarkus)

# Configuration
override using system properties:
for a runner jar: 
`java -Dquarkus.datasource.password=youshallnotpass -jar target/myapp-runner.jar`
for a native executable: 
`./target/myapp-runner -Dquarkus.datasource.password=youshallnotpass`
using environment variables:
for a runner jar: 
`export QUARKUS_DATASOURCE_PASSWORD=youshallnotpass ; java -jar target/myapp-runner.jar`

The syntax for this is %{profile}.config.key=value. 
%dev.quarkus.http.port=8181

Customer Profile
create a variable `QUARKUS_PROFILE` environment variable
and then set `%staging.quarkus.http.port=9999`

# CDI
Quarkus is using GraalVM to build a native executable. One of the limitations of GraalVM is the usage of Reflection. Reflective operations are supported but all relevant members must be registered for reflection explicitly. Those registrations result in a bigger native executable.
You can use package-private modifiers:

```
@ApplicationScoped
public class CounterBean {

    @Inject
    CounterService counterService; 

    void onMessage(@Observes Event msg) { 
    }
}


// A package-private constructor injection. @Inject is optional in this particular case.
@ApplicationScoped
public class CounterBean {

    private CounterService service;

    CounterBean(CounterService service) { 
      this.service = service;
    }
}
```

Scopes
@Dependent, @ApplicationScoped, @Singleton, @RequestScoped and @SessionScoped

Interceptors
Business method interceptors: @AroundInvoke
Interceptors for lifecycle event callbacks: @PostConstruct, @PreDestroy, @AroundConstruct

> CDI beans are created lazily, when needed
A normal scoped bean (@ApplicationScoped, @RequestScoped, etc.) is needed when a method is invoked upon an 

injected instance (contextual reference per the specification)
A bean with a pseudo-scope (@Dependent and @Singleton ) is created when injected.

### Constructor Injection
```
@ApplicationScoped
public class MyCoolService {

  private SimpleProcessor processor;

  MyCoolService() { // dummy constructor needed
  }

  @Inject // constructor injection
  MyCoolService(SimpleProcessor processor) {
    this.processor = processor;
  }
}
//There is no need to declare dummy constructors for normal scoped bean in Quarkus - they are generated automatically. Also if there’s only one constructor there is no need for @Inject.
```

# Build
```
mvnw clean package
mvnw clean package -Pnative

// Create config file
mvnw quarkus:generate-config
/mvnw quarkus:generate-config -Dfile=application.properties

# Check the Extensions
 mvn quarkus:list-extensions
mvn quarkus:add-extension -Dextension=quarkus-jdbc-postgresql

```
### Native Build
Use the link for Graal VM https://github.com/oracle/graal/releases/download/vm-19.2.1/graalvm-ce-linux-amd64-19.2.1.tar.gz
and set the below
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk
export GRAALVM_HOME=/home/pk/programs/graalvm-ce-19.2.1
export PATH=$PATH:$GRAALVM_HOME/bin

//after this install the native image
${GRAALVM_HOME}/bin/gu install native-image
```
execute the command ./mvnw package -Pnative

In addition to the regular files, the build also produces target/getting-started-1.0-SNAPSHOT-runner. You can run it using: ./target/getting-started-1.0-SNAPSHOT-runner.

# DB Access
```

sudo docker pull postgres
sudo docker run --name pk2-postgres -e POSTGRES_PASSWORD=admin -d -p 5432:5432 postgres
this will expose the port to the outside of containder and then you can connect from DBeaver

docker rm pk2-postgres
default username is postgres 

./mvnw quarkus:add-extension -Dextensions="agroal"
./mvnw quarkus:add-extension -Dextensions="jdbc-postgresql"

./mvnw quarkus:list-extensions
./mvnw quarkus:add-extension -Dextensions="hibernate-validator"
./mvnw quarkus-bootstrap:build-tree 
./mvnw compile quarkus:dev
./mvnw package -Pnative
```

## Configuration
```
quarkus.datasource.url=jdbc:postgresql://localhost:5432/postgres?currentSchema=schema1
quarkus.datasource.driver=org.postgresql.Driver
quarkus.datasource.username=user1
quarkus.datasource.password=admin
quarkus.datasource.min-size=3
quarkus.datasource.max-size=13

Auto create of tables
#quarkus.hibernate-orm.database.generation=drop-and-create
```

Define the Postgress SQL
```
jdbc:postgresql:[//][host][:port][/database][?key=value…​]
```
## Quarkus Panache
https://in.relation.to/2019/11/12/hibernate-search-quarkus/
https://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html

## Kubernetes
if you are running locally the for image to be identified and picked by the minikube run this command and then build the docker image
For minishift use `"eval $(minishift docker-env)"` instead `eval $(minikube docker-env)`
and then do `docker build -f `

To pick the ip address automatically use the command 

`curl $(minikube service quarkus-quickstart --url)/hello`

```
docker build -f src/main/docker/Dockerfile.jvm -t pk/project-service .

```