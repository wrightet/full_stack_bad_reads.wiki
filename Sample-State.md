{
    entities: {
        books: {
            1: {
                title: 'The Hobbit',
                author: 'J.R.R Tolkien',
                genre: 'Fantasy',
                read: true,
                currentlyReading: false,
                wantToRead: false,
                reviewIds: [1,2]

            },
            2: {
                title: 'The Name of the Wind',
                author: 'Patrick Rothfuss',
                genre: 'Fantasy',
                read: true,
                currentlyReading: false,
                wantToRead: false,
                reviewIds: [1]

            }

        },

        reviews: {
            1: {
                {user_id: 1,
                rating: 2,
                body: 'A dull antiquated attempt at fantasy'
                },
                {user_id: 2,
                rating: 5,
                body: 'The best book ever written about elevens'
                }
                

            },
            2: {
                {user_id: 1,
                rating: 5,
                body:'When is the next one coming out? Because this is book is too rad for my dad'}
            }
        }
        users: {
            1: {
                username: 'Todd MacTodd',
                email: 'toddsonoftodd@gmail.com',
                reviewedBooks: [1, 2]

            },
            2: {
                username: 'Todd MacTodd',
                email: 'toddsonoftodd@gmail.com',
                reviewedBooks: [1]
            }
        }

        shelves: {
            1: {
                userId: 1,
                name: 'currently reading',
                bookIds: [1]
            },
            2: {
                userId: 1,
                name: 'read',
                bookIds: [1, 2]
            },
            3: {
                userId: 1,
                name: 'want to read',
                bookIds: [15, 21, 32, 4]
            }
                
        }
    },
    errors: {
        login: ["Incorrect username/password combination"],
            reviewForm: ["rating cannot be blank"],
  },
    session: {
        currentUserId: 1 }
}