* Dextensions="health"
* How to use the time in hibernate
 https://in.relation.to/2018/02/20/java8-date-time-mapping/

* mvn quarkus:add-extension -Dextension="quarkus-smallrye-health"
/health/live - The application is up and running.
/health/ready - The application is ready to serve requests.
/health - Accumulating all health check procedures in the application.

* docker run -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 -p 5775:5775/udp -p 6831:6831/udp -p 6832:6832/udp -p 5778:5778 -p 16686:16686 -p 14268:14268 -p 9411:9411 jaegertracing/all-in-one:latest
* http://localhost:16686/

*  ``` sysctl vm.max_map_countsudo 
sysctl -w vm.max_map_count=262144 ```

* VCode shotcut https://zellwk.com/blog/useful-vscode-keyboard-shortcuts/
