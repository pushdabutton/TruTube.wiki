```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        url: "http://aws.something.com/somthingelse",
        authorId: 11,
        totalLikes: 5,
        comment_ids: [3,5,7,9,22]
        title: "Im The Best Gamer"
        description: "10 tips to git guud"
      },
      2: {
        id: 2,
        url: "http://aws.something.com/somthingelse",
        authorId: 25,
        totalLikes: 5,
        comment_ids: [12,17,23]
        title: "PS6 Unboxing"
        description: "watch me live my best life playing PS6"
      },
      3: {
        id: 3,
        url: "http://aws.something.com/somthingelse",
        authorId: 11,
        comment_ids: [],
        totalLikes: 2,
        title: "Shakshuka Receipe"
        description: "cant pronouce it but its the bomb"
        
      }
    },
    users: {
      11: {
        id: 11,
        url: "http://aws.something.com/somthingelse",
        authoredvideoIds: [1, 3], 
        username: "MegaMan"
               
      },
      25: {
        id: 25,
        url: "http://aws.something.com/somthingelse",
        authoredvideoIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        username: "SpiderMan_WannaBe"
      }
    },
    comments: {
      3: {
        id: 3,
        video_id: 2,
        authorId: 11,
        like_ids: [2,4,5,6],
        parent_id: null,
        body: "stop hacking noob"
      },
      2: {
        id: 4,
        video_id: 2,
        authorId: 12,
        like_ids: [],
        parent_id: 3,
        body: "how about you just git guud",
      },
      3: {
        id: 5,
        video_id: 3,
        authorId: 6,
        like_ids: [4,5,6,7,8],
        parent_id: null
        body: "how do you pronouce it??"
      }


    },
    Likes: {
      10: {
        likerId: 11,
        videoId: 1,
        value: true,
      },
      11: {
        likerId: 25,
        videoId: 1,
        value: false,
      },
      12: {
        likerId: 25,
        videoId: 3,
        value: true,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videoForm: ["video url cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```