* [`static CallOptions.Builder builder()`](#builder)
* [`boolean isVideo()`](#isVideo)
* [`VideoOptions getVideoOptions()`](#getVideoOptions)

<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build new instance of `CallOptions`.

### Arguments
none

### Returns
[`CallOptions.Builder`](./CallOptions) - instance of builder.

### Example
```
CallOptions.Builder builder = CallOptions.builder();
CallOptions callOptions = builder.build();
```

<a name="isVideo"></a>
## `isVideo()`

### Description
Getter for `video` field.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - value of `video` field.

### Example
```
boolean video = CallOptions.builder().video(true).build().isVideo();
```

<a name="getVideoOptions"></a>
## `getVideoOptions()`

### Description
Getter for `videoOptions` field.

### Arguments
none

### Returns
[`VideoOptions`](./VideoOptions) - value of `videoOptions` field.

### Example
```
VideoOptions videoOptions = VideoOptions.builder()
                            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                            .build();

VideoOptions videoOptions = CallOptions.builder().videoOptions(videoOptions).build().getVideoOptions();
```
