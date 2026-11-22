# Epidemic: Bio-Wars

`Epidemic: Bio-Wars` is a Telegram game system about viruses, laboratories, infections, corporations, pets, marriages, events, and donation mechanics. Game logic runs in a Python application using aiogram, while separate background and utility tasks run in the Go service `buster/`.

Game Telegram channel: https://t.me/epidemic_news

## Requirements

- Python 3.12
- Poetry
- Redis
- MySQL or MariaDB
- Go 1.20+ for the optional `buster` service

## Configuration

Secrets and runtime settings are read from the local `input` file. This file is ignored by Git and must not be committed to the repository.

Create it from the template:

```bash
cp input.example input
```

Example:

```dotenv
TOKEN=replace_with_telegram_bot_token
ADMIN_ID=777000
ADMIN_CHAT_ID=-777000
BOT_ID=777000
BOT_USERNAME=my_bot
ip=localhost
db=epidemic
user=epic
password=change_me
REDIS_IP=localhost
CRYPTO_BOT_TOKEN=
GENAI_API_KEY=
CHAT_LOGS=-777000
CHAT_ADMINS=-777000
```

Fields:

- `TOKEN`: Telegram bot token from BotFather.
- `ADMIN_ID`: comma-separated Telegram administrator IDs.
- `ADMIN_CHAT_ID`: administrator chat ID.
- `BOT_ID`: the bot's Telegram ID.
- `BOT_USERNAME`: the bot's username without `@`.
- `ip`, `db`, `user`, `password`: MySQL connection settings for the Python application.
- `REDIS_IP`: Redis host.
- `CRYPTO_BOT_TOKEN`: CryptoBot token, required only for cryptocurrency payments.
- `GENAI_API_KEY`: Google Generative AI key, required only for GenAI features.
- `CHAT_LOGS`, `CHAT_ADMINS`: chat IDs for logging and moderation.

## MySQL and Redis

Start Redis and MySQL locally, then create the database and user specified in `input`.

Example MySQL setup:

```sql
CREATE DATABASE epidemic CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'epic'@'localhost' IDENTIFIED BY 'change_me';
GRANT ALL PRIVILEGES ON epidemic.* TO 'epic'@'localhost';
FLUSH PRIVILEGES;
```

The Python application automatically creates and updates its tables at startup through `core/utils/db_api/create_database.py`.

## Installing Python Dependencies

```bash
poetry install
```

If Poetry is not installed:

```bash
python3 -m pip install --user pipx
pipx install poetry
```

## Starting the Bot

```bash
poetry run python app.py
```

Expected output after a successful startup:

```text
Started succesfully!
```

The bot uses long polling and drops accumulated pending updates at startup.

## Starting Buster

The Go service reads MySQL settings from environment variables:

- `MYSQL_HOST`, defaults to `localhost`
- `MYSQL_USER`, defaults to `epidemic`
- `MYSQL_PASSWORD`, no default value
- `MYSQL_DATABASE`, defaults to `epidemic`

Start:

```bash
cd buster
MYSQL_HOST=localhost \
MYSQL_USER=epic \
MYSQL_PASSWORD=change_me \
MYSQL_DATABASE=epidemic \
go run .
```

Build a local binary:

```bash
cd buster
go build -o go_buster .
```

`go_buster` is ignored by Git.

## Useful Checks

```bash
python3 -m py_compile $(git ls-files '*.py')
cd buster && go test ./...
```

## Troubleshooting

- `File not found: input`: create `input` from `input.example`.
- MySQL connection error: check `ip`, `db`, `user`, and `password` in `input`.
- Redis connection error: check `REDIS_IP` and that Redis is listening on port `6379`.
- Payments not working: check `CRYPTO_BOT_TOKEN`.
- GenAI features not working: check `GENAI_API_KEY`.
