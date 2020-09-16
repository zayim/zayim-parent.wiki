# `extends` [`Call`](./Call)

* [`User destination()`](#destination)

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
Toast.makeText(getApplicationContext(), "Destination: " + call.destination().getIdentity() + " " + call.destination().getDisplayName() , Toast.LENGTH_LONG);
```
