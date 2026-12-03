# NLP
Beginner-friendly NLP projects using Python, covering text preprocessing, Word Cloud generation and Named Entity Recognition with spaCy.
# Text Analytics and Natural Language Processing (NLP) using Python
## About the Project
This repository contains two beginner-friendly Natural Language Processing (NLP) projects developed using Python and Jupyter Notebook.
The projects demonstrate how text data can be cleaned, processed, analysed and visualised using popular Python libraries such as NLTK, spaCy, Pandas, Matplotlib and WordCloud.
The repository covers two important NLP concepts:
1. **Text Preprocessing and Word Cloud Generation**
2. **Named Entity Recognition (NER) using spaCy**
These practical exercises help demonstrate fundamental NLP techniques and text analytics concepts.
---
## Projects Included
### 1. Text Preprocessing and Word Cloud
**File:** `Text_Preprocessing_WordCloud.ipynb`
This notebook demonstrates how raw customer reviews can be cleaned and transformed into meaningful text data.
**Key Operations:**
- Importing NLP and data visualization libraries.
- Creating a sample dataset containing customer product reviews.
- Converting text into lowercase.
- Removing special characters and punctuation using Regular Expressions.
- Tokenizing sentences into individual words using NLTK.
- Removing common English stopwords.
- Creating cleaned text data using Pandas.
- Generating a Word Cloud to visualize frequently occurring words.
- Identifying the top 10 most frequently used words using Python's Counter module.
**Output:**
- Original and cleaned customer reviews.
- Word Cloud visualization of customer reviews.
- Top 10 frequently occurring words with their frequencies.
### 2. Named Entity Recognition (NER) using spaCy
**File:** `Named_Entity_Recognition_spaCy.ipynb`
This notebook demonstrates Named Entity Recognition (NER), an NLP technique used to identify and classify important information from text.
The project uses sample news headlines to extract named entities using the spaCy English language model.
**Key Operations:**
- Installing and importing spaCy.
- Loading the `en_core_web_sm` English language model.
- Creating a sample dataset of news headlines.
- Processing headlines using spaCy.
- Identifying named entities and their corresponding labels.
- Extracting entities such as people, organizations and locations where identified.
- Storing extracted information in a Pandas DataFrame.
- Visualizing entity-type frequency using a Matplotlib bar chart.
**Output:**
- Extracted named entities from news headlines.
- Entity classification and labels.
- Structured entity DataFrame.
- Bar chart representing the frequency of different entity types.
---
## Technologies and Libraries Used
| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| NLTK | Text preprocessing and tokenization |
| spaCy | Named Entity Recognition |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| WordCloud | Word Cloud generation |
| Regular Expressions (re) | Text cleaning |
| Counter | Word frequency analysis |

---

## Project Structure

```text
Text-Analytics-NLP/
│
├── Text_Preprocessing_WordCloud.ipynb
│
├── Named_Entity_Recognition_spaCy.ipynb
│
└── README.md
```
---
## Installation and Setup
### Step 1: Clone the Repository
```bash
git clone <your-repository-url>
```
### Step 2: Navigate to the Project Folder
```bash
cd Text-Analytics-NLP
```
### Step 3: Install Required Libraries
For the Text Preprocessing and Word Cloud notebook:
```bash
pip install nltk wordcloud matplotlib pandas
```
For the Named Entity Recognition notebook:
```bash
pip install spacy pandas matplotlib
```
### Step 4: Download the spaCy English Model
```bash
python -m spacy download en_core_web_sm
```
### Step 5: Run the Notebooks
Open the notebooks using Jupyter Notebook or Google Colab and execute the cells sequentially.

---
## Learning Outcomes
Through these projects, I explored:
- Fundamental concepts of Natural Language Processing.
- Text cleaning and preprocessing techniques.
- Tokenization and stopword removal.
- Word frequency analysis.
- Word Cloud visualization.
- Named Entity Recognition using spaCy.
- Extracting structured information from unstructured text.
- Data manipulation and visualization using Python.
---
## Applications
These NLP techniques can be applied in:
- Customer review analysis.
- Social media text analysis.
- News and article analysis.
- Information extraction.
- Text summarization workflows.
- Search engines and document processing.
- Business intelligence and text analytics.
---
## Dataset Information
Both notebooks use small, manually defined sample datasets:
- **Text Preprocessing:** 10 sample customer product reviews.
- **Named Entity Recognition:** 10 sample news headlines.
No external dataset is required to run these notebooks.
---
## Conclusion
These projects provide practical experience with basic Natural Language Processing techniques using Python.
The first notebook focuses on cleaning and visualizing text data, while the second explores extracting meaningful entities from unstructured text.
Together, they demonstrate the fundamentals of text analytics, NLP preprocessing, information extraction and data visualization.
**Domain:** Python | Natural Language Processing | Data Analytics | Machine Learning
