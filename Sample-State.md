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
                positions: [400, 401],
                shorting: false,
                tradeHist: [600, 601, 604, 605]
            },
            502: {
                id: 502,
                userId: 123,
                accountName: "short account",
                balance: 3674.50,
                positions: [402, 403],
                shorting: true,
                tradeHist: [602, 606]
            },
            503: {
                id: 503,
                userId: 124,
                accountName: "all or nothing",
                balance: 5.38,
                postitions: {ABC: [498, 50.19]},
                shorting: true,
                tradeHist: [603]
            }
        },
        positions: {
            400: {
                id: 400,
                acctNum: 501,
                ticker: 'ABC',
                shares: 100,
                price: 51.23
            },
            401: {
                id: 401,
                acctNum: 501,
                ticker: 'XYZ',
                shares: 200,
                price: 26.32
            },
            402: {
                id: 402,
                acctNum: 502,
                ticker: 'AAAA',
                shares: -100,
                price: 62.31
            },
            403: {
                id: 403,
                acctNum: 502,
                ticker: 'BBBB',
                shares: -50,
                price: 101.89
            },
            404: {
                id: 404,
                acctNum: 503,
                ticker: 'ABC',
                shares: 498,
                price: 50.19
            }
        },
        trades: {
            600: {
                id: 600,
                accId: 501,
                action: 'Buy',
                ticker: 'AAAA',
                numShares: 100,
                fillPrice: 50,
                totalDrCr: -5000,
                date: 'Mon Jul 19 2021 09:45:45'
                },
             601: {
                id: 601,
                accId: 501,
                action: 'Sell',
                ticker: 'AAAA',
                numShares: -100,
                fillPrice: 60,
                totalDrCr: 6000,
                date: 'Tue Jul 20 2021 11:12:02'
                },
            602: {
                id: 602,
                accId: 502,
                action: 'Sell',
                ticker: 'AAAA',
                numShares: -100,
                fillPrice: 62.31,
                totalDrCr: 6231.00,
                date: 'Thu Jul 22 2021 13:37:51'
                },
             603: {
                id: 603,
                accId: 503,
                action: 'Buy',
                ticker: 'ABC',
                numShares: 498,
                fillPrice: 50.19,
                totalDrCr: 24994.92,
                date: 'Thu Jul 22 2021 14:19:32'
                },
             604: {
                id: 604,
                accId: 501,
                action: 'Buy',
                ticker: 'ABC',
                numShares: 100,
                fillPrice: 51.23,
                totalDrCr: -5123.00,
                date: 'Fri Jul 23 2021 10:40:26'
                },
             605: {
                id: 605,
                accId: 501,
                action: 'Buy',
                ticker: 'XYZ',
                numShares: 200,
                fillPrice: 26.32,
                totalDrCr: -5264.00,
                date: 'Fri Jul 23 2021 10:50:53'
                },
             606: {
                id: 606,
                accId: 502,
                action: 'Sell',
                ticker: 'BBBB',
                numShares: -50,
                fillPrice: 101.89,
                totalDrCr: 5094.50,
                date: 'Fri Jul 23 2021 12:40:26'
                }
            }
        }
    },
    session: { 
        currentUserId: 501 
        },
    errors: {
        login: ["Incorrect username/password combination"]
    }
 }

// Notes about this sample state: 
// * First user has 2 accounts, second user has 1 account
// * tradeHist in accounts is an array of trade.id's