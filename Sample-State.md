```javascript
{
    entities: {
        users: {
            1: {
                id: 3,
                username: "Peggie",
                shelvesIds: [9, 12],
                cannerIds: [2, 3],
                cannedIds: [6, 8, 11]
            }
        }
        shelves: {
            1: {
                id: 1,
                name: "The coolest shelf",
                about: "What you would consider the Top Shelf.",
                tinIds: [4, 8, 23, 85]
            }
            2: {
                id: 2,
                name: "Other things to consider.",
                about: "Just an extra shelf to fix.",
                tinIds: [2, 7, 23, 31]
            }
        }
        tins: {
            1: {
                id: 4,
                author_id: 9,
                title: "The Midnight Site",
                about: "From the creators of the Best Club",
                url: "www.whoismyson.com/1",
            }
            2: {
                id: 12,
                author_id: 22,
                title: "Dice's Strategy",
                about: "For those looking to get back into the game. Join now!",
                url: "www.frogsanddice.com/1",
            }
        }
        errors: {
            login: ["Invalid credentials!"],
            form: ["Please review your submission and try again!"],
            blanks: ["This entry cannot be blank."]
        }
        session: {
            currentUser: 3
        }
    }
}

```