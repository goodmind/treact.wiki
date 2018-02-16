# Future

- [Techdebt](https://www.bithound.io/github/goodmind/treact/development/techdebt)
- [Updates manager](https://github.com/zerobias/telegram-mtproto/issues/20)
- Reduce bundle size

# 0.2
### TypeScript
- [ ] stricter types (any any any 😋 )
   - [ ] This is impossible until ramda has better typings
- [ ] Mapped MTProto types (https://goo.gl/JmBEwO)
### React & Redux
### Telegram
- [ ] AST parser for TL, so we can better represent types (https://github.com/zerobias/ties or https://github.com/Termina1/tlhydra/tree/rewrite)
- [ ] [Send plain-text messages to user or group](/goodmind/treact/issues/10)
- [ ] [View media in messages: photo, video](/goodmind/treact/issues/45)
- [ ] Desktop notifications
- [ ] Emoji display in all browsers (Chrome, non-OSX ones)
  - [ ] https://www.npmjs.com/package/react-twemoji
- [ ] Emoji keyboard
- [ ] View brief profile info
- [ ] View group info, members list
- [ ] Download documents from messages
- [ ] Send files (photos or documents) via attach icon or drag'n'drop

# 0.1 (July 2017)
### TypeScript
- [x] noImplicitAny
- [x] TL to TypeScript generator (https://github.com/goodmind/tl2typescript)
### Webpack
### Redux & React
- [x] flatten histories state
- [x] migrate from `react-router` 3.x
- [x] remove `redux-connect`
### Telegram
- [x] Sign in by phone number + SMS code
- [x] View messages history for each chat/group (bottom-posting) with infinite scrolling
- [x] View list of existings chats (up-posting) with infinite scrolling

