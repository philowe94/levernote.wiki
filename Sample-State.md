```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "johnsmith@test.com",
            },

        },
        notes: {
            1: {
                id: 1,
                title: "Groceries",
                body: "1. Milk 2. Cinnamon Toast Crunch",
                notebook_id: 1,
                author_id: 1,
                createdAt: "2021-05-4T08:35:23.549Z",
                updatedAt: "2021-05-4T08:35:23.549Z"

            },
            2: {
                id: 2,
                title: "Mothers Day Shopping",
                body: "1. Flowers 2. ???",
                notebook_id: 1,
                author_id: 1,
                createdAt: "2021-05-5T12:11:50.547Z",
                updatedAt: "2021-05-5T12:11:50.547Z",

            },
            3: {
                id: 3,
                title: "Godzilla vs Kong Review",
                body: "When they fought, it was cool.",
                notebook_id: 2,
                author_id: 1,
                createdAt: "2021-05-5T19:00:39.010Z",
                updatedAt: "2021-05-5T19:00:39.010Z",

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
                name: "Movies",
                author_id: 1,
            }

        },
        tags: {
            1: {
                id: 1,
                name: "Shopping",
                author_id: 1
            },
            2: {
                id: 2,
                name: "Movies",
                author_id: 1
            }
        },
        noteTags: {
            1: {
                noteId: 1,
                tagId: 1
            },
            2: {
                noteId: 2,
                tagId: 1
            }
            3: {
                noteId: 3,
                tagId: 2
            }
        }
    },
    session: {
        currentUserId: 1,
    }

}
```