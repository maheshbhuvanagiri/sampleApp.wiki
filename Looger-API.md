#### Logging API

The NextGen Framework provides a Logging feature as API to log Info, Error, Debug, Fatal and Audit events . This Api internally uses the Logger Base classes provided by NextGen framework which uses Castle Windsor's logging facility. It internally uses Serilog for logging.
         This Api can be consumed in other application to log their events and all of the log details will be maintained in this Logging Api log Files that are configured for this api.

**Details Logging API Urls:**

1. **LoggingDebug:**  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

* Method:	POST 
* URL: api/v1/Logger/debug
* Parameter: LogInfo	
* Object Type: LogInfo
* Properties: 
  1. ApplicationName : string,
  2. LogMessage: string

 Sample Json Object: 
   {
    applicationName: “App1”,
    logMessage: “UserLoggedIn withId: 0029”
   }

After successful logging of the log Info request from the api, a Http response message is returned to the Request with      

 Response Code: 200
 Response Message: “Logged Debug Message Successfully”

2. **LogError**  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

* Method: POST 
* URL: api/v1/Logger/error
* Parameter: LogInfo	
* Object Type: LogInfo
* Properties: 
  1. ApplicationName : string,
  2. LogMessage: string

 Sample Json Object: 
   {
    applicationName: “App1”,
    logMessage: “Object Reference occurred”
   }

After successful logging of the log Info request from the api, a Http response message is returned to the Request with      

 Response Code: 200
 Response Message: “Logged Error Message Successfully”

3. **LoggingInfo:**  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

* Method:	POST 
* URL: api/v1/Logger/info
* Parameter: LogInfo	
* Object Type: LogInfo
* Properties: 
  1. ApplicationName : string,
  2. LogMessage: string

 Sample Json Object: 
   {
    applicationName: “App1”,
    logMessage: “Information”
   }

After successful logging of the log Info request from the api, a Http response message is returned to the Request with      

 Response Code: 200
 Response Message: “Logged Info Message Successfully”

4. **LoggingFatal:**  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

* Method:POST 
* URL: api/v1/Logger/fatal
* Parameter: LogInfo	
* Object Type: LogInfo
* Properties: 
  1. ApplicationName : string,
  2. LogMessage: string

 Sample Json Object: 
   {
    applicationName: “App1”,
    logMessage: “fatal message”
   }

After successful logging of the log Info request from the api, a Http response message is returned to the Request with      

 Response Code: 200
 Response Message: “Logged Fatal Message Successfully”


