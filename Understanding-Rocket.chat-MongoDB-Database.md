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

# HTML rendering of the last Markdown message

While the JSON query for the large message is quite broad, the skeletal structure helps to generate the corresponding HTML structure as follows:
```
<h3>Introduction </h3>
<br>
<div>This is a test document to demonstrate markdown formatting. Markdown is a lightweight markup language used for creating formatted text using a plain-text editor. </div>
<br>
<div>| Emoji | Meaning | </div>
<div>|-------|-------------| </div>
<div>| <span title=":smiley:"><span class="rcx-message__emoji emojione emojione-people _1f603 :smiley:">😃</span></span>| Happy | </div>
<div>| <span title=":tada:"><span class="rcx-message__emoji emojione emojione-objects _1f389 :tada:">🎉</span></span> |Celebration | </div>
<div>| <span title=":rocket:"><span class="rcx-message__emoji emojione emojione-travel _1f680 :rocket:">🚀</span></span>| Rocket | </div>
<br>
<h3>Features of Markdown </h3>
<br>
<div>Markdown allows you to: </div>
<ul>
	<li>Write formatted text easily </li>
	<li>Use <strong>bold</strong> and <strong>italic</strong> styling </li>
	<li>Create tables, lists, and headings </li>
</ul>
<br>
<div>| Icon | Description | </div>
<div>|------|--------------| </div>
<div>| <span title=":wink:"><span class="rcx-message__emoji emojione emojione-people _1f609 :wink:">😉</span></span> | A playful wink | </div>
<div>| <span title=":pencil:"><span class="rcx-message__emoji emojione emojione-objects _1f4dd :pencil:">📝</span></span> | Editing or writing |</div>
<div>| <span title=":bulb:"><span class="rcx-message__emoji emojione emojione-objects _1f4a1 :bulb:">💡</span></span> | A bright idea | </div>
<br>
<h3>Conclusion </h3>
<br>
<div>Markdown is simple, versatile, and widely used in documentation, README files, and even online forums. <span title=":rocket:"><span class="rcx-message__emoji emojione emojione-travel _1f680 :rocket:">🚀</span></span></div>
```