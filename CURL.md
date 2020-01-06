```
curl -v http://www.example.com/
-- output to the console
curl -o out.json http://www.example.com/index.html

--POST
curl -d 'id=9&name=baeldung' http://localhost:8082/spring-rest/foos/new
curl -d @request.json -H "Content-Type: application/json"  http://localhost:8082/spring-rest/foos/new
curl -d '{"id":9,"name":"baeldung"}' -H 'Content-Type: application/json' http://localhost:8082/spring-rest/foos/new

-PUT
curl -d @request.json -H 'Content-Type: application/json'  -X PUT http://localhost:8082/spring-rest/foos/9

-Delete
curl -X DELETE http://localhost:8082/spring-rest/foos/9

-Change HOST
curl -H "Host: com.xyz" http://example.com/
curl http://localhost:8083/api/heroes/hello: HTTP GET on a given URL.
curl -X GET http://localhost:8083/api/heroes/hello: Same effect as the previous command, an HTTP GET on a given URL.
curl -v http://localhost:8083/api/heroes/hello: HTTP GET on a given URL with verbose mode on.
curl -H 'Content-Type: application/json' http://localhost:8083/api/heroes/hello: HTTP GET on a given URL passing the JSON Content Type in the HTTP Header.
curl -X DELETE http://localhost:8083/api/heroes/1: HTTP DELETE on a given URL.

```