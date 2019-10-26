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
You can use a template string into which the paste variables will then be inserted. Check out the instructions in the [Templating in actions](https://github.com/d-Rickyy-b/pastepwn/wiki/Templating-in-actions) wiki page.