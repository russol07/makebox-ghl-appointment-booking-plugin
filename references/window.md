# The window

[assets/window.html](../assets/window.html) is a ready page that shows the result in the chat.

- Use it when this app can show an HTML artifact or an inline visual. Show it once per result, after the work is done. If the app cannot, or the person wants plain text, give a normal table or list instead and do not mention the window.
- Copy the file as it is and replace only the sample object between `/*DATA*/` and `/*END*/`. Keep the same keys. Write `<` inside the data as `\u003c`. Use only real values from this conversation. A value you do not have is `null`.
- The page may hold customers' names. Keep it private to this chat: do not publish or share it, and leave out phones, emails and anything the picture does not need.
- For an inline visual, leave out the first line, `<!doctype html>`.
- `next` holds two or three short requests that fit this result, in the person's words, and one about other areas, such as "What else can you do in my GoHighLevel?". A tap only puts the text in the message box. While a change waits for a yes, set `next` to `[]`.
- Write the labels and `next` in the data in the person's language.
- The window changes nothing in GoHighLevel. Its main button only puts the person's choice in the message box or copies it. The change itself still follows the approval steps in the skill.
- Under the window write two sentences at most: what to look at and what you need from the person. Do not repeat the whole content.
