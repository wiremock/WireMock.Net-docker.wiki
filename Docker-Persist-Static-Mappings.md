Persist the mappings when you restart the container:

```
docker run -it --name wiremock-net -p 9091:80 -v $PWD/wiremock-net/mappings:/app/__admin/mappings sheyenrath/wiremock.net -c dotnet wiremock-net.dll --Urls http://*:80 --ReadStaticMappings true --WireMockLogger WireMockConsoleLogger
```


That creates the mappings folder in a volume and launches wiremock with ReadStaticMappings enabled.

```
docker cp .\bl-Default.json wiremock-net:/app/__admin/mappings/bl-Default.json
```