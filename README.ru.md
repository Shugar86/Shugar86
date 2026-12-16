<picture>
  <img src="assets/profile-hero.svg" alt="Shugar86 — от идеи к полезному инструменту." width="100%">
</picture>

[English](README.md) · **Русский**

# AI Engineer · LLM/RAG · Автоматизация

Я **Shugar86**, независимый разработчик прикладных AI-систем. Соединяю модели с инструментами, документами и рабочими процессами: от MCP-коннектора и состояния агента до поиска по базе знаний, фоновых заданий и интерфейса.

Ниже — мои проекты с открытым кодом, конкретными инженерными решениями и ссылками на проверки. Разрабатываю вместе с AI-инструментами; принимаю архитектурные решения, проверяю изменения и отвечаю за результат.

[Vids Studio](#vids-studio) · [My Agent](#my-agent) · [REVERSCAD](#reverscad) · [Другие проекты](#другие-проекты) · [Как я работаю](#как-я-работаю)

## Vids Studio

### MCP-интеграция Codex и Claude Code с Google Vids

**[v0.4.0 preview](https://github.com/Shugar86/vids-studio/releases/tag/v0.4.0)** · Windows · macOS · Linux · MIT

Локальный MCP-коннектор, Python native host и расширения Chrome позволяют агенту работать в явно подключённом документе Google Vids. Результат монтажа остаётся редактируемым в исходном редакторе.

- Отдельные сессии и очереди документов; один владелец задачи для каждого документа.
- Сохранение неопределённых результатов операций и восстановление состояния перед продолжением.
- Ограничение параллельной нагрузки и локальная панель управления новыми командами.
- Отдельные процессы заданий экспорта, техническая проверка MP4 через FFmpeg/ffprobe и воспроизводимые архивы для двух клиентов.

**Стек:** JavaScript / Node.js, MCP, Python, Chrome Extension, SQLite, FFmpeg.

[Код MCP-сервера](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/server/index.mjs) · [Координация документов](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/native/fleet.py) · [Успешный CI проверенного main](https://github.com/Shugar86/vids-studio/actions/runs/40018770012) · [Установка](https://github.com/Shugar86/vids-studio/blob/main/docs/ru/platforms.md)

<p>
  <a href="https://shugar86.github.io/vids-studio/ru/">
    <img src="assets/sasha-and-the-lamp-v5.jpg" alt="Саша и лампа — деморолик Vids Studio" width="240">
  </a>
</p>

**[Смотреть «Саша и лампа · Claude v5»](https://shugar86.github.io/vids-studio/ru/)** — публичный деморолик на 45,5 секунды, собранный в Google Vids.

**Статус:** предварительная версия. CI проверяет оба профиля на Linux и отдельные нативные сценарии Windows/macOS. Приёмка автоматического экспорта в живом Google Vids остаётся отдельной задачей. Новые монтажные помощники и валидатор плана серии из `main` ещё не входят в опубликованные ZIP v0.4.0. [Границы проверок](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/docs/ru/testing.md) · [Изменения после релиза](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/CHANGELOG.md)

## My Agent

### Модульные AI-агенты и автоматизация процессов

**[Открыть репозиторий](https://github.com/Shugar86/my-agent)**

Платформа собирает агента из роли, навыков, инструментов и памяти. В коде реализованы оркестрация субагентов, асинхронный LLM-шлюз с retry/fallback/streaming, история диалогов на SQLite/PostgreSQL и retrieval по ChromaDB с метаданными источников.

Для процессов — собственный DAG-движок с условиями, обработкой ошибок и повторными попытками, Redis-очередь с возвратом незавершённых заданий, визуальный редактор React Flow. Для исполнения кода предусмотрены Docker-изоляция и ограничения ресурсов.

**Стек:** Python, FastAPI, React / TypeScript, PostgreSQL, Redis, ChromaDB, Docker.

[Оркестратор](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/core/orchestrator.py) · [LLM-шлюз](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/core/llm_gateway.py) · [Retrieval](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/tools/vector_db.py) · [Workflow executor](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/core/workflow/executor.py)

**Статус:** прототип платформы. Исходники и тесты открыты; проверенный CI содержит неуспешные Python- и demo-e2e-проверки. [Результат CI](https://github.com/Shugar86/my-agent/actions/runs/28405879403).

## REVERSCAD

### Обработка 3D-сканов и восстановление CAD-геометрии

**[Открыть репозиторий](https://github.com/Shugar86/reverscad)**

Исследовательский конвейер STL → геометрические примитивы и сечения → CAD-операции → STEP. Реализованы RANSAC-детекция, уточнение параметров, построение профилей, интерактивное дерево операций, API и 3D-интерфейс.

Отдельный модуль сравнивает исходную и восстановленную геометрию по max/mean/RMS-отклонению. Это позволяет различать сформированный файл и приемлемое качество модели.

**Стек:** Python, NumPy, SciPy, trimesh, build123d, FastAPI, React / Three.js.

[Конвейер](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/reverse_engineering_app/pipeline.py) · [Интерактивная реконструкция](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/reverse_engineering_app/geomagic_pipeline.py) · [Анализ отклонений](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/cad_engine/deviation_analyzer.py)

**Статус:** R&D-прототип. Сохранённый benchmark пока не подтверждает достижение допуска; точность реконструкции требует доводки. [Отчёт](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/output/benchmark_report.json).

## Другие проекты

- **[PriceDesk](https://github.com/Shugar86/ecommerce-price-analytics)** — учебный проект B2B-аналитики: нормализация прайсов, контроль качества источников, fuzzy-кандидаты с сохранением решений аналитика и ценовые аномалии. [Реализация обработки данных](https://github.com/Shugar86/ecommerce-price-analytics/blob/b0a4a950c04066a70b3aa12a89d27723a452114b/app/collectors/normalized_io.py). Себестоимость в аналитической модели симулируется; [проверенный CI требует исправления](https://github.com/Shugar86/ecommerce-price-analytics/actions/runs/28402538050).
- **[Methodist Agent](https://github.com/Shugar86/methodist-agent)** — прототип помощника для учебных документов: планирование задач, шаблоны DOCX/XLSX/PPTX, Word COM и резервные способы создания файлов. [Планировщик](https://github.com/Shugar86/methodist-agent/blob/481b6f85717d98f17acf5c037d03561baaf36889/src/core/orchestrator.py) · [Работа с документами](https://github.com/Shugar86/methodist-agent/blob/481b6f85717d98f17acf5c037d03561baaf36889/src/agents/document_specialist.py).

## Как я работаю

**От задачи к системе.** Выясняю, какое действие нужно человеку; проектирую инструменты, состояние, данные и обработку ошибок вокруг этого действия.

**AI как участник разработки.** Использую модели для реализации, исследования и ревью. Архитектуру и результат проверяю по коду, артефактам и воспроизводимым сценариям.

**Проверка соответствует обещанию.** Успешная сборка, работа компонента и приёмка всего пользовательского сценария — отдельные результаты. В описаниях проектов сохраняю их границы.

- **[VibeCraft](https://github.com/Shugar86/vibecraft-manifest)** — философия и инженерные ориентиры сотрудничества человека и моделей, разборы конкретных сцен и форматы поведения. Документация и схемы; RU / EN.
- **[AI Pair Programming](https://github.com/Shugar86/ai-pair-programming-guide)** — практический курс работы с AI-разработчиком: постановка задачи, изменения, ревью, Git и несколько агентов. RU / EN.

Интересуют удалённые задачи **AI Engineer, LLM/RAG и автоматизации**: интеграция моделей, инструменты агентов, базы знаний и процессы с понятным результатом.

---

[Все публичные репозитории](https://github.com/Shugar86?tab=repositories) · [Обсудить публичные проекты](https://github.com/Shugar86/Shugar86/issues) · [English](README.md)

<sub>Описание сверено с исходниками и доступными результатами проверок 16 декабря 2026 года. Ссылки на реализацию закреплены на проверенных коммитах.</sub>
