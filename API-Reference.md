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