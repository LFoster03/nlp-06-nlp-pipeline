# NLP Portfolio – Web Mining & Text Analysis
## Author: Lindsay Foster
### Date: April 2026

# NLP Portfolio Presentation

This portfolio summarizes my work in Web Mining and Applied NLP, demonstrating how I built a structured pipeline to extract, process, and analyze text data from web sources.

---

## NLP Techniques Implemented

I implemented several core NLP techniques in this project:

- **Tokenization**: Broke extracted text into individual words for analysis
- **Text Cleaning and Normalization**: Removed HTML tags, punctuation, and standardized text to lowercase
- **Frequency Analysis (Unigram)**: Counted word occurrences to identify important terms
- **Web Scraping / HTML Extraction**: Collected and parsed HTML data from an arXiv page

Evidence:
- Configuration file: `src/nlp/config_foster.py`
- Transformation logic: `src/nlp/stage03_transform_foster.py`
- Output file: `data/processed/new_arvix_processed.csv`

---

## Systems and Data Sources

The data source for this project was an arXiv research paper abstract:

- Source URL: https://arxiv.org/abs/2604.05917
- Data type: HTML document

Challenges:
- Extracting meaningful content from structured HTML
- Filtering out non-relevant elements such as navigation and formatting

These were handled using targeted parsing techniques and structured extraction.

---

## Pipeline Structure (EVTL)

I implemented a structured NLP pipeline using the EVTL framework, which is a standard way to process text through multiple steps to generate insights :contentReference[oaicite:1]{index=1}.

**Extract**
- Retrieved HTML using the configured URL
- Saved raw HTML to: `data/raw/new_arvix_raw.html`

**Validate**
- Verified that expected content (title and abstract) exists before processing

**Transform**
- Cleaned and tokenized the extracted text
- Prepared data for analysis

**Load**
- Saved structured output to:
  `data/processed/new_arvix_processed.csv`

---

## Signals and Analysis Methods

I computed the following signals:

- Word frequency (most common tokens)
- Token distribution across the abstract

These methods reflect unigram-based NLP analysis, where patterns in word frequency help identify key topics in text.

---

## Insights

The analysis revealed several useful patterns:

- Frequently occurring words highlighted the main topic of the research paper
- Technical terms appeared more often than general language
- Cleaning the data improved the visibility of meaningful keywords

This demonstrates how simple NLP techniques can extract useful insights from unstructured text.

---

## Representative Work

### Module 6 NLP Pipeline
- https://github.com/LFoster03/nlp-06-nlp-pipeline
- This project demonstrates a complete EVTL pipeline for extracting and analyzing text from a web source.

### Module 5 Web Documents
- https://github.com/LFoster03/nlp-05-web-documents
- This project shows the foundational steps of HTML extraction and text processing.

---

## Skills

- Building structured NLP pipelines using Python
- Extracting and parsing HTML data using BeautifulSoup
- Cleaning and normalizing unstructured text data
- Performing frequency-based text analysis (unigram models)
- Organizing processed data into structured formats (CSV)
- Communicating technical results using Markdown documentation

---

## Portfolio Links

- Module 6 repository: https://github.com/LFoster03/nlp-06-nlp-pipeline






## NLP Techniques Implemented

In this project, I implemented several core NLP techniques:

- **Tokenization**: Broke extracted text into individual words for analysis
- **Text Cleaning and Normalization**: Removed HTML tags, punctuation, and normalized text to lowercase
- **Frequency Analysis (Unigram)**: Counted word occurrences to identify common terms
- **Web Scraping / HTML Extraction**: Parsed HTML from an arXiv abstract page using a structured pipeline
- **Data Structuring**: Converted extracted content into a structured CSV format for analysis

Example output:
- Processed file: `data/processed/new_arvix_processed.csv`

## Systems and Data Sources

The primary data source was an arXiv research paper abstract:

- Source URL: https://arxiv.org/abs/2604.05917
- Data type: HTML web page
- Extracted content: Title, abstract text, and metadata

Challenges:
- HTML structure required parsing specific tags
- Needed to isolate meaningful text from page layout elements

Tools used:
- Python
- BeautifulSoup (for HTML parsing)

## Pipeline Structure (EVTL)

The project follows an Extract → Validate → Transform → Load pipeline:

**Extract**
- Retrieved HTML using `PAGE_URL` in `config_foster.py`
- Saved raw HTML to: `data/raw/new_arvix_raw.html`

**Validate**
- Checked that HTML content was successfully retrieved
- Ensured expected tags (title, abstract) were present

**Transform**
- Parsed HTML using BeautifulSoup
- Cleaned and tokenized text
- Performed word frequency analysis

**Load**
- Saved structured results to:
  - `data/processed/new_arvix_processed.csv`

## Signals and Analysis Methods

The following signals were computed:

- **Word Frequency**: Identified the most common terms in the abstract
- **Token Distribution**: Measured how often words appeared
- **Basic Context Signals**: Observed co-occurrence of important terms

These methods relate to early NLP models such as unigram and n-gram models, where patterns in word frequency help predict likely text sequences.

## Insights

The analysis revealed several key patterns:

- Frequently used terms highlighted the main topic of the research paper
- Technical vocabulary appeared consistently, indicating domain-specific language
- Common words were filtered out, making meaningful keywords more visible

These insights demonstrate how even simple frequency-based methods can extract useful information from unstructured text.

## Representative Work

### Project 1: arXiv Web Mining Pipeline
- [View Project](PASTE_YOUR_GITHUB_LINK_HERE)
- Extracts and analyzes research paper abstracts using a structured NLP pipeline.
- Demonstrates web scraping, text cleaning, and frequency analysis.

### Project 2: (Add another if you have one)
- [View Project](LINK)
- Brief description

## Skills

- Building end-to-end NLP pipelines (Extract → Validate → Transform → Load)
- Web scraping and HTML parsing using Python and BeautifulSoup
- Cleaning and normalizing unstructured text data
- Performing frequency-based text analysis (unigram models)
- Structuring data into CSV format for analysis
- Managing project configuration using Python modules
- Communicating technical results using Markdown

## Connection to Language Models

This project reflects foundational NLP concepts used in modern language models:

- Frequency analysis relates to unigram and n-gram models
- Structured text preprocessing enables downstream prediction tasks
- Clean, well-prepared corpora improve model performance

These principles are demonstrated in simplified form using tools like Toy GPT and scale to modern transformer-based systems.
