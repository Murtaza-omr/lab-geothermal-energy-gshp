# LAB 69 — مختبر هندسة الطاقة الحرارية الأرضية والمضخات الحرارية الأرضية
# LAB 69 — Geothermal Energy & Ground-Source Heat Pump Engineering Lab

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- معاينة / Preview: https://murtaza-omr.github.io/lab-geothermal-energy-gshp/
- مستودع / Repository: https://github.com/Murtaza-omr/lab-geothermal-energy-gshp
- منصة المختبرات الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Mortada Platform: https://murtaza-omr.github.io/

> **تعليمي فقط:** ليس تصميم حفر ولا تقييم خزان ولا شهادة تصميم ولا بديلاً عن مهندس مرخّص وبيانات موقع حقيقية. كل نموذج مبسّط أو تجريبي موسوم صراحة داخل قسمه بالعربي والإنجليزي، والعيّنة الاصطناعية موسومة.
> **Educational only:** not drilling design, not reservoir assessment, not design certification, and not a substitute for a licensed engineer and real site data. Every simplified or empirical model is explicitly labelled in its section in both languages, and the synthetic sample is labelled.

## الوصف / Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) بملف `index.html` واحد، لوحة تحكم حية بـ14 مؤشراً، مشهد بطل آبار/طبقات أرض متحرك، رسوم canvas من البيانات الحية، وصابونة AI (كرة حمراء بعينين تتبعان المؤشر/اللمس؛ أسئلة المختبر تُجاب محلياً من بياناتك الحية، والعامة عبر خدمة صابونة، بلا حقل مفتاح API أبداً)، وتصدير CSV/JSON كامل، وسجل أحداث.

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html`: live 14-KPI dashboard, animated geothermal wells/strata hero scene, canvas charts from live data, Sabouna AI (red ball with cursor/touch-tracking eyes; lab questions answered locally from your live data, general questions via the Sabouna service, never an API-key field), full CSV/JSON export, and an event log.

### الأقسام / Sections

1. **تدرج وخزان / Gradient & reservoir** — حرارة عند العمق، حرارة في المكان حجمية مبسّطة موسومة بعامل استخلاص مدخل.
2. **زوج إنتاج/حقن / Doublet** — قدرة حرارية، هبوط ضغط رأس بئر مبسّط موسوم، اختراق حراري بحجم مكنوس مبسّط موسوم.
3. **ORC ووميض / ORC & flash** — حد كارنو وكفاءة قانون ثانٍ مدخلة وقدرة صافية واستهلاك محلول نوعي، وميض مبسّط موسوم.
4. **مبادل مباشر / Direct-use HX** — LMTD وUA وفعالية ε-NTU تيار معاكس وحرارتا خروج.
5. **مضخة أرضية / GSHP** — COP بكفاءة قانون ثانٍ مدخلة، استخلاص أرضي، طول/عدد آبار مبسّط موسوم، طاقة وكلفة وانبعاثات موسمية.
6. **انجراف أرضي / Ground drift** — عدم توازن سنوي مبسّط موسوم، ليس محاكاة g-function.
7. **فرز ترسّب/تآكل / Scaling screen** — أسلوب Langelier مبسّط موسوم، ليس نموذجاً جيوكيميائياً.
8. **اقتصاديات / Economics** — LCOE/LCOH مبسّطان موسومان، NPV واسترداد بمعدل خصم مدخل.
9. **CSV صارم / Strict CSV** — `month,flow_kg_s,t_prod_c,t_inj_c`: رفض صفوف سيئة بأخطاء صفّية بلا إصلاح صامت، قدرة حرارية، انحدار انخفاض خطي/أسي موسوم، تكامل شبه منحرف. عيّنة اصطناعية موسومة.

### أرقام افتراضية / Default numbers

حرارة خزان 90.0 °C، حرارة في المكان مبسّطة 190.18 PJ وقابلة للاستخلاص 28.53 PJ، قدرة زوج 9.405 MWth واختراق مبسّط 25.1 سنة، ORC صافي 593 kW بكفاءة 8.05٪، حمل مبادل 5,756 kW وفعالية 0.656، COP مضخة أرضية 4.62 وطول آبار مبسّط 313 m، انجراف كلي مبسّط 3.50 K، LSI فرز 1.03، LCOE مبسّط 0.1213 $/kWh.

Reservoir 90.0 °C, simplified heat-in-place 190.18 PJ and recoverable 28.53 PJ, doublet 9.405 MWth and simplified breakthrough 25.1 yr, ORC net 593 kW at 8.05% efficiency, HX duty 5,756 kW and effectiveness 0.656, GSHP COP 4.62 and simplified borehole length 313 m, simplified total drift 3.50 K, screen LSI 1.03, simplified LCOE 0.1213 $/kWh.

## طريقة الاستخدام / How to use

1. افتح رابط المعاينة — لوحة الـ14 مؤشراً تظهر فوراً. / Open the preview — the 14-KPI dashboard appears immediately.
2. غيّر أي مدخل في الأقسام التسعة؛ تتحدث النتائج والرسوم والتحذيرات لحظياً. / Change any input in the nine sections; results, charts and warnings update live.
3. بدّل اللغة من الزر أعلى الصفحة (عربي RTL / English LTR). / Switch language with the top button.
4. في القسم 9 الصق CSV بالترويسة الدقيقة أو استعد العيّنة الاصطناعية الموسومة ثم حلّل. / In section 9 paste CSV with the exact header or restore the labelled synthetic sample, then analyse.
5. اسأل صابونة AI (الكرة الحمراء) عن بياناتك الحية أو سؤالاً عاماً. / Ask Sabouna AI (the red ball) about your live data or a general question.
6. صدّر CSV/JSON من لوحة التحكم. / Export CSV/JSON from the dashboard.

## التواصل / Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MIT License
