# Yuta Bot — Telegram 18+ Content Auto-Remover

Scans stickers/photos sent in a group and instantly deletes 18+ (NSFW)
content. Detection runs fully on a local model (NudeNet) — no paid API and
no daily/monthly limits.

## Setup

1. **Get a token from BotFather**
   Message @BotFather, create a bot with `/newbot`, and copy the token.

2. **Install dependencies**
   ```
   pip install -r requirements.txt
   ```
   (On first run NudeNet downloads its model file — internet is needed for
   the first run only. ffmpeg for video stickers is bundled via
   `imageio-ffmpeg`, so no system install is needed.)

3. **Set environment variables**
   ```
   export BOT_TOKEN="123456:ABC-your-token"
   export OWNER_ID="your_telegram_user_id"   # optional, restricts /setstart to you
   export DATA_DIR="/data"                   # optional, where the /start message is saved
   ```

4. **Run the bot**
   ```
   python bot.py
   ```

5. **Group setup**
   - Add the bot to your group
   - Make the bot an **Admin**
   - Enable only the **"Delete Messages"** permission (others optional)

The bot will now scan every sticker/photo 24/7 and delete NSFW content.

## Custom /start message

In the bot's DM:

- Reply to a photo or a text message with `/setstart`, or
- Send a photo with the caption `/setstart`, or
- Send `/setstart your text here`

From then on, `/start` sends exactly that photo/text. If nothing is set,
`/start` sends nothing.

On Railway the filesystem resets on every redeploy. To keep the saved
message, add a **Volume** mounted at `/data` and set `DATA_DIR=/data`.

## Settings (top of bot.py)

- `NSFW_LABELS` — which labels count as "18+"
- `CONFIDENCE_THRESHOLD` — how confident the model must be (higher = fewer
  false positives, lower = stricter detection)

## Notes

- **Video stickers (.webm)** are scanned by extracting the first frame with
  ffmpeg (bundled through `imageio-ffmpeg`).
- **Animated (.tgs / Lottie) stickers** are still skipped — different format,
  needs a different frame extraction method.
- Without the "Delete Messages" permission, deleting will fail (an error is
  shown in the logs).
