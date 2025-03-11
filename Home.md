Welcome to the Rocket.Chat wiki!

This is a personal documentation of my findings while exploring the Rocket.chat core monorepo. Most of it is through my digging and understanding of how everything comes together.

**Important:** Don't bother looking up the official documentation. Those are for developers looking to create third party apps on top of the Rocket.chat interface or framework. The project I am looking to contribute to currently requires peeking at the Rocket.chat core codebase, especially the Composer component. I am entirely on my own at the moment.

# How to add hover over tags:

Just wrap `<span title="example"></span>` around a particular DOM/TSX element and run the `yarn dsv` command, and on mouse hovering that element, a floating bubble will show "example" on that element. It has been helping me to quickly explore the codebase by "bookmarking" elements.

# Initial list of findings:

1. `apps/meteor/packages/rocketchat-i18n/i18n/` is a symlink to `packages/i18n/src/locales`
2. `apps/meteor/packages/rocketchat-i18n/i18n/en.i18n.json` or `packages/i18n/src/locales/en.i18n.json` stores all the default English files. Probably the easiest thing to tinker about modifying strings for every existing sentence on RC.
3. Numbers enclosing in tag structures such as `<0></0>`, `<1></1>`, `<2></2>` and so on, are replaced. Texts within these tags can be thought of as labels. These are not rendered. Sometimes, they are labeled within `{{variable}}`. Need a better understanding of the `react-i18next` library.
4. The `react-18next` library has been explained visually [here](https://www.youtube.com/watch?v=SA_9i4TtxLQ).
5. `apps/meteor/client/views/room/composer` is the root folder probably containing all the files related to the Message Composer.
6. `apps/meteor/client/views/room/composer/RoomComposer/RoomComposer.tsx` is the root component of the Composer. It loads all the `{children}` components within this component.
7. [`apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx):
- In [L403](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L403): This code is responsible for the emoji picker
```
<MessageComposerAction
	icon='emoji'
	disabled={!useEmojis || isRecording || !canSend}
	onClick={handleOpenEmojiPicker}
	title={t('Emoji')}
/>
```
- In [L409](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L409): This code renders the divider between the Emoji picker button and the Bold formatter button
```
<MessageComposerActionsDivider />
```
- In [L410](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L410): This code renders the formatter buttons Bold, Italics, Strikethrough, Inline code, Multi-Line code, Link and KaTeX
```
{chat.composer && formatters.length > 0 && (
	MessageBoxFormattingToolbar
		composer={chat.composer}
		variant={sizes.inlineSize < 480 ? 'small' : 'large'}
		items={formatters}
		disabled={isRecording || !canSend}
	/>
)}
```
- In [L418](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L418): This code renders the attach media buttons which contains a `MessageComposerActionsDivider` component, Audio Message, Video Message, Upload file and More actions buttons
```
<MessageBoxActionsToolbar
	canSend={canSend}
	typing={typing}
	isMicrophoneDenied={isMicrophoneDenied}
	rid={room._id}
	tmid={tmid}
	isRecording={isRecording}
	variant={sizes.inlineSize < 480 ? 'small' : 'large'}
/>
```

# How to open the Rocket.chat Meteor MongoDB database

1. Download using `wget`
```
$ wget https://downloads.mongodb.com/compass/mongodb-mongosh_2.4.2_amd64.deb
```
2. Install using `dpkg`
```
$ sudo dpkg -i mongodb-mongosh_2.4.2_amd64.deb
```
3. Test to see if mongosh is successfully installed
```
$ mongosh --version
```
It should give you the version number if it is installed successfully.

Ensure Rocket.chat is running. You may encounter a message log like this:
```
@rocket.chat/meteor:dsv: I20250311-18:59:32.516(5.5)? +-----------------------------------------------+
@rocket.chat/meteor:dsv: I20250311-18:59:32.517(5.5)? |                 SERVER RUNNING                |
@rocket.chat/meteor:dsv: I20250311-18:59:32.518(5.5)? +-----------------------------------------------+
@rocket.chat/meteor:dsv: I20250311-18:59:32.519(5.5)? |                                               |
@rocket.chat/meteor:dsv: I20250311-18:59:32.519(5.5)? |  Rocket.Chat Version: 7.5.0-develop           |
@rocket.chat/meteor:dsv: I20250311-18:59:32.519(5.5)? |       NodeJS Version: 22.13.1 - x64           |
@rocket.chat/meteor:dsv: I20250311-18:59:32.519(5.5)? |      MongoDB Version: 7.0.5                   |
@rocket.chat/meteor:dsv: I20250311-18:59:32.519(5.5)? |       MongoDB Engine: wiredTiger              |
@rocket.chat/meteor:dsv: I20250311-18:59:32.520(5.5)? |             Platform: linux                   |
@rocket.chat/meteor:dsv: I20250311-18:59:32.520(5.5)? |         Process Port: 27720                   |
@rocket.chat/meteor:dsv: I20250311-18:59:32.520(5.5)? |             Site URL: http://localhost:3000/  |
@rocket.chat/meteor:dsv: I20250311-18:59:32.520(5.5)? |     ReplicaSet OpLog: Enabled                 |
@rocket.chat/meteor:dsv: I20250311-18:59:32.521(5.5)? |          Commit Hash: f92505204b              |
@rocket.chat/meteor:dsv: I20250311-18:59:32.521(5.5)? |        Commit Branch: tinkering-branch        |
@rocket.chat/meteor:dsv: I20250311-18:59:32.521(5.5)? |                                               |
@rocket.chat/meteor:dsv: I20250311-18:59:32.522(5.5)? +-----------------------------------------------+
```
This means that the mongoDB instance is also running.

4. Check the port where the mongoDB is running
```
$ ps aux | grep mongod
```
You should see something such as this
```
ishan    1109271  1.1  0.9 3029832 77820 pts/7   Sl+  19:00   0:48 /home/ishan/.meteor/packages/meteor-tool/.3.1.2.h9ndkk7lrql++os.linux.x86_64+web.browser+web.browser.legacy+web.cordova/mt-os.linux.x86_64/dev_bundle/mongodb/bin/mongod --bind_ip 127.0.0.1 --port 3001 --dbpath /home/ishan/Rocket.Chat/apps/meteor/.meteor/local/db --oplogSize 8 --replSet meteor --noauth
ishan    1121117  0.0  0.0   4032  1972 pts/5    S+   20:09   0:00 grep --color=auto mongod
```
This means the port to connect to is `mongodb://localhost:3001`  
5. Run to successfully connect to the Rocket.chat mongoDB database
```
$ mongosh "mongodb://localhost:3001"
```

# Understanding the mongoDB database

MongoDB is NoSQL based, so information is stored in Binary JSON. The following are two screenshots showing the rendered markdown texts on screen. One screenshot is from the `#general` room, and the other is from `#testroom`, which is a room created by me.

![image](https://github.com/user-attachments/assets/8cccbc55-ff34-4eba-9281-e2de138f174d)
![image](https://github.com/user-attachments/assets/18c1352d-d992-4245-af30-86053d14935b)

To observe how mongoDB stores them in the NoSQL database, these messages were sent into these two rooms.

1. Start with connecting to the mongoDB database:
```
$ mongosh "mongodb://localhost:3001"
```
You will get something like this
```
Connecting to:          mongodb://localhost:3001/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+2.4.2
Using MongoDB:          7.0.5
Using Mongosh:          2.4.2

For mongosh info see: https://www.mongodb.com/docs/mongodb-shell/

------
   The server generated these startup warnings when booting
   2025-03-11T18:56:45.599+05:30: Using the XFS filesystem is strongly recommended with the WiredTiger storage engine. See http://dochub.mongodb.org/core/prodnotes-filesystem
   2025-03-11T18:56:47.625+05:30: /sys/kernel/mm/transparent_hugepage/enabled is 'always'. We suggest setting it to 'never'
   2025-03-11T18:56:47.625+05:30: vm.max_map_count is too low
------

meteor [direct: primary] test>
```
It is currently in the `test` database, which is not the correct database to check our messages.  
2. List all the databases with `show dbs`:
```
meteor [direct: primary] test> show dbs
admin    80.00 KiB
config  324.00 KiB
local     2.23 MiB
meteor    6.79 MiB
```
3. Switch to the `meteor` database:
```
meteor [direct: primary] test> use meteor
switched to db meteor
meteor [direct: primary] meteor>
```
The prompt now shows `meteor` instead of `test` so we are in the correct database.
4. List all the collections:
```
meteor [direct: primary] meteor> show collections
.
.
.
rocketchat_message
rocketchat_message_reads
.
.
.
rocketchat_roles
rocketchat_room
.
.
.
```
It will list a bunch of collections which I have omitted, as we would like to focus on `rocketchat_message` and `rocketchat_room`.
5. List all the rooms. Note that since the last message of the `#testroom` has a large message, the JSON output is large, so it will be truncated. We can observe the full message when listing the messages.
```
meteor [direct: primary] meteor> db.rocketchat_room.find().limit(5).pretty()
[
  {
    _id: 'GENERAL',
    ts: ISODate('2025-03-10T01:18:47.227Z'),
    t: 'c',
    name: 'general',
    usernames: [],
    msgs: 3,
    usersCount: 1,
    _updatedAt: ISODate('2025-03-11T17:20:04.414Z'),
    u: { _id: 'rocket.cat', username: 'rocket.cat', name: 'Rocket.Cat' },
    default: true,
    lastMessage: {
      _id: 'yitNosAKEtz2WjsLa',
      rid: 'GENERAL',
      msg: '## Here is another markdown message',
      ts: ISODate('2025-03-11T17:20:02.952Z'),
      u: {
        _id: '2mvmcvapWmG7oWhZc',
        username: 'ishan.mitra',
        name: 'Ishan Mitra'
      },
      _updatedAt: ISODate('2025-03-11T17:20:03.776Z'),
      urls: [],
      mentions: [],
      channels: [],
      md: [
        {
          type: 'HEADING',
          level: 2,
          value: [
            {
              type: 'PLAIN_TEXT',
              value: 'Here is another markdown message'
            }
          ]
        }
      ]
    },
    lm: ISODate('2025-03-11T17:20:02.952Z')
  },
  {
    _id: '67d09c4469865d4f6ff04926',
    fname: 'testroom',
    _updatedAt: ISODate('2025-03-11T20:38:12.993Z'),
    topic: 'This is a test room topic',
    broadcast: false,
    encrypted: false,
    name: 'testroom',
    t: 'p',
    msgs: 2,
    usersCount: 1,
    u: {
      _id: '2mvmcvapWmG7oWhZc',
      username: 'ishan.mitra',
      name: 'Ishan Mitra'
    },
    ts: ISODate('2025-03-11T20:25:40.588Z'),
    ro: false,
    sysMes: true,
    default: false,
    lastMessage: {
      _id: 'HZpWmm6AYhn6FawF8',
      rid: '67d09c4469865d4f6ff04926',
      msg: '### Introduction  \n' +
        'This is a test document to demonstrate markdown formatting. Markdown is a lightweight markup language used for creating formatted text using a plain-text editor.  \n' +
        '\n' +
        '| Emoji |     Meaning  |  \n' +
        '|-------|-------------|  \n' +
        '|   😃   | Happy          |  \n' +
        '|   🎉   | Celebration |  \n' +
        '|   🚀   | Rocket         |  \n' +
        '\n' +
        '### Features of Markdown  \n' +
        'Markdown allows you to:  \n' +
        '- Write formatted text easily  \n' +
        '- Use **bold** and *italic* styling  \n' +
        '- Create tables, lists, and headings  \n' +
        '\n' +
        '| Icon |   Description   |  \n' +
        '|------|--------------|  \n' +
        '| :wink: | A playful wink |  \n' +
        '| :pencil: | Editing or writing |  \n' +
        '| :bulb: | A bright idea        |  \n' +
        '\n' +
        '### Conclusion  \n' +
        'Markdown is simple, versatile, and widely used in documentation, README files, and even online forums. 🚀',
      ts: ISODate('2025-03-11T20:35:30.635Z'),
      u: {
        _id: '2mvmcvapWmG7oWhZc',
        username: 'ishan.mitra',
        name: 'Ishan Mitra'
      },
      _updatedAt: ISODate('2025-03-11T20:37:48.837Z'),
      urls: [],
      mentions: [],
      channels: [],
      md: [
        {
          type: 'HEADING',
          level: 3,
          value: [ { type: 'PLAIN_TEXT', value: 'Introduction  ' } ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'PARAGRAPH',
          value: [
            {
              type: 'PLAIN_TEXT',
              value: 'This is a test document to demonstrate markdown formatting. Markdown is a lightweight markup language used for creating formatted text using a plain-text editor.  '
            }
          ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '| Emoji |     Meaning  |  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '|-------|-------------|  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '|   ' },
            { type: 'EMOJI', unicode: '😃' },
            { type: 'PLAIN_TEXT', value: '   | Happy          |  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '|   ' },
            { type: 'EMOJI', unicode: '🎉' },
            { type: 'PLAIN_TEXT', value: '   | Celebration |  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '|   ' },
            { type: 'EMOJI', unicode: '🚀' },
            { type: 'PLAIN_TEXT', value: '   | Rocket         |  ' }
          ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'HEADING',
          level: 3,
          value: [ { type: 'PLAIN_TEXT', value: 'Features of Markdown  ' } ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: 'Markdown allows you to:  ' }
          ]
        },
        {
          type: 'UNORDERED_LIST',
          value: [
            {
              type: 'LIST_ITEM',
              value: [
                {
                  type: 'PLAIN_TEXT',
                  value: 'Write formatted text easily  '
                }
              ]
            },
            {
              type: 'LIST_ITEM',
              value: [
                { type: 'PLAIN_TEXT', value: 'Use ' },
                {
                  type: 'BOLD',
                  value: [ { type: 'PLAIN_TEXT', value: 'bold' } ]
                },
                { type: 'PLAIN_TEXT', value: ' and ' },
                {
                  type: 'BOLD',
                  value: [ { type: 'PLAIN_TEXT', value: 'italic' } ]
                },
                { type: 'PLAIN_TEXT', value: ' styling  ' }
              ]
            },
            {
              type: 'LIST_ITEM',
              value: [
                {
                  type: 'PLAIN_TEXT',
                  value: 'Create tables, lists, and headings  '
                }
              ]
            }
          ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'PARAGRAPH',
          value: [
            {
              type: 'PLAIN_TEXT',
              value: '| Icon |   Description   |  '
            }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '|------|--------------|  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '| ' },
            {
              type: 'EMOJI',
              value: { type: 'PLAIN_TEXT', value: 'wink' },
              shortCode: 'wink'
            },
            { type: 'PLAIN_TEXT', value: ' | A playful wink |  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '| ' },
            {
              type: 'EMOJI',
              value: { type: 'PLAIN_TEXT', value: 'pencil' },
              shortCode: 'pencil'
            },
            { type: 'PLAIN_TEXT', value: ' | Editing or writing |  ' }
          ]
        },
        {
          type: 'PARAGRAPH',
          value: [
            { type: 'PLAIN_TEXT', value: '| ' },
            {
              type: 'EMOJI',
              value: { type: 'PLAIN_TEXT', value: 'bulb' },
              shortCode: 'bulb'
            },
            {
              type: 'PLAIN_TEXT',
              value: ' | A bright idea        |  '
            }
          ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'HEADING',
          level: 3,
          value: [ { type: 'PLAIN_TEXT', value: 'Conclusion  ' } ]
        },
        { type: 'LINE_BREAK' },
        {
          type: 'PARAGRAPH',
          value: [
            {
              type: 'PLAIN_TEXT',
              value: 'Markdown is simple, versatile, and widely used in documentation, README files, and even online forums. '
            },
            { type: 'EMOJI', unicode: '🚀' }
          ]
        }
      ],
      editedAt: ISODate('2025-03-11T20:37:48.802Z'),
      editedBy: { _id: '2mvmcvapWmG7oWhZc', username: 'ishan.mitra' }
    },
    lm: ISODate('2025-03-11T20:37:53.274Z')
  }
]
meteor [direct: primary] meteor> db.rocketchat_message.find().limit(5).pretty()
[
  {
    _id: '67ce8dae77e83bffe2060966',
    t: 'uj',
    rid: 'GENERAL',
    ts: ISODate('2025-03-10T06:58:54.342Z'),
    msg: 'ishan.mitra',
    u: {
      _id: '2mvmcvapWmG7oWhZc',
      username: 'ishan.mitra',
      name: 'Ishan Mitra'
    },
    groupable: false,
    _updatedAt: ISODate('2025-03-10T06:58:54.342Z')
  },
  {
    _id: 'qy68vt6LYqEwHyErc',
    rid: 'GENERAL',
    msg: '# This is markdown',
    ts: ISODate('2025-03-11T10:06:03.124Z'),
    u: {
      _id: '2mvmcvapWmG7oWhZc',
      username: 'ishan.mitra',
      name: 'Ishan Mitra'
    },
    _updatedAt: ISODate('2025-03-11T10:06:03.202Z'),
    urls: [],
    mentions: [],
    channels: [],
    md: [
      {
        type: 'HEADING',
        level: 1,
        value: [ { type: 'PLAIN_TEXT', value: 'This is markdown' } ]
      }
    ]
  },
  {
    _id: 'yitNosAKEtz2WjsLa',
    rid: 'GENERAL',
    msg: '## Here is another markdown message',
    ts: ISODate('2025-03-11T17:20:02.952Z'),
    u: {
      _id: '2mvmcvapWmG7oWhZc',
      username: 'ishan.mitra',
      name: 'Ishan Mitra'
    },
    _updatedAt: ISODate('2025-03-11T17:20:03.776Z'),
    urls: [],
    mentions: [],
    channels: [],
    md: [
      {
        type: 'HEADING',
        level: 2,
        value: [
          {
            type: 'PLAIN_TEXT',
            value: 'Here is another markdown message'
          }
        ]
      }
    ]
  },
  {
    _id: 'eFpFR9uAcvNwYAbdE',
    rid: '67d09c4469865d4f6ff04926',
    msg: ':wink: this is a testroom :wink:',
    ts: ISODate('2025-03-11T20:26:22.199Z'),
    u: {
      _id: '2mvmcvapWmG7oWhZc',
      username: 'ishan.mitra',
      name: 'Ishan Mitra'
    },
    _updatedAt: ISODate('2025-03-11T20:26:22.239Z'),
    urls: [],
    mentions: [],
    channels: [],
    md: [
      {
        type: 'PARAGRAPH',
        value: [
          {
            type: 'EMOJI',
            value: { type: 'PLAIN_TEXT', value: 'wink' },
            shortCode: 'wink'
          },
          { type: 'PLAIN_TEXT', value: ' this is a testroom ' },
          {
            type: 'EMOJI',
            value: { type: 'PLAIN_TEXT', value: 'wink' },
            shortCode: 'wink'
          }
        ]
      }
    ]
  },
  {
    _id: 'HZpWmm6AYhn6FawF8',
    rid: '67d09c4469865d4f6ff04926',
    msg: '### Introduction  \n' +
      'This is a test document to demonstrate markdown formatting. Markdown is a lightweight markup language used for creating formatted text using a plain-text editor.  \n' +
      '\n' +
      '| Emoji |     Meaning  |  \n' +
      '|-------|-------------|  \n' +
      '|   😃   | Happy          |  \n' +
      '|   🎉   | Celebration |  \n' +
      '|   🚀   | Rocket         |  \n' +
      '\n' +
      '### Features of Markdown  \n' +
      'Markdown allows you to:  \n' +
      '- Write formatted text easily  \n' +
      '- Use **bold** and *italic* styling  \n' +
      '- Create tables, lists, and headings  \n' +
      '\n' +
      '| Icon |   Description   |  \n' +
      '|------|--------------|  \n' +
      '| :wink: | A playful wink |  \n' +
      '| :pencil: | Editing or writing |  \n' +
      '| :bulb: | A bright idea        |  \n' +
      '\n' +
      '### Conclusion  \n' +
      'Markdown is simple, versatile, and widely used in documentation, README files, and even online forums. 🚀',
    ts: ISODate('2025-03-11T20:35:30.635Z'),
    u: {
      _id: '2mvmcvapWmG7oWhZc',
      username: 'ishan.mitra',
      name: 'Ishan Mitra'
    },
    _updatedAt: ISODate('2025-03-11T20:37:48.837Z'),
    urls: [],
    mentions: [],
    channels: [],
    md: [
      {
        type: 'HEADING',
        level: 3,
        value: [ { type: 'PLAIN_TEXT', value: 'Introduction  ' } ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'PARAGRAPH',
        value: [
          {
            type: 'PLAIN_TEXT',
            value: 'This is a test document to demonstrate markdown formatting. Markdown is a lightweight markup language used for creating formatted text using a plain-text editor.  '
          }
        ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'PARAGRAPH',
        value: [ { type: 'PLAIN_TEXT', value: '| Emoji |     Meaning  |  ' } ]
      },
      {
        type: 'PARAGRAPH',
        value: [ { type: 'PLAIN_TEXT', value: '|-------|-------------|  ' } ]
      },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '|   ' },
          { type: 'EMOJI', unicode: '😃' },
          { type: 'PLAIN_TEXT', value: '   | Happy          |  ' }
        ]
      },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '|   ' },
          { type: 'EMOJI', unicode: '🎉' },
          { type: 'PLAIN_TEXT', value: '   | Celebration |  ' }
        ]
      },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '|   ' },
          { type: 'EMOJI', unicode: '🚀' },
          { type: 'PLAIN_TEXT', value: '   | Rocket         |  ' }
        ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'HEADING',
        level: 3,
        value: [ { type: 'PLAIN_TEXT', value: 'Features of Markdown  ' } ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'PARAGRAPH',
        value: [ { type: 'PLAIN_TEXT', value: 'Markdown allows you to:  ' } ]
      },
      {
        type: 'UNORDERED_LIST',
        value: [
          {
            type: 'LIST_ITEM',
            value: [
              {
                type: 'PLAIN_TEXT',
                value: 'Write formatted text easily  '
              }
            ]
          },
          {
            type: 'LIST_ITEM',
            value: [
              { type: 'PLAIN_TEXT', value: 'Use ' },
              {
                type: 'BOLD',
                value: [ { type: 'PLAIN_TEXT', value: 'bold' } ]
              },
              { type: 'PLAIN_TEXT', value: ' and ' },
              {
                type: 'BOLD',
                value: [ { type: 'PLAIN_TEXT', value: 'italic' } ]
              },
              { type: 'PLAIN_TEXT', value: ' styling  ' }
            ]
          },
          {
            type: 'LIST_ITEM',
            value: [
              {
                type: 'PLAIN_TEXT',
                value: 'Create tables, lists, and headings  '
              }
            ]
          }
        ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '| Icon |   Description   |  ' }
        ]
      },
      {
        type: 'PARAGRAPH',
        value: [ { type: 'PLAIN_TEXT', value: '|------|--------------|  ' } ]
      },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '| ' },
          {
            type: 'EMOJI',
            value: { type: 'PLAIN_TEXT', value: 'wink' },
            shortCode: 'wink'
          },
          { type: 'PLAIN_TEXT', value: ' | A playful wink |  ' }
        ]
      },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '| ' },
          {
            type: 'EMOJI',
            value: { type: 'PLAIN_TEXT', value: 'pencil' },
            shortCode: 'pencil'
          },
          { type: 'PLAIN_TEXT', value: ' | Editing or writing |  ' }
        ]
      },
      {
        type: 'PARAGRAPH',
        value: [
          { type: 'PLAIN_TEXT', value: '| ' },
          {
            type: 'EMOJI',
            value: { type: 'PLAIN_TEXT', value: 'bulb' },
            shortCode: 'bulb'
          },
          { type: 'PLAIN_TEXT', value: ' | A bright idea        |  ' }
        ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'HEADING',
        level: 3,
        value: [ { type: 'PLAIN_TEXT', value: 'Conclusion  ' } ]
      },
      { type: 'LINE_BREAK' },
      {
        type: 'PARAGRAPH',
        value: [
          {
            type: 'PLAIN_TEXT',
            value: 'Markdown is simple, versatile, and widely used in documentation, README files, and even online forums. '
          },
          { type: 'EMOJI', unicode: '🚀' }
        ]
      }
    ],
    editedAt: ISODate('2025-03-11T20:37:48.802Z'),
    editedBy: { _id: '2mvmcvapWmG7oWhZc', username: 'ishan.mitra' }
  }
]
```
The JSON query is quite large and complex, but it provides valuable insights into how markdown is processed from the original message into a JSON structure. This understanding will assist in decoding the code that converts markdown language into HTML and vice versa.