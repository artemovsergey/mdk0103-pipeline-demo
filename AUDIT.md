# Аудит пайплайна курса: карта для ревьюера

Это демонстрационный репозиторий курса, созданный на этапе 1 пайплайна.
Цель аудита — проверить, что пайплайн, границы этапов, ворота и источники
правды устроены непротиворечиво.

## Что читать по порядку

1. `README.md` — что это за репозиторий.
2. `AGENTS.md` — контракт агентов: источники правды, роли, ворота, правила.
3. `docs/architecture.md` — карта пайплайна: принцип, два контура, этапы.
4. `docs/pipeline.md` — главный контракт: этапы, входы, выходы, ворота, статусы.
5. `TOOLING.md` — политика выбора инструментов.
6. `docs/superpowers/specs/2026-12-11-stage1-repository-init-design.md` — дизайн этапа 1.
7. `docs/superpowers/plans/2026-12-11-stage1-repository-init.md` — план реализации этапа 1.
8. `docs/init-report.md`, `course.yaml`, `plan.yml`, `syllabus/normative.yml` — фактическое состояние демо.
9. `.opencode/agents/*.md`, `.agents/skills/_shared/course-contract.md` — роли агентов и общий контракт.
10. `scripts/pipeline.py`, `scripts/check_repo.py`, `scripts/preflight.py`, `.github/workflows/quality.yml` — оркестратор и ворота.

## Инварианты, которые надо проверить

- Markdown и YAML — единственный источник правды; DOCX, PDF, PPTX, сайт — производные артефакты в `dist/`.
- Два контура: репозиторий курса в git и глобальные инструменты в `~/.config/opencode/`.
- `plan.yml` — производный манифест, руками не правится; собирается из КТП.
- Этап 1: минимальный вход — тип (МДК/УД), специальность, модуль, МДК/УД, часы. ФГОС и учебный план нужны только к РП.
- `preflight.py` — жёсткий вход перед РП; порядок поиска: репозиторий колледжа → официальный источник в интернете → преподаватель.
- `check_repo.py` разделяет ошибки и предупреждения; `.git` допустим; `dist` — ошибка только при пустом `plan.yml`.
- Статусы занятий считаются из файлов и отчётов, а не из ручных пометок.
- BB-форма: две формы по 4 вопроса из-за лимита 10 полей.
- Активные агенты: `course-architect-agent`, `content-agent`, `methodist-agent`; у каждого явно записана модель.

## Текущее состояние демо

- Этап 1 пройден: `check_repo.py` — 0 ошибок, 9 предупреждений.
- `pipeline.py next` — этап 2, рабочая программа.
- `preflight.py` — РП не начинается: нет ФГОС 09.02.07 и учебного плана.
- 71 тест зелёный; `check_docs_drift.py` — 0 проблем; `check_agents.py` — 3 агента, 0 ошибок.
- Демо-курс: МДК 01.03 «Разработка мобильных приложений», 09.02.07, ПМ.01, 72 = 32 + 40.

## Что проверить в коде

- `pipeline.py`: `stage_no`, `AGENT_BY_KIND`, `PRESENTATION_BUILDERS` (только доска), `status`/`next`/`check`, возвраты на доработку.
- `check_repo.py`: `--root`, обязательные поля, арифметика часов, нормативка, `dist`/`.git`.
- `preflight.py`: `--root`/`--materials-repo`, обязательные документы, `provenance`/`checked`, отчёт.
- Тесты: покрытие границ, отсутствие мёртвых ссылок.
- `quality.yml`: какие ворота реально запускаются, нет ли шагов для удалённых файлов.

## Как запустить проверки

```bash
python3 scripts/test_check_repo.py
python3 scripts/test_preflight.py
python3 scripts/test_docs_drift.py
python3 scripts/test_pipeline_state.py
python3 scripts/test_check_materials.py
python3 scripts/test_exec_examples.py
python3 scripts/check_docs_drift.py --root .
python3 scripts/check_agents.py --expect opencode-go/deepseek-v4.1-flash
```

Нужен `pyyaml`; для сборки — `python-docx`, `python-pptx`, `pandoc` (для этих тестов не обязательны).

## Что не входит в аудит

- содержание лекций и практик (их ещё нет);
- оценка методики преподавания;
- юридическая актуальность локальных нормативных актов.
