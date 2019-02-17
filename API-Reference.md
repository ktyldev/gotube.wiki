# Structs
## Song struct
the following is an example struct for the song ["Darude - Sandstorm"](https://www.youtube.com/watch?v=y6120QOlsfU)
```json
{
    "title":     "Darude - Sandstorm",
    "id":        "y6120QOlsfU",
    "thumbnail": "https://i.ytimg.com/vi/y6120QOlsfU/hqdefault.jpg",
    "duration":  "PT3M53S"
}
```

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
* `index`: position in the queue to add the video to. `-1` appends the video to the end of the queue.

responses:
* `200`: the item has successfully been added to the queue and is ready for playback.
* `400`: either the id provided is not a valid youtube id or the position is outside the possible range. 
* `500`: an error occurred adding the video to the queue. the body will contain a human-readable error message.

### Move

route: `/move`

method: `POST`

post data:
* `oldIndex`: the index in the queue of the item to move.
* `newIndex`: the index to move the item to.

responses:
* `200`: the item was successfully moved.
* `400`: at least of the indices wasn't a valid queue index.

### Remove

route: `/remove`

method: `POST`

post data:
* `index`: the index in the queue of the item to remove.

responses:
* `200`: the item was successfully removed from the queue.
* `400`: the provided index wasn't a valid queue index.


### Clear

route: `/clear`

method: `POST`

post data:
* n/a

responses:
* `200`: the queue was successfully cleared.

### Queue

route: `/queue`

method: `GET`

responses:
* `200`: returns a json array containing song structs for all songs in the current queue.

### Stream

route: `/stream/{id}`

method: `GET`

responses:
* `200`: returns a stream of the song with the requested youtube id in the vorbis (ogg) format.

## Queries
### Search

route: `/search`

method: `POST`

post data:
* `query`: the keywords to search for.
* `maxResults`: the maximum amount of results to return.

responses:
* `200`: a list of song structs relating to the search query.
* `500`: couldn't serialize results correctly.

### Info

route: `/info/{id}`

method: `GET`

responses:
* `200`: body contains a single song struct relating to the provided youtube id.
* `400`: the provided id is not a valid youtube id.
* `500`: couldn't get any info about the video with the provided id.