* [`User constructor(String identity, String displayName)`](#constructor)
* [`String getIdentity()`](./User.md/getIdentity)
* [`String getDisplayName()`](#getDisplayName)

<a name="constructor"></a>
## `constructor(identity, displayName)`

### Description
Creates new instance using given parameters.

### Arguments
* `identity`: [*String*](https://developer.android.com/reference/java/lang/String) - Representing identity of the registered User.
* `displayName`: [*String*](https://developer.android.com/reference/java/lang/String) - Representing what should be displayed on device at call receiving end.

### Returns
[`User`](./User.md) - Created instance.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User registeredUser = new User(identity, displayName);
Log.d("WebRTC", "User with identity: " + registeredUser.getIdentity() + " and displayName: " + registeredUser.getDisplayName());
```

<a name="getIdentity"></a>
## `getIdentity()`

### Description
Getter for `identity` field.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Value of `identity` field.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User registeredUser = new User(identity, displayName);
Log.d("WebRTC", "User with identity: " + registeredUser.getIdentity());
```

<a name="getDisplayName"></a>
## `getDisplayName()`

### Description
Getter for `displayName` field.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Value of `displayName` field.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User registeredUser = new User(identity, displayName);
Log.d("WebRTC", "User with displayName: " + registeredUser.getDisplayName());
```
