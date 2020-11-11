# test-connection

## Purpose: 
Tests the connection to the server. 

## Connection path
`<current-domain>/api/testconnection `

## Data to send 
optional
```json
{
"test-var": "<does not matter>",
}
```

## Data to receive 
```json
{
"result" : "it is working",
"test-var": "<does not matter>"
}
```
## information about data 
It is optional to send `test-var`. However, if you do, you will receive it back.  
