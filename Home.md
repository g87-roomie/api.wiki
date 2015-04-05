# Calling the endpoint
To call any endpoint you can make the GET/POST/PUT/DELETE request to 

`http://braindead.com/api/<endpoint>.php`

And the standard response would be as below.

    {
      "status": "success",
      "data": <dataObj>
    }

In case of error the response would be

    {
      "status": "error",
      "message": <errorMessage>
    }

Some of the endpoints need a token to be sent as one of the params. This token can be generated