PastePwn offers a `TelegramAction` with which you can send matched pastes via Telegram to your personal account or a channel.

To acheive this you must follow these simple steps.

### Setting up the TelegramAction

1) Obtain a bot token from the [@BotFather](https://t.me/BotFather) by sending `/newbot` to the BotFather account and following the steps
2) Obtain your user_id or channel_id via the Telegram API or an existing bot.
3) In the file where you initialize pastepwn, add the following lines of code¹
4) Initialize the TelegramAction `telegram_action = TelegramAction(token="<bot_token>", receiver="<user_id>")`²
5) Initialize an Analyzer and pass the TelegramAction to it `mail_analyzer = MailAnalyzer(telegram_action)`

_¹Check the [example](https://github.com/d-Rickyy-b/pastepwn/tree/master/examples/example.py) file if you need help_  
_²Instead of a user_id you can use a channel_id or group_id_

### Using Template strings
You can use a template string into which the paste variables will then be inserted. Simply provide a `template` string to the TelegramAction. The following variables will be substituted with the corresponding value of the paste.

| Variable           | Description                                 | Example Value                                                |
|--------------------|---------------------------------------------|--------------------------------------------------------------|
| `${title}`         | Title of a paste                            | Once we all know when we goto function                       |
| `${body}`          | Content of a paste                          | This is the content                                          |
| `${key}`           | Unique identifier of a paste                | 0CeaNm8Y                                                     |
| `${size}`          | Size of a paste in bytes                    | 890                                                          |
| `${user}`          | Uploader of a paste                         | admin                                                        |
| `${date}`          | Date of uploading as unix timestamp         | 1442911802                                                   |
| `${expire}`        | Expiration date of a paste                  | 1442998159                                                   |
| `${syntax}`        | Syntax of a paste                           | java                                                         |
| `${scrape_url}`    | Scraping URL provided by pastebin           | `https://scrape.pastebin.com/api_scrape_item.php?i=0CeaNm8Y` |
| `${full_url}`      | Normal (public) URL of the paste            | `https://pastebin.com/0CeaNm8Y`                              |
| `${analyzer_name}` | Name of the analyzer, which matched a paste | WordAnalyzer (Spotify)                                       |

**Example template**: `A new paste uploaded by ${user} has been matched by ${analyzer_name}`

**Example output**: `A new paste uploaded by admin has been matched by WordAnalyzer (Spotify)`