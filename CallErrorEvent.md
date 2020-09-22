* [`CallErrorEvent(ErrorCode errorCode)`](#CallErrorEvent)
* [`ErrorCode getReason()`](#getReason)

<a name="CallErrorEvent"></a>
## `CallErrorEvent(errorCode)`

### Description
Creates new instance of `CallErrorEvent`.

### Arguments
* `errorCode`: [*ErrorCode*](./ErrorCode) - Error code that describes what caused call to fail.

### Returns
[`CallErrorEvent`](./CallErrorEvent) - Created instance.

<a name="getReason"></a>
## `getReason()`

### Description
Getter for `errorCode` field.

### Arguments
none

### Returns
[`ErrorCode`](./ErrorCode) - Value of `errorCode` field.