# Backend

The backend application is using ASP.NET

***

## API Endpoints

### Authentication

The site uses Office 365 accounts in order to authenticate users. After logging in, each visitor receives a JWT token for authorization in the future. Registration is not a requirements, as it is done by Microsoft.

|Route|Method|Description|Parameters|
|-----|------|-----------|----------|
|/user/login|`post`|Returns a JWT token after authentication|`email` (required)<br />`password` (required)|
|/user/logout|`post` `get`|Logs out the user|-|
