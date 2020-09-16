# `extends` [`Call`](./Call)

* [`void accept()`](#accept)
* [`void decline()`](#decline)
* [`User source()`](#source)

<a name="hangup"></a>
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

<a name="source"></a>
## `source()`

### Description
Returns User who originated incoming call.

### Arguments
none

### Returns
[`User`](./User) - User who originated incoming call.

### Example
```
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received incoming call from:  " + incomingCall.source().getIdentity());
    }
};
```
