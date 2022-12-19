# Contact API
Contact API uses [json-rpc protocol](https://www.jsonrpc.org/specification).  
## Description of common action parameters
### Required for all methods  
- **token** (*string*) - user token  
### Required for specific methods  
- **appid** (*int*) - the application id, you can see this parametr in [GaijinCentral](https://central-admin.gaijin.net) in *Application* tab see *External IDs* value.
- **apprUid** (*int*) - the unique identifier of the user for sending a friendship request
- **requestorUid** (*int*) - the unique identifier of the user who sent the friendship request
- **groupName** (*string*) - the name of the game
- **comment** (*string*) - just a comment for some action

## Client methods  
### Login
For work with contact, the user must log in to the contact server. Without this, the contacts API may not work propely.
```js
{
  "method": "cln_cs_login",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "appid": 1222,
    "token": "user token"
  }
}
```
<details>
<summary><b>Response</b></summary>
NOTE: The following fields are present in response, but not supported:
- chardToken

```js
{
  "chardToken": 212969517706894,
  "user_id": 16929100,
  "nick": "test156",
  "login": {
    "first": 1670923278,
    "last": 1670926150
  },
  "externalid": []
}
```

</details>

## Get contact list
Action return the contact list for the user. Contact list is the map with key like `#TycoonCity#requestsToMe`  
  - `#TycoonCity` - the first part of the key is the game name
  - `#requestsToMe` - the second part of the key is the contact status

For more information about contact status and it's changing, see [scheme](#contact-status-change-scheme)

```js
{
  "method": "cln_get_contact_lists_ext",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token"
  }
}
```

<details>
<summary><b>Response</b></summary>

```js
{
  "jsonrpc": "2.0",
  "id": "912eb0e0-853e-47d6-a519-49dcb4b7e604",
  "result": {
    "#TycoonCity#requestsToMe": [
      {
        "uid": 118904222,
        "nick": "test260",
        "time": {
       "$date": 1671443640722
      }
    ],
    "#TycoonCity#approved": [
      {
        "uid": 16929170,
        "nick": "test217",
        "time": {
       "$date": 1671443640315
      },
      {
        "uid": 16929150,
        "nick": "test199",
        "time": {
       "$date": 1671443640112
      }
    ]
  }
}
```

</details>

## Client methods to change the status of contact 
All actions in this part return "OK" or error

### Friendship request
User id for the friendship request specified in the *apprUser* parameter
```js
{
  "method": "cln_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "apprUid": 16929100,
    "comment": "frendship test request",
    "groupName": "TycoonCity" 
  }
}
```

### Cancel friendship request
Cancel a friendship request to the user specified in the *apprUser* parameter
```js
{
  "method": "cln_cancel_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "apprUid": 16929100,
    "groupName": "TycoonCity"
  }
}
```

### Approve friendship request
Approve a friendship request from the user specified in the *requestorUid* parameter
```js
{
  "method": "cln_approve_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "requestorUid": 16929110,
    "groupName": "TycoonCity"
  }
}
```

### Reject friendship request
Reject a friendship request from the user specified in the *requestorUid* parameter
```js
{
  "method": "cln_reject_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "requestorUid": 16929110,
    "groupName": "TycoonCity",
    "comment": "reject friendship test request"
  }
}
```



### Delete user from friend list
Delete the user, specified in the *requestorUid* parameter, from friend list
```js
{
  "method": "cln_break_approval_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "requestorUid": 16929110,
    "groupName": "TycoonCity",
    "comment": "break_test"
  }
}
```

### Add to black list
Added the user, specified in the *requestorUid* parameter, to black list
```js
{
  "method": "cln_blacklist_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token", 
    "requestorUid": 16929110,
    "groupName": "TycoonCity",
    "comment": "black_test"
  }
}
```

### Remove from black list
Remove the user, specified in the *requestorUid* parameter, to black list
```js
{
  "method": "cln_remove_from_blacklist_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "requestorUid": 16929110,
    "groupName": "TycoonCity",
    "comment": "test"
  }
}
```


## Contact status

### Possible contact status values:
- `#requestsToMe` - the status of the user who received the friend request
- `#myRequests` - the status of the user who send the friend request
- `#approved` - status means users are friends
- `#rejectedByMe` - the status of the user who rejected the friend request
- `#myRejectedRequests` - the status of the user whose friend request was rejected
- `#InBlacklist` - the status of the user whose friend request was added to the black list
- `#myBlacklist` - the status of the user who added to the black list

### Status change scheme