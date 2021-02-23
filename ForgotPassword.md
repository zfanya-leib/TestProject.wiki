### Description
provides the ability for end user to reset his password. the user will get an email with link for password reset page.
upon reset password request the server checks if the user is valid and register in the system before it sends the response.
****

### Request URI

The client should send HTTP POST request to the following uri:<br/>
`http://srv.fakelook.com/forgotpsw
****

### Request Headers
****

### Request parameters

| Parameter | Description | Type | mandatory |
|---------|-----------|----|---------|
|    user   |   user account unique identifier|  String    |    True       |
|           |             |      |           |
****

### Response parameters

| Parameter | Description | Type | mandatory |
|---------|-----------|----|---------|
|    resetlink       |   link to reset password page          |  String    |       True    |
|           |             |      |           |
****

