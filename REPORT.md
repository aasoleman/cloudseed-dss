# Prototype Documentation Report / تقرير توثيق النموذج الأولي

**Title / العنوان:** CloudSeed DSS — Physics-Informed Reinforcement-Learning Decision Support for Cloud Seeding Evaluation
**Project / المشروع:** Hybrid Intelligent Predictive Models Associated to Efficient Evaluation of Cloud Seeding's Impact — grant UJ-24-SUTU-20746, University of Jeddah
**Principal investigator / الباحث الرئيس:** Dr. Ala Abdulsalam Alarood
**Related publication / البحث المرتبط:** Alarood et al., "A Physics-Informed Reinforcement Learning Framework for Predictive Evaluation of Cloud Seeding Effectiveness", *Expert Systems*, 2026; 43:e70365, https://doi.org/10.1111/exsy.70365
**Version / الإصدار:** 1.1, revised after peer review (research prototype / نموذج أولي بحثي)

---

## 1. Research problem / مشكلة البحث

**EN.** Cloud seeding is used in arid regions to enhance rainfall, but its effect is small relative to natural variability, and evaluation is usually statistical and post-event. Purely data-driven models ignore aerosol–cloud–precipitation physics and give no guidance on *when* seeding is worth its cost. The prototype demonstrates a reproducible, physics-aware pipeline that (a) detects and quantifies seeding-related change against a control region and (b) recommends seeding decisions state by state.

**AR.** يُستخدم تلقيح السحب في المناطق الجافة لزيادة الأمطار، لكن أثره صغير مقارنة بالتباين الطبيعي، وتقييمه عادةً إحصائي وبعد وقوع الحدث. والنماذج المعتمدة على البيانات وحدها تتجاهل فيزياء الهباء والسحب والهطول ولا تُرشد إلى وقت التلقيح الذي يستحق كلفته. يعرض النموذج الأولي مساراً قابلاً للتكرار وواعياً بالفيزياء: (أ) يكشف ويقدّر التغير المرتبط بالتلقيح مقابل منطقة ضبط، و(ب) يوصي بقرار التلقيح لكل حالة جوية.

## 2. Objectives / الأهداف

1. Quantify seeding-related precipitation change with target/control regression and non-parametric change-point tests. / تقدير التغير المرتبط بالتلقيح.
2. Embed aerosol–cloud–precipitation physics in learning. / دمج الفيزياء في التعلم.
3. Compare against a data-only baseline and simple policies with transparent metrics. / مقارنة شفافة مع خط أساس وسياسات بسيطة.
4. Provide an interactive what-if tool for planners. / أداة تفاعلية «ماذا لو».

## 3. System design / تصميم النظام

| Stage | Method | Code (`core.js`) |
|---|---|---|
| Data | 7 stations, 2000–2025 daily, shared synoptic weather + station climate; simulated seeding of one station from 2012 on favourable days | `genData`, `parseCSV` |
| Derived variables | Humidity: Magnus formula with dew point ≈ Tmin − 1 °C. Cloud density: 0.6·sunshine deficit + 0.4·pressure deficit/3, month baselines and min-max scaling from training days only | `derive` |
| Target-Control Regression | OLS of monthly target on control precipitation, residuals, piecewise fit around the change point | `tcr` |
| Change point | CUSUM of residuals, maximum absolute value; Welch t on pre/post residual means | `tcr` |
| Trend test | Mann-Kendall S, Var(S)=n(n−1)(2n+5)/18, Z with continuity correction, two-sided p (no tie correction) | `mannKendall` |
| Physics prior | φ(A,C,W)=α·A^β·(C+0.02)^γ·exp(δ·W), parameters fitted by Adam on the training period | `fitPhi` |
| Network | 1 hidden layer, 16 tanh units, Adam (lr 0.003, batch 64); loss = MSE + λ·mean(P_pred−φ)² | `trainMLP` |
| Baseline | GBDT-lite: 300 depth-1 boosting rounds, learning rate 0.1, 24 quantile bins | `trainGBDT` |
| Bellman agent | Tabular Q-learning, 75 states (5 previous-day humidity × 5 previous-day cloud × 3 pre-decision rainfall estimate), ε-greedy; contextual bandit, or sequential with a yearly flight budget | `qlearn`, `qlearnBudget` |
| Reward | R = (ΔP − cost)·1[Seed], cost = 0.8 mm-equivalent | `RL`, `qlearn` |
| Physics-initialised agent | Q(Seed) initialised from an approximate analytic prior ψ(H,C,W); compared with zero initialisation | `qlearn` |

**Decision task.** Rainfall of day t is estimated, and the seeding decision taken, from information up to day t−1 only (checked by `evaluate.js`).

**Evaluation task.** Same-day precipitation at the target station from the day's atmospheric state and the previous day's precipitation (the day's own precipitation is never an input). Chronological split 70/15/15 (train/validation/test); inputs are standardised with training statistics.

**Engineered features** (optional): previous-day control precipitation, previous-day target-control residual, regime flag (after change point), previous-month CUSUM level.

## 4. Simulator and ground truth / المحاكي والحقيقة المرجعية

- Rain occurrence and intensity share a regional random draw across stations, so target and control are strongly correlated (monthly R² ≈ 0.76 in the default run).
- Dubai receives a +25 % enhancement (adjustable) on rainy days with high cloud index from 2012-01.
- The seeding decision is evaluated against a **hidden** enhancement function ΔP(c, h, wind) the agent never observes; the physics prior is a deliberately approximate version of it, so fine-tuning matters.
- The action does not alter next-day weather; decisions become sequential only through the flight budget.

## 5. How to run / التشغيل

See `README.md`. Default settings: seed 7, effect 25 %, target Dubai, control Ras Al Khaimah, λ = 0.3, flight budget 30 per year, 25 network epochs, 15 Q-learning epochs, engineered features on, baseline given the same features.

## 6. Results (version 1.1) / النتائج

Version 1.1 corrects two weaknesses of 1.0: decisions read same-day values not available before a flight, and the rainfall estimate could not affect the decision. The policy figures of 1.0 (about 80 % of oracle) are therefore withdrawn.

**Change detection** (default run, seed 7): target-control R² = 0.760 (β = 0.830); CUSUM change point 2014-01 (built-in effect starts 2012-01); mean residual shift +22.4 %, Welch t = 2.72; Mann-Kendall Z = 3.26, p ≈ 0.001.

**Same-day rainfall estimation** (after the event; test period, default run)

| Model | RMSE (mm) | MAE (mm) | R² | Wet-day accuracy | False-positive rate | Recall |
|---|---|---|---|---|---|---|
| R-PIBRL network | 2.920 | 0.841 | 0.023 | 82.7 % | 16.0 % | 50.9 % |
| GBDT-lite | 2.901 | 0.716 | 0.035 | 70.1 % | 29.6 % | 63.6 % |

**Seeding policies**, pre-decision information only, ten records, mean ± 95 % CI (mm-equivalent per day)

| Policy | Unlimited flights | % of oracle | 30 flights/year | % of oracle |
|---|---|---|---|---|
| Always seed | −0.265 ± 0.042 | −116 % | – | – |
| Rule of thumb | 0.107 ± 0.019 | 45 % | 0.042 ± 0.004 | 40 % |
| Tuned rule | 0.102 ± 0.019 | 42 % | 0.049 ± 0.008 | 45 % |
| Q-learning, no physics | 0.109 ± 0.019 | 46 % | 0.030 ± 0.007 | 28 % |
| PIB-RL | 0.109 ± 0.019 | 46 % | 0.033 ± 0.010 | 31 % |
| Oracle | 0.237 ± 0.023 | 100 % | 0.106 ± 0.003 | 100 % |

Reinforcement learning shows no advantage over a simple rule. The physics prior speeds learning but does not raise the final value.

## 7. Mapping to the Prototype Review Form / مطابقة نموذج التحكيم

| Criterion / المعيار | Evidence / الدليل |
|---|---|
| National priorities / الأولويات الوطنية | Water security (Vision 2030, National Water Strategy 2030) — Overview tab |
| Clear objectives / وضوح الأهداف | §2; Overview tab |
| Scientifically sound theory / سلامة النظرية | §3: target-control design, CUSUM, Mann-Kendall, Koren-Feingold prior, Bellman equation; detection validated against known built-in effect |
| Literature review / المسح الأدبي | Published paper, Sections 1–2 |
| Achieves objectives / تحقيق الأهداف | §6 held-out and repeated results, including negative findings |
| Industrial applicability / التطبيق الصناعي | What-if console, CSV upload; roadmap in §9 |
| Clear and logical steps / وضوح الخطوات | §3; run log in the interface |
| Contribution to the problem / المساهمة | Change detection and policy comparison (§6) |
| Practical feasibility / الجدوى | Runs in a browser in under a minute, no server or GPU |
| Current relevance / الاهتمام الحالي | Physics-informed ML for weather modification |

## 8. Limitations / القيود

1. **Synthetic data.** Station weather archives (e.g. Meteostat) contain no seeding-event records, so seeding labels and effect size are simulated; the prototype shows method behaviour, not real-world efficacy.
2. **Aerosol** is a proxy (synthetic, or constant 0.3 for uploaded data); the physics prior is only as good as that input.
3. **Derived variables** (humidity, cloud density) are approximations.
4. **Information.** Daily surface observations of the previous day give little skill; radar, forecasts and sub-daily data are not used.
5. **Policy gain.** The learned agent does not beat a simple rule, and does worse under a flight budget.
6. **Simplified RL.** Discretised states; the action does not influence the next state; the continuous Bellman network of the paper is not reproduced. These results are not a reproduction of the accuracy figures reported in the paper.
7. **Association, not causation.** Change-point detection against a control region does not establish causation.
8. Confidence intervals cover ten **simulated** records only; the CSV upload path was tested only with a Meteostat-style file generated from the simulator (not real exports); the Arabic interface was checked visually in the main tabs (static text and key figures are translated; method evidence tables and some chart labels remain in English); Chart.js is bundled locally.

## 9. Roadmap / خارطة الطريق

- Replace synthetic data with Meteostat station data and operator seeding logs; add satellite AOD and radar.
- Pilot with an operator in shadow mode, with metrics fixed in advance; ablations for λ and engineered features (controls already exposed).
- Continuous-state Bellman network (DQN) with action-dependent transitions.
- Automated tests for `core.js`.

## 10. Reproducibility / قابلية التكرار

All randomness is seeded (data seed in the interface; network and Q-learning seeds fixed). `core.js` can be executed in Node with `require('./core.js')`; `Core.runPipeline(Core.genData(), 1, 5, cfg)` reproduces the pipeline without the interface.

## 11. Acknowledgement / الشكر

This work was funded by the University of Jeddah, Jeddah, Saudi Arabia, under grant No. (UJ-24-SUTU-20746). The authors, therefore, thank the University of Jeddah for its technical and financial support.
