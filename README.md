# convert-stickerset-tg-bot

A Telegram bot that converts a whole Telegram sticker pack into WhatsApp sticker packs (`.wastickers`).

## How it works

1. Send the bot any single sticker from the pack you want.
2. The bot finds the pack that sticker belongs to, downloads every sticker and converts it to the 512×512 WebP format WhatsApp expects.
3. You get back one or more `.wastickers` files, plus a summary (how many stickers were converted, how many failed).
4. Open each file with a sticker-import app to add the pack to WhatsApp.

### Importing into WhatsApp

WhatsApp can't open `.wastickers` files by itself. Install a free sticker app such as **Sticker Maker** (App Store / Google Play), open the file with it and tap "Add to WhatsApp".

## Limits and behaviour

- **Supported:** regular (static) and video stickers.
- **Not supported:** animated (`.tgs`) stickers. They are skipped and counted as not converted.
- **Large packs are split.** WhatsApp allows at most 30 stickers per pack, so bigger Telegram packs come back as several files ("1 часть", "2 часть", …).
- **A pack needs at least 3 convertible stickers** to be valid for WhatsApp. Otherwise the bot reports that the pack is not valid.
- **One conversion per user at a time.** Messages you send while a conversion is running are deleted. If more than 10 users are being served, the bot asks you to try again later.

## Requirements

- [Node.js](https://nodejs.org/) 18 or newer
- [FFmpeg](https://ffmpeg.org/download.html) available in your `PATH`. It is only needed for video stickers. Static stickers convert without it.
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

## Setup

```bash
git clone https://github.com/gassyrdaulet/convert-stickerset-tg-bot.git
cd convert-stickerset-tg-bot
npm install
```

Create a `token.json` file in the project root. It is listed in `.gitignore`, so it won't be committed.

```json
{
  "BOT_TOKEN": "123456:ABC-your-bot-token",
  "AUTHOR_NAME": "Your name"
}
```

| Key           | Description                                                    |
| ------------- | -------------------------------------------------------------- |
| `BOT_TOKEN`   | Token you got from @BotFather.                                 |
| `AUTHOR_NAME` | Publisher name written into every sticker pack (`author.txt`). |

## Running

```bash
node index
```

On Windows you can also double-click `start_win.bat`. When the console prints `Bot successfully started.`, the bot is ready to receive stickers.

## Troubleshooting

| Problem                               | Likely cause                                                                                           |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `token.json` not found / crash on start | The file is missing or isn't valid JSON. See the Setup section.                                      |
| Video stickers always fail            | FFmpeg isn't installed or isn't in your `PATH`.                                                        |
| "Failed to receive stickerpack"       | The sticker has no pack (for example a sticker from a custom emoji or a deleted pack).                 |
| "No stickers have been uploaded"      | The pack is entirely animated. Try a regular or video pack.                                            |
