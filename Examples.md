To use the examples on this page, prepend your method of executing Route Sixty-Sink using the syntax below.

```plaintext
(dotnet run -- |./RouteSixtySink.exe) <command> <options>
```

Check out our [blog](https://www.mandiant.com/resources/route-sixty-sink-launch) for more examples and explanations about how to use **_Route Sixty-Sink_**.

## <span dir="">🧿</span> ASP.NET Core RouteFinder

####      Find ASP Net Core Routes

```plaintext
aspnetcore -i <DLL OR DIRECTORY>
```

####     Find ASP Net Core Routes and Invoke RouteRunner

```plaintext
aspnetcore -i <DLL OR DIRECTORY> --routerunner -e <SCHEME://URL:PORT>
```

####     Find Active Server Pages Routes

```plaintext
aspnetpages -i <PAGE OR DIRECTORY OF PAGES> -d <DEPENDENCY DLL OR DIRECTORY> 
```

## <span dir="">🧿</span> SinkFinder

####     Find Sinks From Default sinks.json File

```plaintext
sinkfinder -i <INPUT DLL OR DIRECTORY> -d <DEPENDENCY DLL OR DIRECTORY>  
```

####     Find Sinks (Recursing '3' levels deep into method call hierarchy)

```plaintext
sinkfinder -i <INPUT DLL OR DIRECTORY> -d <DEPENDENCY DLL OR DIRECTORY> -l 3
```

####     Find Sinks From a Manual Regex Query

```plaintext
sinkfinder -i <INPUT DLL OR DIRECTORY> -d <DEPENDENCY DLL OR DIRECTORY> -s <REGEX QUERY> -r
```

## <span dir="">🧿</span> Class Discovery

####     Enumerate all Classes

```plaintext
discovery -i <INPUT DLL OR DIRECTORY> -d <DEPENDENCY DLL OR DIRECTORY> 
```

####     Enumerate all Methods and Classes

```plaintext
discovery -i <INPUT DLL OR DIRECTORY> -d <DEPENDENCY DLL OR DIRECTORY> -m
```

####     Enumerate all Public Methods and Classes

**Note:** Useful for finding non-Web API based application entry points

```plaintext
discovery -i <INPUT DLL OR DIRECTORY> -d <DEPENDENCY DLL OR DIRECTORY> -m -p
```

