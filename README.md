# Seep

**Is the salt leaving your palms?**

Seep is a handheld meter that tells a Liwa date palm farmer, in about two minutes, whether each irrigation really washes the salt below the roots or just wastes water, and whether the farm can **water less, safely**.

We are **designing and building the meter ourselves**: the electronics, the 3D-printed body and the phone app. It is made to be **easy for anyone, of any age and any level of skill**: pour two samples, press one button, read one answer.

Tatweer Hackathon Edition 2 · Track 1: Environment · Liwa, Al Dhafra, Abu Dhabi · Team AEGIS-X

> **Try the meter in 3D:** **https://firaol-tes.github.io/seep/**
> See where the water comes from and where it goes on a Liwa farm, then turn the meter, pour the two samples, press the button and see the answer. Press **Play the story** for the whole idea in 9 steps. The page opens with a short summary, has a box **For partners**, and is also in Arabic (press **العربية**).

**بالعربية:** Seep جهاز محمول يخبر مزارع نخيل التمر في ليوا، في دقيقتين تقريبًا، إن كانت كل رية تغسل الملح فعلًا إلى ما تحت الجذور أم تهدر الماء فقط. يأخذ العامل عيّنة ماء من النقّاط، وعيّنة أخرى من كوب صغير مدفون على عمق متر تقريبًا تحته، فيقارن Seep الملح في العيّنتين ويعطي إجابة واحدة واضحة: قلّل الري، أو استمر كما أنت، أو زد الري. نحن نصمّم الجهاز ونبنيه بأنفسنا. شاهد الفكرة كاملة بالعربية: **https://firaol-tes.github.io/seep/?lang=ar**

---

## 1. The problem

| Fact | Value | Source |
|---|---|---|
| Salinity of the well water used on Liwa farms | up to about 22 dS/m | [1] |
| Water applied in Liwa South | about 57,000 m³ per hectare per year, against a recommended ceiling of 32,000 | [1] |
| Salinity measured in Liwa South farm soils | 8 to 40 dS/m | [1] |
| Soil salinity at which date palm yield starts to fall | 4.0 dS/m, then about 3.6 % yield lost per extra dS/m | [2] |
| Dates produced in Al Dhafra (2019) | 86,904 tonnes | [3] |

Farms already apply far more water than the official ceiling, yet the soil around the roots stays salty. **The water is not washing the salt out where the roots are, and no farm measures whether it does.** Some farms over-water and drain the aquifer; others under-leach and lose yield. Without a measurement, nobody can tell which.

The number that answers this is the **leaching fraction (LF)**: the share of the applied water that drains below the roots and carries salt with it [4, 5]. What a palm needs is the **leaching requirement (LR)**, given by the FAO formula for the salinity of the water [4]. Farmers have no simple, affordable tool that measures LF.

**Other tools estimate the leaching fraction; Seep measures it.** Irrigation calculators and advice apps work out a palm's water from the weather and the FAO formulas, then assume how much of it drains below the roots. Satellites see palms weaken, but not why. Seep looks at the water that actually leaves the root zone.

## 2. The idea

1. **A small cup under the roots.** Under one dripper, a funnel and a small cup are buried about 1 m deep, with a thin tube up to the surface. It has no electronics. It catches some of the water that got past the roots.
2. **Two samples, once a week.** The worker takes water from the dripper (**IN**) and pulls up the water from the cup (**OUT**).
3. **Pour, press, read.** Each sample is poured into its own funnel on the meter. One press of the button, and Seep measures the salt in both, works out **LF = salt in ÷ salt out**, and compares it with what the palm needs for that water.
4. **One clear answer** on the screen:

| Seep says | When | What it means |
|---|---|---|
| **Water less, save X %** | LF is well above what the palm needs | More water drains than needed; the saving is worked out from LF and LR |
| **OK, keep going** | LF is close to what the palm needs | On target |
| **Water more** | LF is well below what the palm needs | Salt is building up around the roots |
| **Water too salty: blend or treat** | The water needs more than 40 % leaching | Washing alone cannot fix water this salty |
| **No drainage reached the cup** | The cup is empty | Salt is building up: one deep watering, then check again in 2 days |

5. **Where to look first.** A free Sentinel-2 satellite map [6] flags the palms that look most stressed, so the farmer samples those first. Every reading records whether the flag was right.
   **Farm history from space:** each owner also sees their own farm since winter 2016–17, as pictures rather than charts: the parts that got weaker painted red, the parts that got stronger green, compared with the neighbour farms, with one plain sentence read aloud. The satellite shows *that* the palms changed; Seep's reading shows *whether salt is the reason*.
6. **AI analysis in the app.** The app keeps each palm's history. Its AI looks at the readings over time, the salt-crust photo taken by the meter's camera and the farm map, finds the trends (for example, salt building up in one block for three weeks), and explains them in plain words, by voice in Arabic, Urdu and English. A weekly card goes to the pump worker by WhatsApp.

The answer itself is worked out **on the meter**, by fixed rules from the measurement and the FAO formula, so it is the same every time. The AI analyses, explains and translates, but it never changes the measured numbers or the answer.

## 3. What it could save

| | Value | How we got it |
|---|---|---|
| Water Liwa South farms apply above the recommended ceiling | about 25,000 m³ per hectare per year, 44 % of what they apply | 57,000 − 32,000 [1] |
| Saving in the screen example (water near 10 dS/m, LF 0.41 where the palm needs 0.22) | 24 % of the water | FAO water balance [4]: saving = 1 − (1 − LF) ÷ (1 − LR) |
| The same saving on a Liwa South farm | about **13,600 m³ per hectare per year** (13.6 million litres, about 5 Olympic pools of 2,500 m³), over half of the gap to the ceiling | 24 % × 57,000 m³ |
| Rule of thumb for water near 10 dS/m | every 0.1 of LF above what the palm needs is about 13 % of the water, or about 7,300 m³ per hectare per year | (LF − LR) ÷ (1 − LR) |
| What "water more" protects | date palm yield falls about 3.6 % for each dS/m of soil salinity above 4 dS/m; 1 % of Al Dhafra's dates is about 870 tonnes a year | [2]; 1 % of 86,904 t [3] |

These are worked examples from published figures, not measurements. The real saving depends on each farm's water and its LF, and that is exactly what Seep measures. Seep only says "water less" when the measured LF is above what the palm needs, so the saving does not cost yield. Less water pumped also means less energy spent on pumping and less groundwater taken from the aquifer.

## 4. Easy for everyone

- **For any age and any level of skill.** Pour two samples, press one button, read one answer. Nothing to set up and no numbers to work out.
- **Colours guide every step:** blue for IN, amber for OUT, on the funnels, the cups and the screen.
- **The screen tells you what to do next** and gives one short sentence as the result, not a page of numbers.
- **It speaks your language.** The app reads the answer aloud in Arabic, Urdu or English, so reading is not needed.
- **One button, in the middle, under your thumb.**

## 5. Who it is for

- **Farm owners and managers** in Liwa, who decide the watering schedule.
- **Pump workers**, who run it every day.
- **Water and farm agencies in Al Dhafra**, who want farms to use less groundwater without losing yield.

## 6. How we will prove it

| Check | Pass mark | When |
|---|---|---|
| The meter reads salt correctly | Two certified conductivity standards, 3 readings each, every reading within ±3 % | 13 Dec |
| The meter gives the right LF | Within ±0.05 of a true LF made by weighing salt water on a 0.01 g scale, at LF 0.2, 0.3, 0.5 and 0.8, 3 repeats each | 14 Dec |
| The buried cup really catches drainage | A see-through glass tank of farm sand shows it, and the cup water matches the drained water within ±3 % | 14 Dec |
| Real people can use it | At least 2 people complete a reading on their own and explain the answer back, with written feedback and a recording | 14-15 Dec |
| Salt is accounted for | Salt in = salt out + salt stored, within ±5 % | 17 Dec |

## 7. Plan

| Date | Milestone |
|---|---|
| 10 Dec | Check-in 2: plan and first piece of work (this repository and the 3D meter) |
| 11-14 Dec | Build the meter (first readings 13 Dec); calibration and LF checks; first farm map |
| 14-15 Dec | Testing with 2 people |
| 15 Dec | Milestone 3: working core, test results, tester feedback, short video |
| 16-17 Dec | Salt balance, voice advice and WhatsApp card; hardware freeze |
| 19 Dec | Final submission: working meter and app, all results, 3-minute video, slides |

## 8. What is in this repository

| | |
|---|---|
| [`index.html`](index.html) | The interactive 3D farm and meter, the story, a short summary and a box for partners, in English and Arabic, live at https://firaol-tes.github.io/seep/ |
| `README.md` | The problem, the idea, what it could save, the proof plan and the timeline |

The designs, photos, code, parts list and test results will be added here as each part is built and tested, and all of them will be here by the final submission on 19 December.

**Status (11 Dec):** the problem analysis, the design and the test plan are done, and the meter is being built. Nothing has been wet-tested yet; the first readings are planned for 13 Dec. The values on the 3D meter's screen are an example for a well near 10 dS/m, **not** a measurement.

## 9. For partners and reviewers

We would welcome:

1. A review of the idea, and anything we should change.
2. An introduction to a few farmers in Liwa or Al Dhafra who would let us try the meter.
3. Comments from an irrigation or date palm expert.
4. Any data you can share on water or soil salinity in Liwa.

If you reached this page from our message, please reply there. Thank you.

## References

1. Athamneh B., Environment Agency – Abu Dhabi. *Salt-affected soils management: soil salinity management plan of the UAE.* FAO INSAS 1st meeting, 2021, slides 12-14. https://www.fao.org/fileadmin/user_upload/GSP/INSAS/1st_meeting/insas_United_Arab_Emirates-_updated_version.pdf
2. Tanji K.K., Kielen N.C. *Agricultural drainage water management in arid and semi-arid areas.* FAO Irrigation and Drainage Paper 61, Annex 1, 2002 (after Maas and Hoffman 1977). https://www.fao.org/4/y4263e/y4263e0e.htm
3. Statistics Centre – Abu Dhabi. *Agricultural Statistics 2019.* October 2020.
4. Ayers R.S., Westcot D.W. *Water Quality for Agriculture.* FAO Irrigation and Drainage Paper 29 Rev. 1, 1985. http://www.fao.org/4/t0234e/T0234E03.htm
5. Rhoades J.D., Kandiah A., Mashali A.M. *The use of saline waters for crop production.* FAO Irrigation and Drainage Paper 48, 1992, chapter 6. https://www.fao.org/4/t0667e/t0667e0b.htm
6. European Space Agency. *Sentinel-2 mission overview.* https://sentiwiki.copernicus.eu/web/s2-mission

## Licence

MIT. See [`LICENSE`](LICENSE).
