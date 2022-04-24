GET /api/v1/room/{room_code}

Request
```
empty
```

Response
```
// 200 OK
{
    "room" : {
        "roomCode" : "asdf1234asdf1234",
        "users" : [ "Dog", "Cat" ],
        "currentUser" : {
            "nickname?" : "Cat",
            "isLeader" : false,
            "isMember" : true,
        } | null,
        "game?" : {
            "status" : "GOING" | "DONE",
            "category" : "Food",
            "keyword" : "Apple",
            "liar" : "Cat" | null,
        } | null,
    }
}

// 200 OK
{
    "room": {
        "roomCode": "cab21595cf",
        "users": [
            "Kyle"
        ],
        "currentUser": {
            "nickname": "Kyle",
            "isLeader": true,
            "isMember": true
        },
        "game": null
    }
}

// Not found user
{
    "room": {
        "roomCode": "a253f71dd8",
        "users": [],
        "currentUser": null,
        "game": null
    }
}

// Not this room member
{
    "room": {
        "roomCode": "a01f24121c",
        "users": [
            "Kyle3"
        ],
        "currentUser": {
            "nickname": null,
            "isLeader": false,
            "isMember": false
        },
        "game": null
    }
}
```