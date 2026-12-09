# 3D Career Paths Map from Job Postings

An interactive 3D map of New York City government jobs, built with Candogram, where students can see how roles connect and follow career paths from Student and Entry-Level up to Manager and Executive.

**🚀 Try the live app: [nyc-career-paths.vercel.app](https://nyc-career-paths.vercel.app/)**

[![Career map overview: click to open the live app](slides-export/app-screenshots/map-overview.png)](https://nyc-career-paths.vercel.app/)

---

### 👥 **Team Members**

| Name | School | GitHub Handle | Contribution |
|------|--------|---------------|--------------|
| Annie Dong | Barnard College of Columbia University | @annniedong | **Integration, front end and design:** merged the data and retrieval pipeline into the web app and wired the map to the Gemini embeddings and move graph; set up the Vite + three.js app, onboarding wizard and per-level filters; made seniority the map's vertical axis (UMAP with level projected out) |
| Guy-robert Bogning | University of Central Oklahoma | @bamiboy237 | **Data and embeddings:** preprocessing pipeline and data dictionary; Gemini job representations and work-passage selection; job move graph; work-profile and goal embeddings; goal candidate retrieval |
| Nivedha Balasubramaniam | San Jose State University | @nivedha-b | **Data and embeddings:** selected-node candidate retrieval from the full job collection, with qualification-overlap scoring for job transitions |
| Jonathan Power | Florida International University | @JopoPopo | **Front end and tech stack:** resume upload, job filtering and job details panel in the web app |
| Alexa Bueno | University of Illinois Chicago | @abueno21 | **Data and embeddings:** career path exploration: breadth-first search between jobs, ranking paths by transition score and length, and path diversification |

---

## 🎯 **Project Highlights**

- Cleaned 2,362 raw NYC job postings into **1,228 distinct jobs** across 5 career levels and 14 job categories.
- Used a Gemini Flash model to pick out only the passages describing the actual work in each posting, then embedded them with **Gemini Embedding 2** (1,536 dimensions).
- Selected work passages beat full descriptions and titles alone: average top-5 neighbor relevance of **1.47 / 2**, versus 1.33 for full descriptions and 1.07 for titles (80 jobs, automated evaluator).
- Built a directed graph of **77,278 job-to-job moves** that ranks the closest jobs at the same or next seniority level.
- Combined embeddings with **BM25 keyword search** through reciprocal rank fusion, so goal search also respects exact title words.
- Shipped a static web app where seniority is the vertical axis, similar work sits close together, and each job shows where it leads and how to get there.

---

## 👩🏽‍💻 **Setup and Installation**

**Requirements:** Python 3.12+, [uv](https://docs.astral.sh/uv/), Node.js 20.19+ (for Vite) and a Gemini API key (only needed to regenerate embeddings or descriptions).

1. Clone the repository:

   ```bash
   git clone https://github.com/Break-Through-Tech/Candogram-1B-3d-career-paths-map-from-job-postings.git
   cd Candogram-1B-3d-career-paths-map-from-job-postings
   ```

2. Install Python dependencies:

   ```bash
   uv sync
   ```

3. Add your Gemini key (copy `.env.example` to `.env` and fill in `GEMINI_API_KEY`).

4. Run the pipeline. The raw postings are in `data/Jobs_NYC_Postings_20260608.csv`, and processed artifacts are written to `data/processed/`.

   ```bash
   uv run python main.py
   uv run python -m src.job_descriptions
   uv run python -m src.job_graph
   ```

   `main.py` cleans the postings. `src.job_descriptions` selects work passages (add `--generate` to call Gemini for jobs not yet processed). `src.job_graph` embeds jobs and builds the move graph, reusing saved vectors where it can.

5. Build the map data and run the web app:

   ```bash
   uv run --with umap-learn python web/scripts/build-job-data.py
   cd web
   npm install
   npm run dev
   ```

   `npm run build` writes a static site to `web/dist/`. The deployed version is hosted on Vercel at [nyc-career-paths.vercel.app](https://nyc-career-paths.vercel.app/). See [web/README.md](web/README.md) for details.

---

## 🏗️ **Project Overview**

This project was completed through the **Break Through Tech AI Program's AI Studio** (Fall 2026), with **Candogram** as our host company. Candogram uses data analytics and visualization to help people make informed decisions about career pathways.

**Objective:** Use job postings and text representations, embeddings, dimensionality reduction and nearest-neighbor search to build an interactive 3D scatter plot that shows career paths from entry-level to senior positions. Our stretch goal was to use the job description and requirements, not just the title, to decide how jobs relate.

**Why it matters:** As college students, many of us are still figuring out what comes after graduation and how different roles connect. The map helps students:

1. **Discover** opportunities they didn't know existed.
2. **Understand** which roles connect and what a career transition looks like.
3. **Decide** about their professional future with more information.

**Our approach:**

1. **Prepare:** clean 1,228 NYC government jobs and pick out the duties in each description.
2. **Embed:** Gemini Embedding 2 turns each job into a vector, so similar work sits close together.
3. **Connect:** rank the closest jobs at the same or next level to build paths.
4. **Explore:** a 3D map shows jobs in five seniority layers, with paths you can follow.

---

## 📊 **Data Exploration**

**Dataset:** NYC Open Data job postings for New York City government agencies (June 2026 snapshot), CSV, 2,362 rows and 30 columns. Full column definitions are in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

**What made it messy:**

- Repeated postings for the same job.
- Salaries in annual, hourly and daily units.
- Category labels joined with inconsistent separators, and commas inside category names.

**Preprocessing** ([src/preprocessing.py](src/preprocessing.py), [src/job_descriptions.py](src/job_descriptions.py)):

1. **Merge duplicates:** one row per job.
2. **Normalize titles:** clean titles and map categories to 14 canonical labels (a job can have several).
3. **Rank levels:** career level becomes an ordered rank.
4. **Annualize pay:** hourly (×2,080) and daily (×260) rates become full-time yearly pay.
5. **Extract duties:** an LLM selects verbatim passages that describe the work. Each passage must match the source text exactly; 1,200 jobs use selected passages and 28 fall back to the full description.

**EDA insights:**

| Career level | Jobs |
|---|---:|
| Student | 33 |
| Entry-Level | 145 |
| Experienced | 888 |
| Manager | 132 |
| Executive | 30 |

- Most jobs are mid-level, and pay rises with level, so seniority works as an "up" direction on the map.
- Categories are uneven: some of the 14 fields hold far more jobs than others.
- Seniority explains only 3.3% of the variance in the job embeddings, which are organized mainly by field. A plain projection hides the levels, so we place them explicitly.

---

## 🧠 **Model Development**

**Why not a trained classifier?** A classifier needs labeled examples, and job postings come with no "this job leads to that job" labels. We measure similarity instead.

**Job representation** ([src/job_graph.py](src/job_graph.py), [src/embedding_config.py](src/embedding_config.py)):

- Each job is embedded with Gemini Embedding 2 (1,536 dimensions) from its business title, civil-service title, raw category and selected work passages.

**Search and ranking** ([src/goal_search.py](src/goal_search.py), [src/node_exploration.py](src/node_exploration.py)):

1. **Gemini Embedding 2:** close vectors mean similar work.
2. **BM25 keyword search:** ranks jobs by exact word matches, so titles still count.
3. **Reciprocal rank fusion:** merges the two rankings into one list.

**Career moves:**

1. **Find candidates:** search every job for roles at the same level or the next one up.
2. **Rank the top moves:** role similarity leads (weight 0.90), with small boosts for shared title words (0.06), the same civil-service title (0.03) and a shared field (0.01).
3. **Chain the moves:** the web app follows the strongest move at each level to show "where it leads" and "how to get here".

**Map layout** ([web/scripts/build-job-data.py](web/scripts/build-job-data.py)):

- **Vertical axis:** the five career levels are five separate layers. Height inside a layer follows salary percentile among jobs of that level.
- **Horizontal axes:** a 2D UMAP of the embeddings after projecting out the level centroids, so position reflects field and a path climbs nearly straight up.
- **Gravity view:** a selected job becomes a planet circled by its eight most similar titles at one level. Closer means more similar work, bigger means higher pay.

Every modeling choice, with the alternatives we rejected and before/after comparisons, is recorded in [MODEL_DECISIONS.md](MODEL_DECISIONS.md).

---

## 📈 **Results & Key Findings**

**Embedding input comparison** (average relevance of each job's top-5 neighbors, 0–2 scale, 80 jobs):

| Input | Relevance | Pros | Cons |
|---|---:|---|---|
| Title only | 1.07 | Simple, no extra processing | Scored lowest |
| Full descriptions | 1.33 | Nothing is left out | Mixes duties with agency background and hiring steps |
| **Selected work passages** | **1.47** | Focused on what the job involves, about half the text | Extra LLM step; 28 jobs fall back to full text |

Against full descriptions, selected passages improved 31 jobs, tied 39 and worsened 10.

**Map layout:** with levels as layers and the level signal projected out of the horizontal layout, the typical step to a top next move shrank from 0.39 to 0.20 of a random job-pair distance, and nearby jobs shared a category more often (0.663 → 0.773).

**Nearby jobs:** ranking "nearby" by embedding similarity instead of map position raised agreement on agency (0.538 → 0.578), category (0.735 → 0.756) and education level (0.434 → 0.476), signals that are not in the embedding text.

**The app** ([live demo](https://nyc-career-paths.vercel.app/)):

| Path from an entry-level job | Gravity view |
|---|---|
| [![Path from an entry-level job](slides-export/app-screenshots/path-entry.png)](https://nyc-career-paths.vercel.app/) | [![Gravity view](slides-export/app-screenshots/gravity-view.png)](https://nyc-career-paths.vercel.app/) |

---

## 🚀 **Next Steps**

- Make the gamified experience stronger.
- Add more features to the interface.
- Bring in student feedback on what they want to see.

**Limits to keep in mind:**

- Relevance scores come from an automated judge, not human raters.
- 888 of 1,228 jobs are Experienced, so that layer is dense.
- Similar jobs are not a guarantee of a realistic move; postings carry no real career histories.
- The data covers only NYC government jobs from one snapshot.

---

## 📝 **License**

_License to be chosen with our Challenge Advisor._

---

## 📄 **References**

- [NYC Open Data: NYC Jobs](https://data.cityofnewyork.us/City-Government/NYC-Jobs/kpav-sd4t)
- [Gemini API embeddings documentation](https://ai.google.dev/gemini-api/docs/embeddings)
- [UMAP: Uniform Manifold Approximation and Projection](https://umap-learn.readthedocs.io/)
- [three.js](https://threejs.org) and [Vite](https://vite.dev)
- [Meta: Scaling the Instagram Explore recommendations system](https://engineering.fb.com/2023/08/09/ml-applications/scaling-instagram-explore-recommendations-system/) (retrieval followed by ranking)
- [LinkedIn: job matching with LLMs](https://arxiv.org/html/2402.13435)

---

## 🙏 **Acknowledgements**

Thank you to our Challenge Advisor, **Henning Seip** (Candogram), for technical guidance and feedback on our prototypes, and to our AI Studio Coach, **Nagalakshmi Pulivarthi**, for support with team deadlines and questions. Thank you also to the Break Through Tech AI Program.
