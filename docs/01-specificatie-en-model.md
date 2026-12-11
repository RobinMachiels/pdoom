# p-doom.be: Functionele Specificatie & Wiskundig Risicomodel (v1.0)

## 1. Visie, positionering en transparantie

**p-doom.be** is een Vlaamse, openbaar controleerbare risico-index en educatieve aftelklok rond de maatschappelijke impact van geavanceerde AI-systemen. Het project is een initiatief van de cursisten van de opleiding **"Full stack & AI automation developer"** van **SyntraPXL**. De site brengt twee benaderingen samen tot één sluitend geheel:

1. **Een dagelijks nieuwsgedreven en geclusterd observatorium** (het redactionele platform en de kritische review uit `Whiteboard.png`), dat wereldwijd AI-nieuws, beleidsdocumenten, preprints en lab-blogs verwerkt over 9 afgebakende thema's.
2. **Een wiskundig sluitend Competing-Risks Countdown Model** (uit `pdoom_pzoo_diagram.png` en `4situaties.jpeg`), waarin vier elkaar uitsluitende toekomstscenario's altijd optellen tot exact `100.0%` en rechtstreeks vertalen naar een live aftelklok (`T50`) en een 3-traps governance-stoplicht.

### Duidelijke disclaimer voor bezoekers
Op elke pagina van `p-doom.be` staat expliciet:
- De index meet hoe **gebeurtenissen in het nieuws en bevestigde mijlpalen** de risicoverdeling verschuiven ten opzichte van een transparante startwaarde (baseline).
- Het is een **gekalibreerde nieuws- en risico-indicator**, geen orakel en geen absolute voorspelling van de werkelijkheid.
- Alle formules, brongewichten, promptversies en onderliggende LLM-beoordelingen zijn openbaar inspecteerbaar op `/methode`.

### Wetenschappelijke en conceptuele bronnen
- **AI Futures Project / AI 2027 (april 2025)**, Daniel Kokotajlo, Eli Lifland, Thomas Larsen, Romeo Dean &amp; Scott Alexander (`https://ai-2027.com`) - onderbouwt de **10-jaarshorizon (`H = 10 jaar`, 2026 - 2036)** en de twee concurrerende splitsingen bij een snelle intelligentie-explosie (*Race Ending* vs. *Slowdown Ending*).
- **Krystal Jackson, Deepika Raman, Jakub Kryś et al. (2026)**, *Open Problems in AI Risk Modeling: Insights from a Workshop on the Technical Foundations of AI Risk Modeling*, `arXiv:2609.03178` (`cs.CY`) - basis voor het causale risicomodel, de overstap naar een kwantitatief concurrerende-risico's raamwerk en de governance-drempels.
- **Vie McCoy (december 2026)**, voormalig OpenAI-onderzoeker - publieke introductie van `p(zoo)` (blijvende menselijke machteloosheid onder welwillende AI) naast `p(doom)` (catastrofale uitsterving), en het pleidooi om menselijk toezicht en co-evolutie centraal te zetten.

---

## 2. De 4 eindscenario's op horizon H = 10 jaar (AI-2027 venster)

Geïnspireerd door de korte doorlooptijden uit `ai-2027.com` evalueert het model de kansverdeling op een spannende tijdshorizon van **`H = 10 jaar`** (`2026` tot `2036`). De vier scenario's zijn onderling uitsluitend en sommen via de Kolmogorov-eis altijd exact op tot **`100.0%`**.

| # | Scenario | Korte omschrijving | Baseline (z = 0) | 90% Beta-BI | Aandeel in verlies | SyntraPXL Kleurcode |
|---|---|---|---|---|---|---|
| 1 | **Menselijke Regie (*Slowdown*)** | Ideale uitkomst. Omvat zowel "geen ASI binnen 10 jaar" als een succesvolle *Slowdown* / uitgelijnde AI onder duurzaam menselijk toezicht. | `35.0%` | `24% - 46%` | n.v.t. (overleving) | Groen (`#009B48`) |
| 2 | **`p(zoo)` - De Gouden Kooi** | Verzorgde machteloosheid (*Gradual Disempowerment* onder welwillende AI). De mensheid overleeft in comfort en zonder oorlog of verplicht werk, maar heeft alle beslissingsmacht uit handen gegeven. | `22.0%` | `12% - 32%` | `33.85%` (`22/65`) | Amber (`#FBBA00`) |
| 3 | **De Mierenhoop** | Totale onverschilligheid. Geavanceerde AI negeert de mensheid en benut aarde en ruimte voor eigen doelen; mensen overleven in de marges zonder zeggenschap. | `18.0%` | `9% - 27%` | `27.69%` (`18/65`) | Antraciet (`#4E5460`) |
| 4 | **`p(doom)` - Uitsterving (*Race*)** | Totale catastrofe. Het systeem ziet de mensheid als obstakel of grondstoffenconcurrent (zoals het *AI-2027 Race Ending*), met een onomkeerbare existentiële crash als gevolg. | `25.0%` | `15% - 35%` | `38.46%` (`25/65`) | Signaalrood (`#FF3521`) |

> **Baseline-check:** `35.0% + 22.0% + 18.0% + 25.0% = 100.0%`. Het totale verlies van menselijke regie binnen 10 jaar is `65.0%`, wat een urgente en spannende aftelklok van `6.6 jaar` (`ca. 2033`) oplevert.

---

## 3. De 9 thema's en 4 dimensieloze drivers

### 3.1 Van nieuws naar 4 drivers
In het oorspronkelijke whiteboard werd elk artikel rechtstreeks aan `p-doom` of `p-zoo` gekoppeld. In het verenigde model beoordeelt de LLM elke geclusterde gebeurtenis op **4 onafhankelijke drivers**, overeenkomstig de 3+1 structuur van het Competing-Risks diagram:

1. **`gov` (Governance-rem, `z_gov`)**: audits, bindende regelgeving, interpretabiliteit, alignment-doorbraken en noodrem-mechanismen. Een positieve `gov`-score **verlaagt alle drie de verlieshazards**. Een negatieve `gov`-score (bv. afschaffing van veiligheidseisen) versnelt alle risico's.
2. **`zoo` (Kooi-druk, `z_zoo`)**: autonome beslissingsovername door AI in overheid en maatschappij, emotionele afhankelijkheid via AI-companions, intellectuele gemakzucht en vrijwillige machtsoverdracht. Verhoogt `p(zoo)`.
3. **`mier` (Onverschilligheidsdruk, `z_mier`)**: grootschalige autonome AI-ecosystemen, ongecontroleerde self-improvement (`RSI`), instrumentele convergentie en economische verdringing zonder mensgerichte doelen. Verhoogt `De Mierenhoop`.
4. **`doom` (Crash-druk, `z_doom`)**: mislukte veiligheidstests, scheming, cyberwapens, CBRN-uplift, compute-races zonder evaluatie en ernstige AI-incidenten. Verhoogt `p(doom)`.

### 3.2 De 9 vaste thema's
Elke gebeurtenis krijgt tijdens de filtering en clustering **precies één hoofdthema** toegewezen (zodat één bericht niet dubbel of driedubbel wordt geteld). De lijst breidt de 8 oorspronkelijke thema's uit met thema #9 (*Capabilities & compute*), zoals gevraagd in kritische review #9:

| # | Slug | Naam (NL) | Typische onderwerpen & signalen | Primaire drivers |
|---|---|---|---|---|
| 1 | `rsi` | Recursieve Zelfverbetering (RSI) | Automated AI research, AI die eigen architectuur of trainingsdata verbetert | `mier`, `doom`, `zoo` |
| 2 | `capabilities` | Capabilities & Compute *(nieuw)* | Nieuwe frontiermodellen, doorbraken op benchmarks, megaclusters en rekenkracht | `mier`, `zoo`, `doom` |
| 3 | `misalignment` | Misalignment & Scheming | Deceptive alignment, reward hacking, eval-sabotage, liegende agents | `doom`, `zoo`, `mier` |
| 4 | `instrumental` | Doel Heiligt de Middelen | Power-seeking AI, instrumentele convergentie, omzeilen van stopknoppen | `doom`, `mier` |
| 5 | `cybersecurity` | Cybersecurity & Gewichtendiefstal | Autonome zero-day exploits, gestolen modelgewichten, kritieke infrastructuur | `doom` |
| 6 | `takeover` | Machtsovername & Afhankelijkheid | AI in overheidsbeslissingen, militaire regie, economische uitholling, companions | `zoo`, `mier` |
| 7 | `lab_race` | AI-labs Competitie | Veiligheidsteams die opstappen, geschrapte evals door race-druk, open-weight lekken | `doom`, `gov` (negatief) |
| 8 | `policies` | Beleid, Audits & Governance | EU AI Act handhaving, internationale verdragen, compute governance, AISI-audits | `gov`, `zoo` |
| 9 | `cbrn` | Biologische & Militaire Wapens | CBRN-uplift evaluaties, autonome wapensystemen, lab-synthese via AI | `doom` |

---

## 4. Twee-lagen inputmodel & nieuws-pipeline

### 4.1 Laag 1: Blijvende mijlpalen (structurele verschuivingen)
Nieuwsartikelen vervagen na enkele weken. Een historisch kantelpunt (zoals de invoering van bindende compute-drempels of het behalen van autonome R&D) mag niet zomaar na 90 dagen verdwijnen. Daarom bestaat **Laag 1** uit redactioneel bevestigde **Mijlpalen**:
- Elk mijlpaal-record draagt een blijvende, begrensde z-bijdrage per driver (`d_gov`, `d_zoo`, `d_mier`, `d_doom`, typisch tussen `-0.50` en `+0.50`).
- Ze kunnen in de tijd worden toegevoegd of bijgesteld (bv. wanneer een nieuwe wet later weer wordt ingetrokken), en worden als ankerpunten weergegeven op de tijdslijn (`/verloop`).

### 4.2 Laag 2: Dagelijkse nieuws-pipeline (5 stappen)
1. **Ophalen (één brede pool)**: Elke nacht haalt de pipeline berichten op uit één gezamenlijke bronnenpool (RSS-feeds, arXiv `cs.AI`/`cs.CY`, officiële beleidsregisters, nieuwsbrieven zoals CAIS, Zvi Mowshowitz, Transformer, Import AI, GovAI/Epoch AI, en officiële blogs van Anthropic/OpenAI/DeepMind).
2. **Opschonen & normaliseren**: Canonicalisatie van URL's (verwijderen van UTM-parameters), taalherkenning, samenvatting extraheren en berekenen van een semantische embedding-vector. Exacte URL-duplicaten worden meteen verwijderd.
3. **Filteren & hoofdthema kiezen**: Een snel, goedkoop LLM-model (of classifier) filtert ruis (product-PR, gadgetnieuws, financiële kwartaalcijfers zonder AI-risicorelevantie) weg en wijst aan elk relevant artikel **exact één hoofdthema** uit de 9 thema's toe.
4. **Clusteren tot gebeurtenissen (Event Clustering)**: Artikelen binnen een tijdsvenster van 72 uur met hetzelfde hoofdthema en een hoge embedding-cosinesimilariteit (`>= 0.82`) worden samengevoegd tot één **Gebeurtenis (Event)**. Een productrelease waar 40 nieuwsites over schrijven, telt daardoor als **1 gebeurtenis**, gewogen naar de sterkste bron in het cluster.
5. **LLM-beoordeling (3 runs, mediaan)**: Het hoofdmodel beoordeelt elke nieuwe of sterk uitgebreide gebeurtenis **3 keer onafhankelijk** met een vaste promptversie en strikt JSON-schema.

### 4.3 Vaste bronweging
In plaats van zelfgerapporteerde betrouwbaarheid hanteert `p-doom.be` een vaste bronweging per categorie:

| Broncategorie (`source_tier`) | Voorbeelden | Vast gewicht (`w_src`) |
|---|---|---|
| `official` | EU AI Act publicaties, UK AISI, NIST, Federal Register, VN-rapporten | `1.0` |
| `paper` | arXiv preprints, peer-reviewed papers, Epoch AI / GovAI onderzoek | `0.9` |
| `quality_press` | Financial Times, De Tijd, De Standaard, Knack, Reuters, MIT Tech Review | `0.8` |
| `blog_newsletter` | CAIS, Zvi Mowshowitz, Import AI, Transformer, officiële lab-blogs | `0.5` |
| `social` | Geverifieerde onderzoekersposts, publieke verklaringen op sociale media | `0.2` |

Het brongewicht van een geclusterde gebeurtenis is het **maximum** van de brongewichten van de artikelen in dat cluster (eventueel met een kleine bevestigingsbonus van `+0.05` bij >= 3 onafhankelijke kwaliteitsbronnen, geplafonneerd op `1.0`).

### 4.4 LLM-scores en betrouwbaarheid (3-run mediaan)
Voor elke run `r in {1, 2, 3}` geeft de LLM 4 gehele scores in `{-2, -1, 0, +1, +2}`:
- `gov_score`: `-2` (afbraak toezicht/audits) tot `+2` (sterke governance-rem of veiligheidsdoorbraak)
- `zoo_score`: `-2` (sterkere menselijke regie) tot `+2` (sterke verschuiving naar passieve afhankelijkheid)
- `mier_score`: `-2` tot `+2` (verschuiving naar onverschillige autonome AI-systemen)
- `doom_score`: `-2` (sterke risicoverlaging) tot `+2` (ernstig catastrofaal/veiligheidsrisico)

De definitieve gebeurtenisscore per driver `s_d` is de **mediaan** van de 3 runs. De zekerheid (`confidence`) wordt objectief berekend uit de overeenstemming van de 3 runs (gemiddeld over de relevante drivers):
- Alle 3 runs exact gelijk op een driver: `1.00`
- 2 van de 3 runs gelijk en max afwijking 1: `0.67`
- Sterke spreiding tussen de 3 runs: `0.33`

---

## 5. Wiskundige specificatie: van gebeurtenissen naar kansen en T50

### 5.1 Van gebeurtenis-impact naar genormaliseerde driver-z-scores
Om ervoor te zorgen dat stijgend AI-nieuwsvolume de risico's niet automatisch elk jaar opdrijft (review #3), meten we per driver `d in {gov, zoo, mier, doom}` de **relatieve intensiteit** ten opzichte van het normale jaarvolume.

Voor elke gebeurtenis `e` op tijdstip `t_e <= t` met maximale ouderdom 90 dagen:
- Verouderingsfactor (halfwaardetijd `30 dagen`):
  `decay(t, t_e) = 0.5 ^ ((t - t_e) / 30)`
- Ruwe gebeurtenisbijdrage voor driver `d`:
  `impact_{e,d} = s_{e,d} * confidence_e * w_{src,e}`

De gewogen dagelijkse of rollende 90-daagse som voor driver `d` op dag `t` is:
`R_d(t) = sum_{e in [t-90d, t]} impact_{e,d} * decay(t, t_e)`

Daarnaast berekenen we het rollende 365-daagse gemiddelde `mu_d(t)` en de standaardafwijking `sigma_d(t)` van `R_d` over de afgelopen 365 dagen, met een minimale vloer `sigma_min = 1.5` (zodat een heel rustige periode geen extreme z-scores veroorzaakt wanneer er één nieuwsbericht binnenkomt):
- Nieuwsgedreven z-score:
  `z_{news,d}(t) = clamp((R_d(t) - mu_d(t)) / max(sigma_d(t), sigma_min), -3.0, +3.0)`
- Totale driver-score inclusief Laag 1 (blijvende mijlpalen `M_d(t)`):
  `z_{total,d}(t) = clamp(z_{news,d}(t) + M_d(t), -3.5, +3.5)`

*(Opmerking: bij een lege nieuwsstroom of exact gemiddeld nieuwsjaar geldt `z_{news,d} = 0`.)*

### 5.2 Cox Competing-Risks Engine
De baseline overlevingskans (Menselijke Regie behouden) op horizon `H = 10 jaar` is `P_0(regie) = 0.35`. Daaruit volgt de totale baseline hazard-rate `Lambda_0`:
- `Lambda_0 = -ln(0.35) / 10 = 0.1049822 / jaar` (afgerond `0.1050 / jaar`)

De drie concurrerende verlieshazards splitsen `Lambda_0` op volgens hun baseline-aandelen (`22 : 18 : 25` op som `65`):
- `lambda_{0,zoo}  = Lambda_0 * (22 / 65) = 0.0355324 / jaar` (`33.85%`)
- `lambda_{0,mier} = Lambda_0 * (18 / 65) = 0.0290720 / jaar` (`27.69%`)
- `lambda_{0,doom} = Lambda_0 * (25 / 65) = 0.0403778 / jaar` (`38.46%`)

Op dag `t` passen de 4 dimensieloze z-scores deze hazards exponentieel aan (met startkalibratie `beta_k = 0.25` en governance-rem `beta_g = 0.20`):
- `lambda_k(t) = lambda_{0,k} * exp(beta_k * z_{total,k}(t) - beta_g * z_{total,gov}(t))` voor `k in {zoo, mier, doom}`
- Totale verliesintensiteit:
  `Lambda(t) = lambda_zoo(t) + lambda_mier(t) + lambda_doom(t)`

### 5.3 Live Aftelklok (`T50` en tijdvenster)
Onder een constante actuele hazard `Lambda(t)` volgt het kantelpunt (`T`) een exponentiële overlevingsverdeling:
- Mediaan kantelpunt:
  `T_50(t) = ln(2) / Lambda(t)`
  *(Baseline: `ln(2) / 0.1049822 = 6.60 jaar`, afgerond `6.6 jaar`, ofwel mediaan jaar `2026 + 6.6 = ca. 2033`)*
- 90%-tijdvenster `[T_05, T_95]`:
  - `T_05(t) = -ln(0.95) / Lambda(t)` *(Baseline: `0.49 jaar`)*
  - `T_95(t) = -ln(0.05) / Lambda(t)` *(Baseline: `28.54 jaar`)*

### 5.4 De 4 kansen op 10 jaar (exact 100.0%)
Met de Cumulative Incidence Function (CIF) van het Cox Competing-Risks model:
- `P(regie, H=10) = exp(-Lambda(t) * 10)`
- `P(k, H=10) = (lambda_k(t) / Lambda(t)) * (1 - exp(-Lambda(t) * 10))` voor `k in {zoo, mier, doom}`

Omdat `(lambda_zoo + lambda_mier + lambda_doom) / Lambda = 1`, geldt wiskundig altijd:
`P(regie) + P(zoo) + P(mier) + P(doom) = 1.0000` (`100.0%`).

### 5.5 Gevoeligheidscontrole (opgelost t.o.v. whiteboard)
In het oorspronkelijke whiteboard duwde één extreem thema `p(doom)` al naar `83%` en alle thema's samen naar bijna `100%`. Met de Cox-kalibratie (`beta_k = 0.25`, `beta_g = 0.20`) reageert de index spannend, strak op het `ai-2027.com`-tijdpad en realistisch:

| Testscenario | `z_gov` | `z_zoo` | `z_mier` | `z_doom` | Regie | `p(zoo)` | Mierenhoop | `p(doom)` | `T50` |
|---|---|---|---|---|---|---|---|---|---|
| **Baseline** | `0` | `0` | `0` | `0` | `35.0%` | `22.0%` | `18.0%` | `25.0%` | `6.6 j` |
| **Actuele nieuwsstand** | `+0.2` | `+0.5` | `+0.1` | `+0.4` | `33.2%` | `23.4%` | `17.4%` | `26.0%` | `6.3 j` |
| **AI-2027 Race Ending** | `0` | `0` | `0` | `+3` | `22.3%` | `18.4%` | `15.1%` | `44.3%` | `4.6 j` |
| **Fikse kooi-piek** | `0` | `+3` | `0` | `0` | `23.5%` | `39.8%` | `15.4%` | `21.3%` | `4.8 j` |
| **Alle risico's hoog** | `0` | `+3` | `+3` | `+3` | `10.8%` | `30.2%` | `24.7%` | `34.3%` | `3.1 j` |
| **AI-2027 Slowdown Ending** | `+3` | `-2` | `-2` | `-2` | `70.5%` | `10.0%` | `8.2%` | `11.3%` | `19.8 j` |

---

## 6. Adaptieve 3-traps Governance-drempel (5-jaars AI-2027 venster)

Het stoplicht wordt berekend op de **5-jaars incidentiekansen** (`H_5 = 5 jaar`, het kritieke `ai-2027.com` beslisvenster 2026 - 2031) en op de mediaan **`T_50`**:
- `P_5j(k) = (lambda_k(t) / Lambda(t)) * (1 - exp(-Lambda(t) * 5))`

| Niveau | Voorwaarde | Betekenis op p-doom.be |
|---|---|---|
| **ROOD - Noodrem / Pauze** | `P_5j(doom) >= 20.0%` of `T_50 < 5.0 jaar` | Kritiek risicovenster: onmiddellijke moratorium- en pauzedrempel |
| **ORANJE - Audit-plicht** | Niet Rood, én (`P_5j(doom) >= 10.0%` of `P_5j(zoo) >= 12.0%`) | Verplichte onafhankelijke audits en nalevingstoezicht vereist |
| **GROEN - Waakzaam** | `P_5j(doom) < 10.0%` én `P_5j(zoo) < 12.0%` én `T_50 >= 5.0 jaar` | Risico binnen voorlopig beheersbare bandbreedte |

> **Belangrijke constatering bij de baseline:** bij `z = 0` is `P_5j(doom) = 15.7%` (`>= 10.0%`) en `P_5j(zoo) = 13.8%` (`>= 12.0%`), met `T_50 = 6.6 jaar`. Het model start vandaag dus scherp in **ORANJE (Audit-plicht)**, op slechts enkele procentpunten van de rode noodremdrempel (`20.0%` of `< 5.0 jaar`).

---

## 7. Live Bayes-update via JA / NEE publieksstemming (homepage & QR)

Het publieksstemmen staat prominent in beeld op de homepage (`/`) én op de mobiele QR-stempagina (`/stem` en `/stem/{groep}`), rond één directe, begrijpelijke kernvraag:

> **"Wordt AI het einde van de mensheid?"** (`p(doom)` binnen 10 jaar)
> - **`JA`**: ik verwacht een catastrofale afloop (`p(doom)`).
> - **`NEE`**: de mensheid overleeft.

Om nul frictie te houden is de stem na één klik op `JA` of `NEE` meteen geregistreerd. Wie op `NEE` klikt, krijgt daarnaast vrijblijvend een optionele vervolgkeuze te zien (*"Hoe zie je die overleving? Menselijke Regie · De Gouden Kooi (p-zoo) · De Mierenhoop - overslaan mag"*).

### Wiskundige koppeling (Beta-Binomial + conditionele Dirichlet)
Via een Bayes-update met prior-gewicht **`N_0 = 50`** (standaard) combineert de site het nieuwsmodel `P_model(k)` met het totaal aantal `JA`-stemmen (`n_ja`), `NEE`-stemmen (`n_nee`, `n_tot = n_ja + n_nee`) en optionele verdiepingskeuzes (`m_regie`, `m_zoo`, `m_mier`):

1. **Directe update van `p(doom)`**:
   - `P_post(doom) = (N_0 * P_model(doom) + n_ja) / (N_0 + n_tot)`
   - `P_post(niet_doom) = 1 - P_post(doom)`
2. **Conditionele verdeling over de 3 overlevingsscenario's (`k in {regie, zoo, mier}`)**:
   - `M_0 = N_0 * (1 - P_model(doom))`
   - `m_tot = m_regie + m_zoo + m_mier`
   - `P_post(k) = P_post(niet_doom) * (N_0 * P_model(k) + m_k) / (M_0 + m_tot)`
   - *(Als niemand de optionele verdieping kiest (`m_tot = 0`), worden de drie overlevingskansen proportioneel herschaald zodat de onderlinge verhouding uit het nieuwsmodel exact behouden blijft.)*
3. **Kolmogorov-check & publieke aftelklok**:
   - `P_post(regie) + P_post(zoo) + P_post(mier) + P_post(doom) = 1.0000` (`100.0%`).
   - Bij `n_ja = n_nee = 0` geldt exact `P_post === P_model`.
   - `Lambda_post = -ln(max(P_post(regie), 0.001)) / 10`
   - `T_50,post = ln(2) / Lambda_post`
4. **Exact 90% geloofwaardigheidsinterval (Beta-BI)**:
   - Voor `p(doom)`: 5e en 95e percentiel van `Beta(N_0 * P_model(doom) + n_ja, N_0 * (1 - P_model(doom)) + n_nee)`.
   - Voor de drie overlevingsscenario's: overeenkomstige effectieve alpha-massa `alpha_eff,k = (N_0 + n_tot) * P_post(k)` tegen `alpha_eff,tot = N_0 + n_tot`.

Op de homepage toont een prominente **Publieksbarometer (JA / NEE)** rechtstreeks het publiekspercentage naast het nieuwsmodel, en bovenaan blijft de toggle **`Nieuwsmodel`** vs. **`+ Publieksstemmen`** de hoofdklok en 4-scenario verdeling schakelen.

---

## 8. Oplossing van alle 12 kritische review-punten (Whiteboard sectie 8)

| Review-punt | Oorspronkelijk probleem | Definitieve oplossing in p-doom.be v1 |
|---|---|---|
| **1. Veel te gevoelig** | Logit-gewicht `1.0` duwde één thema al naar `83%` | Cox-helling `beta_k = 0.25`, `beta_g = 0.20` + genormaliseerde z-scores (`[-3, +3]`) |
| **2. Samen boven 100%** | Losse berekeningen voor `p-doom` en `p-zoo` braken de 100%-balk | Competing-Risks CIF op 4 scenario's: som is wiskundig altijd `100.0%` |
| **3. Meer nieuws = meer risico** | Som groeide mee met toenemend AI-nieuwsvolume | Rollende 365-daagse z-score normalisatie met `sigma_min` vloer |
| **4. Jaartal telt dubbel** | Aparte temposcore naast index zonder echte tijdsas | `T_50 = ln(2) / Lambda(t)` rolt direct uit de hazard-rate op 25 jaar |
| **5. Alles vervaagt** | Na rustige maand zakte alles terug naar startwaarde | Twee lagen: Laag 1 blijvende mijlpalen + Laag 2 nieuws met 30d-halfwaardetijd |
| **6. Eén gebeurtenis telt vaak** | 40 artikelen over één release of 3 thema's telden meervoudig | Embedding-clustering (72u) tot gebeurtenissen + max 1 hoofdthema per gebeurtenis |
| **7. P-zoo-feed botst** | Aparte feeds leverden opinie en dubbels t.o.v. hoofdscore | Eén gezamenlijke artikelpool; elke gebeurtenis krijgt alle 4 driver-scores |
| **8. Markten zijn geen nieuws** | Metaculus/Polymarket door een LLM laten scoren is circulair | Markten (Metaculus, Polymarket) dienen als extern ijkpunt op `/methode` |
| **9. Capabilities ontbreken** | Modellen en compute hadden geen eigen thema | 9e thema `capabilities` (*Capabilities & Compute*) toegevoegd |
| **10. Zekerheid/bronweging vaag** | LLM schat eigen zekerheid slecht in; bronweging ontbrak | Vaste bronweging (`1.0` t/m `0.2`) + zekerheid uit overeenstemming van 3 LLM-runs |
| **11. Zoektermen sturen uitkomst** | Populaire zoektermen gaven thema's automatisch meer gewicht | Brede AI-inname + filtermodel kiest hoofdthema; normalisatie op nieuwsvolume |
| **12. IJkset te klein** | 50 artikelen op 8 thema's was te klein voor validatie | 180-artikel ijkset (20 per thema), dubbel menselijk gescoord + `pdoom:calibrate` |

---

## 9. Historische backfill (2023 - 2026) & IJkset-protocol

1. **Historische tijdslijn vanaf 2023-01-01**:
   - **Ankerlaag (Mijlpalen 2023-2026)**: een gecureerde reeks van ca. 20 sleutelmijlpalen (o.a. GPT-4 & FLI-pauzebrief maart 2023, oprichting UK AISI november 2023, EU AI Act goedkeuring 2024, introductie van frontier reasoning/agentic modellen en eerste publieke scheming-evals in 2025, tot de `p(zoo)`-discussie rond Vie McCoy in december 2026).
   - **Archief-backfill**: via `pdoom:backfill --from=2023-01-01` worden historische arXiv-abstracts, RSS/Substack-archieven (Zvi, Import AI, CAIS) en officiële beleidsberichten per dag ingelezen, geclusterd en gescoord, zodat `/verloop` vanaf dag 1 een doorlopende 4-jarentijdslijn toont.
2. **IJkset (180 artikelen)**:
   - 20 representatieve gebeurtenissen per thema (= 180 stuks), onafhankelijk gescoord door 2 menselijke beoordelaars (meten van inter-rater agreement / Cohen's kappa).
   - Bij elke wijziging aan het LLM-model of de promptversie draait eerst `php artisan pdoom:calibrate` tegen deze 180 items vooraleer de nieuwe configuratie in productie gaat.
