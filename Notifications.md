# Notifications using FCM

## Backend Working

```mermaid
sequenceDiagram
    autonumber
    box Devices of the Same User
    participant D1 as Device 1
    participant D2 as Device 2
    end
    box Servers
    participant S as Metadata Server
    participant FCM as FCM Server
    end
   
    D1->>+FCM: Initiate registration process
    Note over D1, FCM: Using the Firebase SDK
    FCM->>-D1: device_registration_token
    D1->>+S: device_registration_token
    Note over D1,S: 1st registration of the user
    S-->>+FCM: Create device_group
    Note over S: send registration_token, <br> notification_key_name
    FCM-->>-S: notification_key
    Note over S: store the key <br> in a DB
    S->>-D1: Success
    D2->>+FCM: Initiate registration process
    Note over D2, FCM: Using the Firebase SDK
    FCM->>-D2: device_registration_token
    
    D2->>+S: device_registration_token
    Note over D2,S: 2nd registration of the user
    S-->>+FCM: Add device to original device_group
    Note over S: send new registration_token and old <br> notification_key_name
    FCM-->>-S: notification_key
    S->>-D2: Success
```

## Workflow

1. The device that needs to receive notifications should first fetch a registration token from Firebase using the Firebase SDK.
```js
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
import { getMessaging } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-messaging.js";

const app = initializeApp({ ... });

const messaging = getMessaging(app);

const vapidKey = "<our vapid key received from firebase console>";

export async function getToken() {
  const currentToken = await messaging.getToken({ vapidKey: vapidKey });
  return currentToken;
}

```
2. This token then needs to be sent to the register device API endpoint.
3. A handler needs to be setup to handle in app notification as well as background notifications.

> [!NOTE]
> In app notifications are the notifications received when the user is active on the app whereas background notifications are those which are received when the app is not active.
```js
messaging.onMessage((payload) => {
  const { notification } = payload;
  const { title, body, image } = notification;

  // Send a notification to the user
});

// Similarly setup messaging.onBackgroundMessage!
```

> [!IMPORTANT]
> The background messaging will have be handled differently depending on the type of platform. On the web, we can use service workers while on mobile platforms, platform native APIs need to be used.
## Definitions

### Signature

JSON encoded signature from https://github.com/yral-dapp/yral-identity-ts/pkgs/npm/identity

### Token

The registration token received from Firebase for registering the device.

## APIs

### Register/Update a new device

Registers a new device with the given token in the device group for the given user principal if a token for that device doesn't already exist. Otherwise, it replaces the old token which might have become stale due to which a new token was generated.

> [!NOTE]
> The device fingerprint is used here to check if the given device is already registered or not!
```http
POST /notifications/:user_principal
{
  "registration_token": {
    "token": "...",
  },
  "signature": {/* Very Large JSON object */}
}
```

### Unregister a device

Removes the device from the device group for the given principal.

```http
DELETE /notifications/:user_principal
{
  "registration_token": {
    "token": "...",
  },
  "signature": {/* Very Large JSON object */}
}
```

### Send notification
Sends notification to a particular user principal

**Note: Needs to have a bearer auth key `Authorization: Bearer {token}` or could just use bearer auth method directly if your client provides that.**
```http
POST /notifications/:user_principal/send
{
  "data": {
     "title": string,
     "body": string
  },
  "signature": {/* Very Large JSON object */}
}