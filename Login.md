### Description
Login web method provides authentication mechanism for Fakelook front end clients
****

### Request URI

The client should send HTTP POST request to the following uri:<br/>
`http://srv.fakelook.com/login`
****

### Request Headers
****

### Request parameters

| Parameter | Description | Type | mandatory |
|---------|-----------|----|---------|
|    user   |   user account unique identifier|  String    |    True       |
|    psw    |   user password | String |   True        |
|           |             |      |           |
****

### Response parameters

| Parameter | Description | Type | mandatory |
|---------|-----------|----|---------|
|    AuthToken       |   authentication token, this token should be used by the client<br/> for all consequent requests during client session.<br/> the token expires upon logout or in case the end user is not active for 15min          |  String    |       True    |
|           |             |      |           |
|           |             |      |           |
****
