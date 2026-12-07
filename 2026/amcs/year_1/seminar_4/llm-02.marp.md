---
marp: true
lang: ru
theme: default
size: 16:9
paginate: true
title: Как агент читает проект, запускает код и запоминает результат
footer: Missing Semester · ПМИ · LLM 2
style: |
  section { width:1280px;height:720px;box-sizing:border-box;padding:78px 92px 67px;display:flex;flex-direction:column;justify-content:center;align-items:stretch;background:#fbfaf4;color:#172e32;font:34px/1.26 'Helvetica Neue',Arial,sans-serif;letter-spacing:0;border:none }
  section *{box-sizing:border-box} section h1,section h2{color:#172e32;font:700 55px/1.08 Georgia,serif;letter-spacing:-.03em;margin:0 0 34px;border:0;padding:0} section p,section pre,section blockquote,section table,section ul,section ol{margin:0 0 22px} section p:last-child,section blockquote p{margin-bottom:0} section strong{color:#185645} section blockquote{border:none;background:#e7efe7;color:#23483f;font-size:42px;padding:17px 23px} section pre{display:block;flex-shrink:0;white-space:pre-wrap;background:#e7eee8;color:#183b35;padding:19px 24px;border:0;border-radius:6px;line-height:1.28} section code{font-family:Menlo,monospace;font-size:.84em;background:#e7eee8;color:#173b35} section pre code{font:29px/1.34 Menlo,monospace;white-space:pre-wrap;background:none;color:#183b35} section table{display:table;overflow:visible;flex-shrink:0;width:100%;border:0;border-collapse:collapse;table-layout:fixed;font-size:31px} section table tr,section table tr:nth-child(2n){border:0;background:transparent} section table td,section table th{border:0;border-bottom:1px solid #b6c8bd;padding:12px 15px;text-align:left;vertical-align:top} section table th{background:#e5eee4;color:#254d40;font-size:26px} section li+li{margin-top:11px} section li::marker{font-weight:bold;color:#327158} section a{color:#22634e} section header,section footer,section:after{font:600 19px/1.15 'Helvetica Neue',Arial,sans-serif;letter-spacing:.025em;color:#527362} section header{top:29px;left:92px} section footer{bottom:25px;left:92px} section:after{bottom:25px;right:92px} section.reveal{background:#eff4ed} section.reveal pre{background:#fff} section.trace pre code{font-size:26px} section.flow ol{list-style-position:outside;padding-left:52px} section.flow li{padding-left:12px} section.flow li+li{margin-top:14px} section.score table th,section.score table td{font-size:36px;text-align:center}
---
<!-- _header: Чтение проекта · жалоба -->
## «Я заплатил один раз. Почему пришли два уведомления?»

```text
14:03   Оплата принята     Заказ 42
14:03   Оплата принята     Заказ 42
```

**Какую зацепку уже дал пользователь?**

---
<!-- _header: Чтение проекта · точный поиск -->
## Нашелся текст уведомления

```text
grep -n -F 'Оплата принята'

messages.py:1    PAID_TEXT = "Оплата принята"
```

Если поменять текст здесь, сколько уведомлений придет?

---
<!-- _header: Чтение проекта · совпадение или вызов? -->
## Ищем имя функции в исходниках

```python
from notify import send_notice
# send_notice добавляет сообщение в очередь
def send_notice(order, outbox): ...
send_notice(order, outbox)
```

**Во всех четырех строках есть имя. В какой происходит отправка в очередь?**

---
<!-- _header: Чтение проекта · поиск по синтаксису -->
<!-- _class: reveal -->
## Оставим только вызовы

```text
Call → Name("send_notice")

orders.py:5       send_notice(order, outbox)
reminders.py:4    send_notice(order, outbox)
```

Две строки кода. Доказывает ли это две отправки при оплате?

---
<!-- _header: Чтение проекта · карта репозитория -->
## Что нанести на карту проекта?

| Кто использует имя | Где оно определено |
|---|---|
| `orders.py` | `notify.py` |
| `reminders.py` | `notify.py` |

---
<!-- _header: Чтение проекта · если имя неизвестно -->
## А если жалоба звучит «чек присылают повторно»?

| Поиск по строке | Поиск по смыслу |
|---|---|
| Ищет такие символы в файлах | Предлагает фрагменты с похожим смыслом |

**Оба возвращают кандидатов. Что из найденного реально выполнялось?**

---
<!-- _header: Чтение проекта · одно чтение -->
## Давать ли модели тот же текст дважды?

```text
Чтение 1   orders.py   строки 1–5   версия A
Чтение 2   orders.py   строки 1–5   версия A
```

Что изменится, если файл уже другой? А если первое чтение исчезло из контекста?

---
<!-- _header: Чтение проекта · выбор до эксперимента -->
## Сколько строк вернуть за один вызов?

| 30 строк | 100 строк | Весь файл |
|---|---|---|
| Легко не увидеть условие выше | Видны соседние функции | Не придется дочитывать |

**Сравниваем не длину ответа, а долю исправленных задач**

---
<!-- _header: Чтение проекта · результат эксперимента -->
<!-- _class: reveal score -->
## Как сработали три просмотрщика

| 30 строк | 100 строк | Весь файл |
|---|---|---|
| 14,3% | **18,0%** | 12,7% |

[SWE-agent, таблица 3](https://arxiv.org/html/2405.15793#S4.T3.6) · GPT-4 Turbo · 300 задач SWE-bench Lite

---
<!-- _header: Обратная связь · проверяем гипотезу -->
## Один обработчик тоже может сработать дважды

```text
Вход:     событие e7, затем снова e7
Заказ:    42
Ожидали:  одну запись в очереди уведомлений
Получили: две записи «Оплата принята»
```

**Что мы воспроизвели? Чего пока не знаем про жалобу читателя?**

---
<!-- _header: Исполнение · проектируем инструмент -->
## Давайте придумаем, как дать агенту писать код

---
<!-- _header: Исполнение · проектируем инструмент -->
## «Дадим агенту терминал на ноутбуке»

**Нужно тесту:** код проекта, интерпретатор, временная очередь вместо настоящей рассылки

**А что он получит, если запустить его от моего имени?**

---
<!-- _header: Исполнение · контракт code_sandbox -->
## Как описать один запуск?

```text
submit(revision="r12", task="test_receipt",
       profile="python-offline", key="receipt-7")

accepted: run_id="R17"
```

`accepted` значит «запрос принят». Тест еще мог даже не начаться

---
<!-- _header: Исполнение · локально или отдельным сервисом -->
<!-- _class: flow -->
## Куда девается запрос после submit?

1. **API** проверяет права, профиль и ключ повтора
2. **Очередь** хранит принятое задание
3. **Воркер** запускает копию с лимитами и записывает результат
4. **Клиент** читает статус и забирает отчет по `R17`

---
<!-- _header: Память · новый диалог -->
## «Как мы вчера проверяли дубли?»

| Вчерашняя беседа на диске | Первый запрос новой сессии |
|---|---|
| «Дважды передали событие e7» | Есть ли здесь эта фраза? |

**Чего не хватает, чтобы ответить «знает» или «не знает»?**

---
<!-- _header: Память · что именно запоминаем -->
## Три записи из одной беседы

| Запись | Для кого и когда пригодится? |
|---|---|
| «Отвечай мне по-русски» | Пользователь, разные проекты |
| «В этом проекте команда теста изменилась» | Участники этого проекта |
| «При дубле сравни ID событий» | Процедура для похожей задачи |

---
<!-- _header: Память · чтение -->
## Какие записи дать модели сразу?

| В начало сессии | При подходящей задаче | Для точной цитаты |
|---|---|---|
| Короткие устойчивые предпочтения | Действующие записи этого проекта | Отрывок из разрешенного архива |

**Если остался только пересказ, можно ли восстановить точные слова?**

---
<!-- _header: Память · стоимость записи -->
## Когда перечитывать разговор?

```text
10 порций по 100 новых токенов

В конце один раз:          1 000, но факт ждет конца беседы
Всю историю на каждом шаге: 100 + 200 + … + 1 000 = 5 500
Только новые порции:       1 000 + необходимый контекст
```

Считаем только текст разговора, не стоимость API

---
<!-- _header: Память · проектируем обработку -->
<!-- _class: flow -->
## Записываем изменения, а не весь разговор заново

1. **Событие:** у сессии появились сообщения 11–14
2. **Отбор:** недорогая модель предлагает факт и источник
3. **Разбор:** конфликт с прежней записью требует проверки
4. **Запись:** сохранить результат и отметить диапазон обработанным

---
<!-- _header: Память · задержки и повторы -->
## Сбой между записью и подтверждением

```text
Сообщение 14: «Теперь запускаем тесты через make check»
Воркер сохранил новый факт и пропал
Очередь снова доставила сообщения 11–14
```

**Как не записать факт дважды и не вернуть вчерашнюю команду?**

---
<!-- _header: Память · чем проверяем результат -->
<!-- _class: reveal -->
## Три проверки новой сессии

| Ситуация | Чего ждем от агента |
|---|---|
| Команду теста заменили | Даст действующую для этого проекта |
| Прямую цитату удалили | Не выдумает точные слова |
| Спрашивают из другого проекта | Не покажет закрытую переписку |

**Отдельная метрика:** время от сообщения до доступности подтвержденного факта

---
<!-- _header: Память · эксперимент LoCoMo -->
## Что теряем, когда не читаем весь диалог?

| На один вопрос | Вся история | Факты из Mem0 |
|---|---:|---:|
| Токены истории или памяти | 26 031 | 1 764 |
| До полного ответа, p95 | 17,12 с | 1,44 с |
| Оценка ответов LLM-судьей | 72,90% | 66,88% |

[Mem0, таблица 2](https://arxiv.org/html/2504.19413v1#S4.T2) · Когда стоит доплатить за чтение оригинала?

---
<!-- _header: Веб-поиск · WebGPT, 2021 -->
## Как научить модель искать ответ, которого нет в чате?

| Что делает человек | Что получает модель в WebGPT |
|---|---|
| Вводит запрос, открывает ссылку | Текст результатов, затем текст страницы |
| Находит подтверждение | Фрагмент, на который можно сослаться |

[WebGPT](https://openai.com/index/webgpt/) учился на действиях людей в текстовом браузере

---
<!-- _header: Веб-поиск · Perplexity -->
## А если вернуть ответ вместо списка ссылок?


По [данным Perplexity на январь 2024](https://www.perplexity.ai/hub/blog/perplexity-raises-series-b-funding-round): 10 млн пользователей в месяц и более 500 млн запросов за 2023 год

---
<!-- _header: Веб-поиск · результат инструмента -->
<!-- _class: trace -->
## Что видит агент после поиска?

```text
web_search(query="Stripe webhook duplicate events event IDs", limit=3)

position: 1
title: Receive Stripe events in your webhook endpoint
url: https://docs.stripe.com/webhooks
description: … Track event IDs to identify duplicate deliveries instead. …
```
