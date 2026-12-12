# chatbot-java-framework

A small Java framework to speed up the creation of chatbots. It provides the structure for bots, commands and actions, with support for multiple platforms and storage backends.

> **Status:** work in progress. The documentation is incomplete and the APIs may change.

## What's inside

- **Bot abstraction**: `BotAbstract`, `BotFactory`, `BotCommand`, `BotAction`.
- **Platforms**: Telegram (`TelegramBot`, `TelegramCommand`, `TelegramAction`) and Discord (`DiscordBot`, `DiscordCommand`, `DiscordAction`), selected through the `Platform` enum.
- **Data layer**: `DataManager` with implementations for JSON, SQLite and MySQL.
- **Utilities**: configuration loading, logging, file and command helpers.
- **Javadoc**: generated API documentation in the [`javadoc/`](javadoc/index.html) folder.

## Requirements

- Java 11+
- Maven

## Build

```bash
mvn -B compile
```

## Project layout

```
src/main/java/
├── Runner.java        # Entry point
├── entities/
│   ├── Action.java
│   └── Bot/           # BotFactory, BotAbstract, BotCommand, BotAction
│       ├── discord/
│       └── telegram/
├── data/              # DataManager and json/, sqlite/, mysql/ implementations
├── enums/             # Platform
└── utils/             # ConfigurationUtils, CommandUtils, FileUtils, LoggerUtils
```

## Contributing

Issues and pull requests are welcome. Since the documentation is still in progress, opening an issue with questions is a good way to help shape it.
