* [`void addSink(VideoRenderer videoRenderer)`](#addSink)
* [`void removeSink(VideoRenderer videoRenderer)`](#removeSink)

<a name="addSink"></a>
## `addSink(VideoRenderer videoRenderer)`

### Description
Add a video renderer to get video from the video track in `proxy` field.

### Arguments
* `videoRenderer`: [*VideoRenderer*](./VideoRenderer) - Video renderer that receives video.

### Returns
none

<a name="removeSink"></a>
## `removeSink(VideoRenderer videoRenderer)`

### Description
Remove a video renderer to stop receiving video from the video track in `proxy` field.

### Arguments
* `videoRenderer`: [*VideoRenderer*](./VideoRenderer) - The video renderer that should no longer receive video.

### Returns
none