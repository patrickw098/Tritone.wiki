```js
 {
   entities: {
     users: {
       1: {
         id: 1,
         username: "Parzival",
         display_name: "Parzival",
         online_status: true,
         avatar_url: "someimageurl.png",
         friends: [2,3,5],
         servers: [1]
       },
       2: {
         id: 2,
         username: "Art3mis",
         display_name: "Art3mis",
         online_status: false,
         avatar_url: "someimageurl.png",
         friends: [1,3],
         servers: [1]
       }
     },
     servers: {
       1: {
         id: 1,
         name: "High Five",
         creator_id: 1,
         image_url: "someimageurl.png",
         users: [1, 2, 3, 6, 7],
         channels: [1, 2, 3]
       }
     },
     channels: {
       1: {
         id: 1,
         name: "general",
         messages: [1, 2, 5, 7, 9, 23, 68, 90]
       },
       2: {
         id: 2,
         name: "riddles discussion",
         messages: [3, 4, 6, 8, 10, 27, 60, 127, 485, 575]
       }
     },
     messages: {
       1: {
         id: 1, 
         body: "I'm Wade Watts",
         author_id: 1,
         channel_id: 1,
       },
       2: {
         id: 2, 
         body: "Don't tell me your real name.",
         author_id: 2,
         channel_id: 1,
       }
     }
   },
   ui: {
     loading: false
   },
   session: {
     currUser: {
       id: 1
     }
   },
   errors: {
     sessionErrors: [],
     otherErrors: []
   }   
 }

  