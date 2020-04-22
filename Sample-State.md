```javascript
{
    entities: {
        users: {
            1: {
                id: 1
                username: "j.belfort",
                email: "wswolf@dollasigns.com",
                assetsIds: [1,2,3],
                watchListIds: [1,2]
            },
            2: {
                id: 2,
                username: "yeezy2020",
                email: "westisbest@kanye.com",
                assetsIds: [3],
                watchListIds: [3]
            }
        },
        assets: {
            1: {
                id: 1,
                ticker: 'AAPL',
                ownerId: [1],
                listId: [1,3]
            },
            2: {
                id: 2,
                ticker: 'GOOGL',
                ownerId: [1],
                listId: [2,3]
            },
            3: {
                id: 3,
                ticker: 'NVDA',
                ownerId: [1,2],
                listId: []
            }
            4: {
                id: 4,
                ticker: 'NKE',
                ownerId: [],
                listId: [3]
            }
        },
        watchLists: {
            1: {
                id: 1,
                name: 'wolfpack1',
                ownerId: [1],
                assetIds: [1]
            },
            2: {
                id: 2,
                name: 'wolfpack2',
                ownderId: [1],
                assetIds: [2]
            },
            3: {
                id: 3,
                name: 'yeezus',
                ownderId: [3],
                assetIds: [1,2,3]
            }
        }
    },
    session: { currentUserId: 1 },
    errors: {
        login: ["Incorrect username/password combination"],
        listForm:  ["Watchlist name cannot be blank"]
    },
}
```