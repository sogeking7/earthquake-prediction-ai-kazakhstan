# Artificial intelligence for earthquake prediction: induced seismicity from industrial activities in Kazakhstan

**Machine learning offers increasingly powerful tools for detecting and forecasting earthquakes, yet applying these methods to induced seismicity in Kazakhstan's oil-producing regions remains an almost entirely unexplored frontier.** This matters because Kazakhstan—the world's 13th-largest oil producer at **87.7 million tonnes in 2024**—concentrates over 65% of its output in three western fields (Tengiz, Kashagan, Karachaganak) situated in regions with documented seismicity and accelerating ground deformation. Satellite radar interferometry shows subsidence rates at Tengiz surging from −15.7 mm/year (2004–2009) to **−79.3 mm/year** (2016–2017), while recurring M4+ earthquakes and the absence of dedicated induced-seismicity regulations create an urgent research and policy gap. This paper synthesizes the current state of AI-based seismology, the science of induced seismicity, Kazakhstan-specific seismic and industrial data, available datasets and analytical methodologies, and social-policy implications to establish a foundation for systematic investigation.

---

## 1. Current AI and machine learning methods in earthquake seismology

The application of artificial intelligence to earthquake science has accelerated dramatically since 2018, with deep learning architectures achieving performance that rivals or exceeds human analysts in specific tasks. Mousavi and Beroza (2023, *Annual Review of Earth and Planetary Sciences*, 51:105–129) provide a comprehensive overview, identifying phase picking and detection as the most mature and successful ML applications. **EQTransformer** (Mousavi et al., 2020, *Nature Communications*) uses a hierarchical attention mechanism with CNN encoder blocks, bidirectional LSTM layers, and transformer decoders for simultaneous earthquake detection and P/S phase picking, trained on the global STEAD dataset. It detected twice as many earthquakes in Japan using fewer than one-third of available stations. **PhaseNet** (Zhu & Beroza, 2019, *Geophysical Journal International*), a 1D U-Net architecture, achieves higher recall than EQTransformer in some cross-domain tests but shows 13–56% recall degradation when transferred to new geographic regions.

For earthquake forecasting—predicting the time, location, and magnitude of future events—the challenge remains formidable. The **Epidemic-Type Aftershock Sequence (ETAS) model** (Ogata, 1988, *JASA*, 83:9–27) remains the gold standard. A rigorous benchmark study by Stockman et al. (2024) tested five neural point processes against ETAS on California data and found **none of the neural approaches outperformed ETAS** in spatial or temporal log-likelihood. A sobering review by Mignan and Broccardo (2020) of 77 ANN earthquake forecasting papers (1994–2019) found that only 47% compared against any baseline and merely 22% of those used a proper null hypothesis. Zhang et al. (2024, *Geophysical Journal International*) warned that comparing ML models only against a Poisson null hypothesis creates a "misleading sense of achievement."

Nevertheless, several hybrid approaches show genuine promise. **SafeNet** (2025, *Nature Scientific Reports*), a multimodal fusion neural network integrating 282-dimensional seismic indicators with geological maps through LSTM and Vision Transformer encoders, outperformed 13 benchmark models—including ETAS variants—in macro F1 scores, correctly recalling **21 of 40 M≥5 regions** versus 11 for ETAS. **CL-ETAS** (Zhang et al., 2024, *GJI*), combining ConvLSTM with the classical ETAS model, outperformed both components alone for forecasting M≥3 earthquakes in Southern California. The RECAST model (Dascher-Cousineau et al., 2023, *Geophysical Research Letters*) achieved 1000× computational speedup over ETAS while maintaining comparable performance.

Graph Neural Networks represent an emerging frontier. **GENIE** (McBrearty & Beroza, 2023, *BSSA*) re-detected approximately 96% of M>1 USGS catalog events and identified 4.2× more events. PEGSGraph (Hourcade et al., 2025) uses GNNs to estimate earthquake magnitude and focal mechanism within two minutes of origin from prompt elastogravity signals. For event classification, XGBoost achieved **96.41% accuracy** for tectonic earthquakes and 94.04% for mining-induced seismicity in three-class discrimination (Wang et al., 2022, *Computers & Geosciences*), while a naïve Bayes classifier with five physics-based spectral features reached 97.5% accuracy for the same task (Koper et al., 2024, *GJI*).

Key limitations persist across all approaches. **Data imbalance** is fundamental: large earthquakes (M≥6) are extremely rare, and maximum predicted magnitudes remain confined to M5–M6 regardless of model architecture (Sadhukhan et al., 2023, *Frontiers in Earth Science*). **Generalization** across geographic regions is poor. **Interpretability** of deep learning models hinders scientific understanding and public trust, though physics-informed features with simpler models can achieve comparable classification performance.

### ML specifically for induced seismicity

Several studies have applied ML specifically to induced seismicity with encouraging results. **ConvNetQuake** (Perol et al., 2018, *Science Advances*) detected **17× more earthquakes** than the Oklahoma Geological Survey catalog using a CNN on single waveforms. Hui et al. (2022, *Scientific Reports*) used Random Forest to forecast induced seismicity rates in Oklahoma from injection parameters, achieving **adjusted R² of 0.75**, with pore pressure rate and poroelastic stressing rate as the two most important features—notably, operational parameters alone achieved only R²=0.2. Cuvier et al. (2025) demonstrated gradient boosting for forecasting fluid-induced seismicity at the Soultz-sous-Forêts EGS using only injection parameters. For distinguishing induced from natural earthquakes, Tang et al. (2020, *JGR: Solid Earth*) used SVM classifiers on 30,181 events in Tianshan, China, finding that induced earthquakes exhibit lesser high-frequency energy due to shallow depths and altered P/S ratios from pore fluid effects. SeisViT (2025, *Journal of Seismology*) applied Vision Transformers for this discrimination task.

---

## 2. Physical mechanisms and global evidence for induced seismicity

The scientific understanding of how industrial activities trigger earthquakes rests on well-established geomechanics. The primary mechanism is **pore-pressure diffusion**: injected fluids increase pore pressure, reducing effective normal stress on pre-existing faults and bringing them closer to Mohr-Coulomb failure (Moein et al., 2023, *Nature Reviews Earth & Environment*, 4:847–863). Triggering thresholds can be remarkably low—as little as **0.01–0.1 MPa**, with some authors reporting thresholds of just a few kilopascals. Poroelastic coupling transmits stress at seismic-wave speed, explaining seismicity that outpaces the pore-pressure front. Aseismic slip driven by fluid injection can load nearby faults seismically (Yu et al., 2021, *Nature Communications*), while thermal and chemical effects provide complementary mechanisms.

Ellsworth's landmark 2013 review (*Science*, 341:1225942) established that wastewater disposal poses higher earthquake risk than hydraulic fracturing itself. Weingarten et al. (2015, *Science*, 348:1336–1340) demonstrated that high injection **rates**, not merely volumes, drive induced seismicity. McGarr (2014, *JGR Solid Earth*) proposed that cumulative seismic moment scales linearly with injected fluid volume, though this relationship has been exceeded in numerous cases.

### Oklahoma: the definitive modern case study

Oklahoma's transformation from one noticeable earthquake per year to **888 M≥3 events in 2015**—exceeding California's rate—provides the most thoroughly documented case of injection-induced seismicity. Keranen et al. (2014, *Science*, 345:448–451) demonstrated that fluid migration from high-rate disposal wells into the Arbuckle Group was responsible, with earthquakes tracked to 35 km from wells at a triggering threshold of approximately 0.07 MPa. The **2016 Pawnee Mw 5.8 earthquake**, the largest recorded in Oklahoma history, ruptured a previously unknown basement fault and is potentially the largest event ever induced by fluid injection (Yeck et al., 2017, *Geophysical Research Letters*). Hincks et al. (2018) found through Bayesian network analysis that injection depth relative to crystalline basement was the strongest correlate of seismic energy release.

### Groningen: extraction-induced seismicity and field closure

Europe's largest gas field (2,740 bcm recoverable) experienced over **1,700 induced earthquakes**, with the pivotal M3.6 Huizinge event on August 16, 2012, triggering a cascade of production caps that culminated in **complete field closure in October 2023**. Unlike injection-induced seismicity, Groningen's mechanism involves differential compaction from pressure depletion, reducing reservoir pressure and creating stress changes on pre-existing faults. Over 28,000 buildings were damaged. The Dutch government's decision to leave an estimated 450 bcm of recoverable gas in the ground—50% more than total EU gas consumption in 2023—demonstrates how induced seismicity can force the abandonment of enormous economic resources.

### Pohang and Basel: enhanced geothermal disasters

The **Mw 5.4 Pohang earthquake** (November 15, 2017) in South Korea, the most damaging earthquake there since instrumental observation began, was definitively linked to EGS fluid injection by a Korean Government Commission in 2019 (Kim et al., 2018, *Science*, 360:1007–1009). Despite a relatively small total injected volume of approximately 12,800 m³, the earthquake far exceeded the M3.5 predicted by volume-based models, demonstrating that induced earthquakes can tap into tectonic strain in "runaway" ruptures (Shapiro et al., 2021, *Nature Communications*). In Basel, Switzerland, EGS injection in 2006 triggered an ML 3.4 earthquake that caused 7–9 million Swiss Francs in damage, leading to project cancellation. Notably, the largest events occurred **after injection stopped**, highlighting the critical challenge of post-injection seismicity.

Hydraulic fracturing itself has produced the **largest globally recorded HF-induced earthquake of M5.7** in the Sichuan Basin, China (2018), while in North America the largest was Mw 4.6 in British Columbia (2015). At the basin scale, 0.1–1% of HF wells are associated with M>3 events.

---

## 3. Kazakhstan's seismic landscape and industrial activity

### Tengiz: subsidence, recurring earthquakes, and data opacity

The Tengiz oil field, discovered in 1979 with **6–9 billion barrels** of recoverable reserves, is operated by TengizChevroil (Chevron 50%, ExxonMobil 25%, KazMunayGas 20%, Lukoil 5%). It produced 27.8 million tonnes in 2024 (31.7% of national output) and is expanding through the **$48.9 billion Future Growth Project** (FGP), which received first oil in January 2025, targeting an additional 260,000 bpd.

Satellite ISBAS DInSAR analysis has documented a dramatic acceleration in ground subsidence: from a maximum rate of **−15.7 mm/year** (ENVISAT, 2004–2009) to **−79.3 mm/year** (Sentinel-1, 2016–2017), forming a well-defined subsidence bowl (Kyrgizbayeva et al., 2015; corroborated by Zhantaev et al., 2012, and Comola et al., 2016). Academician Mouftakh Diarov of Atyrau has warned that since 1993, hydrocarbons have been extracted in growing volumes without adequate water or gas injection to fill voids, causing "a moderate violation of the static state of the subsoil" with falling in situ pressure, changed phase relationships, and altered temperature conditions.

Multiple M4+ earthquakes have occurred near the field: **M4.1** (November 2021, 12 km depth, 23 km from Qaraton), **M4.0** (October 2020, May 2022), and most recently **M4.2** (May 11, 2025, ~10 km depth, 29 km southwest of Karaton village). Critically, TCO operates its own seismic station at Tengiz but **does not share data with the national seismological network**, according to KNDC head Dr. Natalya Mikhailova.

### The 2008 Western Kazakhstan earthquake and Karachaganak

On April 26, 2008, a magnitude **5.1–5.6 earthquake** struck the village of Rybtsekh near Lake Shalkar, damaging 123 homes and destroying 11. Tanatkan Abakanov, Director of the Institute of Seismology, publicly attributed the earthquake to "a technogenic factor," stating it was "possible that it was provoked by the intensive extraction of hydrocarbons at the Karachaganak Field." Notably, seismic monitoring conducted at Karachaganak in 2006–2007 had recorded several earthquakes before the foreign investors closed the monitoring station. The Atyrau region has experienced significant historical seismicity, including two **M6.0 events** in 1978 and 1979 near Shalkar.

### The Gazli precedent in neighboring Uzbekistan

Three earthquakes of Ms≥7.0 struck Gazli, Uzbekistan in 1976–1984 (April 1976 Ms 7.0, May 1976 Ms 7.0, March 1984 Ms 7.3) in a previously nearly aseismic region. It is generally believed these represent induced seismicity from large-scale gas extraction (Simpson & Leith, 1985, *BSSA*), though the connection remains debated. If confirmed, these would constitute the **largest seismic events caused by human activity**. The geological similarity between Gazli and western Kazakhstan's gas fields makes this precedent directly relevant.

### Monitoring infrastructure and critical gaps

Kazakhstan's seismological monitoring is organized across multiple institutions. The **Kazakhstan National Data Center** (KNDC) at the Institute of Geophysical Research operates 5 seismic arrays, 8 three-component stations, and 3 infrasound arrays, primarily established for nuclear test monitoring. Key stations include Makanchi (PS23, primary IMS station for CTBTO) and Borovoye (AS057). The **Kashagan offshore field** has the most modern monitoring: an 11-sensor Güralp borehole network (installed 2013) detecting events down to M0.5–2.5, though data is processed in the UK with restricted access.

The critical gap is in western Kazakhstan's oil-producing regions. Western, central, and northern Kazakhstan historically had almost no seismic stations. After the 2008 earthquake, it was revealed that Karachaganak's monitoring station had been shut down. TCO's private Tengiz station data remains inaccessible to national researchers. KNDC head Mikhailova has repeatedly raised the need for seismic control at Tengiz "but still no solution" has been found.

---

## 4. Available datasets and analytical methodology

### Seismic catalogs for Central Asia

Several key datasets enable research on Kazakhstan seismicity:

- **USGS ComCat**: API-accessible global catalog; Kazakhstan can be queried by bounding box (40–56°N, 46–88°E), though detection threshold is approximately M4+ for the region's interior.
- **EMCA Catalogue** (Earthquake Model Central Asia; Mikhailova et al., 2015; DOI: 10.5880/GFZ.EWS.2015.001): **33,620 earthquakes** across Central Asia from 2000 BC to 2009, in MLH scale (1.5–8.3), CSV format.
- **CASHA Catalog** (Lawrence Livermore National Laboratory, LLNL-TR-828313): Approximately **442,500 events** (1900–2017) with 1.6 million arrivals, PSHA-ready with duplicate removal and magnitude harmonization.
- **HECCA** (Poggi et al., 2024, *NHESS*, 24:2597–2613): The most recent harmonized catalog merging ISC-GEM, EMCA, CASHA, and national data.
- **ISC Bulletin and ISC-GEM Catalogue**: The definitive global record, with 51,093 Central Asian events from 33 contributing agencies.

For ML applications, the **Kaggle LANL Earthquake Prediction** competition dataset (laboratory seismic signals, 4,500+ teams) demonstrated ML achieving R²>0.98 at 1-second horizons. The **UCI Seismic-Bumps dataset** (2,584 records from a Polish coal mine, 19 features, 6.6% positive class) provides a directly analogous induced-seismicity prediction benchmark. Industrial data is available through the **IEA Kazakhstan Energy Profile**, EIA country analysis, and KAZENERGY National Energy Reports, documenting that Kazakhstan's 271 oil fields and 61 gas condensate fields hold over 90% of reserves in 15 major fields.

### Methodological framework for correlation analysis

The proposed analytical approach combines statistical seismology, geophysical modeling, and machine learning in a hybrid framework:

**Statistical detection of induced seismicity** begins with the space-time ETAS model (Ogata, 1998; Zhuang et al., 2002, *JASA*), which decomposes seismicity into background (Poisson) and triggered (self-exciting) components. Spatial-temporal variability in the background rate serves as a "proxy of fluid signal" (Hainzl & Ogata, 2005, *JGR*). The nonstationary ETAS model of Kumazawa and Ogata (2014, *Annals of Applied Statistics*) incorporates change-point analysis for detecting the onset of induced seismicity. **Granger causality testing** can assess whether injection volume or production rate time series causally precede seismicity rate changes, as demonstrated for geophysical time series at Campi Flegrei (2020).

**Geophysical stress modeling** employs Coulomb stress transfer calculations (COULOMB 3.3, USGS) and pore pressure diffusion modeling. Zhai et al. (2019, *PNAS*) demonstrated that pore-pressure diffusion enhanced by poroelastic stresses controls Oklahoma's induced seismicity. **PyLith**, an open-source finite element code recently updated with fully coupled poromechanics (Walker et al., 2023, *GJI*), enables simultaneous modeling of earthquake faulting and poroelasticity.

**Feature engineering** for the ML component should incorporate both operational parameters (injection rate, pressure, cumulative volume) and physics-derived features (modeled pore pressure rate, poroelastic stressing rate, distance to fault, distance to basement). The Oklahoma Random Forest study demonstrated that physics-based features achieve R²=0.75 while operational parameters alone reach only R²=0.2—a finding with critical implications for model design. The key discriminating features between induced and natural earthquakes include:

- **Depth distribution** (induced seismicity is typically shallower)
- **High-frequency energy content** (lower for induced events due to shallow attenuation)
- **P/S amplitude ratios** (altered by pore fluid effects)
- **Temporal correlation** with injection operations versus Omori law decay
- **Spatial clustering** near wells versus along regional fault structures

**Transfer learning** offers a practical path for data-scarce Kazakhstan: pre-training models on Oklahoma's abundant induced seismicity data, then fine-tuning with KNDC and CASHA catalog data for the Tengiz-Karachaganak region, validating against DInSAR deformation observations as ground truth.

---

## 5. Regulatory frameworks reveal Kazakhstan's critical policy gap

International regulatory responses to induced seismicity provide a spectrum of approaches. **Oklahoma's 33 directives** (2015–2024) mandated 40% volume reductions, well plug-backs (cementing lower Arbuckle injection zones), and ad hoc shut-ins, reducing seismicity from approximately 900 M≥3 events in 2015 to roughly 17 by 2022. Skoumal et al. (2024, *The Seismic Record*, 4(4):279) found plug-backs **reduced earthquake rates by a factor of approximately four**. **Alberta's tiered Traffic Light Protocol** sets yellow at ML 2 and red at ML 4 for the Fox Creek area, but imposes more stringent thresholds of ML 1 (yellow) and ML 2.5 (red) near the Brazeau Dam. The **United Kingdom** applies the world's strictest threshold at **ML 0.5** for a red light—a level the industry called "absurd" but which the government maintained, leading to an effective moratorium on hydraulic fracturing since November 2019.

Community impacts are severe and well-documented. In Groningen, 42% of survey respondents were willing to protest against continued extraction, over 28,000 buildings were damaged, and the field was ultimately closed at enormous economic cost (€363 billion in cumulative Dutch treasury revenues foregone). In Oklahoma, property values declined 3–4% statewide, and communities expressed resentment toward preparing for a hazard they perceived as industrially caused and therefore not their responsibility.

**Kazakhstan has no specific induced seismicity regulatory framework** comparable to any of these international systems. Its Environmental Code (No. 400-VI, 2021) requires environmental impact assessments and mandates geodynamic monitoring at oil and gas fields in the Caspian region, but establishes no traffic light protocols, no magnitude-based operational thresholds, and no mandatory data-sharing between operators and national seismological networks. This gap is particularly consequential given that over **7 million Kazakhstanis** live in seismically prone regions and more than 50% of industrial potential is concentrated there. The $5.1 billion fine levied on the NCOC consortium in 2023 for environmental violations at Kashagan demonstrates regulatory capacity for enforcement but also highlights the reactive rather than preventive approach to industrial risk management.

The opacity of seismic data from operators compounds the regulatory deficit. TCO's refusal to share seismic monitoring data with national authorities, Karachaganak's closure of its monitoring station before the 2008 earthquake, and the processing of Kashagan's Güralp network data in the UK rather than domestically all undermine independent scientific assessment. As early as 1996, Kazakhstan's government raised the question of possible technogenic earthquakes from intensive oil and gas development, including a special letter by regional governors of five oblasts, yet three decades later the monitoring infrastructure remains inadequate.

---

## 6. Toward an AI-enabled framework for Kazakhstan

An integrated approach to induced seismicity prediction in Kazakhstan would combine the analytical components described above into a deployable system. The proposed architecture has three tiers: (1) enhanced monitoring through mandatory operator data-sharing and densification of the KNDC network in western Kazakhstan; (2) physics-informed ML models trained via transfer learning from Oklahoma/Alberta data and fine-tuned on local observations; and (3) an adaptive traffic light protocol calibrated to Kazakhstan's specific geological and industrial context.

The AI component should leverage the hybrid modeling approach that has proven most effective internationally—feeding ETAS-derived background rates and geophysical stress model outputs as features into ensemble ML models (Random Forest, gradient boosting) rather than relying on pure deep learning. **Explainability is essential** for regulatory adoption: SHAP analysis and permutation importance, as demonstrated by Hill (2024, *GRL*) at Paradox Valley, provide physically interpretable feature rankings that can inform policy decisions. Real-time deployment would require edge computing at field stations, building on the IoT-integrated earthquake detection frameworks demonstrated in recent transformer-based systems (TFEQ, 2024, *Scientific Reports*).

The ethical dimension cannot be overlooked. Communities near Karachaganak have reported health crises including mass fainting episodes among children, while residents near Kashagan described their air as "poisoned" during 2024 public hearings. AI-based monitoring systems must be designed with equity in mind—ensuring that early warnings and risk information reach frontline communities, not only operator control rooms. The digital divide in rural western Kazakhstan, where most oil production occurs, represents a practical barrier that the system design must address.

---

## Conclusion

Three converging findings define the research frontier explored in this paper. First, **hybrid physics-ML models** that integrate geophysical stress calculations with machine learning classifiers represent the most promising approach to induced seismicity prediction, outperforming both pure statistical and pure deep learning methods. The Oklahoma experience demonstrates that physics-derived features (pore pressure rate, poroelastic stressing rate) are dramatically more predictive than raw operational parameters, achieving R²=0.75 versus R²=0.2. Second, **Kazakhstan's circumstantial evidence for industrial-induced seismicity is substantial and growing**—five-fold acceleration in Tengiz subsidence, recurring M4+ earthquakes in oil-producing regions, the Institute of Seismology director's direct attribution of the 2008 earthquake to Karachaganak operations, and the Gazli precedent 200 km across the Uzbek border. Third, **the regulatory and monitoring gap is the most actionable finding**: Kazakhstan lacks any induced-seismicity-specific regulations, operators withhold seismic data from national authorities, and monitoring station coverage in western oil-producing regions remains critically insufficient.

The path forward requires simultaneous action on three fronts: mandatory seismic data transparency from operators, densification of the monitoring network guided by the EMCA/CASHA/HECCA catalogs, and development of an AI-enabled adaptive traffic light system calibrated to Kazakhstan's geological conditions and industrial scale. International precedent—from Oklahoma's 33 regulatory directives to the Netherlands' ultimate decision to close Europe's largest gas field—demonstrates that the costs of inaction far exceed the costs of prevention.