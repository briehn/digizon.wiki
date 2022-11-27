````js
{
  entities:{
    users:{
      1:{
        id: 1,
        email: 'billyjoe@gmail.com',
        name: 'Billy Joe'
      },
      2:{
        id: 2,
        email: 'high4life@high.io',
        name: 'Bob Marley'
      },
      3:{
        id: 3,
        email: 'woe@woe.me',
        name: 'Wednesday Addams'
      }
   },
   products:{
      1:{
        id: 1,
        name: 'Thing',
        description: 'An sentient hand that was the result of an experiment.',
        category: 'Tools',
        price: 99.99
      },
      2:{
        id: 2,
        name: 'Golden Hemp Tray',
        description: '24K gold tray, made only for the classiest of users.',
        category: 'Decorations',
        price: 249.99
      },
      3:{
        id: 3,
        name: "A Pogostick",
        description: 'A pogostick meant for a specific someone.',
        category: 'Toys',
        price: 999.99
      }
   },
   reviews:{
      1: {
        id: 1,
        authorId: 3,
        productId: 1,
        body: 'No one buy Thing or I will ruin you.',
        rating: 5
      },
      2: {
        id: 2,
        authorId: 2,
        productId: 2,
        body: 'It's fake gold!',
        rating: 1
      },
      3: {
        id: 3,
        authorId: 1,
        productId: 1,
        body: 'I bought this for myself and it was very entertaining.',
        rating: 4
      }
   },
   carts:{
      1: {
        id: 1,
        userId: 3,
        productId: 1,
        numberOfItems: 1
      },
      2: {
        id: 2,
        userId: 2,
        productId: 2,
        numberOfItems: 2
      },
      3: {
        id: 3,
        userId: 1,
        productId: 1,
        numberOfItems: 15
      }
   }
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect Login Credentials"],
    reviewForm: ["Cannot leave an empty review. Please add text to body."],
  },
  session: { 
    currentUserId: 1 
  }
}
````