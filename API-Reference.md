# API Reference
## Util
### Ping

route: `/ping`

method: `GET`

responses:
* `200`: returns the number of nanoseconds since the unix epoch.

### Version

route: `/version`

method: `POST`

responses:
* `200`: returns `"gotube/{version}"`.

## Queue Management
### Add

route: `/add`

method: `POST`

post data:
* `id`: id of the video to add to the queue.
* `position`: position in the queue to add the video to. `-1` appends the video to the end of the queue.

responses:
* `200`: the item has successfully been added to the queue and is ready for playback.
* `400`: either the id provided is not a valid youtube id or the position is outside the possible range. 
* `500`: an error occurred adding the video to the queue. the body will contain a human-readable error message.