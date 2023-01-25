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
  
}

```