GET /api/v1/room/{room_code}

Request
```
empty
```

Response
```
200 OK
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
```