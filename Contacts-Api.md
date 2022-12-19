# Contact API
Contact API uses [json-rpc protocol](https://www.jsonrpc.org/specification).  
## Description of common action parameters
### Required for all methods  
- **token** (*string*) - user token  
### Required for specific methods  
- **appid** (*int*) - the application id, you can see this parametr in [GaijinCentral](https://central-admin.gaijin.net) in *Application* tab see *External IDs* value.
- **apprUid** - the unique identifier of the user for sending a friendship request
- **requestorUid** - the unique identifier of the user who sent the friendship request
- **groupName** - the name of the game
- **comment** - just a comment for some action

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
  "user_id": 118904911,
  "nick": "a_lobanov_adm",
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
    Possible contact status values:
    - `#requestsToMe` - the status of the user who received the friend request
    - `#myRequests` - the status of the user who send the friend request
    - `#approved` - status means users are friends
    - `#rejectedByMe` - the status of the user who rejected the friend request
    - `#myRejectedRequests` - the status of the user whose friend request was rejected
    - `InBlacklist' - the status of the user whose friend request was added to the black list
    - 'myBlacklist' - the status of the user who added to the black list

For more information about changing the status of the contact, see [scheme](#contact-status-change-scheme)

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
        "uid": 118904911,
        "nick": "a_lobanov_adm",
        "time": {
       "$date": 1671443640612
      }
    ]
  }
}
```

</details>

### Friendship request
```js
{
  "method": "cln_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token", //user who sends the friendship request
    "apprUid": 77021043, //userid you want to add as a friend
    "comment": "req_test", //just comment
    "groupName": "TycoonCity" 
  }
}
```

### Approve friendship request
```js
{
  "method": "cln_approve_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token", //user who approve the friendship
    "requestorUid": 118904911, //user who sent the friendship request
    "groupName": "TycoonCity"
  }
}
```

### Reject friendship request
```js
{
  "method": "cln_reject_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token" //user who reject the friendship",
    "requestorUid": 118904911, //user who sent the friendship request
    "groupName": "TycoonCity",
    "comment": "" // just comment
  }
}
```

### Cancel friendship request
```js
{
  "method": "cln_cancel_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token", //user who sends the friendship request
    "apprUid": 77021043, //user from the friendship request
    "groupName": "TycoonCity"
  }
}
```

### Delete from friedlist
```js
{
  "method": "cln_break_approval_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token", //user who delete the friend
    "requestorUid": 118904911, //user to delete from the friendlist
    "groupName": "TycoonCity",
    "comment": "break_test"
  }
}
```

### Add to black list
```js
{
  "method": "cln_blacklist_request_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token", 
    "requestorUid": 118904911, //user to add to the blacklist
    "groupName": "TycoonCity",
    "comment": "black_test"
  }
}
```

### Remove from black list
```js
{
  "method": "cln_remove_from_blacklist_for_contact",
  "id": "request id",
  "jsonrpc": "2.0",
  "params": {
    "token": "user token",
    "requestorUid": 118904911,
    "groupName": "TycoonCity",
    "comment": "test"
  }
}
```


## Contact status change scheme
