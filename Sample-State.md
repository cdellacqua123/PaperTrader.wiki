```javascript
 {
    entities: {
        users: {
            123: {
                id: 123,
                username: "John Keynes",
                email: "jk@econ.edu"
            },
            124: {
                id: 124,
                username: "Adam Smith",
                email: "as@econ.edu"
            }
        },
        accounts: {
            501: {
                id: 501,
                userId: 123,
                accountName: "long account",
                balance: 4613.00,
                positions: {ABC: [100, 51.23], XYZ: [200, 26.32]},
                shorting: false
            },
            502: {
                id: 502,
                userId: 123,
                accountName: "short account",
                balance: 3674.50,
                positions: {AAAA: [-100, 62.31], BBBB: [-50, 101.89]},
                shorting: true
            },
            503: {
                id: 503,
                userId: 124,
                accountName: "all or nothing",
                balance: 5.38,
                postitions: {ABC: [498, 50.19]},
                shorting: true
            }
        },
        history: {
            600: {
                id: 600,
                accId: 501,
                trades: {
                    AAAA: [100, 50, 5000, 'Mon Jul 19 2021 09:45:45'],
                    AAAA: [-100, 60, 6000, 'Tue Jul 20 2021 11:12:02'],
                    ABC: [100, 51.23, 5123.00, 'Fri Jul 23 2021 10:40:26'],
                    XYZ: [200, 26.32, 5264.00, 'Fri Jul 23 2021 10:50:53']
                }
            },
            601: {
                id: 601,
                accId: 502,
                trades: {
                    AAAA: [-100, 62.31, 6231.00, 'Thu Jul 22 2021 13:37:51'],
                    BBBB: [-50, 101.89, 5094.50, 'Fri Jul 23 2021 12:40:26']
                }
            },
            602: {
                id: 602,
                accId: 503,
                trades: {
                    ABC: [498, 50.19, 24994.92, 'Thu Jul 22 2021 14:19:32']
                }
            }
        }
    },
    session: { 
        currentUserId: 501 
        },
    errors: {
        login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
        }
 }

// Notes about this sample state: 
// * First user has 2 accounts, second user has 1 account
// * History does have a nested object with an array inside of it, I believe this will still be an efficient way to track history of 
//   trades specific to an account.