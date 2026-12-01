This project sets "crossSessionInbound" to "hold" in .claude/settings.json or .claude/settings.local.json, so Claude hasn't seen it. A project can be stricter than your own setting.
To deliver messages without review, remove that setting there and ${…}. Claude may then act on messages before you have read them.
