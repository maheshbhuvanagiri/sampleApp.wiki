 
Logging API
             
	The NextGen Framework provides a Logging feature as API to log Info, Error, Debug, Fatal and Audit events . This Api internally uses the Logger Base classes provided by NextGen framework which uses Castle Windsor's logging facility. It internally uses Serilog for logging.
         This Api can be consumed in other application to log their events and all of the log details will be maintained in this Logging Api log Files that are configured for this api.
     
            Details Logging API Urls:
1.	LoggingDebug:  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

Method	URL            
POST	api/v1/Logger/debug

Parameter	Object Type	Properties
LogInfo	LogInfo	ApplicationName : string,
LogMessage:string

Sample Json Object: 
{
 applicationName: “App1”,
 logMessage: “UserLoggedIn withId: 0029”
}

After successful logging of the log Info request from the api, a Http response message is returned to the Request with      Response Code: 200 
Response Message: “Logged Debug Message Successfully”

2.	LoggingError:  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.



Method	URL            
POST	api/v1/Logger/error

Parameter	Object Type	Properties
LogInfo	LogInfo	ApplicationName : string,
LogMessage:string

Sample Json Object: 
{
 applicationName: “App1”,
 logMessage: “Object Reference occurred”
}

After successful logging of the log Info request from the api, a Http response message is returned to the Request with the Response Code: 200 and Response Message: “Logged Error Message Successfully”

3.	LoggingInfo:  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

Method	URL            
POST	api/v1/Logger/info

Parameter	Object Type	Properties
LogInfo	LogInfo	ApplicationName : string,
LogMessage:string

Sample Json Object: 
{
 applicationName: “App1”,
 logMessage: “Info Data for this call”
}

After successful logging of the log Info request from the api, a Http response message is returned to the Request with the Response Code: 200 and Response Message: “Logged Info Message Successfully”

4.	Logging Fatal:  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.


Method	URL            
POST	api/v1/Logger/fatal

Parameter	Object Type	Properties
LogInfo	LogInfo	ApplicationName : string,
LogMessage:string

Sample Json Object: 
{
 applicationName: “App1”,
 logMessage: “Fatal Message”
}

After successful logging of the log Info request from the api, a Http response message is returned to the Request with the Response Code: 200 and Response Message: “Logged fatal Message Successfully”


5.	Logging Audit:  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.


Method	URL            
POST	api/v1/Logger/fatal

Parameter	Object Type	Properties
AuditInfo	AuditInfo	ApplicationName: string
UserId: long,
ServiceName: string
MethodName: string
Parameters: string
ExecutionTime: int
ClientAddress: string

Sample Json Object: 
{
  applicationName: “App1”,
 userId: “Fatal Message”,
 serviceName: “AppSerivecs”,
 methodName: “getItems”,
 executionTime: 200,
 clientAddress: “10.1.3.1” 
}

After successful logging of the log Info request from the api, a Http response message is returned to the Request with the Response Code: 200 and Response Message: “Logged Audit Message Successfully”
All the Logged information can be checked in the Log files of this API that are configures in the web.config file
<add key="serilog:write-to:RollingFile.pathFormat" value="C:/logs/LoggerClientApi-{Date}.txt" />
<add key="Serilog.Error" value="C:/logs/LoggerClientApi-Error-Log-{Date}.log" />
<add key="Serilog.Audit" value="C:/logs/LoggerClientApi-Audit-Log-{Date}.log" />
<add key="Serilog.Main" value="C:/logs/LoggerClientApi-Main-Log-{Date}.log" />

All the Error, Info and Fatal requests are logged in the files configured to below keys “Serilog.Error”, “Serilog.Main”, Debug requests are logged to file configured to key “serilog:write-to:RollingFile.pathFormat” and Audit to “Serilog.Audit”
