In case you want to use [docker-compose](https://docs.docker.com/compose/gettingstarted/#step-3-define-services-in-a-compose-file) to mount a volume to **persist and read the static mapping .json files**, use the following example:


## docker-compose.yml
``` yml
version: "3.8"

services:
  wiremock:
    image: sheyenrath/wiremock.net
    ports:
       - "9091:80"
    volumes:
      - ./wiremock/mappings:/app/__admin/mappings
    command: ["dotnet", "wiremock-net.dll", "--Urls", "http://*:80", "--ReadStaticMappings", "true", "--WireMockLogger", "WireMockConsoleLogger"]
```