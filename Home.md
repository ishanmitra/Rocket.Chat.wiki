Welcome to the Rocket.Chat wiki!

This is a personal documentation of my findings while exploring the Rocket.chat core monorepo. Most of it is through my digging and understanding of how everything comes together.

**Important:** Don't bother looking up the official documentation. Those are for developers looking to create third party apps on top of the Rocket.chat interface or framework. The project I am looking to contribute to currently requires peeking at the Rocket.chat core codebase, especially the Composer component. I am entirely on my own at the moment.

# How to add hover over tags

Just wrap `<span title="example"></span>` around a particular DOM/TSX element and run the `yarn dsv` command, and on mouse hovering that element, a floating bubble will show "example" on that element. It has been helping me to quickly explore the codebase by "bookmarking" elements.

# Initial list of findings

1. `apps/meteor/packages/rocketchat-i18n/i18n/` is a symlink to `packages/i18n/src/locales`
2. `apps/meteor/packages/rocketchat-i18n/i18n/en.i18n.json` or `packages/i18n/src/locales/en.i18n.json` stores all the default English files. Probably the easiest thing to tinker about modifying strings for every existing sentence on RC.
3. Numbers enclosing in tag structures such as `<0></0>`, `<1></1>`, `<2></2>` and so on, are replaced. Texts within these tags can be thought of as labels. These are not rendered. Sometimes, they are labeled within `{{variable}}`. Need a better understanding of the `react-i18next` library.
4. The `react-18next` library has been explained visually [here](https://www.youtube.com/watch?v=SA_9i4TtxLQ).
5. `apps/meteor/client/views/room/composer` is the root folder probably containing all the files related to the Message Composer.
6. `apps/meteor/client/views/room/composer/RoomComposer/RoomComposer.tsx` is the root component of the Composer. It loads all the `{children}` components within this component.
7. [`apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx):
- In [L403](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L403): This code is responsible for the emoji picker
```tsx
<MessageComposerAction
	icon='emoji'
	disabled={!useEmojis || isRecording || !canSend}
	onClick={handleOpenEmojiPicker}
	title={t('Emoji')}
/>
```
- In [L409](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L409): This code renders the divider between the Emoji picker button and the Bold formatter button
```tsx
<MessageComposerActionsDivider />
```
- In [L410](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L410): This code renders the formatter buttons Bold, Italics, Strikethrough, Inline code, Multi-Line code, Link and KaTeX
```tsx
{chat.composer && formatters.length > 0 && (
	MessageBoxFormattingToolbar
		composer={chat.composer}
		variant={sizes.inlineSize < 480 ? 'small' : 'large'}
		items={formatters}
		disabled={isRecording || !canSend}
	/>
)}
```
- In [L428](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L428): This code renders the Submit button. How the button functions needs to be studied. Also disabling this code does not disable the Enter to send hotkey.
```tsx
<MessageComposerToolbarSubmit>
	{!canSend && (
		<MessageComposerButton primary onClick={onJoin} loading={joinMutation.isPending}>
			{t('Join')}
		</MessageComposerButton>
	)}
	{canSend && (
		<>
			{isEditing && <MessageComposerButton onClick={closeEditing}>{t('Cancel')}</MessageComposerButton>}
			<MessageComposerAction
				aria-label={t('Send')}
				icon='send'
				disabled={!canSend || (!typing && !isEditing)}
				onClick={handleSendMessage}
				secondary={typing || isEditing}
				info={typing || isEditing}
			/>
		</>
	)}
</MessageComposerToolbarSubmit>
```

- In [L161](https://github.com/ishanmitra/Rocket.Chat/blob/f92505204bc2061b80452389f4fe052792b8202c/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx#L161): When logging the parameters sent to `onSend()`, `text` holds the value of the user input in the Composer textbox, `tshow` is `undefined`, `previewUrls` is `undefined` and `isSlashCommandAllowed` is `true`
```tsx
const handleSendMessage = useEffectEvent(() => {
	const text = chat.composer?.text ?? '';
	chat.composer?.clear();
	popup.clear();

	// console.log("Executing handleSendMessage");
	// console.log("Text:", text);
	// console.log("tshow:", tshow);
	// console.log("previewUrls:", previewUrls);
	// console.log("isSlashCommandAllowed:", isSlashCommandAllowed);

	onSend?.({
		value: text,
		tshow,
		previewUrls,
		isSlashCommandAllowed,
	});
});
```
8. [`apps/meteor/client/views/room/composer/ComposerMessage.tsx`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/views/room/composer/ComposerMessage.tsx):
- From [L44](https://github.com/ishanmitra/Rocket.Chat/blob/0000781a7810e5e531d18480f9aa06c9f08d081f/apps/meteor/client/views/room/composer/ComposerMessage.tsx#L44) to [L67](https://github.com/ishanmitra/Rocket.Chat/blob/0000781a7810e5e531d18480f9aa06c9f08d081f/apps/meteor/client/views/room/composer/ComposerMessage.tsx#L67): Modifying the code as shown below to accept a hardcoded message proves that the onSend function is defined here and [`MessageBox.tsx`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/views/room/composer/messageBox/MessageBox.tsx) is imported in [L11](https://github.com/ishanmitra/Rocket.Chat/blob/0000781a7810e5e531d18480f9aa06c9f08d081f/apps/meteor/client/views/room/composer/ComposerMessage.tsx#L11) 
```tsx
onSend: async ({
	value: _text,
	tshow,
	previewUrls,
	isSlashCommandAllowed,
}: {
	value: string;
	tshow?: boolean;
	previewUrls?: string[];
	isSlashCommandAllowed?: boolean;
}): Promise<void> => {
	try {
		await chat?.action.stop('typing');
		const hardcodedMessage = "This is a hardcoded message!";

		const newMessageSent = await chat?.flows.sendMessage({
			text: hardcodedMessage,
			tshow,
			previewUrls,
			isSlashCommandAllowed,
		});
		if (newMessageSent) onSend?.();
	} catch (error) {
		dispatchToastMessage({ type: 'error', message: error });
	}
},
```
9. [`apps/meteor/client/lib/chats/ChatAPI.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/lib/chats/ChatAPI.ts)
- From [L146](https://github.com/ishanmitra/Rocket.Chat/blob/0000781a7810e5e531d18480f9aa06c9f08d081f/apps/meteor/client/lib/chats/ChatAPI.ts#L146): There is a definition for sendMessage, but I do not think it is part of the stack call.

```tsx
readonly flows: {
	readonly uploadFiles: (files: readonly File[], resetFileInput?: () => void) => Promise<void>;
	readonly sendMessage: ({
		text,
		tshow,
	}: {
		text: string;
		tshow?: boolean;
		previewUrls?: string[];
		isSlashCommandAllowed?: boolean;
	}) => Promise<boolean>;
	readonly processSlashCommand: (message: IMessage, userId: string | null) => Promise<boolean>;
	readonly processTooLongMessage: (message: IMessage) => Promise<boolean>;
	readonly processMessageEditing: (
			message: Pick<IMessage, '_id' | 't'> & Partial<Omit<IMessage, '_id' | 't'>>,
			previewUrls?: string[],
		) => Promise<boolean>;
		readonly processSetReaction: (message: Pick<IMessage, 'msg'>) => Promise<boolean>;
		readonly requestMessageDeletion: (message: IMessage) => Promise<void>;
		readonly replyBroadcast: (message: IMessage) => Promise<void>;
	};
```
10. [`apps/meteor/app/ui/client/lib/ChatMessages.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/app/ui/client/lib/ChatMessages.ts)
- In [L14](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/app/ui/client/lib/ChatMessages.ts#14): `sendMessage` is imported
```tsx
import { sendMessage } from '../../../../client/lib/chats/flows/sendMessage';
```
- In [L178](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/app/ui/client/lib/ChatMessages.ts#178): `sendMessage` binding function is present
```tsx
this.flows = {
	uploadFiles: uploadFiles.bind(null, this),
	sendMessage: sendMessage.bind(this, this),
	processSlashCommand: processSlashCommand.bind(null, this),
	processTooLongMessage: processTooLongMessage.bind(null, this),
	processMessageEditing: processMessageEditing.bind(null, this),
	processSetReaction: processSetReaction.bind(null, this),
	requestMessageDeletion: requestMessageDeletion.bind(this, this),
	replyBroadcast: replyBroadcast.bind(null, this),
};
```
11. [`apps/meteor/client/lib/chats/flows/sendMessage.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/lib/chats/flows/sendMessage.ts)
- [L38](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/client/lib/chats/flows/sendMessage.ts#38): The `sendMessage` function is declared here. Executing a `console.trace()` confirms the stack call.
```tsx
export const sendMessage = async (
	chat: ChatAPI,
	{
		text,
		tshow,
		previewUrls,
		isSlashCommandAllowed,
	}: { text: string; tshow?: boolean; previewUrls?: string[]; isSlashCommandAllowed?: boolean },
): Promise<boolean> => {
	console.trace("sendMessage function called with: text: ", text, ", tshow: ", tshow, ", previewUrls: ", previewUrls, ", isSlashCommandAllowed: ", isSlashCommandAllowed);
.
.
.
}
```

12. [`apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts)
- [L317](https://github.com/ishanmitra/Rocket.Chat/blob/develop/apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts#317): `text` is defined as a **getter function** and _NOT_ a variable. The `input.value` returns santized text from the `textarea` component.
```tsx
get text(): string {
	return input.value;
},
```