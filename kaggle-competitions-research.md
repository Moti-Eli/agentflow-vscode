# Top 10 Kaggle Competitions - April 2026

Research compiled on 2026-04-16.

---

## 1. ARC Prize 2026 - ARC-AGI-3 (Fluid Intelligence)
- **Prize:** $2M total across all ARC tracks; Milestone prizes: 1st $25K, 2nd $10K, 3rd $2.5K
- **Deadline:** Milestone #1: June 30, 2026 | Milestone #2: September 30, 2026
- **Link:** https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3

**Task:** Build an AI agent capable of "fluid intelligence" - solving novel interactive reasoning environments it has never seen before. ARC-AGI-3 is the first *interactive* reasoning benchmark. Each task is a turn-based environment with no instructions, no rules, and no stated goals. Your agent must explore, figure out how the environment works, discover what "winning" looks like, and act efficiently across increasingly difficult levels.

**Evaluation:** Agents scored by per-level action efficiency compared to human baselines (0%-100% per level).

**Requirement:** Solutions must be open-sourced before receiving official evaluation scores.

---

## 2. NFL Big Data Bowl 2026 - Prediction Track
- **Prize:** $100,000 total (shared across tracks)
- **Deadline:** Entry deadline passed (Nov 2025), but analytics track may still be active
- **Link:** https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-prediction

**Task:** Build models to predict player movement after the ball is thrown in NFL games, using pre-pass tracking data. You get player tracking data from the 2023-2024 NFL seasons, and your predictions are evaluated against real 2025 season outcomes (Weeks 14-18).

**What to do:** Use spatial-temporal features (player positions, velocities, routes, formations) to predict where each player will be while the ball is in the air. Winners present at the NFL Scouting Combine.

---

## 3. BirdCLEF+ 2026 (Acoustic Species Identification)
- **Prize:** $50,000
- **Deadline:** May 27, 2026
- **Link:** https://www.kaggle.com/competitions/birdclef-2026

**Task:** Build a model that automatically identifies wildlife species from their vocalizations in audio recordings collected across the Pantanal wetlands in South America - one of the world's most biodiverse and threatened ecosystems.

**What to do:** Process audio files (spectrograms, mel-frequency features), handle noisy real-world recordings with overlapping species calls, and classify which species are present. Classic audio classification / multi-label problem. Popular approaches include CNNs on spectrograms, transformer-based audio models, and ensemble methods.

**Hosted by:** Cornell Lab of Ornithology & Google DeepMind.

---

## 4. ARC Prize 2026 - ARC-AGI-2 (Novel Reasoning)
- **Prize:** Part of the $2M ARC Prize pool; same milestone structure as AGI-3
- **Deadline:** Same milestones as AGI-3
- **Link:** https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2

**Task:** Create an AI capable of novel reasoning on *static* grid-based puzzles. Given input-output grid pairs as examples, your model must figure out the underlying transformation rule and apply it to new test inputs.

**What to do:** Each task shows a few example input/output grid pairs. You need to infer the abstract rule (rotation, color mapping, pattern completion, etc.) and produce the correct output for unseen test inputs. This is about generalization - not pattern matching on training data. Program synthesis and neuro-symbolic approaches tend to do well.

---

## 5. Dishcovery Mission II (CVPR 2026 - Food VLM Challenge)
- **Prize:** Research competition (academic recognition, CVPR workshop presentation)
- **Deadline:** Aligned with CVPR 2026 (June 2026)
- **Link:** https://www.kaggle.com/competitions/dishcovery-mission-ii-cvpr-2026

**Task:** Build a Vision-Language Model (VLM) that matches food images to detailed text captions. Two sub-tasks:
1. **Multi-label:** Given a food image, retrieve all relevant ingredient/component captions (scored by F1)
2. **Single-label:** Given a food image, retrieve the single best dense food description (scored by Accuracy)

**What to do:** Train on 400K food image-caption pairs (includes synthetic and noisy real data). Fine-tune or adapt VLMs for food domain understanding. No proprietary/pay-to-use models allowed. External data and pre-trained models are permitted.

---

## 6. WiDS Global Datathon 2026 (Wildfire Impact)
- **Prize:** Awards + recognition (exact amounts TBD)
- **Deadline:** Spring 2026
- **Link:** https://www.kaggle.com/competitions/WiDSWorldWide_GlobalDathon26

**Task:** Predict Time-to-Threat for evacuation zones using survival analysis on wildfire data. Given real-time wildfire data from Watch Duty (a nonprofit), predict how quickly a wildfire will threaten specific evacuation zones.

**What to do:** Apply survival analysis techniques (Cox proportional hazards, random survival forests, deep survival models) to predict when a wildfire will reach threat level for different zones. Features include weather data, terrain, vegetation, historical fire behavior. Great competition for learning survival analysis in a real-world context.

---

## 7. AnimalCLEF26 @ CVPR & CLEF (Animal Re-Identification)
- **Prize:** Academic recognition + CVPR/CLEF workshop
- **Deadline:** Aligned with CVPR & CLEF 2026
- **Link:** https://www.kaggle.com/competitions/animal-clef-2026

**Task:** Discovery and re-identification of individual animals from photos. Given images of animals, cluster/match them to identify unique individuals - supporting wildlife population monitoring, movement tracking, and behavioral analysis.

**What to do:** Build a model that can tell individual animals apart from photos (like facial recognition, but for animals). Evaluated using Adjusted Rand Index (ARI) - penalizes both over-clustering and under-clustering. Self-supervised and unsupervised approaches are encouraged. Optional: use the WildlifeReID-10k dataset (~25GB) for enhanced training.

---

## 8. Playground Series S6E4 - Predicting Irrigation Need
- **Prize:** Swag/Medals (Playground series)
- **Deadline:** ~End of April 2026 (monthly rotation)
- **Link:** https://www.kaggle.com/competitions/playground-series-s6e4

**Task:** Predict whether crops need irrigation based on environmental and soil features. A tabular classification/regression problem using synthetic data generated from real-world agricultural datasets.

**What to do:** Classic tabular ML - use gradient boosting (XGBoost, LightGBM, CatBoost), feature engineering, and ensemble methods. Great for beginners and for practicing competitive ML techniques. Playground Series competitions rotate monthly and are the best way to practice and earn Kaggle medals.

---

## 9. AI Cup 2026 - Performance Track
- **Prize:** EUR 7,000 total
- **Deadline:** 2026 (student competition)
- **Link:** https://www.kaggle.com/competitions/ai-cup-2026-performance

**Task:** A student-focused AI competition organized by Epoch and AIC4NL, focused on fostering AI innovation to solve societal challenges. The Performance Track focuses on maximizing AI model performance on a core task provided by TNO (Netherlands Organisation for Applied Scientific Research).

**What to do:** Optimize your model's quantitative metrics on the provided task. Assessment is based exclusively on Kaggle leaderboard scores. Open only to students (BSc/MSc/PhD) and recent 2025 graduates.

---

## 10. SPLxUTSPAN 2026 Data Challenge (Basketball Biomechanics)
- **Prize:** Research recognition
- **Deadline:** 2026
- **Link:** https://www.kaggle.com/competitions/spl-utspan-data-challenge-2026

**Task:** Predict basketball free throw shooting outcomes using state-of-the-art biomechanical markerless motion capture data. Given detailed body movement data captured during free throw attempts, predict whether the shot goes in.

**What to do:** Work with motion capture data (joint positions, angles, velocities over time) to build predictive models. Combines sports analytics with biomechanics and time-series analysis. Interesting for anyone interested in the intersection of sports science and ML.

---

## Honorable Mentions
- **ARC Prize 2026 - Paper Track** - Write a research paper about your AGI approach (no code needed)
- **Playground Series S6E3** - Predict Customer Churn (telecom)
- **Playground Series S6E2** - Predicting Heart Disease
- **Playground Series S6E1** - Predicting Student Test Scores
- **March Machine Learning Mania 2026** - NCAA Basketball tournament predictions
