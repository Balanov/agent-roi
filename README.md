# agent-roi — калькулятор эффекта агентной автоматизации

<a href="https://raw.githubusercontent.com/Balanov/agent-roi/main/docs/readme/field-note.svg?inline=1"><img width="100%" src="https://raw.githubusercontent.com/Balanov/agent-roi/main/docs/readme/field-note.svg?inline=1" alt="One assumption. Twice the risk."></a>

<details>
<summary><strong>See both scenarios and the assumptions behind them</strong></summary>

Hypothetical retailer: RUB 600M in annual turnover, 25% of items unreachable, RUB 1.5M pilot.

| Agent demand share | Annual demand | Demand at risk | Simple payback |
|---|---:|---:|---:|
| 0.5% | RUB 3M | RUB 750k | 24 months |
| 1% | RUB 6M | RUB 1.5M | 12 months |

This is the demand model in `docs/calc.js`, not a measurement of savings. Payback assumes full recovery without margins or ongoing costs.

**[Check the demand model](https://github.com/Balanov/agent-roi/blob/6dacd6d33de03f3482a3343f6647df97b65a2fa9/docs/calc.js)**

</details>

**The problem.** Agentic automation is sold with numbers nobody can check, and the coefficient behind them is usually invented.

**What you get.**

- The formula is disclosed - you can read it and disagree with it.
- Every coefficient is pinned to a public source.
- 16 companies with figures that were verified, not estimated.
- Unit-tested in CI, so a wrong number fails the build.
- An open calculator - no account, no tracking.
- MIT.


[![CI](https://github.com/Balanov/agent-roi/actions/workflows/ci.yml/badge.svg)](https://github.com/Balanov/agent-roi/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE) [![Stars](https://img.shields.io/github/stars/Balanov/agent-roi?style=flat-square&label=stars)](https://github.com/Balanov/agent-roi)

Открытый калькулятор: подставьте компанию или свои цифры — получите экономию на процессе
и потенциал агентного канала в рублях. Формула раскрыта, каждый коэффициент привязан
к публичному источнику.

Автор: Антон Баланов · [balanov.pro](https://balanov.pro/) · MIT

---

## Что здесь

| Файл | Что это |
|---|---|
| `docs/index.html` | посадочная страница с калькулятором |
| `docs/calc.js` | движок расчёта (чистый JS, без зависимостей) |
| `docs/companies.js` | данные компаний — отдельно от движка, чтобы правки не ломали формулу |
| `docs/_theme.css` | визуальный язык (графит, циан, Montserrat) |
| `tests/test_formula.py` | юнит-тесты формулы + эталонная реализация на Python |
| `tools/hh_signals.py` | сбор публичных сигналов hh.ru (открытые страницы, без авторизации) |

## Формула

```
H_month   = M × (p1×p2 + p1×p3×q) × AHT / 60          человеко-часов в месяц
A_gross   = H_month × 12 × C                            валовая экономия, ₽/год
cost_year = M × 12 × p1 × p2 × cost_ai + fixed × 12     стоимость решения, ₽/год
A_net     = A_gross − cost_year                         чистый эффект A, ₽/год
B         = R × d × m                                  потенциал агентного канала, ₽/год
в день    = (A_net + B) / 365
```

`q = 0,5`, `fixed = 120 000 ₽/мес` — зафиксированные допущения, вынесены в настройки.

Экономия на процессе и потенциал нового канала **не смешиваются в одно число**:
первое проверяется пилотом, второе зависит от того, как вы откроете канал.

## Проверка

```bash
python tests/test_formula.py
```

12 тестов: нулевой поток, предельные доли, монотонность по объёму, стоимости оператора
и стоимости обращения у агента, разделение «отклонено» и «решено», соответствие
«в год» и «в день». Эталонная реализация на Python намеренно дублирует логику `calc.js`:
если две реализации разойдутся, CI это поймает.

## Правило честности данных

- В `companies.js` попадает только то, что подтверждено публичным источником, и рядом стоит ссылка.
- Если компания не раскрывает выручку или объём поддержки — стоит `null` и текст «нет публичных
  данных», а не правдоподобная оценка.
- Единственная оценка в датасете — `m` для Ozon: нижняя граница потока, посчитанная из числа
  открытых вакансий поддержки на hh.ru. Цепочка расчёта показана на странице.
- Никаких закрытых баз: hh.ru — публичные страницы, финансы — отчётности компаний.
- Страница не обещает сумму как факт: любое число — результат формулы с конкретными входами,
  и все входы видны и редактируются.

## Связанное

- [readiness-probe](https://github.com/Balanov/readiness-probe) — измеритель того, что ИИ-агент
  реально может прочитать с витрины. Числа в калькуляторе (p2, доступность агентного канала)
  опираются на это измерение.
- [balanov.pro](https://balanov.pro/) — продуктовый портфель.

## Related projects

- [shim](https://github.com/Balanov/shim) — a local-first harness for any model, MCP servers and Agent Skills.
- [verdict](https://github.com/Balanov/verdict) — a local semantic verifier for agent tool calls.
- [priemka](https://github.com/Balanov/priemka) — acceptance gates for AI systems before production.
- [held](https://github.com/Balanov/held) — held-out measurement for claimed AI and robot improvements.

## Related

- [pact](https://github.com/Balanov/pact) — a tiny contract for agent-initiated payments: quote, consent, commit, receipt, chained by digests.
- [attest](https://github.com/Balanov/attest) — offline verifier for PACT trails: one static Go binary, standard library only.

- [pact-conformance](https://github.com/Balanov/pact-conformance) — a GitHub Action that verifies a payment trail in CI and ships a badge.
- [awesome-pact](https://github.com/Balanov/awesome-pact) — implementations, merchants, adapters and writing about verifiable agent payments. Add yours in one line.
