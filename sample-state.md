`{`
  `entities: {`
    `messages: {`
      `1: {`
        `id: 1,`
        `body: "hello everyone!",`
        `authorId: 1,`
        `channelId: 1`
      `},`
      `2: {`
        `id: 2,`
        `body: "when is the project due?",`
        `authorId: 1,`
        `channelId: 1`
      `},`
      `3: {`
        `id: 3,`
        `body: "this is an amazing slack clone",`
        `author_id: 2,`
        `channelId: 1`
      `}`
    `},`
    `users: {`
      `1: {`
        `id: 1,`
        `email: "test1@test.com",`
        `full_name: "Henry Han",`
        `authoredMessageIds: [1, 2],`
        `channelMembershipIds: [1]`
      `},`
      `2: {`
        `id: 2,`
        `email: "test2@test.com",`
        `full_name: "Irene Bae",`
        `authoredMessageIds: [3],`
        `channelMembershipIds: [1]`
       `},`
    `},`
    `channels: {`
      `1: {`
        `id: 1,`
        `name: "general",`
        `userIds: [1, 2],`
        `messageIds: [1, 2, 3]`
      `}`
    `}`
    `memberships: {`
      `1: {`
        `id: 1,`
        `userId: 1,`
        `channelId: 1`
      `}`
      `2: {`
        `id: 2,`
        `userId: 2,`
        `channelId: 1`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
  `},`
  `session: { currentUserId: 1 }`
`}`