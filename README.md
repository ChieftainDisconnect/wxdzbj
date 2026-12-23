> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# SentryBot
A Discord/Fluxer bot (discord.py) that detects those dreaded four-image scams and pings online or idle moderators to handle them.

It requires only the base permissions needed to view and send messages. You can assign additional permissions to the `SentryBot` role (kick member, ban member, manage messages, or manage members); depending on what is granted, the bot will kick, ban, delete, or time out.

You need to put your email address in the `useragent` file, put your Discord bot token in the `discord_token` file, and install the requirements. Have fun!

Because the bot needs to track which moderators are online and scan messages, it requires all privileged intents:
<img width="2106" height="489" alt="image" src="https://github.com/user-attachments/assets/139039fe-0a64-44e3-80cc-6729b9e70e0a" />


## If you want to add the public version:

🔗Invite: https://discord.com/oauth2/authorize?client_id=1517141264443773059

📧Email: sentrybot@excessive.space (please send any scam images the bot doesn't recognize)

💬Message: .damaged


## Config files:

You need three config files to use all the features.

1. `useragent` — an email address to put in your user agent so sites can contact you.
2. `discord_token` — your bot token. See Discord to get one.
3. `.cloudflade_config.json` — a file for configuring S3-compatible storage. See below:

```json
{
  "ACCESS_KEY_ID": "",
  "SECRET_ACCESS_KEY": "",
  "S3_API_ENDPOINT": "",
  "BUCKET_NAME": ""
  "CLOUDFLARE_API_TOKEN": "",
  "ACCOUNT_ID": "",
  "GATEWAY_ID": ""
}
```

The `CLOUDFLARE_API_TOKEN` is needed for OCR through Cloudflare's AI systems, as are `ACCOUNT_ID` and `GATEWAY_ID`.

## There are two context menu commands:

### Check Scam

target: message

use: analyzes the message's images/links and gives a report of what it found.

### Report Scam

target: message

use: anonymously uploads the message's images to a private storage server so an admin can check whether they are scams and add them to the list that is checked against.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
