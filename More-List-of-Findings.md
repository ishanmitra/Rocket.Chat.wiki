In [`apps/meteor/app/ui/client/lib/ChatMessages.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/app/ui/client/lib/ChatMessages.ts#L188): The definition of the editor functions are defined here.
```tsx
public get currentEditing() {
	if (!this.composer || !this.currentEditingMID) {
		return undefined;
	}

	return {
		mid: this.currentEditingMID,
		reset: async (): Promise<boolean> => {
			if (!this.composer || !this.currentEditingMID) {
				return false;
			}

			const message = await this.data.findMessageByID(this.currentEditingMID);
			if (this.composer.text !== message?.msg) {
				this.composer.setText(message?.msg ?? '');
				return true;
			}

			return false;
		},
		stop: async (): Promise<void> => {
			if (!this.composer || !this.currentEditingMID) {
				return;
			}

			const message = await this.data.findMessageByID(this.currentEditingMID);
			const draft = this.composer.text;

			if (draft === message?.msg) {
				await this.data.discardDraft(this.currentEditingMID);
			} else {
				await this.data.saveDraft(this.currentEditingMID, (await this.data.getDraft(this.currentEditingMID)) || draft);
			}
				this.composer.setEditingMode(false);
			this.currentEditingMID = undefined;
			clearHighlightMessage();
		},
		cancel: async (): Promise<void> => {
			if (!this.currentEditingMID) {
				return;
			}

			await this.data.discardDraft(this.currentEditingMID);
			await this.currentEditing?.stop();
			this.composer?.setText((await this.data.getDraft(undefined)) ?? '');
		},
	};
}
```

In [`apps/meteor/client/components/message/toolbar/useEditMessageAction.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/client/components/message/toolbar/useEditMessageAction.ts#L47): The definition of the function when Edit Message is selected, are defined here.
```ts
return {
		id: 'edit-message',
		icon: 'edit',
		label: 'Edit',
		context: ['message', 'message-mobile', 'threads', 'federated'],
		type: 'management',
		async action() {
			await chat?.messageEditing.editMessage(message);
		},
		order: 8,
		group: 'menu',
	};
```

In [`apps/meteor/app/ui/client/lib/ChatMessages.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/app/ui/client/lib/ChatMessages.ts#L117): The `editMessage` is defined here.
```tsx
editMessage: async (message: IMessage, { cursorAtStart = false }: { cursorAtStart?: boolean } = {}) => {
	const text = (await this.data.getDraft(message._id)) || message.attachments?.[0]?.description || message.msg;

	await this.currentEditing?.stop();

	if (!this.composer || !(await this.data.canUpdateMessage(message))) {
		return;
	}

	this.currentEditingMID = message._id;
	setHighlightMessage(message._id);
	this.composer.setEditingMode(true);

	this.composer.setText(text);
	cursorAtStart && this.composer.setCursorToStart();
	!cursorAtStart && this.composer.setCursorToEnd();
	this.composer.focus();
},
```

In [`apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts):

- In [`L251`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts#L251): The `!document.execCommand?.('insertText', false, text)` should not be confused with the insertText command declared inside this TypeScript file. This is a deprecated but still a highly working function that ensures the history of the editor is still being maintained.

```ts
if (!document.execCommand?.('insertText', false, pattern.replace('{{text}}', selectedText))) {
	input.value = initText + pattern.replace('{{text}}', selectedText) + finalText;
}
```

- In [`L298`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/app/ui-message/client/messageBox/createComposerAPI.ts#L298): The `substring` function is defined here. This needs to be updated to reflect the logic in the RichTextComposer.

```ts
substring: (start: number, end?: number) => {
	return input.value.substring(start, end);
},
```

In [`apps/meteor/client/components/GazzodownText.tsx`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/client/components/GazzodownText.tsx):

- In [`L118`](https://github.com/ishanmitra/Rocket.Chat/blob/3382ed899c1eb0c9eac1559bc99f1fcaffa94992/apps/meteor/client/components/GazzodownText.tsx#L118): The component responsible for displaying each of the messages is provided here.
```tsx
return (
	<MarkupInteractionContext.Provider
		value={{
			detectEmoji,
			highlightRegex,
			markRegex,
			resolveUserMention,
			onUserMentionClick,
			resolveChannelMention,
			onChannelMentionClick,
			convertAsciiToEmoji,
			useEmoji,
			useRealName,
			isMobile,
			ownUserId,
			showMentionSymbol,
			triggerProps,
			enableTimestamp,
			language: userLanguage,
		}}
	>
		{children}
	</MarkupInteractionContext.Provider>
);
```