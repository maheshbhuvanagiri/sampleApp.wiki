### ## Logging API

The NextGen Framework provides a Logging feature as API to log Info, Error, Debug, Fatal and Audit events . This Api internally uses the Logger Base classes provided by NextGen framework which uses Castle Windsor's logging facility. It internally uses Serilog for logging.
         This Api can be consumed in other application to log their events and all of the log details will be maintained in this Logging Api log Files that are configured for this api.

**Details Logging API Urls:**
1.	LoggingDebug:  This api url is provided as a HttpPost Method, that takes the LogInfo Object as parameter and logs the message in the logger files configured in the api.

Method	URL            
POST	api/v1/Logger/debug
