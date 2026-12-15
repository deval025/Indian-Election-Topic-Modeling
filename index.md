# Comparative Topic Modeling of Indian Elections (2014 vs 2024)

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-NMF%20%2B%20TF--IDF-F7931E?logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-preprocessing-154F5B)
![gensim](https://img.shields.io/badge/gensim-c__v%20coherence-4B8BBE)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)

What did the media talk about before India's two most recent landmark general elections, and how did that change over a decade?

This project builds a hand-collected corpus of **684 news articles** from *The Economic Times* and applies **Non-Negative Matrix Factorization (NMF)** to find the topics that dominated coverage before the 2014 and 2024 Lok Sabha elections. The topics are checked against the BJP and INC election manifestos and the Wikipedia pages for each election.

It was written as a paper for the Text and Multimedia Mining course (TxMM 2024–25) at Radboud University. 📄 **[Read the paper (PDF)](Comparative%20Topic%20Modeling%20of%20Indian%20Elections.pdf)**

---

## Highlights

| | 2014 | 2024 |
|---|---|---|
| Articles | 407 (Feb–Mar 2014) | 277 (Feb–early Apr 2024) |
| Mean article length | 360 words | 482 words |
| Topics selected | 15 | 10 |
| c_v coherence | 0.675 | 0.690 |
| Reconstruction error | 18.63 | 14.68 |

**Main findings**

- **Persistent themes:** economic development, inflation and seat allocation appear in both cycles.
- **New in 2024:** unemployment, farmers' welfare (MSP), the caste census and "defending the Constitution".
- **Controversies drive coverage:** the Telangana split, the Gujarat riots and the Lokpal bill in 2014; electoral bonds, the CAA and the economic white paper in 2024.
- **What the media left out:** manifesto priorities such as women's issues, healthcare and education never surfaced as topics, which points to gaps in media coverage, or in the sample.

---

## Pipeline

```mermaid
flowchart LR
    A[Economic Times archive<br/>manual collection,<br/>every 4 days] --> B[Raw .txt articles]
    B --> C[EDA<br/>lengths, word counts,<br/>stopwords, word clouds]
    C --> D[Preprocessing<br/>contractions, regex cleanup,<br/>stopwords + special words,<br/>lemmatisation]
    D --> E[TF-IDF<br/>5,000 features]
    E --> F[NMF<br/>k = 5..29]
    F --> G[Model selection<br/>c_v coherence +<br/>reconstruction error]
    G --> H[Topics<br/>top 10 terms each]
    H --> I[Validation<br/>BJP and INC manifestos,<br/>Wikipedia]
```

1. **Data collection.** Automated scraping with BeautifulSoup and newspaper3k returned truncated articles (cut off at "Read more at: …"), so every article was collected by hand from the archive at four-day intervals to cover the whole campaign without duplicates.
2. **Exploratory analysis.** Document length, special-character counts, raw word frequencies, stopword counts and word clouds. The most frequent content words were politician and party names.
3. **Preprocessing.** Expand contractions, strip non-letters and single characters, lowercase, tokenise, remove NLTK stopwords plus a hand-tuned **special words** list, then lemmatise with WordNet.
4. **Vectorisation.** TF-IDF with a 5,000-term vocabulary.
5. **Topic modeling.** NMF (`random_state=42`) for every k from 5 to 29. The number of topics is chosen with gensim's c_v coherence, alongside the reconstruction error ‖V − WH‖.
6. **Validation.** Each topic is named by comparing its top terms with the BJP and INC manifestos and the Wikipedia article for that election.

### The key challenge: names drowned out issues

The first NMF runs gave topics like "modi, bjp, gujarat" and "rahul, gandhi, congress". They showed who was in the news, not what was discussed. Removing politician and party names as **special words** moved the topics onto issues (corruption, inflation, electoral bonds). Removing too many proper nouns made the topics worse, though, so the list was tuned by hand over many iterations for each year.

---

## Results

### 2014: 15 topics

| Topic | Top terms |
|---|---|
| Seat allocation | seat, candidate, sabha, lok, election, poll, varanasi, leader, campaign, ticket |
| Economy (interim budget) | budget, interim, government, economy, finance, raja, fiscal, certain, going, election |
| Telangana issue | telangana, seemandhra, andhra, region, state, tdp, reddy, pradesh, mp, jagan |
| Jan Lokpal bill | lokpal, swaraj, jurist, panel, rao, appointment, opposition, selection, sushma, member |
| Gujarat development questions | gujarat, state, people, development, minister, riot, country, rally, chief, prime |
| Inflation and economic growth | manifesto, growth, cent, sector, india, policy, economic, tax, inflation, job |
| Kejriwal's remarks on jailing journalists | medium, remark, electronic, jail, leader, social, crush, sold, comment, journalist |
| Party politics and alliances | alliance, tamil, nadu, party, ally, seat, poll, chennai, pmk, touch |
| Special category status (Seemandhra, Bihar) | bihar, special, status, category, bandh, state, betrayal, jdyou, seemandhra, demand |
| Accusations | rss, patel, sardar, mahatma, assassination, gandhi, gandhiji, secretary, ec, killed |
| Corruption | corrupt, corruption, list, assam, politics, politician, minister, gogoi, allegation, chief |
| Black money | hard, money, black, fm, working, upas, paralysis, pension, policy, chidambarams |
| Third front and party switching | party, patnaik, left, formation, jdyou, noncongress, nonbjp, alternative, odisha, bjd |
| Jan Lokpal bill (Delhi assembly) | binny, government, jan, support, lokpal, delhi, assembly, power, mlas, mla |
| Ashok Chavan issue | cbi, director, statement, mastered, art, independent, sinha, manipulation, chavan, pliability |

### 2024: 10 topics

| Topic | Top terms |
|---|---|
| Seat allocation | congress, karnataka, seat, bjp, party, chhindwara, sabha, candidate, mp, lok |
| Electoral bonds | bond, electoral, crore, donor, donation, company, court, profit, donated, sbi |
| CAA | caa, citizenship, bengal, matua, rule, amendment, bangladesh, tmc, act, law |
| Defending the Constitution | constitution, rally, democracy, minister, india, country, opposition, prime, people, leader |
| Katchatheevu island | dmk, tamil, nadu, katchatheevu, lanka, aiadmk, sri, stalin, island, minister |
| Delhi and Punjab (AAP) | delhi, aap, punjab, candidate, swaraj, lok, sabha, mann, seat, aam |
| Caste census and guarantees | manifesto, nyay, congress, guarantee, yatra, caste, party, promise, census, promised |
| White paper and the economy | paper, upa, white, sitharaman, government, economy, economic, crisis, finance, budget |
| Party SWOT analyses | party, bjp, state, strength, poll, weakness, seat, opportunity, threat, assembly |
| Inflation, farmers and youth unemployment | farmer, government, msp, price, post, support, border, youth, life, bharat |

### Choosing the number of topics

| | 2014 | 2024 |
|---|---|---|
| Coherence | ![Coherence 2014](images/coherence_2014.png) | ![Coherence 2024](images/coherence_2024.png) |
| Reconstruction error | ![Reconstruction error 2014](images/reconstruction_error_2014.png) | ![Reconstruction error 2024](images/reconstruction_error_2024.png) |

For 2014 coherence peaks at **k = 15**. For 2024, k = 6 and k = 10 score almost the same (0.691 vs 0.690), and **k = 10** was chosen because it keeps distinct issues such as electoral bonds and the CAA apart. Reconstruction error drops steadily as k grows, so it served as a sanity check rather than the selection criterion.

<details>
<summary><b>Word clouds of the cleaned corpora</b></summary>

**2014**

![Word cloud 2014](images/wordcloud_2014.png)

**2024**

![Word cloud 2024](images/wordcloud_2024.png)

</details>

---

## Dataset

| Folder | Articles | Period | Source |
|---|---|---|---|
| [`Data/2014 Data/`](Data/2014%20Data) | 407 | February–March 2014 | The Economic Times archive |
| [`Data/2024 Data/`](Data/2024%20Data) | 277 | February–early April 2024 | The Economic Times archive |

Each article is a plain `.txt` file, with the headline on the first line followed by the body text. The articles are copyrighted by The Economic Times and are included for academic, non-commercial research only.

---

## Run it yourself

The notebooks were written in Google Colab (Python 3.10).

```bash
git clone https://github.com/deval025/Indian-Election-Topic-Modeling.git
cd Indian-Election-Topic-Modeling
pip install jupyterlab pandas scikit-learn nltk gensim contractions wordcloud matplotlib
jupyter lab
```

Before running, point `data_directory` in the second code cell at the local data folder. The notebooks were run on Colab, where the path was `/content/Data 2014`:

```python
data_directory = "Data/2014 Data"   # in 2014.ipynb
data_directory = "Data/2024 Data"   # in 2024.ipynb
```

The NLTK resources (`stopwords`, `punkt`, `punkt_tab`, `wordnet`) are downloaded by the notebook itself. Running the coherence sweep over k = 5…29 takes a few minutes.

---

## Repository structure

```
.
├── 2014.ipynb                                     # EDA, preprocessing, NMF for 2014
├── 2024.ipynb                                     # Same pipeline for 2024
├── Comparative Topic Modeling of Indian Elections.pdf   # Paper
├── Data/
│   ├── 2014 Data/                                 # 407 articles (.txt)
│   └── 2024 Data/                                 # 277 articles (.txt)
└── images/                                        # Figures exported from the notebooks
```

---

## Limitations and next steps

- **One outlet, two months.** A single national English-language newspaper misses regional, vernacular and social-media narratives.
- **Manual collection.** Sampling every four days by hand may introduce selection bias.
- **Hand-tuned special words.** The stopword list changes both the topics and the best k, and was tuned by trial and error.
- **Bag-of-words model.** NMF on TF-IDF ignores word order and context. Embedding-based models such as **BERTopic** or **Top2Vec** could find more nuanced themes.
- **Next steps:** add regional and multilingual sources, cover more election cycles, and make the preprocessing reusable as a script instead of duplicated notebook cells.

---

## License

The code and notebooks are released under the [MIT License](LICENSE). The news articles in [`Data/`](Data) are copyrighted by The Economic Times and are **not** covered by this license; they are included for academic, non-commercial research only.

---

## Author

**Deval Patel**, Radboud University, Nijmegen.
Questions or feedback? [Contact me](mailto:deval9325@gmail.com) or open an issue.
