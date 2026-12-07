# Slack Style for Buzz

[한국어](README.md) | **English**

A plugin that makes the Buzz desktop app look and feel like Slack.

- Aubergine sidebar and left app bar, with the conversation as a white card
- Left app bar: labels under the icons, order **bot → Home → DM → Activity → Agents**, icons that fill in when selected
- Rows pinned at the top of the sidebar: **Threads · Huddles · Mentions · DMs · Reactions**
- Korean menu names (Activity → 내 활동, Team → 팀, Direct messages → 다이렉트 메시지, and so on)
- Slack's text sizes and spacing, bold names, rounded-square profile pictures
- A formatting bar (bold, italic, link, lists…) across the top of the message box, and Slack-style placeholder text ("#채널에 메시지 보내기")
- A tab row under the channel name: **Messages · Files · Canvas**, with a list of the channel's files
- **Alerts for every new channel message**, like Slack's "All new messages" (Buzz alone only alerts for mentions, DMs and thread replies)
- Profile card: hovering a picture or a name opens a Slack-style card above it (large picture and name, local time, Profile/Message buttons)
- **Link previews**: a Slack-style card with the title, description, site and picture under each web link in a message (see "Link previews" below)
- **Forums as post cards**: forum channels are not run together like chat; as in Buzz's earlier forum view, each post is a rounded card (author, time, text, reply count). Click a card to open its replies
- Right-click the Direct messages title for hidden DMs; **Mute and hide** in a DM's right-click menu
- **File cards and previews**: files in messages and in the message box show as Slack-style white cards (a coloured file icon, the name in bold, the file type), and clicking an HTML or text file opens it in a viewer (scripts in HTML are not run)
- **Undo send**: right after sending, `Cmd+Z` (`Ctrl+Z` on Windows) in the empty message box deletes the message and puts its text back in the box, as in Slack (not for messages with files; typing something else ends it)
- Finer details: the message hover toolbar, selected channel rows, date dividers, the new-messages line, code blocks and more

## Install

### With a link (easiest)

Copy the link below (copy button at the top-right of the box) and **paste it into a Buzz chat and click it**, or paste it into your browser's address bar.
Buzz opens the plugin install screen; click **Install plugin**. Opening the link alone installs nothing.

```
buzz://plugin-install?repository=https%3A%2F%2Fgithub.com%2Fpango-gy%2Fbuzz-slack-style
```

Pinning this link in a team channel lets everyone install it in one click.

### Manual install

1. In Buzz, open **Settings → Plugins → Manage plugins**.
2. Click **Add** and choose **Add from Git**.
3. Paste the address below and add it. Leave Branch and Folder empty.

   ```
   https://github.com/pango-gy/buzz-slack-style
   ```
4. Check that **Slack Style** is turned on in the list.

When a new version is published, open the same screen and click **Update** (or **Check for updates**) on Slack Style.

On first install, Slack-like Buzz settings are applied once: **Message density → Compact** (every message on the left, no bubbles) and **Open threads in → Side pane**. Later changes you make are left alone. To apply them again, use **Settings → Slack Style → Slack-like settings → Apply again**.

### Language and color

Each person picks these under **Settings → Slack Style**.

- **Language**: 한국어 / English / Automatic (computer language). English keeps Buzz's menus in their original English and shows this plugin's own labels in English too. Click **Reload** after changing it.
- **Color**: Aubergine · Navy · Jade · Burgundy · Graphite, or **Custom** (pick a sidebar color with the color picker and the other colors follow). Applies right away. Very light colors are darkened so text stays readable.
- In Buzz's dark mode the sidebar and the top and left bars turn darker automatically.

### Turn it off or remove it

Click **Disable** under **Manage plugins → Slack Style** and Buzz returns to its original look right away.

## Channel message alerts

- When someone else posts in a channel, a macOS alert shows **"#channel · sender"** with a preview of the message. Clicking it opens that message.
- No alert for mentions, DMs and thread replies (Buzz already alerts for those), muted channels, your own messages, or messages older than two minutes (catch-up after reconnecting).
- No alert for a message Buzz marks read while its window is in front (the channel you have open). When Buzz is in the background, that channel alerts too. Alerts arrive about a second late so this can be checked.
- **Settings → Notifications → 채널 메시지** turns these alerts on or off and sets their sound.
- Per channel, right-click it and use **다음에 대해 알림… (Notify me about…)**: **All new posts** (channel alerts on) / **Mentions only** (channel alerts off) / **Mute** (Buzz's mute). The choice is saved on each person's own computer. These items can't be reached with the arrow keys.
- People who have not picked yet get the default from `CHANNEL_ALERTS.channels` in `plugin.js` (`"all"` or a list of channel names).
- Buzz has no broadcast mention like `@here`/`@channel`, so this plugin alerts for messages containing `@here`, `@channel` or `@everyone` — even in channels set to Mentions only, but not in muted ones. Only people with the plugin get these alerts.
- Only the community that is currently open can alert.
- This relies on Buzz's internal live message feed, which is not a documented plugin API. If a Buzz update changes it, channel alerts stop; nothing else is affected.

## Link previews

- When a message has a link (including one written without `https://`, such as `example.com`), a card with the page's title, description, site name and picture appears under it. Clicking the card opens the link.
- **Buzz itself** reads the card's content from that page (`host.readPage`). It reads only the page's head, hands the plugin only the title, description and image addresses, and sends no cookies. If Buzz cannot fetch the picture, it is shown straight from its address. This is how Slack builds link previews too.
- So when a link shows in a message, your computer visits that site. Addresses that are not public, such as internal ones, are not read and get no card.
- Because of this, installing or updating asks you to approve **reading public web pages and images** (`publicPages`, `publicImages`).
- To turn the cards off, set `LINK_PREVIEWS` in `plugin.js` to `false`.

## Good to know

- Tuned for Buzz **1.0.6 with the English interface**. On other versions some styles may not apply. The app does not break; those parts just fall back to Buzz's default look.
- Some styling depends on Buzz's internal page structure, so a Buzz update can shift parts of it. Please report anything that looks off.
- Threads, Mentions, DMs and Reactions in the sidebar, and DM and Activity in the left bar, are shortcuts that open Buzz's Activity page on that tab.
- While the formatting bar is open, Buzz hides the @, file and emoji buttons. Close the bar with the **X** on its left to bring them back.
- Message text and what you type are never translated or changed.
- Korean text uses Noto Sans KR only on computers that have it installed; others keep the system font.
- Buzz plugins run inside the app without restrictions. This plugin changes how Buzz looks and adds the alerts above; it does not send any data outside Buzz. The one exception is link previews: Buzz reads the page of a link in a message (see "Link previews" above).

## Settings

All settings are constants near the top of `plugin.js`. After editing, reload the plugin in Buzz to apply them.

| Constant | What it controls |
| --- | --- |
| `COLORS` | Base colors of the sidebar, left bar, selection and so on |
| `THEMES`, `DEFAULT_THEME` | Color themes to pick from; the theme for people who have not picked |
| `DARK_MODE_DARKEN` | How much darker the top and left bars and the sidebar get in dark mode |
| `DEFAULT_LANGUAGE` | Language for people who have not picked (`"auto"`, `"ko"`, `"en"`) |
| `SIZES` | Channel row height, sidebar and message text size, channel title size |
| `TRANSLATIONS` | Menu names to show in Korean (`"English": "한글"`) |
| `ACTIVITY_ROWS`, `HIDE_ACTIVITY_ROW` | Shortcuts pinned at the top of the sidebar and their order; hide Buzz's own Activity row |
| `HUDDLES`, `HUDDLES_LABEL` | The Huddles row and recent-huddles page |
| `SCREEN_SHARE` | Screen sharing trial: share from the huddle bar's screen button, watch with "Watch" on the share's message. Computers connect directly with no outside server, so it works only on one office network or VPN. Viewers need this plugin too. |
| `HUDDLE_WITHOUT_MIC` | Gives the huddle a silent microphone on a computer with none, so it can still join and listen |
| `DOCK_APPS`, `DOCK_ORDER`, `DOCK_RENAMES`, `DOCK_ICON_OVERRIDES` | Left bar buttons, order, names and icons |
| `DOCK_LABELS`, `DOCK_TILE`, `DOCK_ICON` | Left bar labels, icon tile and icon size |
| `DOCK_NEW_BUTTON`, `DOCK_NEW_BUTTON_BOTTOM` | Show the + button in the left bar, and its distance from the window bottom |
| `AUTHOR_WEIGHT`, `UNREAD_WEIGHT`, `CHANNEL_TITLE_WEIGHT` | Weight of names, unread channels and the channel title |
| `AVATAR_RADIUS`, `MESSAGE_INDENT`, `AVATAR_GAP`, `STACK_GAP` | Profile picture corners, message position and spacing |
| `DM_AVATAR`, `DM_AVATAR_RADIUS` | Picture size and corners in the sidebar's direct-message list |
| `FORMAT_BAR`, `FORMAT_BAR_HEIGHT`, `FORMAT_BUTTONS` | Formatting bar above the message box: on/off, height, buttons |
| `COMPOSER_ICON`, `COMPOSER_BUTTON_GAP`, `COMPOSER_BUTTON_ORDER` | Message box button icon size, spacing and bottom-row order |
| `COMPOSER_BORDER`, `COMPOSER_BORDER_FOCUS` | Message box border strength, idle and while typing |
| `PLACEHOLDER_SUFFIX`, `PLACEHOLDERS` | Placeholder text in an empty message box |
| `CHANNEL_TABS`, `FILES_PAGE` | Tab row under the channel name (Messages · Files · Canvas); messages the Files tab reads at a time |
| `CHANNEL_ALERTS` | Channel message alerts: on/off, default channels, quiet while viewing |
| `SLACK_CORNERS`, `CARD_RADIUS` | Corner size of menus, dialogs and buttons; sidebar and conversation corners |
| `SLACK_FONTS`, `SLACK_LETTER_SPACING` | Use Noto Sans KR (where installed); zero letter spacing |
| `FONT_SMOOTHING` | `""` Buzz default (thinner), `"auto"` slightly heavier |
| `ROW_RADIUS`, `SECTION_INDENT`, `PINNED_ROW_HEIGHT` | Sidebar row corners, section indent, pinned row height |
| `MENTION_SELECTED`, `INLINE_CODE_COLOR`, `NEW_LINE_COLOR` | Selected @mention suggestion, inline code text, the new-messages line |
| `SEARCH_HEIGHT` | Height of the search box at the top |
| `LINK_PREVIEWS` | Link preview cards on or off |
| `FILE_PREVIEWS`, `FILE_CARD_WIDTH`, `COMPOSER_FILE_WIDTH`, `FILE_KIND_COLORS` | HTML and text file previews on or off, file card widths (messages, message box), icon colours by file type |
| `FORUM_CARDS` | Forum channels as a list of post cards on or off |
| `UNDO_SEND`, `UNDO_SEND_WINDOW_MS` | Undo send with `Cmd+Z` on or off, and how long it stays possible |
| `DM_SECTION_MENU` | Right-click menu on the Direct messages title (hidden DMs) on or off |

## Development

There is no build step: `manifest.json` and `plugin.js` are the whole plugin.
To edit and check changes locally, add this folder with **Add → Add from folder → Browse**.
(Dragging the folder in installs a copy, so your edits would not show up.)
