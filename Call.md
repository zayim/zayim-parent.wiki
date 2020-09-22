* [`String id()`](#id)
* [`CallOptions callOptions()`](#callOptions)
* [`CallStatus status()`](#status)
* [`void hangup()`](#hangup)
* [`void setEventListener(CallEventListener callEventListener)`](#setEventListener)
* [`void mute(boolean shouldMute)`](#mute)
* [`void sendDTMF(String dtmf) throws ActionFailedException`](#sendDTMF)
* [`void speakerphone(boolean enabled)`](#speakerphone)
* [`boolean muted()`](#muted)
* [`boolean speakerphone()`](#isSpeakerphone)
* [`int duration()`](#duration)
* [`Date startTime()`](#startTime)
* [`Date endTime()`](#endTime)
* [`Date establishTime()`](#establishTime)
* [`boolean hasLocalVideo()`](#hasLocalVideo)
* [`boolean hasRemoteVideo()`](#hasRemoteVideo)
* [`User source()`](#source)
* [`User destination()`](#destination)
* [`void cameraOrientation(VideoOptions.CameraOrientation cameraOrientation`](#setCameraOrientation)
* [`VideoOptions.CameraOrientation cameraOrientation()`](#getCameraOrientation)

<a name="id"></a>
## `id()`

### Description
Returns ID of a call, unique identifier for every call on Infobip RTC platform.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Call ID.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Call ID: " + call.id(), Toast.LENGTH_LONG);
```

<a name="callOptions"></a>
## `callOptions()`

### Description
Returns call options used to construct a call.

### Arguments
none

### Returns
[`CallOptions`](./CallOptions) - Call options.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
CallOptions callOptions = CallOptions.builder().build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
Toast.makeText(getApplicationContext(), "Call options: " + call.callOptions(), Toast.LENGTH_LONG);
```

<a name="status"></a>
## `status()`

### Description
Returns current call status.

### Arguments
none

### Returns
[`CallStatus`](./CallStatus) - Call status.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Call status: " + call.status(), Toast.LENGTH_LONG);
```

<a name="hangup"></a>
## `hangup()`

### Description
Hangs up call, which ends up in both parties receiving hangup event, after hangup is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.hangup();
    }
});
```

<a name="setEventListener"></a>
## `setEventListener(callEventListener)`

### Description
Configures event handler for call events. There are 2 event types in Infobip RTC API, ones that are configured globally, per connection basis (RTC events), and ones that are configured per call basis (call events). This one handles call events.

### Arguments
* `callEventListener`: [*CallEventListener*](./CallEventListener) - Interface with event methods that should be implemented, method per call event to be handled.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        Toast.makeText(getApplicationContext(), "Established!", Toast.LENGTH_LONG);
    }

    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        Toast.makeText(getApplicationContext(), "Hangup!", Toast.LENGTH_LONG);
    }

    @Override
    public void onError(CallErrorEvent callErrorEvent) {
        Toast.makeText(getApplicationContext(), "Error!", Toast.LENGTH_LONG);
    }

    @Override
    public void onRinging(CallRingingEvent callRingingEvent) {
        Toast.makeText(getApplicationContext(), "Ringing!", Toast.LENGTH_LONG);
    }
});
```

<a name="mute"></a>
## `mute(shouldMute)`

### Description
Toggles mute option.

### Arguments
`shouldMute`: *boolean* - Whether call should be muted after action or not.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.mute(true);
    }
});
```

<a name="sendDTMF"></a>
## `sendDTMF(dtmf) throws ActionFailedException`

### Description
Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments
* `dtmf`: [*String*](https://developer.android.com/reference/java/lang/String) - One of the allowed DTMF characters (digits from `0` to `9`, `*` and `#`).

### Returns
none

### Throws
`ActionFailedException` - if sending fails for any reason.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.sendDTMF("1");
    }
});
```

<a name="speakerphone"></a>
## `speakerphone(enabled)`

### Description
Toggles whether sound should be played on speakerphone or not. When call is started, it is disabled by default.

### Arguments
`enabled`: *boolean* - Whether sound should be played on speakerphone or not.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.speakerphone(true);
    }
});
```
<a name="muted"></a>
## `muted()`

### Description
Returns information whether audio is muted or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is audio muted

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
String muted = call.muted() ? "muted" : "not muted";
Toast.makeText(getApplicationContext(), "Audio is " + muted , Toast.LENGTH_LONG);
```

<a name="isSpeakerphone"></a>
## `speakerphone()`

### Description
Returns information whether speakerphone is enabled or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is speakerphone on

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
String speakerphoneOn = call.speakerphone() ? "on" : "off";
Toast.makeText(getApplicationContext(), "Speakerphone is " + speakerphoneOn, Toast.LENGTH_LONG);
```

<a name="duration"></a>
## `duration()`

### Description
Returns call duration in seconds calculated from the time call was established. Initially, duration is `0`.

### Arguments
none

### Returns
[`int`](https://developer.android.com/reference/java/lang/Integer) - Call duration

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        int durationInSeconds = call.duration();
        int seconds = durationInSeconds % 60;
        long minutes = durationInSeconds / 60 % 60;
        long hours = durationInSeconds / 3600;
        String duration = String.format(Locale.getDefault(), "%02d:%02d:%02d", hours, minutes, seconds);
        Toast.makeText(getApplicationContext(), "Duration: " + duration, Toast.LENGTH_LONG);
    }
});
```

<a name="startTime"></a>
## `startTime()`

### Description
Returns time when the call started (but not yet established). Initially, startTime is `null`.

### Arguments
none

### Returns
[`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call started

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Date startTime = call.startTime();
Toast.makeText(getApplicationContext(), "Start time: " + call.startTime(), Toast.LENGTH_LONG).show();
```

<a name="endTime"></a>
## `endTime()`

### Description
Returns time when the call finished. Initially, endTime is `null`.

### Arguments
none

### Returns
[`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call finished

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.hangup();
    }

    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        Toast.makeText(getApplicationContext(), "End time: " + call.endTime(), Toast.LENGTH_LONG);
    }
});
```

<a name="establishTime"></a>
## `establishTime()`

### Description
Returns time when the call was established. Initially, establishTime is `null`.

### Arguments
none

### Returns
[`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call was established

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        Toast.makeText(getApplicationContext(), "Establish time: " + call.establishTime(), Toast.LENGTH_LONG);
    }
});
```

<a name="hasLocalVideo"></a>
## `hasLocalVideo()`

### Description
Returns information whether the current call has local video or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Call has local video

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
CallOptions callOptions = CallOptions.builder()
                          .video(true)
                          .build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
String hasLocalVideo = call.hasLocalVideo() ? "has" : "doesn't have";
Toast.makeText(getApplicationContext(), "Call " + hasLocalVideo + " local video", Toast.LENGTH_LONG);
```

<a name="hasRemoteVideo"></a>
## `hasRemoteVideo()`

### Description
Returns information whether the current call has remote video or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Call has remote video

### Example
```
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        String hasRemoteVideo = incomingCall.hasRemoteVideo() ? "has" : "doesn't have";
        Log.d("WebRTC", "Call " + hasRemoteVideo + " remote video");
    }
};
```

<a name="source"></a>
## `source()`

### Description
Returns User who originated call.

### Arguments
none

### Returns
[`User`](./User) - User who originated call.

### Example
```
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", incomingCall.destination().getIdentity() + " received incoming call from:  " + incomingCall.source().getIdentity());
    }
};
```

<a name="destination"></a>
## `destination()`

### Description
Returns destination User which was called.

### Arguments
none

### Returns
[`User`](./User) - Destination to which call was placed.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), call.source().getIdentity() + " is calling " + call.destination().getIdentity(), Toast.LENGTH_LONG);
```

<a name="setCameraOrientation"></a>
## `cameraOrientation(VideoOptions.CameraOrientation cameraOrientation`

### Description
Change local video orientation.

### Arguments
* `cameraOrientation`: [*VideoOptions.CameraOrientation*](./CameraOrientation) - Camera orientation.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
VideoOptions videoOptions = VideoOptions.builder()
                            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                            .build();

CallOptions callOptions = CallOptions.builder()
                          .video(true)
                          .videoOptions(videoOptions)
                          .build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.cameraOrientation(VideoOptions.CameraOrientation.BACK);
    }
});
```

<a name="getCameraOrientation"></a>
## `VideoOptions.CameraOrientation cameraOrientation()`

### Description
Get current camera orientation.

### Arguments
none

### Returns

[`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

VideoOptions videoOptions = VideoOptions.builder()
                            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                            .build();

CallOptions callOptions = CallOptions.builder()
                          .video(true)
                          .videoOptions(videoOptions)
                          .build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
String cameraOrientation = call.cameraOrientation().name();
Toast.makeText(getApplicationContext(), "Camera orientation is " + cameraOrientation, Toast.LENGTH_LONG);
});
```