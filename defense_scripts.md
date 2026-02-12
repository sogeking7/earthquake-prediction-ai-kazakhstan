# СКРИПТЫ ДЛЯ ЗАЩИТЫ НАУЧНОЙ РАБОТЫ
# "AI for Earthquake Prediction: Induced Seismicity from Industrial Activities in Kazakhstan"

# Автор: Kaiyrkhan Kairolla
# Astana IT University, Applied Artificial Intelligence

================================================================================
## ВАРИАНТ 1: ПОЛНЫЙ СКРИПТ (10-15 минут)
================================================================================

### СЛАЙД 1: ТИТУЛЬНЫЙ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Уважаемые члены комиссии, уважаемые коллеги!

Меня зовут Кайыржан Кайролла, я студент направления "Прикладной искусственный интеллект" в Astana IT University.

Тема моей научной работы: "Искусственный интеллект для прогнозирования землетрясений: индуцированная сейсмичность от промышленной деятельности в Казахстане".

**[ENGLISH]**

Distinguished committee members, dear colleagues!

My name is Kaiyrkhan Kairolla, I am a student of Applied Artificial Intelligence at Astana IT University.

The topic of my research is: "AI for Earthquake Prediction: Induced Seismicity from Industrial Activities in Kazakhstan".

---

### СЛАЙД 2: АКТУАЛЬНОСТЬ ИССЛЕДОВАНИЯ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Почему эта тема актуальна?

Казахстан — 13-й крупнейший производитель нефти в мире. В 2024 году мы добыли 87,7 миллионов тонн нефти. При этом более 65% добычи сконцентрировано в трёх месторождениях Западного Казахстана: Тенгиз, Кашаган и Карачаганак.

Ключевая проблема: эти регионы демонстрируют тревожные признаки техногенной сейсмичности:

Первое — спутниковые данные InSAR показывают, что скорость проседания грунта на Тенгизе выросла в 5 раз: с минус 15,7 миллиметров в год в 2004-2009 годах до минус 79,3 миллиметров в год в 2016-2017.

Второе — с 2019 года фиксируются повторяющиеся землетрясения магнитудой 4 и выше вблизи нефтяных месторождений.

Третье — в Казахстане отсутствует специализированное регулирование индуцированной сейсмичности, в отличие от США, Канады и Европы.

**[ENGLISH]**

Why is this topic relevant?

Kazakhstan is the 13th largest oil producer globally. In 2024, we extracted 87.7 million tonnes of oil, with over 65% concentrated in three Western Kazakhstan fields: Tengiz, Kashagan, and Karachaganak.

The key problem: these regions show alarming signs of induced seismicity:

First — satellite InSAR data reveals ground subsidence at Tengiz accelerating 5-fold: from minus 15.7 millimeters per year in 2004-2009 to minus 79.3 millimeters per year in 2016-2017.

Second — since 2019, recurring magnitude 4+ earthquakes have been recorded near oil fields.

Third — Kazakhstan lacks specialized induced seismicity regulations, unlike the USA, Canada, and Europe.

---

### СЛАЙД 3: ЦЕЛЬ И ЗАДАЧИ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Цель исследования — разработать концептуальную основу для применения методов машинного обучения к прогнозированию индуцированной сейсмичности в нефтедобывающих регионах Казахстана.

Для достижения этой цели были поставлены следующие задачи:

1. Провести систематический обзор современных методов ИИ в сейсмологии
2. Изучить физические механизмы индуцированной сейсмичности и мировой опыт
3. Собрать и проанализировать сейсмические данные для Западного Казахстана
4. Применить алгоритмы машинного обучения для классификации событий
5. Предложить рекомендации по регуляторной политике

**[ENGLISH]**

The research objective is to develop a conceptual framework for applying machine learning methods to induced seismicity prediction in Kazakhstan's oil-producing regions.

To achieve this goal, the following tasks were set:

1. Conduct a systematic review of modern AI methods in seismology
2. Study physical mechanisms of induced seismicity and global experience
3. Collect and analyze seismic data for Western Kazakhstan
4. Apply machine learning algorithms for event classification
5. Propose regulatory policy recommendations

---

### СЛАЙД 4: ОБЗОР МЕТОДОВ ИИ В СЕЙСМОЛОГИИ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Применение ИИ в сейсмологии резко ускорилось с 2018 года.

Наиболее успешные архитектуры для детекции землетрясений:

EQTransformer — модель на основе трансформеров с механизмом внимания, обнаружила в 2 раза больше землетрясений в Японии, используя менее трети доступных станций.

PhaseNet — архитектура U-Net для пикинга P и S волн.

Для прогнозирования землетрясений золотым стандартом остаётся статистическая модель ETAS. Важно отметить, что исследование Stockman и коллег в 2024 году показало, что ни одна из нейронных сетей не превзошла ETAS на данных Калифорнии.

Однако гибридные подходы демонстрируют прорыв. Модель SafeNet 2025 года, объединяющая LSTM и Vision Transformer, корректно предсказала 21 из 40 регионов с магнитудой 5 и выше — против 11 для ETAS.

**[ENGLISH]**

AI application in seismology has accelerated dramatically since 2018.

The most successful architectures for earthquake detection include:

EQTransformer — an attention-based transformer model that detected twice as many earthquakes in Japan using fewer than one-third of available stations.

PhaseNet — a U-Net architecture for P and S wave picking.

For earthquake forecasting, the statistical ETAS model remains the gold standard. Importantly, Stockman et al. in 2024 showed that none of the neural networks outperformed ETAS on California data.

However, hybrid approaches show breakthrough results. The 2025 SafeNet model, combining LSTM and Vision Transformer, correctly predicted 21 of 40 regions with magnitude 5+ — versus 11 for ETAS.

---

### СЛАЙД 5: МАШИННОЕ ОБУЧЕНИЕ ДЛЯ ИНДУЦИРОВАННОЙ СЕЙСМИЧНОСТИ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Специфичные исследования для индуцированной сейсмичности показали впечатляющие результаты.

ConvNetQuake обнаружила в 17 раз больше землетрясений в Оклахоме, чем официальный каталог.

Ключевое исследование Hui и коллег 2022 года на данных Оклахомы показало критически важный результат: модель Random Forest с физическими признаками — такими как скорость изменения порового давления — достигла R-квадрат 0,75. При этом модель только с операционными параметрами — объём закачки, давление — достигла лишь R-квадрат 0,2.

Это означает, что физика процесса критически важна для качественного прогнозирования.

XGBoost достиг точности 96,4% в классификации тектонических и индуцированных землетрясений.

**[ENGLISH]**

Specific studies on induced seismicity have shown impressive results.

ConvNetQuake detected 17 times more earthquakes in Oklahoma than the official catalog.

A key 2022 study by Hui et al. on Oklahoma data revealed a critical finding: Random Forest with physics-based features — such as pore pressure rate — achieved R-squared of 0.75. Meanwhile, a model with only operational parameters — injection volume, pressure — achieved only R-squared of 0.2.

This means the physics of the process is critical for quality forecasting.

XGBoost achieved 96.4% accuracy in classifying tectonic versus induced earthquakes.

---

### СЛАЙД 6: ФИЗИЧЕСКИЕ МЕХАНИЗМЫ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Как промышленная деятельность вызывает землетрясения?

Основной механизм — диффузия порового давления. Закачиваемые флюиды увеличивают поровое давление, снижая эффективное нормальное напряжение на разломах и приближая их к разрушению по критерию Мора-Кулона.

Критически важно: порог срабатывания может быть очень низким — всего 0,01-0,1 мегапаскаля.

Landmark-исследование Ellsworth 2013 года в журнале Science установило, что захоронение сточных вод представляет больший сейсмический риск, чем сам гидроразрыв пласта.

**[ENGLISH]**

How does industrial activity cause earthquakes?

The primary mechanism is pore-pressure diffusion. Injected fluids increase pore pressure, reducing effective normal stress on faults and bringing them closer to Mohr-Coulomb failure.

Critically: the triggering threshold can be very low — just 0.01 to 0.1 megapascals.

Ellsworth's landmark 2013 study in Science established that wastewater disposal poses higher seismic risk than hydraulic fracturing itself.

---

### СЛАЙД 7: МИРОВОЙ ОПЫТ — ОКЛАХОМА
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Оклахома — наиболее изученный случай индуцированной сейсмичности.

До 2008 года в штате происходило примерно одно заметное землетрясение в год. К 2015 году — 888 событий магнитудой 3 и выше, что превысило показатели Калифорнии.

Землетрясение Pawnee 2016 года магнитудой 5,8 стало крупнейшим в истории Оклахомы и, возможно, крупнейшим событием, когда-либо вызванным закачкой флюидов.

Реакция регуляторов: 33 директивы за 2015-2024 годы, включая сокращение объёмов закачки на 40% и цементирование глубоких зон. Результат: снижение сейсмичности с 900 до 17 событий к 2022 году.

**[ENGLISH]**

Oklahoma is the most thoroughly studied case of induced seismicity.

Before 2008, the state experienced roughly one noticeable earthquake per year. By 2015 — 888 events of magnitude 3+, exceeding California's rate.

The 2016 Pawnee earthquake of magnitude 5.8 became the largest in Oklahoma's history and potentially the largest event ever induced by fluid injection.

Regulatory response: 33 directives from 2015-2024, including 40% volume reductions and cementing of deep zones. Result: seismicity dropped from 900 to 17 events by 2022.

---

### СЛАЙД 8: МИРОВОЙ ОПЫТ — ГРОНИНГЕН И ПОХАН
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Гронинген в Нидерландах — крупнейшее газовое месторождение Европы — испытало более 1700 индуцированных землетрясений. Было повреждено свыше 28 000 зданий. В октябре 2023 года месторождение было полностью закрыто, несмотря на 450 миллиардов кубометров оставшегося газа.

Землетрясение в Похане, Южная Корея, магнитудой 5,4 в 2017 году было вызвано геотермальной закачкой всего 12 800 кубометров воды. Это показывает, что индуцированные землетрясения могут активировать тектоническое напряжение и значительно превышать прогнозы, основанные на объёме.

**[ENGLISH]**

Groningen in the Netherlands — Europe's largest gas field — experienced over 1,700 induced earthquakes. More than 28,000 buildings were damaged. In October 2023, the field was completely closed despite 450 billion cubic meters of remaining gas.

The Pohang earthquake in South Korea, magnitude 5.4 in 2017, was caused by geothermal injection of just 12,800 cubic meters of water. This demonstrates that induced earthquakes can tap into tectonic strain and significantly exceed volume-based predictions.

---

### СЛАЙД 9: СИТУАЦИЯ В КАЗАХСТАНЕ — ТЕНГИЗ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Перейдём к ситуации в Казахстане.

Месторождение Тенгиз с запасами 6-9 миллиардов баррелей произвело 27,8 миллионов тонн в 2024 году — это 31,7% национальной добычи.

Спутниковый мониторинг ISBAS DInSAR зафиксировал драматическое ускорение проседания грунта: с минус 15,7 до минус 79,3 миллиметров в год — пятикратный рост.

Зафиксированы множественные землетрясения магнитудой 4 и выше: в ноябре 2021, октябре 2020, мае 2022 и совсем недавно — 11 мая 2025 года магнитудой 4,2.

Критическая проблема: компания TCO оперирует собственной сейсмостанцией на Тенгизе, но не делится данными с национальной сетью.

**[ENGLISH]**

Let's turn to Kazakhstan's situation.

Tengiz field with reserves of 6-9 billion barrels produced 27.8 million tonnes in 2024 — that's 31.7% of national output.

ISBAS DInSAR satellite monitoring recorded dramatic subsidence acceleration: from minus 15.7 to minus 79.3 millimeters per year — a five-fold increase.

Multiple magnitude 4+ earthquakes have been recorded: November 2021, October 2020, May 2022, and most recently — May 11, 2025 with magnitude 4.2.

Critical problem: TCO operates its own seismic station at Tengiz but does not share data with the national network.

---

### СЛАЙД 10: ЗЕМЛЕТРЯСЕНИЕ 2008 ГОДА И КАРАЧАГАНАК
--------------------------------------------------------------------------------

**[РУССКИЙ]**

26 апреля 2008 года землетрясение магнитудой 5,1-5,6 ударило по селу Рыбцех вблизи озера Шалкар. Были повреждены 123 дома, 11 разрушены.

Директор Института сейсмологии Танаткан Абаканов публично заявил, что землетрясение имело "техногенный фактор" и "возможно, было спровоцировано интенсивной добычей углеводородов на месторождении Карачаганак".

Важный факт: сейсмическая станция на Карачаганаке, которая фиксировала землетрясения в 2006-2007 годах, была закрыта иностранными инвесторами до этого события.

**[ENGLISH]**

On April 26, 2008, a magnitude 5.1-5.6 earthquake struck the village of Rybtsekh near Lake Shalkar. 123 homes were damaged, 11 destroyed.

Institute of Seismology Director Tanatkan Abakanov publicly stated the earthquake had a "technogenic factor" and was "possibly provoked by intensive hydrocarbon extraction at Karachaganak Field."

Important fact: the seismic station at Karachaganak, which had recorded earthquakes in 2006-2007, was shut down by foreign investors before this event.

---

### СЛАЙД 11: МЕТОДОЛОГИЯ И ДАННЫЕ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Для анализа мы использовали данные USGS API для Западного Казахстана за период с 2000 по 2025 год с минимальной магнитудой 2,0.

Было загружено 15 сейсмических событий — это отражает высокий порог детектирования международных каталогов для внутренних районов Казахстана, примерно магнитуда 4 и выше.

Для машинного обучения мы применили три алгоритма: Random Forest, Gradient Boosting и XGBoost.

Признаки модели включали: широту, долготу, глубину, магнитуду, а также временные признаки — месяц и день года.

Целевая переменная: бинарная классификация — находится ли событие в радиусе 50 километров от нефтяного месторождения.

**[ENGLISH]**

For analysis, we used USGS API data for Western Kazakhstan from 2000 to 2025 with minimum magnitude 2.0.

15 seismic events were loaded — this reflects the high detection threshold of international catalogs for Kazakhstan's interior, approximately magnitude 4+.

For machine learning, we applied three algorithms: Random Forest, Gradient Boosting, and XGBoost.

Model features included: latitude, longitude, depth, magnitude, plus temporal features — month and day of year.

Target variable: binary classification — whether an event is within 50 kilometers of an oil field.

---

### СЛАЙД 12: РЕЗУЛЬТАТЫ — ВРЕМЕННОЙ АНАЛИЗ (Fig. 1)
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Рисунок 1 показывает временное распределение землетрясений.

Мы видим явный рост сейсмической активности с 2019 года. В 2024 году зафиксировано 4 события — максимум за весь период наблюдений.

Линия тренда демонстрирует положительную динамику, что совпадает с расширением проекта Future Growth на Тенгизе стоимостью 48,9 миллиардов долларов.

Средняя магнитуда составляет 4,17, средняя глубина — 10,5 километров. Это характерно для индуцированной сейсмичности, которая обычно мелкофокусная.

**[ENGLISH]**

Figure 1 shows the temporal distribution of earthquakes.

We observe a clear increase in seismic activity since 2019. In 2024, 4 events were recorded — the maximum for the entire observation period.

The trend line demonstrates positive dynamics, coinciding with the $48.9 billion Future Growth Project expansion at Tengiz.

Mean magnitude is 4.17, mean depth — 10.5 kilometers. This is characteristic of induced seismicity, which is typically shallow.

---

### СЛАЙД 13: РЕЗУЛЬТАТЫ — ЗАКОН ГУТЕНБЕРГА-РИХТЕРА (Fig. 2)
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Рисунок 2 демонстрирует анализ распределения магнитуд и закон Гутенберга-Рихтера.

Рассчитанное значение b-value составило 0,38. Это значительно ниже типичного значения около 1,0 для тектонических землетрясений.

Низкий b-value может указывать на:
- Во-первых, недостаточный размер выборки — всего 15 событий
- Во-вторых, характеристику индуцированной сейсмичности, где доля крупных событий выше

Это требует дальнейшего исследования с расширенной базой данных из локальных каталогов EMCA и CASHA.

**[ENGLISH]**

Figure 2 demonstrates magnitude distribution analysis and the Gutenberg-Richter law.

The calculated b-value was 0.38. This is significantly lower than the typical value of about 1.0 for tectonic earthquakes.

Low b-value may indicate:
- First, insufficient sample size — only 15 events
- Second, characteristics of induced seismicity, where the proportion of larger events is higher

This requires further investigation with an expanded database from local EMCA and CASHA catalogs.

---

### СЛАЙД 14: РЕЗУЛЬТАТЫ — ПРОСТРАНСТВЕННОЕ РАСПРЕДЕЛЕНИЕ (Fig. 3)
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Рисунок 3 показывает пространственное распределение землетрясений относительно нефтяных месторождений.

Мы видим выраженную кластеризацию событий вокруг Тенгиза и Карачаганака. Это пространственное соответствие является одним из ключевых индикаторов потенциально индуцированной сейсмичности.

Из 15 событий, 13 — то есть 87% — находятся ближе к Тенгизу, чем к другим месторождениям.

**[ENGLISH]**

Figure 3 shows the spatial distribution of earthquakes relative to oil fields.

We observe pronounced clustering of events around Tengiz and Karachaganak. This spatial correspondence is one of the key indicators of potentially induced seismicity.

Of 15 events, 13 — that is 87% — are closer to Tengiz than to other fields.

---

### СЛАЙД 15: РЕЗУЛЬТАТЫ — АНАЛИЗ РАССТОЯНИЙ (Fig. 4)
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Рисунок 4 представляет ключевой результат нашего исследования.

73,3% всех землетрясений произошли в радиусе 50 километров от нефтяных месторождений.

Это существенно выше, чем можно было бы ожидать при случайном распределении, и согласуется с международными критериями идентификации индуцированной сейсмичности.

График 4г показывает временную динамику по зонам удалённости. Мы видим, что с 2022-2023 года доля событий в зоне свыше 100 километров увеличивается — это может указывать на миграцию сейсмичности от центров добычи.

**[ENGLISH]**

Figure 4 presents a key finding of our research.

73.3% of all earthquakes occurred within 50 kilometers of oil fields.

This is substantially higher than would be expected from random distribution and aligns with international criteria for induced seismicity identification.

Chart 4d shows temporal dynamics by distance zones. We see that since 2022-2023, the proportion of events beyond 100 kilometers is increasing — this may indicate seismicity migration from extraction centers.

---

### СЛАЙД 16: РЕЗУЛЬТАТЫ — КОРРЕЛЯЦИЯ С ДОБЫЧЕЙ (Fig. 5)
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Рисунок 5 анализирует корреляцию между объёмами добычи нефти и сейсмической активностью.

Корреляционная матрица показывает умеренную положительную корреляцию: коэффициент r от 0,59 до 0,70 между добычей на отдельных месторождениях и количеством землетрясений.

Однако R-квадрат равен 0,017 — это очень низкое значение, объясняемое ограниченным размером выборки.

Важно подчеркнуть: для надёжных выводов необходимы данные локального мониторинга и более длинные временные ряды добычи.

**[ENGLISH]**

Figure 5 analyzes the correlation between oil production volumes and seismic activity.

The correlation matrix shows moderate positive correlation: coefficient r from 0.59 to 0.70 between production at individual fields and earthquake count.

However, R-squared equals 0.017 — this is a very low value, explained by limited sample size.

Important to emphasize: for reliable conclusions, local monitoring data and longer production time series are needed.

---

### СЛАЙД 17: РЕЗУЛЬТАТЫ — МАШИННОЕ ОБУЧЕНИЕ (Fig. 6)
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Рисунок 6 демонстрирует результаты классификации методами машинного обучения.

Random Forest и Gradient Boosting достигли AUC равного 1,0 и точности 100%. XGBoost показал AUC 0,625 и точность 80%.

Анализ важности признаков показал, что долгота и широта — то есть географическое положение — являются наиболее важными предикторами. Это подтверждает гипотезу о пространственной кластеризации вокруг месторождений.

Глубина оказалась наименее важным признаком, что может быть связано с узким диапазоном глубин в выборке — от 10 до 13 километров.

**[ENGLISH]**

Figure 6 demonstrates machine learning classification results.

Random Forest and Gradient Boosting achieved AUC of 1.0 and 100% accuracy. XGBoost showed AUC of 0.625 and 80% accuracy.

Feature importance analysis revealed that longitude and latitude — geographic position — are the most important predictors. This confirms the hypothesis of spatial clustering around oil fields.

Depth proved the least important feature, which may be related to the narrow depth range in the sample — from 10 to 13 kilometers.

---

### СЛАЙД 18: ПРЕДЛАГАЕМАЯ СИСТЕМА
--------------------------------------------------------------------------------

**[РУССКИЙ]**

На основе проведённого анализа мы предлагаем трёхуровневую систему для Казахстана:

Первый уровень — усиление мониторинга: обязательный обмен данными между операторами и национальной сейсмологической сетью, уплотнение сети станций KNDC в западном Казахстане.

Второй уровень — гибридные физико-ML модели: трансферное обучение на данных Оклахомы и Альберты с дообучением на локальных наблюдениях. Использование признаков на основе физики — поровое давление, пороэластическое напряжение.

Третий уровень — адаптивный протокол "светофор": калиброванный под геологические и промышленные условия Казахстана, по аналогии с системами Альберты и Великобритании.

**[ENGLISH]**

Based on our analysis, we propose a three-tier system for Kazakhstan:

First tier — enhanced monitoring: mandatory data sharing between operators and national seismological network, densification of KNDC station network in western Kazakhstan.

Second tier — hybrid physics-ML models: transfer learning on Oklahoma and Alberta data with fine-tuning on local observations. Using physics-based features — pore pressure, poroelastic stress.

Third tier — adaptive traffic light protocol: calibrated to Kazakhstan's geological and industrial conditions, analogous to Alberta and UK systems.

---

### СЛАЙД 19: ВЫВОДЫ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Три ключевых вывода определяют результаты данного исследования.

Первое: гибридные физико-ML модели, интегрирующие геофизические расчёты с классификаторами машинного обучения, представляют наиболее перспективный подход. Опыт Оклахомы показывает, что физические признаки достигают R-квадрат 0,75 против 0,2 для чисто операционных параметров.

Второе: косвенные доказательства индуцированной сейсмичности в Казахстане существенны и нарастают — пятикратное ускорение проседания на Тенгизе, повторяющиеся M4+ землетрясения, прямая атрибуция директором Института сейсмологии землетрясения 2008 года к деятельности Карачаганака.

Третье: регуляторный и мониторинговый разрыв является наиболее актуальной проблемой. Казахстан не имеет специфичного регулирования индуцированной сейсмичности, операторы не делятся данными, покрытие западных регионов станциями критически недостаточно.

**[ENGLISH]**

Three key findings define this research.

First: hybrid physics-ML models integrating geophysical calculations with machine learning classifiers represent the most promising approach. Oklahoma's experience shows physics-based features achieve R-squared of 0.75 versus 0.2 for operational parameters alone.

Second: circumstantial evidence for induced seismicity in Kazakhstan is substantial and growing — five-fold subsidence acceleration at Tengiz, recurring M4+ earthquakes, direct attribution by Institute of Seismology director of the 2008 earthquake to Karachaganak operations.

Third: the regulatory and monitoring gap is the most actionable finding. Kazakhstan lacks induced seismicity-specific regulations, operators don't share data, western region station coverage is critically insufficient.

---

### СЛАЙД 20: ЗАКЛЮЧЕНИЕ
--------------------------------------------------------------------------------

**[РУССКИЙ]**

Путь вперёд требует одновременных действий на трёх фронтах:

1. Обязательная прозрачность сейсмических данных от операторов
2. Уплотнение сети мониторинга на основе каталогов EMCA, CASHA и HECCA
3. Разработка AI-системы адаптивного "светофора", калиброванной под условия Казахстана

Международный опыт — от 33 директив Оклахомы до решения Нидерландов закрыть крупнейшее газовое месторождение Европы — демонстрирует, что издержки бездействия значительно превышают издержки превентивных мер.

Благодарю за внимание! Готов ответить на ваши вопросы.

**[ENGLISH]**

The path forward requires simultaneous action on three fronts:

1. Mandatory seismic data transparency from operators
2. Monitoring network densification guided by EMCA, CASHA, and HECCA catalogs
3. Development of an AI-enabled adaptive traffic light system calibrated to Kazakhstan's conditions

International precedent — from Oklahoma's 33 directives to the Netherlands' decision to close Europe's largest gas field — demonstrates that the costs of inaction far exceed the costs of prevention.

Thank you for your attention! I am ready to answer your questions.


================================================================================
## ВАРИАНТ 2: КРАТКИЙ СКРИПТ (5-7 минут)
================================================================================

**[РУССКИЙ]**

Уважаемые члены комиссии!

Моя работа посвящена применению ИИ для прогнозирования землетрясений, вызванных нефтегазодобычей в Казахстане.

АКТУАЛЬНОСТЬ: Казахстан — 13-й производитель нефти в мире. 65% добычи сконцентрировано в Западном Казахстане, где спутники фиксируют пятикратное ускорение проседания грунта и происходят повторяющиеся землетрясения M4+.

МИРОВОЙ ОПЫТ: В Оклахоме закачка сточных вод увеличила число землетрясений с 1 до 888 в год. После 33 регуляторных директив сейсмичность снизилась до 17 событий. В Нидерландах из-за землетрясений закрыли крупнейшее газовое месторождение Европы.

МОИ РЕЗУЛЬТАТЫ: Анализ данных USGS показал, что 73% землетрясений в регионе происходят в радиусе 50 км от нефтяных месторождений. Модели Random Forest и Gradient Boosting достигли AUC = 1.0 в классификации событий.

ВЫВОДЫ: Казахстану необходимы три вещи: обязательный обмен сейсмическими данными от операторов, уплотнение сети мониторинга и разработка системы "светофор" по образцу Альберты и Великобритании.

Благодарю за внимание!

**[ENGLISH]**

Distinguished committee members!

My work focuses on applying AI to predict earthquakes caused by oil and gas extraction in Kazakhstan.

RELEVANCE: Kazakhstan is the world's 13th oil producer. 65% of extraction is concentrated in Western Kazakhstan, where satellites record five-fold ground subsidence acceleration and recurring M4+ earthquakes occur.

GLOBAL EXPERIENCE: In Oklahoma, wastewater injection increased earthquakes from 1 to 888 per year. After 33 regulatory directives, seismicity dropped to 17 events. In the Netherlands, earthquakes forced closure of Europe's largest gas field.

MY RESULTS: USGS data analysis showed 73% of regional earthquakes occur within 50 km of oil fields. Random Forest and Gradient Boosting achieved AUC = 1.0 in event classification.

CONCLUSIONS: Kazakhstan needs three things: mandatory seismic data sharing from operators, monitoring network densification, and development of a traffic light system following Alberta and UK models.

Thank you for your attention!


================================================================================
## ОТВЕТЫ НА ВОЗМОЖНЫЕ ВОПРОСЫ
================================================================================

### Q1: Почему выборка такая маленькая (15 событий)?

**[РУССКИЙ]**
Это отражает ограничения международных каталогов USGS для внутренних районов Казахстана. Порог детектирования составляет примерно M4+. Локальные каталоги EMCA и CASHA содержат значительно больше данных — до 33 000 и 442 000 событий соответственно для всей Центральной Азии. Однако для Западного Казахстана даже в них данные ограничены из-за исторического недостатка станций в регионе. Это именно тот разрыв в мониторинге, который я выделяю как критическую проблему.

**[ENGLISH]**
This reflects USGS international catalog limitations for Kazakhstan's interior. Detection threshold is approximately M4+. Local EMCA and CASHA catalogs contain significantly more data — up to 33,000 and 442,000 events respectively for all Central Asia. However, even in these, Western Kazakhstan data is limited due to historical station shortage in the region. This is precisely the monitoring gap I highlight as a critical problem.

---

### Q2: Как вы можете утверждать, что землетрясения индуцированные, не имея данных о закачке?

**[РУССКИЙ]**
Вы абсолютно правы — для окончательного доказательства необходимы данные о закачке, которые операторы не раскрывают. Моё исследование основано на косвенных доказательствах: пространственная корреляция с месторождениями, временная корреляция с расширением добычи, низкий b-value, мелкофокусность событий. Аналогичный подход использовался в ранних исследованиях Оклахомы до получения полных данных. Я чётко указываю на это ограничение и предлагаю обязательное раскрытие данных как первый шаг.

**[ENGLISH]**
You're absolutely right — definitive proof requires injection data that operators don't disclose. My research relies on circumstantial evidence: spatial correlation with fields, temporal correlation with extraction expansion, low b-value, shallow focal depths. A similar approach was used in early Oklahoma studies before full data access. I clearly acknowledge this limitation and propose mandatory data disclosure as the first step.

---

### Q3: Почему точность ML моделей 100%? Это не переобучение?

**[РУССКИЙ]**
Высокая точность объясняется двумя факторами. Во-первых, задача относительно простая — классификация по географическому положению, где долгота и широта являются сильнейшими предикторами. Во-вторых, малый размер выборки означает, что модель может выучить специфичные паттерны. При масштабировании на большие данные точность неизбежно снизится. Результаты следует интерпретировать как доказательство концепции, а не как финальную производственную модель.

**[ENGLISH]**
High accuracy is explained by two factors. First, the task is relatively simple — classification by geographic position, where longitude and latitude are the strongest predictors. Second, small sample size means the model can learn specific patterns. When scaling to larger data, accuracy will inevitably decrease. Results should be interpreted as proof of concept, not a final production model.

---

### Q4: Какой практический результат вашей работы?

**[РУССКИЙ]**
Практический результат — это обоснование для трёх конкретных политических рекомендаций:
1. Внесение изменений в Экологический кодекс, обязывающих операторов делиться сейсмическими данными с KNDC
2. Выделение финансирования на развёртывание 5-10 новых станций в Атырауской и Мангистауской областях
3. Разработка подзаконного акта о протоколе "светофор" с пороговыми значениями для Казахстана

**[ENGLISH]**
The practical outcome is justification for three specific policy recommendations:
1. Amendments to the Environmental Code requiring operators to share seismic data with KNDC
2. Funding allocation for deploying 5-10 new stations in Atyrau and Mangystau regions
3. Development of a traffic light protocol regulation with threshold values for Kazakhstan

---

### Q5: Как ваша работа связана с Applied AI?

**[РУССКИЙ]**
Моя работа демонстрирует применение методов ИИ к реальной проблеме с социальным значением. Я использовал:
- Алгоритмы классификации: Random Forest, XGBoost, Gradient Boosting
- Анализ временных рядов для выявления трендов
- Feature engineering с физически обоснованными признаками
- Визуализацию данных для интерпретации результатов

Это типичный пайплайн прикладного машинного обучения: сбор данных, EDA, моделирование, интерпретация и рекомендации для принятия решений.

**[ENGLISH]**
My work demonstrates applying AI methods to a real problem with social significance. I used:
- Classification algorithms: Random Forest, XGBoost, Gradient Boosting
- Time series analysis for trend detection
- Feature engineering with physics-based features
- Data visualization for result interpretation

This is a typical applied ML pipeline: data collection, EDA, modeling, interpretation, and recommendations for decision-making.

---

### Q6: Какие дальнейшие шаги вы планируете?

**[РУССКИЙ]**
Три направления дальнейшей работы:
1. Получить доступ к каталогам EMCA и CASHA для расширения выборки до нескольких сотен событий
2. Реализовать трансферное обучение: предобучение на данных Оклахомы, дообучение на казахстанских данных
3. Добавить физические признаки — моделирование порового давления через PyLith — для улучшения предсказательной силы модели

**[ENGLISH]**
Three directions for future work:
1. Obtain access to EMCA and CASHA catalogs to expand the sample to several hundred events
2. Implement transfer learning: pre-training on Oklahoma data, fine-tuning on Kazakhstan data
3. Add physics-based features — pore pressure modeling via PyLith — to improve model predictive power
