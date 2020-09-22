* [`static VideoOptions.Builder builder()`](#builder)
* [`VideoOptions.CameraOrientation getCameraOrientation()`](#getCameraOrientation)

<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build new instance of `VideoOptions`.

### Arguments
none

### Returns
[`VideoOptions.Builder`](./VideoOptions) - instance of builder.

### Example
```
VideoOptions.Builder builder = VideoOptions.builder();
VideoOptions videoOptions = builder.build();
```

<a name="getCameraOrientation"></a>
## `getCameraOrientation()`

### Description
Getter for `cameraOrientation` field.

### Arguments
none

### Returns
[`VideoOptions.CameraOrientation`](./CameraOrientation) - value of `cameraOrientation` field.

### Example
```
VideoOptions.CameraOrientation cameraOrientation = VideoOptions.builder()
                                                   .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                                                   .build()
                                                   .getCameraOrientation();
```
