# Company Intelligence Extractor

An ETL and clustering pipeline that builds a map of the UK tech, software and fintech company landscape from public data. It pulls active companies from the Companies House REST API for 8 SIC codes and removes duplicates. Next it finds and verifies each company's website, then scrapes and cleans the site text. Finally it groups the companies by what their websites say, using sentence-transformer embeddings, UMAP and HDBSCAN, and plots the result on an interactive 2D map. The problem it solves: SIC codes are broad and often inaccurate, so grouping companies by their own website content shows what they actually do.

---

## Key features

- **Companies House extraction:** pages through `/advanced-search/companies` (100 results per page, up to 10,000 per SIC code) for active companies.
- **Rate-limit handling:** waits 10 seconds and retries on HTTP 429, and pauses 0.5 seconds between pages.
- **De-duplication and filtering:** removes duplicates on company number, keeps the 8 target SIC codes and companies incorporated on or after 1 January 2010, and standardises names and towns.
- **Website discovery:** guesses `.co.uk`, `.com` and `.io` domains from the cleaned company name and checks them with concurrent HTTP HEAD requests (`ThreadPoolExecutor`, 50 worker threads).
- **Website verification:** keeps a site only if the domain matches the company name and the page mentions the company's name keywords or its registered town or postcode (30 worker threads).
- **Scraping and cleaning:** uses BeautifulSoup to take the title, meta description and up to 2,000 characters of body text, after removing nav, header, footer, scripts and boilerplate such as cookie and privacy text (30 worker threads).
- **Embeddings:** `all-MiniLM-L6-v2` sentence-transformer, 384 dimensions.
- **Clustering:** reduces embeddings to 10 dimensions with UMAP (cosine distance), then clusters them with HDBSCAN. The clusters were labelled by hand.
- **Visualisation:** 2D UMAP projection, saved as an interactive Plotly HTML map with company name, town, SIC code and website shown on hover.

Note: the pipeline uses threads (`concurrent.futures.ThreadPoolExecutor`). It does not use `asyncio`.

---

## Pipeline

```
Companies House REST API (8 SIC codes, active companies)
        |
Extract and paginate (rate-limit aware)                80,000 records
        |
Remove duplicates on company number                    74,447 unique
        |
Filter by SIC code and incorporation date (>= 2010)    52,231
        |
Discover websites (ThreadPoolExecutor, 50 threads)
        |
Verify websites (name + town/postcode matching, 30 threads)
        |
Scrape and clean web content (30 threads)              13,177 companies
        |
Embed with sentence-transformers (all-MiniLM-L6-v2)    13,177 x 384
        |
UMAP (10D) -> HDBSCAN                                  18 clusters
        |
UMAP (2D) -> Plotly interactive map
```

---

## Tech stack

| Component | Tool |
|-----------|------|
| Data source | Companies House REST API (`requests`) |
| Concurrency | `concurrent.futures.ThreadPoolExecutor` |
| Scraping | `requests`, BeautifulSoup (`bs4`) |
| Data processing | `pandas`, `numpy`, `re` |
| Embeddings | `sentence-transformers` (all-MiniLM-L6-v2) |
| Dimensionality reduction | `umap-learn` |
| Clustering | `hdbscan` |
| Visualisation | Plotly Express |
| Progress | `tqdm` |

---

## Results and metrics

All counts come from the saved outputs in `ai_scrapper_api.ipynb` and the CSV files in this repo.

| Stage | Count |
|-------|-------|
| Records fetched (10,000 cap for each of 8 SIC codes) | 80,000 |
| Unique companies after removing duplicates | 74,447 (`companies_api.csv`) |
| After SIC and incorporation-date filter | 52,231 (`companies_api_clean.csv`) |
| Verified, scraped and cleaned companies embedded | 13,177 |
| Embedding matrix | 13,177 x 384 |
| Final clusters (HDBSCAN `min_cluster_size=150`, `min_samples=10`) | 18 |
| Companies assigned to a cluster | 10,748 (82%) |
| Noise (unclustered) | 2,429 (18%) |

Caveats:
- Every SIC code hit the 10,000-result cap, so the extract is a capped sample, not every company with those codes.
- The verification and scraping cells have no saved output, so the counts between 52,231 and 13,177 are not recorded.
- An earlier HDBSCAN run (`min_cluster_size=20`) gave 94 small clusters. The final settings were chosen to get fewer, more readable segments.
- The largest cluster ('General IT and software') holds 5,473 companies, so the segmentation is uneven.
- Cluster labels were assigned by hand after looking at members. They were not generated automatically.

Final cluster labels: Web and digital services, Generic IT consultancy, Cybersecurity and data, Data and strategy consulting, International IT services, Software development studios, IT training and education, Financial services and fintech, General IT and software, Business consulting and trading, Health tech and wellness, UK regional consultancies, Strategy and research, Global business services, Creative and lifestyle tech, Professional services, Financial software and lending, IT outsourcing and managed services.

---

## Project structure

| File | Included | Description |
|------|----------|-------------|
| `ai_scrapper_api.ipynb` | Yes | Main pipeline notebook |
| `companies_api.csv` | Yes | Raw API extract after removing duplicates (74,447 rows) |
| `companies_api_clean.csv` | Yes | SIC and date filtered (52,231 rows) |
| `clusters_final.html` | Yes | Interactive UMAP visualisation |
| `clusters_final_labelled.html` | Yes | Cluster visualisation with labels |
| `companies_with_websites.csv` | No | Excluded, 5MB |
| `companies_verified.csv` | No | Excluded, file size |
| `companies_scraped.csv` | No | Excluded, 23MB |
| `companies_clean.csv` | No | Excluded, 43MB |
| `companies_meta.csv` | No | Excluded, file size |
| `companies_clustered.csv` | No | Excluded, file size |
| `companies_final.csv` | No | Excluded here (a copy is in the RAG repo) |
| `embeddings.npy` | No | Excluded here, 20MB (a copy is in the RAG repo) |

To regenerate the intermediate files and embeddings, run the notebook from top to bottom with a valid Companies House API key.

---

## Setup and how to run

1. Install dependencies:
```bash
pip install pandas requests beautifulsoup4 sentence-transformers hdbscan umap-learn plotly tqdm
```

2. Get a free Companies House API key at [developer.company-information.service.gov.uk](https://developer.company-information.service.gov.uk).

3. Set your API key as an environment variable and make sure the notebook reads it into `API_KEY`. Never hard-code or commit the key:
```bash
export COMPANIES_HOUSE_API_KEY=your_key_here
```

4. Run the notebook:
```bash
jupyter notebook ai_scrapper_api.ipynb
```

Some later cells read and write files under a Google Drive path (`/content/drive/MyDrive/...`) because that part was run in Google Colab. Change these to local paths when running locally.

---

## SIC codes covered

- 62011: Ready-made interactive leisure and entertainment software development
- 62012: Business and domestic software development
- 62020: Information technology consultancy activities
- 62090: Other information technology service activities
- 63120: Web portals
- 63990: Other information service activities
- 64999: Financial intermediation not elsewhere classified
- 66190: Other activities auxiliary to financial services, except insurance and pension funding

---

## Tests and CI

There are no automated tests and no CI. The project is a single exploratory notebook.

## Deployment

Not deployed. The outputs are the CSV files and the two interactive HTML maps in this repo.

---

## Limitations and next steps

- Website discovery only guesses three domain patterns from the company name, so many companies with other domains are missed.
- The 10,000-results-per-SIC-code cap limits coverage. Splitting queries by incorporation date or region would raise it.
- Only HTTP 429 triggers a retry. Other errors stop that SIC code or skip the company. Exponential backoff and general retries would make it more robust.
- Bare `except:` clauses hide failure reasons. Logging them would help with debugging.
- Next steps: move the notebook into a script or package, add tests, record counts for every stage, and label clusters automatically (for example with c-TF-IDF keywords or an LLM).

## Related projects

This project's embeddings and company data power the [Company Intelligence Q&A RAG System](https://github.com/ravindrareddy-mallireddy/Company-Intelligence-Q-A-RAG-System-), a retrieval-augmented generation pipeline for natural-language queries over the extracted company dataset.

See also [Customer Feedback Intelligence Platform](https://github.com/ravindrareddy-mallireddy/customer-feedback-intelligence).
