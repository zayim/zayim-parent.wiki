# `extends` [`Call`](./Call)

* [`void accept()`](#accept)
* [`void accept(CallOptions callOptions)`](#acceptWithCallOptions)
* [`void decline()`](#decline)

<a name="accept"></a>
## `accept()`

### Description
Accepts incoming call, which ends up in both parties receiving established event, after accept is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received incoming call from:  " + incomingCall.source().getIdentity());
        incomingCall.setEventListener(new DefaultCallEventListener());
        incomingCall.accept();
    }
};
...
```

<a name="acceptWithCallOptions"></a>
## `accept(CallOptions callOptions)`

### Description
Accepts incoming call, which ends up in both parties receiving established event, after accept is processed by Infobip WebRTC platform. This method overrides call options and lets you accept call with different ones.

### Arguments
* `callOptions`: [*CallOptions*](./CallOptions) - Call options.

### Returns
none

### Example
```
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received incoming call from:  " + incomingCall.source().getIdentity());
        incomingCall.setEventListener(new DefaultCallEventListener());

        VideoOptions videoOptions = VideoOptions.builder()
                                    .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                                    .build();
        
        CallOptions callOptions = CallOptions.builder()
                                  .video(true)
                                  .videoOptions(videoOptions)
                                  .build();

        incomingCall.accept(callOptions);
    }
};
...
```

<a name="decline"></a>
## `decline()`

### Description
Declines incoming call, which ends up in both parties receiving hangup event with proper status, after decline is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received incoming call from:  " + incomingCall.source().getIdentity());
        incomingCall.setEventListener(new DefaultCallEventListener());
        incomingCall.decline();
    }
};
...
```