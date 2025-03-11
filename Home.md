Welcome to the Rocket.Chat wiki!

This is a personal documentation of my findings while exploring the Rocket.chat core monorepo. Most of it is through my digging and understanding of how everything comes together.

**Important:** Don't bother looking up the official documentation. Those are for developers looking to create third party apps on top of the Rocket.chat interface or framework. The project I am looking to contribute to currently requires peeking at the Rocket.chat core codebase, especially the Composer component. I am entirely on my own at the moment.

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

# How to add hover over tags:

Just wrap `<span title="example"></span>` around a particular DOM/TSX element and run the `yarn dsv` command, and on mouse hovering that element, a floating bubble will show "example" on that element. It has been helping me to quickly explore the codebase by "bookmarking" elements.