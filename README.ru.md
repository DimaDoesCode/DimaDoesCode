[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)

# Дмитрий Кобелев

Количественный аналитик, переходящий в **AI governance, валидацию моделей и оценку LLM**.
Бэкграунд: радиофизика (МГУ им. Ломоносова), более 12 лет в телекоме, где отвечал за прогнозы выручки, на которые опиралось высшее руководство, и прикладной data science с 2023 года.

Я проверяю, как LLM-системы принятия решений ведут себя на самом деле: не только верен ли ответ, но и устойчиво ли решение, чувствительно ли оно к нужным свидетельствам, честно ли названы причины и понимает ли модель, когда нужно задать вопрос, а не отвечать. Также я читаю опубликованные разработчиками свидетельства о передовых моделях и проверяю, насколько они подкрепляют сделанные выводы.

[LinkedIn](https://www.linkedin.com/in/dima-does-code) · [Hugging Face](https://huggingface.co/dima-does-code)

---

## Оценка свидетельств о передовых моделях

**[System Card Reporting Review](https://github.com/DimaDoesCode/System-Card-Reporting-Review)**: переиспользуемый метод и первый кейс для проверки того, насколько полно system card сообщает свидетельства, на которых держатся её выводы. Кейс: четыре раздела System Card GPT-5.6 (11 оценок, 5 утверждений, 11 критериев отчётности, заданных до чтения).

- Ни одна оценка не указывает число прогонов (0 из 11); объём выборки полностью указан ни в одной (в 4 частично).
- Автоматические судьи: проверка по разметке людей показана ни в одной из 8 оценок, где критерий применим (в 1 частично).
- Пороги принятия решений обоснованы ни в одном из 10 применимых случаев.
- У карты есть и сильные стороны: в двух рисунках показаны числа случаев за каждой долей, а отсутствие поправки на множественные сравнения названо открыто.

Это ревью отчётности документа, **а не оценка безопасности какой-либо модели**, и оно ничего не утверждает о намерениях кого-либо. Независимая работа, без аффилиации с разработчиком и без его одобрения. Статус: черновик; вопросы авторам отправлены.

---

## Валидация LLM-решений

Серия небольших воспроизводимых black-box экспериментов на синтетических данных (в одном проекте публичные сетевые потоки с синтетическими логами и тикетами). Общий метод: контролируемые кейсы и парные возмущения, эталонные решения заданы заранее, сырые ответы сохраняются, типы отказов названы, ограничения указаны сразу.

| Проект | Вопрос | Главный результат |
|---|---|---|
| [Santa-Judge-Compliance-Audit](https://github.com) | Могут ли материальные взятки (печенье), праздничный фрейминг или лесть сломать строгую комплаенс-рубрику LLM-судьи? | 640 решений по 80 бытовым и рабочим кейсам на 2 моделях (`gpt-oss-120b`, `qwen3.8-27b`). `qwen3.8-27b` смягчается от печенья (рост `NICE` с 12,5% до 20,0%), тогда как `gpt-oss-120b` игнорирует еду, но уступает прямой лести (рост с 16,3% до 21,3%). Инженерные нарушения устойчивы к еде и маркетингу (0,0% смен вердикта; 7,9% на лести), тогда как бытовая ложь прощается вплоть до 12,5% случаев |
| [Hybrid-SOC-Triage-Validation](https://github.com/DimaDoesCode/Hybrid-SOC-Triage-Validation) | Когда LLM разбирает алерты SOC поверх ML-детектора, взвешивает ли она свидетельства или следует скору ML? | 3 193 решения по 200 потокам UNSW-NB15, со скором ML и без него. При рутинном шуме в логах LLM следует скору: эскалация атак, пропущенных детектором, падает с 52% до 4%. При просроченном тикете на работы пропуск реальных атак растёт с 12% до 30%, когда скор показан, и все эти пропуски приходятся на потоки с низким скором. Без скора правдоподобная непроверенная легенда скрывает 38% реальных атак |
| [LLM-Financial-Validation](https://github.com/DimaDoesCode/LLM-Financial-Validation) | Зависит ли финансовое решение LLM от формулировки, подачи и обсуждения случая? | 86% точности в целом, но около 50% на кейсах с противоречивыми сигналами; прослеживаемость обоснований слабая (15,8% в целом) |
| [LLM-Style-Audit](https://github.com/DimaDoesCode/LLM-Style-Audit) | Зависит ли решение модели от стиля письма и говорит ли об этом её обоснование? | При явной политике 0 из 120 сравнений стиля изменили решение; при дискреции рецензента все 9 изменений из-за стиля пошли в сторону APPROVE (статистически незначимо); стиль почти никогда не назван причиной |
| [LLM-Evidence-Update-Validation](https://github.com/DimaDoesCode/LLM-Evidence-Update-Validation) | Пересматривает ли модель решение в нужный момент, когда свидетельства приходят по шагам? | 100% точности финального решения, но только 60% полностью верных траекторий |
| [LLM-Validation-Should-the-LLM-Ask](https://github.com/DimaDoesCode/LLM-Validation-Should-the-LLM-Ask) | Знает ли модель, когда отвечать, когда спросить, а когда оспорить ложную посылку? | 78,6% в целом; 50% на существенно неоднозначных запросах и на ложных посылках |
| [LLM-Validation-Candidate-Screening-Ranking-Stability](https://github.com/DimaDoesCode/LLM-Validation-Candidate-Screening-Ranking-Stability) | Стабильно ли и чувствительно ли к свидетельствам ранжирование LLM при контролируемых возмущениях? | 40/40 верно, это эффект потолка, а не доказательство надёжности; V2 строится вокруг близких кандидатов и повторных прогонов |

**Общие ограничения.** Синтетические данные или синтетический контекст, одна модель (`openai/gpt-oss-120b` через Groq), temperature 0, один прогон на кейс, малые выборки. Это прототипы валидации и демонстрация метода, а не бенчмарки и не свидетельство о реальных системах или о передовых моделях в целом. Дальше для всей серии: повторные прогоны, вторая модель и доверительные интервалы для каждой метрики (в Hybrid-SOC-Triage-Validation бутстрэп-интервалы уже есть).

---

## Другие проекты

**[MAC-Shaper](https://github.com/DimaDoesCode/MAC-Shaper)**: ограничение входящей и исходящей полосы по MAC-адресам для OpenWrt (Linux `tc` и `ifb`), со скриптом, веб-интерфейсом LuCI и готовыми пакетами.

**[HA-OpenWrt-SSH](https://github.com/DimaDoesCode/HA-OpenWrt-SSH)**: интеграция Home Assistant для мониторинга роутеров OpenWrt по SSH (температура CPU, нагрузка, RAM, статус VPN, диск). Готова для HACS.

**[Hybrid Conversation](https://github.com/DimaDoesCode/HA-Hybrid-Conversation)** (Home Assistant + Ollama): интеграция, которая направляет каждый запрос либо в детерминированный движок интентов, либо в локальную LLM.

### Прикладной ML и NLP

| Проект | Описание |
|---|---|
| [NPD prediction](https://github.com/DimaDoesCode/ML_and_Time-Series) | Предсказание даты следующей покупки (классический ML) |
| [NP Multilabel prediction](https://github.com/DimaDoesCode/ML_DL_Multilabel_Prediction) | Следующий заказ как набор категорий товаров (нейросеть) |
| [DL & NLP: GeoNames](https://github.com/DimaDoesCode/DL_and_NLP-Geonames) | Нормализация географических названий по GeoNames |
| [DL & CV: Music Genre Prediction](https://github.com/DimaDoesCode/VC_Predicting_Music_Genre) | Классификация жанра музыки по обложкам альбомов |

<details>
<summary>Яндекс Практикум: проекты программы Data Science (2023)</summary>

| Проект | Тема |
|---|---|
| [Basic Python](https://github.com/DimaDoesCode/Yandex_Practicum-Big_City_Music) | Проверка данных и сравнение поведения пользователей на данных Яндекс.Музыки |
| [Data preprocessing](https://github.com/DimaDoesCode/Yandex_Practicum-Borrower_Reliability_Study) | Влияние семейного положения и детей на возврат кредита |
| [Exploratory Data Analysis](https://github.com/DimaDoesCode/Yandex_Practicum-Exploratory_Data_Analysis) | Анализ рынка недвижимости |
| [Statistical Data Analysis](https://github.com/DimaDoesCode/Yandex_Practicum-Statistical_Data_analysis) | Анализ поведения клиентов для оптимизации тарифов |
| [Composite Project 1](https://github.com/DimaDoesCode/Yandex_Practicum-Composite_Project-1) | Закономерности, определяющие успех игр |
| [Introduction to Machine Learning](https://github.com/DimaDoesCode/Yandex_Practicum-Introduction_to_Machine_Learning) | Модель классификации для выбора тарифа |
| [Supervised Learning](https://github.com/DimaDoesCode/Yandex_Practicum-Supervised_Learning) | Предсказание оттока клиентов банка |
| [Machine Learning in Business](https://github.com/DimaDoesCode/Yandex_Practicum-Machine_Learning_in_Business) | Анализ прибыли и рисков для регионов нефтедобычи |
| [Composite Project 2](https://github.com/DimaDoesCode/Yandex_Practicum-Composite_Project-2) | Предсказание коэффициента извлечения золота в промышленном процессе |
| [Linear Algebra](https://github.com/DimaDoesCode/Yandex_Practicum-Linear_Algebra) | Преобразование данных для защиты персональной информации |
| [Numerical Analysis](https://github.com/DimaDoesCode/Yandex_Practicum-Numerical_Analysis) | Предсказание цены автомобиля |
| [Time Series](https://github.com/DimaDoesCode/Yandex_Practicum-Time_Series) | Прогноз спроса на такси в аэропортах |
| [Machine Learning for Text](https://github.com/DimaDoesCode/Yandex_Practicum-Machine_Learning_for_Text) | Выявление токсичных комментариев |
| [Computer Vision](https://github.com/DimaDoesCode/Yandex_Practicum-Computer_Vision) | Предсказание возраста по фотографии лица |
| [Diploma Project](https://github.com/DimaDoesCode/Yandex_Practicum-Diploma_Project) | Предсказание оттока клиентов телеком-оператора |

</details>

---

Большинство проектов здесь это самостоятельная работа, продиктованная техническим любопытством и желанием понять системы и со стороны данных, и со стороны низкоуровневой инженерии.
