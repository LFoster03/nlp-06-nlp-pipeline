# NLP Portfolio – Web Mining & Text Analysis
## Author: Lindsay Foster
### Date: April 2026

# NLP Portfolio Presentation

This portfolio summarizes my work in Web Mining and Applied NLP, demonstrating how I built a structured pipeline to extract, process, and analyze text data from web sources.

---

## NLP Techniques Implemented

I implemented several core NLP techniques in this project:

- **Tokenization**: Broke extracted text into individual words for analysis.
- **Text Cleaning and Normalization**: Used spaCy to remove stopwords, punctuation, and normalize text.
- **Frequency Analysis (Unigram)**: Counted word occurrences to identify important terms.
- **Web Scraping / HTML Extraction**: Collected and parsed HTML data from an arXiv page.

Evidence:
- Configuration file: [src/nlp/config_foster.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/config_foster.py)
- Transformation logic: [src/nlp/stage03_transform_foster.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/stage03_transform_foster.py)
- Output file: [data/processed/new_arvix_processed.csv](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/data/processed/new_arvix_processed.csv)

---

## Systems and Data Sources

The data source for this project was an arXiv research paper abstract:

- Source URL: https://arxiv.org/abs/2604.05917
- Data type: HTML document
- Raw HTML stored at: [data/raw/new_arvix_raw.html](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/data/raw/new_arvix_raw.html)

Challenges:
- Extracting meaningful content from structured HTML
- Filtering out non-relevant elements such as navigation and formatting

These were handled using targeted parsing techniques and structured extraction.

---

## Pipeline Structure (EVTAL)

I implemented a structured NLP pipeline using the EVTAL framework, which is a way to process text through multiple steps to generate insights.

Evidence:
- Extract stage: [src/nlp/stage01_extract.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/stage01_extract.py)
- Validate stage: [src/nlp/stage02_validate_foster.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/stage02_validate_foster.py)
- Transform stage: [src/nlp/stage03_transform_foster.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/stage03_transform_foster.py)
- Analyze stage: [src/nlp/stage04_analyze_foster.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/stage04_analyze_foster.py)
- Load stage: [src/nlp/stage05_load.py](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/src/nlp/stage05_load.py)

**Extract**
- Retrieved HTML using the configured URL
- Raw HTML stored at: [data/raw/new_arvix_raw.html](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/data/raw/new_arvix_raw.html)

**Validate**
- Verified that expected content (title and abstract) exists before processing

**Transform**
- Cleaned and tokenized the extracted text
- Prepared data for analysis

**Analyze**
- Computed token frequency distributions using Counter
- Generated a bar chart of the top tokens: [docs/images/new_arvix_top_tokens.png](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/docs/images/new_arvix_top_tokens.png)
- Created a word cloud visualization: [docs/images/new_arvix_wordcloud.png](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/docs/images/new_arvix_wordcloud.png)
- Calculated and reviewed summary statistics (token count, unique tokens, type-token ratio)
- Logged top tokens and statistics for inspection in the pipeline output

**Load**
- Saved structured output to:[data/processed/new_arvix_processed.csv](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/data/processed/new_arvix_processed.csv)

---

## Signals and Analysis Methods

I computed the following signals:

- Word frequency (most common tokens)
- Token count and unique token count
- Type-token ratio (measure of vocabulary diversity)
- Author count and metadata extraction

These signals were generated during the transformation and analysis stages and stored in:
- [data/processed/new_arvix_processed.csv](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/data/processed/new_arvix_processed.csv)

I also generated visual outputs:
- Bar chart: [docs/images/new_arvix_top_tokens.png](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/docs/images/new_arvix_top_tokens.png)
- Word cloud: [docs/images/new_arvix_wordcloud.png](https://github.com/LFoster03/nlp-06-nlp-pipeline/blob/main/docs/images/new_arvix_wordcloud.png)

These methods reflect unigram-based NLP analysis, where patterns in word frequency help identify key topics in text.

---

## Insights

The analysis revealed several useful patterns:

- The abstract contained over 121 cleaned tokens, indicating dense technical content.
- A high type-token ratio showed strong vocabulary diversity.
- Frequently occurring words highlighted the theme of the file such as chemical, cores, dense, ratio.
- Visualizations (bar chart and word cloud) made dominant terms easier to interpret.

These results show that combining word counts with simple metrics helps make the text easier to understand.

---

## Representative Work

### Module 6 NLP Pipeline
- [View Project](https://github.com/LFoster03/nlp-06-nlp-pipeline)
- This project demonstrates a complete EVTAL pipeline for extracting and analyzing text from a web source.
- [Github Pages Site](https://lfoster03.github.io/nlp-06-nlp-pipeline/)

### Module 5 Web Documents
- [View Project](https://github.com/LFoster03/nlp-05-web-documents)
- This project shows the foundational steps of HTML extraction and text processing.

---

## Skills

- Building structured NLP pipelines using Python
- Extracting and parsing HTML data using BeautifulSoup
- Using spaCy for text processing and linguistic analysis
- Cleaning and normalizing unstructured text data
- Performing frequency-based text analysis (unigram models)
- Organizing processed data into structured formats (CSV)
- Communicating technical results using Markdown documentation
- Generating NLP visualizations (bar charts and word clouds)

---

## Portfolio Links
- [Module 6 Repository](https://github.com/LFoster03/nlp-06-nlp-pipeline)

---

## Connection to Language Models

This project shows the basic ideas behind how modern language models work:

- Counting word frequency is similar to early models like unigram and n-gram.
- Cleaning and organizing text helps models make better predictions.
- Better, cleaner data leads to better results.

These ideas are shown in a simple way using tools like Toy GPT and are used in more advanced systems today.
