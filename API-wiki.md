## General rules regarding the api calls 
1. API calls must be [RESTFUL](https://restfulapi.net/) (meaning same as how the web browsers works)
2. All API calls must be over https(port:443) 
3. All API Calls must POST 
4. All data should be formatted as [JSON](https://restfulapi.net/introduction-to-json/). Your request body must be a Json and the response body will be json, with exception of files. 

Any call that does not meet the above criteria will receive 405 or 403 status. 

For all of the APIs bellow, replace the `<current-domain>` with `https://mergen.pw/dialektor`

List of APIs:
1. [test-connection](https://github.com/yasharAhari/Dialektor/wiki/API:-test-connection)
