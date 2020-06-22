```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Zigid1",
                session_token: "*#*#*#*",
                shelves: [1, 12],
                canner: [2, 3],
                canned: [5, 6]
            }
            2: {
                id: 2,
                username: "Meggie",
                session_token: "-=-=-=-=-",
                shelves: [4, 10],
                canner: [14, 6],
                canned: [7, 9]
            }
            3: {
                id: 3,
                username: "Peggie",
                session_token: "/\/\/\/\/",
                shelves: [9, 12],
                canner: [2, 3],
                canned: [6, 8, 11]
            }
        }
        shelves: {
            1: {
                id: 1,
                about: "My most favorite things",
                private: false,
                tins: [4, 8, 23, 85]
            }
            2: {
                id: 2,
                about: "Party Ideas",
                private: true,
                tins: [2, 7, 23, 31]
            }
        }
        tins: {
            4: {
                id: 4,
                title: "The Midnight Site",
                about: "From the creators of the Best Club",
                link: "www.whoismyson.com",
            }
            12: {
                id: 12,
                title: "Dice's Strategy",
                about: "For those looking to get back into the game. Join now!",
                link: "www.frogsanddice.com",
            }
        }
        ui: {
            loading: false,
            browser: safari
        }
        errors: {
            login: "Invalid credentials!",
            form: "Please review your submission and try again!",
            blanks: "This entry cannot be blank.",
        }
        session: {
            currentUser: 1,
            session_token: "*#*#*#"
        }
    }
}

```