# API Reference
## Util
### Ping
Resource:
*  `/ping (GET)`

Responses:
* `200`: returns the number of nanoseconds since the unix epoch.

### Version
Resource:
* `/version (GET)`

Responses:
* `200`: returns `"gotube/{version}"`.

## Queue Management
### Add

route: `/add`

type: `POST`

post data:
* `id`: id of the video to add to the queue.
* `position`: position in the queue to add the video to. `-1` appends the video to the end of the queue.