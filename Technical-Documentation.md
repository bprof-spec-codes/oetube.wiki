# Technologies

## Streaming 

### How it works

We use HLS in order to stream videos to the client. HLS is a media streaming protocol which allows browsers to download media in parts (aka chunks) instead of downloading it all at once. In order to work HLS uses a plain-text `.m3u8` file to let the browser know where each chunk is located (among many other things). An example .m3u8 file looks like this

```
#EXTM3U
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio_high",NAME="english stereo",LANGUAGE="en",AUTOSELECT=YES,URI="105560_audio_1_stereo_128000.m3u8"

#EXT-X-STREAM-INF:BANDWIDTH=18128000,CODECS="avc1.42c00d,mp4a.40.2",RESOLUTION=3840x1920,AUDIO="audio_high"
105560_video_1920_9000000.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=10128000,CODECS="avc1.42c00d,mp4a.40.2",RESOLUTION=2160x1080,AUDIO="audio_high"
105560_video_1080_5000000.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=6128000,CODECS="avc1.42c00d,mp4a.40.2",RESOLUTION=1440x720,AUDIO="audio_high"
105560_video_720_3000000.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=3128000,CODECS="avc1.42c00d,mp4a.40.2",RESOLUTION=1080x540,AUDIO="audio_high"
105560_video_540_1500000.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2128000,CODECS="avc1.42c00d,mp4a.40.2",RESOLUTION=720x360,AUDIO="audio_high"
105560_video_360_1000000.m3u8
```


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

Video streaming uses HLS. When making requests for each chunk, make sure that the header contains the JWT token!

|Route|Method|Description|Parameters|
|-----|------|-----------|----------|
|/video/create `auth`|`post`|Creates a video object, and returns its unique id|`name` (required)<br />`groups[]` (required) - The array of groups that have permission to view the video<br />`description`<br />`indexImage`|
|/video/(:id)|`get`|If authorized, gets the details of the specified video|`id` (required) - The id of the video object|
|/video/(:id) `auth`|`put`|Updates an existing video object|`name` (required)<br />`groups[]` (required) - The array of groups that have permission to view the video<br />`description`<br />`indexImage`|
|/video/upload/ffmpeg/(:id)/(:resolution) `auth`|`post`|Uploads an FFMpeg video to the server|`id` (required) - The id of the video object<br />`resolution` (required) - the resolution of the video (1080/720/480)<br />|
|/video/upload/raw/(:id) `auth`|`post`|Uploads the 'raw' video to the server, which converts it to FFMpeg|`id` (required) - The id of the video object|
|/video/chunk/(:id)|`get`|If authorized, gets a part of the video|`id` (required) - The id of the video object<br />`chunk` (required) - The offset of the chunk<br />`resolution` (required) - 1080/720/480|

### Playlists

All endpoints required for managing ans using playlists.

|Route|Method|Description|Parameters|
|-----|------|-----------|----------|
|/playlist/create `auth`|`post`|Creates a playlist|`name` (required)<br />`description`<br />`previewImage`|
|/playlist/all `auth`|`get`|Gets the list of playlists created by the current user|-|
|/playlist/(:id)|`get`|If authorized, gets all information about a playlist, including all video objects|`id` the id of the playlist|
|/playlist/(:id) `auth`|`put`|Updates all information about a playlist|`id` the id of the playlist<br />`name` (required)<br />`description`<br />`previewImage`|
|/playlist/add/(:id) `auth`|`post`|Adds the specified video to the playlist|`id` the id of the playlist<br />`video` (required) - the video's id|