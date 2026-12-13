# Glossary · Глоссарий

One table for both languages. Russian mirrors use the Russian term from here; on first use in a file the English term follows in brackets. Terms marked "keep" stay in English in Russian text.

Одна таблица для обоих языков. Русские зеркала берут русский термин отсюда; при первом появлении в файле английский термин идет в скобках. Термины с пометкой «keep» в русском тексте остаются по-английски.

| English | Русский | Meaning · Смысл |
|---|---|---|
| acceptance criteria | критерии приемки | what must be true for a result to count as done · что должно выполняться, чтобы результат считался готовым |
| ADR, decision record | решение (ADR) | context, decision, consequences, rejected options · контекст, решение, последствия, отвергнутое |
| architect | архитектор | the whole role of this hub that designs architectures: the conductor and its threads · вся роль хаба, которая проектирует архитектуры: дирижер и его треды |
| architecture | архитектура | the AI engineering harness around one project · AI-инженерная обвязка вокруг одного проекта |
| brief | задание | Max's description of a topic: what and why · описание темы от Max: что и зачем |
| conductor | дирижер | the project's main chat: plans with Max, briefs threads, checks results · основной чат проекта: планирует с Max, дает задания тредам, проверяет результаты |
| context window | контекстное окно | what the model sees at once · то, что модель видит за раз |
| dead end | тупик | what did not work, with its symptom · что не сработало, с симптомом |
| foundation prompt | промт-фундамент | the long prompt a building chat works from (Tone v1) · длинный промт, по которому работает строящий чат (Тон v1) |
| gate | точка остановки | where a flow waits for Max · где поток ждет Max |
| harness | обвязка | rules, skills, hooks, records, checks around an agent · правила, навыки, хуки, записи, проверки вокруг агента |
| hook | хук | code Claude Code runs on an event; a guarantee, not a request · код, который Claude Code запускает на событие; гарантия, а не просьба |
| inbox | входящие | the drop zone `inbox/` · папка `inbox/` для всего найденного |
| intake | оценка чужого | evaluation of other people's work, `intake/` · оценка чужих работ, `intake/` |
| knowledge packet | пакет знаний | raw material for Max's wiki, `outbox/` · сырье для вики Max, `outbox/` |
| library | библиотека | finished architectures as submodules, `library/` · готовые архитектуры как submodule, `library/` |
| mirror | зеркало | the Russian `X.ru.md` of an English `X.md` · русский `X.ru.md` английского `X.md` |
| progressive disclosure | постепенное раскрытие | load details only when needed · подгружать детали только когда нужны |
| prompt | промт | text given to the model · текст, который получает модель |
| quarantine container | карантинный контейнер | an isolated container Max starts to try a suspicious tool · изолированный контейнер, который Max запускает, чтобы попробовать подозрительный инструмент |
| placeholder | заглушка | `<HUB>`, `<WIKI>`, `<WORK>` in tracked files instead of personal paths; values in `CLAUDE.local.md` · `<HUB>`, `<WIKI>`, `<WORK>` в файлах git вместо личных путей; значения в `CLAUDE.local.md` |
| record | запись | a dated entry in a project's memory files · датированная запись в файлах памяти проекта |
| sandbox | песочница | OS-level isolation of shell commands: where they may write, what they may read, which network they reach · изоляция команд оболочки на уровне ОС: куда писать, что читать, куда ходить в сеть |
| skill | навык | a `SKILL.md` procedure loaded on demand · процедура `SKILL.md`, грузится по запросу |
| source of truth | источник истины | the file that wins when copies disagree · файл, который прав, когда копии расходятся |
| staged controls | пульт на стенде | changes to `.claude/` that the agent prepares in `data/_setup/claude/` and Max installs (ADR 0005) · изменения `.claude/`, которые агент готовит в `data/_setup/claude/`, а ставит Max (ADR 0005) |
| subagent | субагент | a separate agent context started by the main one · отдельный контекст агента, запущенный основным |
| submodule | submodule (keep) | a git repository linked inside another at a fixed commit · git-репозиторий, подключенный внутрь другого на точном коммите |
| thread | тред | a separate session the conductor starts on Max's PC for one task · отдельная сессия, которую дирижер запускает на ПК Max для одной задачи |
| threat model | модель угроз | the threats of a topic, each with the mechanism that closes it · угрозы темы, у каждой механизм, который ее закрывает |
| triage | разбор | sorting new inbox items into their homes · раскладка нового из входящих по местам |
| upstream | upstream (keep) | the library repository as a remote of a personal copy · репозиторий библиотеки как remote личной копии |
| verdict | вердикт | the result of an intake evaluation · итог оценки чужого |
