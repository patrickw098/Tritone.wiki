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
         friend_ids: [2,3,5],
         server_ids: [1]
       },
       2: {
         id: 2,
         username: "Art3mis",
         display_name: "Art3mis",
         online_status: false,
         avatar_url: "someimageurl.png",
         friend_ids: [1,3],
         server_ids: [1]
       }
     },
     servers: {
       1: {
         id: 1,
         name: "High Five",
         creator_id: 1,
         image_url: "someimageurl.png",
         user_ids: [1, 2, 3, 6, 7],
         channel_ids: [1, 2, 3]
       }
     },
     channels: {
       1: {
         id: 1,
         name: "general",
         message_ids: [1, 2, 5, 7, 9, 23, 68, 90]
       },
       2: {
         id: 2,
         name: "riddles discussion",
         message_ids: [3, 4, 6, 8, 10, 27, 60, 127, 485, 575]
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

  