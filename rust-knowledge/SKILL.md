---
name: rust-knowledge
description: Knowledge base and workflow for Rust in any domain. Use it first, before answering from memory or web search, for any question about Rust code, crates, tooling or releases: what changed in recent Rust/Cargo releases and whether an API or crate exists or is stable (verified as of Dec 2026); writing or reviewing Rust; crate and Cargo workspace structure, build times; choosing crates or cargo tools (clippy, nextest, cargo-deny, Miri, criterion, samply); slow code, profiling, benchmarks, hot HashMap, allocation or clone paths; memory growth, struct size, padding, layout; async and Tokio, deadlocks and hangs, a Mutex or guard held across .await, Send/Sync errors, threads, channels, atomics, unsafe; Rust books and articles. Domains: libraries, CLI, web, async services, embedded/no_std (Embassy, RTIC), WebAssembly, FFI and Python bindings (PyO3), data/ML, GUI, games (Bevy). Includes a curated library with links, a toolchain guide and a pipeline with tests, benchmarks, review and measured optimization.
---

# Rust: библиотека знаний и пайплайн

Скилл помогает писать, проверять и ускорять Rust-код в любой предметной области. Внутри три вещи:

1. **Библиотека знаний.** Книги, статьи, доклады и паттерны по категориям. Каждый источник дан со ссылкой, автором, годом и пояснением, зачем его читать.
2. **Тулчейн.** Какие инструменты ставить, какие команды запускать и в каком порядке.
3. **Пайплайн.** Порядок работы: тесты до кода, проверки качества, бенчмарки, ревью, поиск решений в библиотеке и повторный замер.

Состояние знаний — декабрь 2026: стабильный Rust 1.100.1, edition 2024 (edition 2027 не объявлена). Rust 1.101 выходит 24 декабря 2026, 1.102 — 4 февраля 2027.

## Куда смотреть

| Задача | Файл |
| --- | --- |
| Новая фича, рефакторинг или оптимизация: порядок работы | [references/pipeline.md](references/pipeline.md) |
| Какие инструменты поставить, команды, CI, `[workspace.lints]`, профили сборки | [references/toolchain.md](references/toolchain.md) |
| Код медленный: найти технику по симптому, профилирование, бенчмарки | [references/performance.md](references/performance.md) — начните с таблицы «Симптом → техника → источник» |
| Как выразить идею типами, выбор между generics, `dyn` и `enum`, ошибки, чеклист ревью | [references/idioms-patterns.md](references/idioms-patterns.md) |
| Структура крейтов и workspace, слои, тесты, feature flags | [references/architecture.md](references/architecture.md) |
| Потоки, async, блокировки, каналы, атомики, `unsafe`, FFI | [references/concurrency-async-unsafe.md](references/concurrency-async-unsafe.md) |
| Особенности домена: web, CLI, библиотеки, embedded, WASM, interop, данные, GUI, игры, системный код | [references/domains.md](references/domains.md) |
| Что почитать, маршрут обучения по уровням | [references/books.md](references/books.md) |

Частые входы: что стабилизировано в последних релизах и что ещё нет — `concurrency-async-unsafe.md`, раздел «Статус стабилизации», и `toolchain.md`, раздел 1; минимальный набор инструментов и порядок CI — `toolchain.md`, разделы 10–11; память, размер структур и паддинг — `performance.md`, раздел «Память, аллокации и layout»; guard через `.await`, зависания async — `concurrency-async-unsafe.md`, разделы «Выбор блокировки» и «Ловушки async».

Справочники большие, поэтому не читайте файл целиком. Найдите раздел через Grep по заголовкам (`^## `) или по ключевому слову, затем прочитайте только его через Read с `offset` и `limit`.

## Как работать

**Для задачи больше одной функции** идите по [пайплайну](references/pipeline.md):

1. Опрос.
2. План и спецификация.
3. Подзадачи.
4. Тесты до кода.
5. Изоляция в worktree.
6. Бенчмарки.
7. Базовый замер и профиль.
8. Ревью.
9. Поиск решений в библиотеке.
10. Оптимизация.
11. Повторный замер.

Для мелкой правки хватает короткого режима из того же файла: тест, код, проверки, ревью.

**Перед тем как объявить работу готовой**, прогоните минимальные проверки и покажите их вывод:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo nextest run --workspace --all-features   # или cargo test
cargo test --doc --workspace
```

Если в изменении есть `unsafe`, добавьте `cargo +nightly miri test`. Для публикуемой библиотеки добавьте `cargo semver-checks`. Если установлен cargo-deny, добавьте `cargo deny check`; если в проекте нет `deny.toml`, запустите `cargo deny check advisories bans sources`, а настройку лицензий (`cargo deny init`) предложите владельцу.

Наличие инструмента проверяйте командой (`cargo --list`, `<инструмент> --version`). Если инструмента нет, скажите об этом и предложите команду установки из [toolchain.md](references/toolchain.md), а не пропускайте шаг молча. Если проверить не удалось, так и пишите: «не удалось проверить», а не «не установлен».

**При оптимизации:**

- Сначала замер, потом правка. Без базовой линии нельзя сказать, что код стал быстрее.
- Ищите технику по симптому в [performance.md](references/performance.md) и указывайте источник рядом с правкой.
- Принимайте правку, только если бенчмарк показал значимый выигрыш, а тесты остались зелёными.

**При ревью** используйте чеклисты:

- [idioms-patterns.md](references/idioms-patterns.md) — для любого кода;
- [concurrency-async-unsafe.md](references/concurrency-async-unsafe.md) — для конкурентного и `unsafe`-кода.

## Правила использования библиотеки

- **Ссылайтесь на источник.** Рекомендуя паттерн или оптимизацию, давайте ссылку из справочника. Тогда пользователь может проверить совет, а решение не выглядит выдуманным.
- **Учитывайте пометки.** `[устарело]` значит, что у материала есть замена, и она указана рядом. `[не проверено]` значит, что утверждение взято из одного вторичного источника; его стоит перепроверить, прежде чем строить на нём решение.
- **Проверяйте версии.** Версии крейтов и статус стабилизаций указаны на декабрь 2026. Если проект использует другие версии или с тех пор вышли новые, сверьтесь с crates.io, docs.rs и release notes Rust. Стабильность API проще всего проверить компиляцией короткого примера на тулчейне проекта (`rustc +<версия> --edition 2024 x.rs`). Можно ли этим API пользоваться, решает MSRV проекта (`rust-version` в `Cargo.toml`).
- **Проверяйте свой код как чужой.** Типичные ошибки кода, написанного агентом (примитивные ID вместо newtype, строки вместо enum, рефлекторные `clone()`/`unwrap()`, лишние зависимости, ослабленные тесты, «подкрученные» бенчмарки), собраны в [idioms-patterns.md](references/idioms-patterns.md), раздел «Код, написанный агентом». Перед PR в rust-lang/rust, cargo, clippy, rustfmt, mdBook и rustlings прочтите их [политику об LLM](https://forge.rust-lang.org/policies/llm-usage.html); у части крейтов экосистемы есть собственная AI-политика в CONTRIBUTING.
- **Говорите о пробелах прямо.** Если в библиотеке нет ответа, так и скажите, а затем ищите в официальной документации. Не выдавайте догадку за материал библиотеки.
- **Следуйте соглашениям проекта.** Если в проекте уже приняты стиль, крейты или архитектура, советы библиотеки применяются в их рамках, а не поверх.
