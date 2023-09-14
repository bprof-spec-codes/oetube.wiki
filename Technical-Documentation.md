# Backend

The backend application is using ASP.NET

***

## API Endpoints

### Authentication

The site uses Office 365 accounts in order to authenticate users. After logging in, each visitor receives a JWT token for authorization in the future. Registration is not a requirements, as it is done by Microsoft.

|Route|Method|Description|Parameters|
|-----|------|-----------|----------|
|/user/login|`post`|Returns a JWT token after authentication|`email` (required)<br />`password` (required)|
|/user/logout `auth`|`post` `get`|Logs out the user|-|

### Video
|Route|Method|Description|Parameters|
|-----|------|-----------|----------|
|/video/create `auth`|`post`|Creates a video object, and returns its unique id|`name` (required)<br />`groups[]` (required) - The array of groups that have permission to view the video<br />`description`<br />`indexImage`|
|/video/(:id)|`get`|If authorized, gets the details of the specified video|`id` (required) - The id of the video object|
|/video/(:id) `auth`|`put`|Updates an existing video object|`name` (required)<br />`groups[]` (required) - The array of groups that have permission to view the video<br />`description`<br />`indexImage`|
|/video/upload/ffmpeg/(:id)/(:resolution) `auth`|`post`|Uploads an FFMpeg video to the server|`id` (required) - The id of the video object<br />`resolution` (required) - the resolution of the video<br />|
|/video/upload/raw/(:id) `auth`|`post`|Uploads the 'raw' video to the server, which converts it to FFMpeg|`id` (required) - The id of the video object|
|/video/chunk/(:id)|`get`|If authorized, gets a part of the video|`id` (required) - The id of the video object<br />`chunk` (required) - The offset of the chunk<br />`resolution` (required) - 1080/720/480|