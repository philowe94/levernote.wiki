```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "johnsmith@test.com",
            },
            2: {
                id: 2,
                email: "Kstyle@butterfly.com"
            }
        }
        notes: {
            1: {
                id: 1,
                title: "Groceries",
                body: "1. Milk 2. Cinnamon Toast Crunch",
                notebook_id: 1,
                author_id: 1
            },
            2: {
                id: 2,
                title: "Half Step",
                body: "Jump Dash Slash Switch Dash Fire",
                notebook_id: nil,
                author_id: 2
            },
            3: {
                id: 3,
                title: "Mothers Day Shopping",
                body: "1. Flowers 2. ???",
                notebook_id: 1,
                author_id: 1
            }

        },
        notebooks: {
            1: {
                id: 1,
                name: "Shopping Lists",
                author_id: 1,
            },
            2: {
                id: 2,
                name: "Servers",
                author_id: 2,
            }

        },
        tags: {
            1: {
                id: 1,
                name: "Shopping",
                author_id: 1
            }
        }
    }
}
```