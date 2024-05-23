## How to render reference links in BMO Chatbot

When you use `![[]]` or `[[]]` wikilinks in BMO Chatbot, it will append the tag `<note-rendered>...<note-rendered>` with the content of the file link.

<img width="1624" alt="Screenshot 2024-05-23 at 4 35 42 PM" src="https://github.com/longy2k/obsidian-bmo-chatbot/assets/40724177/55cb2105-61ca-47ea-95f6-12e6da9a08cd">

You do not need to enable 'Reference Current Note' since the wikilinks will append the entire content of the note into the conversation.

You can also reference subpaths such as `[[example#Heading]]` to get the heading and the content under it.