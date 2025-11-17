# n8n Telegram Chat Summary

Автоматическое создание ежедневных саммари из Telegram каналов с помощью n8n и ChatGPT.

## Описание

Этот workflow для n8n собирает сообщения из Telegram каналов за предыдущий день и создает краткое саммари с помощью ChatGPT 4o-mini. Идеально подходит для каналов разработчиков, новостных каналов и других источников информации.

## Возможности

- Автоматический запуск каждый день в 9:15 утра
- Сбор сообщений из Telegram каналов за предыдущие 24 часа
- Генерация краткого саммари через ChatGPT 4o-mini
- Поддержка нескольких каналов одновременно
- Отправка готового саммари в указанный Telegram чат

## Требования

- n8n (самостоятельный хостинг или облачная версия)
- Telegram Bot Token
- OpenAI API ключ (для ChatGPT)

## Установка

1. Склонируйте этот репозиторий:
```bash
git clone https://github.com/Mukhambetov/n8n-telegram-chat-summary.git
```

2. Скопируйте `.env.example` в `.env` и заполните необходимые данные:
```bash
cp .env.example .env
```

3. Импортируйте workflow файл `telegram-daily-summary.json` в n8n:
   - Откройте n8n
   - Перейдите в раздел Workflows
   - Нажмите "Import from File"
   - Выберите файл `telegram-daily-summary.json`

4. Настройте credentials в n8n:
   - Telegram: добавьте ваш Bot Token
   - OpenAI: добавьте ваш API ключ

## Конфигурация

### Переменные окружения

- `TELEGRAM_BOT_TOKEN` - токен вашего Telegram бота (получить у @BotFather)
- `OPENAI_API_KEY` - ключ API OpenAI
- `TELEGRAM_CHANNEL_IDS` - ID каналов для мониторинга (через запятую)
- `TELEGRAM_DESTINATION_CHAT_ID` - ID чата, куда отправлять саммари

### Настройка Telegram бота

1. Создайте бота через @BotFather в Telegram
2. Получите токен бота
3. Добавьте бота в каналы, которые хотите мониторить
4. Дайте боту права на чтение сообщений

### Получение ID чата/канала

Чтобы узнать ID канала:
1. Перешлите сообщение из канала боту @userinfobot
2. Или используйте метод `getUpdates` Telegram API

## Использование

После импорта и настройки workflow:

1. Активируйте workflow в n8n
2. Workflow будет автоматически запускаться каждый день в 9:15
3. Саммари будет отправлено в указанный чат

Вы также можете запустить workflow вручную для тестирования.

## Структура проекта

```
n8n-telegram-chat-summary/
├── README.md                      # Этот файл
├── telegram-daily-summary.json    # n8n workflow файл
├── .env.example                   # Пример конфигурации
└── .gitignore                     # Git игнор файл
```

## Как это работает

1. **Cron Trigger** - запускает workflow каждый день в 9:15
2. **Set Time Range** - вычисляет временной диапазон (предыдущие 24 часа)
3. **Get Telegram Messages** - получает сообщения из указанных каналов
4. **Format Messages** - форматирует сообщения для отправки в ChatGPT
5. **ChatGPT Summarize** - создает саммари с помощью ChatGPT 4o-mini
6. **Send Summary** - отправляет готовое саммари в Telegram

## Кастомизация

Вы можете настроить:
- Время запуска (измените cron выражение)
- Промпт для ChatGPT (отредактируйте узел ChatGPT)
- Формат вывода саммари
- Язык саммари (русский/английский)

## Лицензия

MIT

## Автор

Mukhambetov
