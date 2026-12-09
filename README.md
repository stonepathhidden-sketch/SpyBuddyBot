# Spy Buddy — Telegram bot for deleted and edited messages

**[@SpyBuddyBot](https://t.me/SpyBuddyBot?start=src_github)** sends you the messages your chat partners deleted or edited in Telegram, and saves view-once photos, videos, voice messages and video notes.

Website: **[spybuddybot.com](https://spybuddybot.com/en/?utm_source=github&utm_medium=readme)** · [Русская версия ниже](#русский)

> This repository is the public page of the bot: description, setup and FAQ. The bot's source code is not published.

## What it does

- **Deleted messages.** When someone deletes a message in a private chat, the bot sends you a copy: text, photos, videos, video notes, voice messages, files, stickers, albums, locations and contacts.
- **Edited messages.** You see the text before and after the edit.
- **View-once and timed media.** Reply to the message before opening it (any text or `.save`), and the file arrives in your chat with the bot.
- **Mini app.** A feed of deleted and edited messages, search over saved chats, per-chat stats, export of a chat to one HTML file.
- **In-chat commands.** About 40 commands you type right in a chat: `.save`, `.mute`, `.text` (voice to text) and more.

## How to connect

It works through the official **Telegram Business chatbots** feature, so there is nothing to install.

1. Phone: **Settings → Edit → Chat automation**. Desktop: **Settings → Telegram Business → Chatbots**.
2. Enter `@SpyBuddyBot` and allow it to read messages.
3. Done. Your chat partners are not notified.

Telegram's documentation states that connecting a business bot does not require Telegram Premium: [core.telegram.org](https://core.telegram.org/api/bots/connected-business-bots).

## Limits, stated plainly

- Private chats only. Groups, channels and secret chats are not covered.
- It cannot show what was deleted before you connected it.
- No bot can grab view-once media on its own: Telegram does not give such media to bots. You have to reply to it before opening.
- Telegram bots cannot download files larger than 20 MB.
- Spy Buddy is an independent service, not affiliated with Telegram.

## Price

7 days free after the first connection, then a subscription paid with Telegram Stars (from a week to lifetime). Current prices are on the [website](https://spybuddybot.com/en/?utm_source=github&utm_medium=readme) and in the bot.

## Privacy

Message text and saved files are stored encrypted (AES-256-GCM). Copies are kept for a limited time, and you can delete your data from the mini app. No ads, no selling of data. [Privacy policy](https://app.spybuddybot.com/privacy?lang=en).

## FAQ

**Can I see messages deleted before I connected the bot?** No. The bot only sees what happens after it is connected.

**Will the other person know?** No. Telegram does not notify chat partners when you connect a business bot.

**Does it work in groups?** No, only in private chats.

**How is it different from modified clients like AyuGram?** Spy Buddy is a bot inside the official Telegram app: no third-party client, no new login on your account.

## Guides

- [How to see deleted messages in Telegram](https://spybuddybot.com/en/see-deleted-telegram-messages/?utm_source=github&utm_medium=readme)
- [How to save view-once photos and videos](https://spybuddybot.com/en/save-view-once-telegram/?utm_source=github&utm_medium=readme)
- [Edited messages: see the original text](https://spybuddybot.com/en/telegram-edited-messages/?utm_source=github&utm_medium=readme)

---

## Русский

**[@SpyBuddyBot](https://t.me/SpyBuddyBot?start=src_github)** присылает сообщения, которые собеседник удалил или изменил в Telegram, и сохраняет исчезающие фото, видео, голосовые и кружки.

Сайт: **[spybuddybot.com](https://spybuddybot.com/?utm_source=github&utm_medium=readme)**

> Это публичная страница бота: описание, подключение и ответы на вопросы. Исходный код бота не публикуется.

**Что умеет**
- Удалённые сообщения: копия текста, фото, видео, кружков, голосовых, файлов, стикеров, альбомов, геопозиций и контактов.
- Изменённые сообщения: текст до и после правки.
- Исчезающие фото и видео: ответьте на сообщение до открытия (любым текстом или `.save`), файл придёт в чат с ботом.
- Мини-приложение: лента удалённого и изменённого, поиск по чатам, статистика, выгрузка чата в один HTML-файл.
- Около 40 команд прямо в чате: `.save`, `.mute`, `.text` (расшифровка голосовых) и другие.

**Как подключить.** Через официальную функцию Telegram Business, ничего ставить не нужно. Телефон: «Настройки → Изменить → Автоматизация чатов». Компьютер: «Настройки → Telegram Business → Чат-боты». Впишите `@SpyBuddyBot` и разрешите читать сообщения. Собеседник об этом не узнает.

**Ограничения.** Только личные чаты, без групп, каналов и секретных чатов. Удалённое до подключения бот не покажет. Исчезающее медиа нужно сохранить ответом до открытия: сам бот его не получает, так устроен Telegram. Файлы больше 20 МБ боты скачать не могут. Spy Buddy — независимый сервис, не связан с Telegram.

**Цена.** 7 дней бесплатно после первого подключения, дальше подписка за Telegram Stars. Актуальные цены на [сайте](https://spybuddybot.com/?utm_source=github&utm_medium=readme) и в боте.

**Статьи**
- [Как посмотреть удалённые сообщения в Телеграме](https://spybuddybot.com/udalennye-soobshcheniya-telegram/?utm_source=github&utm_medium=readme)
- [Как сохранить исчезающее фото и видео](https://spybuddybot.com/ischezayushchie-foto-telegram/?utm_source=github&utm_medium=readme)
- [Сравнение ботов для удалённых сообщений](https://spybuddybot.com/sravnenie-botov/?utm_source=github&utm_medium=readme)
