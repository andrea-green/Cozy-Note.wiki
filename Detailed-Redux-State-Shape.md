```
  {
    session: {},
    allNotes : {
        byId : {
            "note1" : {
                id : 1,
                author_id : 1,
                notebook_id : null,
                title : "Brain dump ",
                content: "Phyrexia pre order available now. "
                created_at: dateTime
            },
            "note2" : {
                id : 2,
                author_id : 3,
                notebook_id : 1,
                title : "Gift ideas",
                content: "commander decks, collector boosters"
                created_at: dateTime
            },
        },
        allIds : ["server1", "server2"]
    },
    allNotebooks : {
        byId : {
            "noteBook1" : {
                id : 1,
                owner_id : 1,
                name : "Chemistry notes",
               created_at: dateTime
            },
            "noteBook2" : {
                id : 2,
                owner_id : 2,
                name : "Biology notes",
               created_at: dateTime
            },
        },
        allIds : ["server1", "server2"]
    },
    singleNote : {
      "note1" : {
                id : 1,
                author_id : 1,
                notebook_id : null,
                title : "Brain dump ",
                content: "Phyrexia pre order available now. "
                created_at: dateTime
            },
    },
    channels : {
        byId : {
            "channel1" : {
                id : "channel1",
                name : "channelName",
                server : "server1",
                type : "channelType",
                is_private: bool
            },
            "channel2" : {
                id : "channel2",
                name : "channelName",
                server : "server1",
                type : "channelType",
                is_private: bool
            },
            "channel3" : {
                id : "channel3",
                name : "channelName",
                server : "server1",
                type : "channelType",
                is_private: bool
            },
            "channel4" : {
                id : "channel4",
                name : "channelName",
                server : "server1",
                type : "channelType",
                is_private: bool
            },
            "channel5" : {
                id : "channel5",
                name : "channelName",
                server : "server1",
                type : "channelType",
                is_private: bool
            },
        },
        allIds : ["channel1", "channel2", "channel3", "channel4", "channel5"],
    },
    members : {
       byId : {
           "member1" : {
                "id" : "member1",
                "username" : "memberUsername"
            },
            "member2" : {
                "id" : "member2",
                "username" : "memberUsername"
            },
            "member3" : {
                "id" : "member3",
                "username" : "memberUsername"
            },
          },
         allIds : ["member1","member2","member3"],
    },
    messages : {
        byId : {
            "message1" : {
                id : "message1",
                message: "messageContent",
                user : "user1",
                channel : "channel1"
                is_edited : bool,
                created_at : dateTime,
                User : {
                     "id" : "user1",
                     "username" : "username"
                }
            },
            "message2" : {
                id : "message2",
                message: "messageContent",
                user : "user2",
                channel : "channel1"
                is_edited : bool,
                created_at : dateTime,
                User : {
                     "id" : "user2",
                     "username" : "username"
                }
            },
            "message3" : {
                id : "message3",
                message: "messageContent",
                user : "user3",
                channel : "channel1"
                is_edited : bool,
                created_at : dateTime,
                User : {
                     "id" : "user3",
                     "username" : "username"
                }
            },
        },
        allIds : ["user1", "user2", "user3"]
    }
}

```