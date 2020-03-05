```javascript
{
entities:{
         users:{
               1: {
                  id: 1
                  username: "demo user"                 
                 }
               2: {}
               }
         bookshelf:{
                   1: {
                      id: 1
                      bookId: 2
                      status: "want to read"
                      },
                   2: {}
                   }
         books:{
               1: {
                  id: 1
                  title: "demo book"
                  writerId: 1
                  averageRate: 4.5
                  description: "this is just a demo book"
                  isbn: 1234567890
                 }
                2: {}
               }
         writers:{
               1: {
                  id: 1
                  name: "demo writer"
                  born: "US"
                  description: "a demo writer"
                 }
               }
         reviews:{
               1: {
                  id: 1
                  userId: 1
                  bookId: 4
                  rate: 3
                  title: "a review"
                  body: "not a bad one"
                  }
               }
         tags:{
               1: {
                   id: 1
                   name: "demo"
                  }
               2: {}
               }
          taggings:{
                   1: {
                      id: 1
                      tagId: 1
                      bookId: 2
                      }
                   }
         },
session:{
        currentUserId: 1
        }
errors:{
       session:{}
       reviews:{}
       tags:{}
       },
ui:{}
}
```