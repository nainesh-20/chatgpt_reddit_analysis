# ChatGPT Reddit Comments Analysis 🤖💬

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![NLP](https://img.shields.io/badge/NLP-Analysis-orange)
![ML](https://img.shields.io/badge/Machine%20Learning-Clustering-red)

> An end-to-end Natural Language Processing project analyzing 52,000+ Reddit comments about ChatGPT using clustering, topic modeling, and sentiment analysis.

[![Portfolio](https://img.shields.io/badge/Portfolio-nainesh--20.github.io-blue?style=flat&logo=google-chrome)](https://nainesh-20.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nainesh%20Rathod-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/nainesh-rathod/)
[![GitHub](https://img.shields.io/badge/GitHub-nainesh--20-181717?style=flat&logo=github)](https://github.com/nainesh-20)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Methodology](#-project-methodology)
- [Results & Insights](#-results--insights)
- [Project Structure](#-project-structure)
- [Visualizations](#-visualizations)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 Overview

This project performs comprehensive **Natural Language Processing (NLP)** analysis on over **52,000 Reddit comments** discussing ChatGPT across multiple subreddits (r/ChatGPT, r/technology, r/Futurology, r/dataisbeautiful). 

By combining **unsupervised machine learning** techniques with **sentiment analysis**, the project uncovers:
- 📊 Main discussion themes and topics
- 🎯 Natural groupings of similar conversations
- 💭 Emotional tones and public perception

### Why This Project?

The rapid rise of ChatGPT sparked massive online discussions. This analysis provides **quantitative insights** into how people perceive and discuss AI technologies, making it valuable for:
- Social media analytics
- Market research and brand perception
- AI feedback analysis
- Content moderation strategies

---

## ✨ Key Features

### 🔍 **Advanced Text Preprocessing**
- Custom cleaning pipeline removing URLs, HTML tags, special characters
- Stopword removal and stemming/lemmatization
- SpaCy-based lemmatization with bigram and trigram generation

### 🎯 **K-Means Clustering**
- TF-IDF vectorization with 1-3 grams
- Optimal cluster identification using Elbow Method
- **4 distinct semantic clusters** discovered
- Cluster hotword extraction and word cloud visualization

### 📚 **Topic Modeling (LDA)**
- Latent Dirichlet Allocation using Gensim
- Coherence score optimization achieving **0.5853**
- **5 dominant topics** identified
- Interactive visualization with PyLDAvis

### 😊 **Sentiment Analysis**
- VADER (Valence Aware Dictionary for sEntiment Reasoning)
- Five-category sentiment classification
- Cluster-wise and topic-wise sentiment distribution
- Polarity score analysis (positive, neutral, negative, compound)

### 📊 **Rich Visualizations**
- Word clouds for each cluster
- Elbow plots and coherence curves
- Sentiment distribution heatmaps
- Interactive topic exploration with PyLDAvis
- Area-fill polarity charts

---

## 🛠️ Tech Stack

### **Core Libraries**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

### **NLP & Machine Learning**
- **NLTK** - Natural language preprocessing
- **SpaCy** (`en_core_web_md`) - Advanced lemmatization
- **Gensim** - LDA topic modeling, bigrams/trigrams, coherence analysis
- **scikit-learn** - TF-IDF vectorization, K-Means clustering, PCA
- **vaderSentiment** - Sentiment analysis

### **Visualization**
- **Matplotlib** & **Seaborn** - Static visualizations
- **Plotly** - Interactive charts
- **PyLDAvis** - Interactive topic model visualization
- **WordCloud** - Word cloud generation
- **missingno** - Missing data visualization

---

## 📊 Dataset

**Source**: [ChatGPT Reddit Comments Dataset](https://www.kaggle.com/datasets/armitaraz/chatgpt-reddit/data)

**Statistics**:
- **Total Comments**: 52,416 (after cleaning: 52,412)
- **Subreddits**: 4 (ChatGPT, technology, Futurology, dataisbeautiful)
- **Features**: comment_id, comment_parent_id, comment_body, subreddit
- **Time Period**: Early ChatGPT discussions (2022-2023)

**Distribution**:
- r/ChatGPT: 29,711 comments
- r/technology: 16,672 comments
- r/Futurology: 5,009 comments
- r/dataisbeautiful: 1,020 comments

---

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook or JupyterLab
- pip package manager

### Step 1: Clone the Repository
```bash
git clone https://github.com/nainesh-20/chatgpt_reddit_analysis.git
cd chatgpt_reddit_analysis
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Using venv
python -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Download Required NLTK & SpaCy Data
```bash
# Download NLTK data
python -c "import nltk; nltk.download('stopwords'); nltk.download('wordnet')"

# Download SpaCy model
python -m spacy download en_core_web_md
```

### Step 5: Download Dataset
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/armitaraz/chatgpt-reddit/data)
2. Place `chatgpt-reddit-comments.csv` in the project directory
3. Update the file path in the notebook if needed

---

## 💻 Usage

### Running the Analysis

1. **Launch Jupyter Notebook**:
```bash
jupyter notebook
```

2. **Open the notebook**:
   - Navigate to `clustering-topic-modeling-and-sentiment-analysis.ipynb`

3. **Run all cells**:
   - Execute cells sequentially from top to bottom
   - Or use `Cell > Run All` from the menu

### Expected Runtime
- **Complete execution**: 15-30 minutes (depending on system)
- **Data preprocessing**: ~2-3 minutes
- **Clustering**: ~3-5 minutes
- **Topic modeling**: ~5-10 minutes
- **Sentiment analysis**: ~3-5 minutes
- **Visualizations**: ~2-5 minutes

### Outputs
The notebook generates:
- ✅ Cleaned and preprocessed dataset
- ✅ 4 K-Means clusters with hotwords
- ✅ 5 LDA topics with coherence scores
- ✅ Sentiment labels and polarity scores
- ✅ Multiple visualizations (word clouds, plots, interactive charts)

---

## 🔬 Project Methodology

### 1️⃣ **Data Preprocessing**
```
Raw Comments → Remove URLs/HTML → Lowercase → Remove Punctuation 
→ Remove Stopwords → Stemming → Filter Short Comments (<8 words)
```

### 2️⃣ **Exploratory Data Analysis (EDA)**
- Distribution analysis across subreddits
- Missing value detection and handling
- Word count and comment length statistics

### 3️⃣ **K-Means Clustering**
```
Comments → TF-IDF Vectorization (1-3 grams) → Elbow Method 
→ K-Means (k=4) → Cluster Assignment → Hotword Extraction
```

**Identified Clusters**:
- **Cluster 0**: Practical usage discussions (use, write, ask, chatgpt)
- **Cluster 1**: AI ethics and humanity (ai, human, bot, ethics)
- **Cluster 2**: General opinions (people, like, think, feel)
- **Cluster 3**: ChatGPT-specific queries (chatgpt, google, search, answer)

### 4️⃣ **Topic Modeling with LDA**
```
Comments → Lemmatization (SpaCy) → Bigrams/Trigrams (Gensim) 
→ TF-IDF Filtering → LDA Training → Coherence Optimization (5 topics)
→ Topic Assignment → PyLDAvis Visualization
```

**Optimal Configuration**:
- **Number of Topics**: 5
- **Coherence Score**: 0.5853
- **Method**: Coherence score comparison across 1-9 topics

### 5️⃣ **Sentiment Analysis**
```
Comments → VADER Polarity Scores (pos, neu, neg, compound) 
→ 5-Category Classification → Cluster/Topic Sentiment Distribution
```

**Sentiment Categories**:
- 😊 Positive (compound ≥ 0.5)
- 🙂 Somewhat Positive (0 < compound < 0.5)
- 😐 Neutral (compound = 0)
- 🙁 Somewhat Negative (-0.5 < compound < 0)
- 😠 Negative (compound ≤ -0.5)

---

## 📈 Results & Insights

### 🎯 Clustering Results
- **Optimal Clusters**: 4 (determined by Elbow Method)
- **Cluster Distribution**: Relatively balanced with slight dominance in practical usage cluster
- **Key Finding**: Clear separation between technical discussions and philosophical AI debates

### 📚 Topic Modeling Results
- **Optimal Topics**: 5 (coherence score: 0.5853)
- **Topic Quality**: High coherence indicates well-separated, meaningful topics
- **Coverage**: Topics span from practical applications to ethical considerations

### 😊 Sentiment Analysis Results
- **Overall Sentiment**: Mixed with slight positive lean
- **Cluster Patterns**: Different clusters show distinct sentiment profiles
- **Topic Sentiment**: Some topics (e.g., AI ethics) show more polarized sentiment

### 🔍 Key Insights
1. **Diverse Discourse**: ChatGPT discussions range from practical how-to queries to deep philosophical questions
2. **Sentiment Variation**: Sentiment varies significantly across discussion topics
3. **Community Differences**: Different subreddits show distinct discussion patterns
4. **Emerging Themes**: Clear emergence of themes around AI ethics, job impact, and creative applications

---

## 📁 Project Structure

```
chatgpt_reddit_analysis/
│
├── clustering-topic-modeling-and-sentiment-analysis.ipynb  # Main analysis notebook
├── chatgpt-reddit-comments.csv                             # Dataset (download separately)
├── requirements.txt                                         # Python dependencies
├── README.md                                                # Project documentation
│
└── outputs/                                                 # Generated visualizations (optional)
    ├── wordclouds/
    ├── plots/
    └── interactive/
```

---

## 🎨 Visualizations

The project includes multiple visualization types:

### 📊 **Static Visualizations**
- Subreddit frequency distribution bar charts
- Elbow plot for optimal cluster selection
- Coherence score plot for topic optimization
- Word clouds for each cluster
- Sentiment distribution bar charts
- Area-fill polarity charts across clusters and topics

### 🔄 **Interactive Visualizations**
- **PyLDAvis**: Interactive topic exploration
  - Topic prevalence and relationships
  - Term frequency analysis
  - Topic overlap visualization

### 📈 **Analytical Charts**
- Pivot tables showing topic-cluster relationships
- Multi-panel sentiment comparison plots
- Hotword frequency distributions

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Ways to Contribute
1. 🐛 **Report bugs** - Open an issue describing the bug
2. 💡 **Suggest enhancements** - Share your ideas for improvements
3. 📖 **Improve documentation** - Help make the README clearer
4. 🔧 **Submit pull requests** - Fix bugs or add features

### Contribution Guidelines
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions
- Add more visualization types
- Implement additional clustering algorithms (DBSCAN, Hierarchical)
- Integrate transformer-based sentiment analysis (BERT, RoBERTa)
- Add temporal analysis if timestamp data becomes available
- Create a web dashboard for interactive exploration
- Implement network analysis of comment threads

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Nainesh Rathod

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📬 Contact

**Nainesh Rathod** - ML Engineer & AI Specialist

[![Email](https://img.shields.io/badge/Email-nainesh.h.rathod%40gmail.com-red?style=for-the-badge&logo=gmail)](mailto:nainesh.h.rathod@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nainesh%20Rathod-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/nainesh-rathod/)
[![GitHub](https://img.shields.io/badge/GitHub-nainesh--20-181717?style=for-the-badge&logo=github)](https://github.com/nainesh-20)
[![Portfolio](https://img.shields.io/badge/Portfolio-nainesh--20.github.io-4285F4?style=for-the-badge&logo=google-chrome)](https://nainesh-20.github.io/)

### 💼 About Me
- 🎓 Master's in Data Science from Indiana University (GPA: 3.8/4.0)
- 🚀 Specializing in LLMs, RAG Systems, and Computer Vision
- 💡 2+ years of experience in ML Engineering
- 🏆 Delivered production-ready AI solutions with 92%+ accuracy

**Open to**: Full-time opportunities, freelance projects, and collaborations in AI/ML

**Project Link**: [https://github.com/nainesh-20/chatgpt_reddit_analysis](https://github.com/nainesh-20/chatgpt_reddit_analysis)

---

## 🙏 Acknowledgments

- **Dataset**: [Armita Raz](https://www.kaggle.com/armitaraz) for providing the ChatGPT Reddit Comments dataset on Kaggle
- **Libraries**: Thanks to all the open-source contributors of NLTK, SpaCy, Gensim, scikit-learn, and other libraries used in this project
- **Inspiration**: The growing community discussions around AI and ChatGPT
- **Tools**: Jupyter Notebook for providing an excellent interactive development environment

### 📚 References & Resources
- [VADER Sentiment Analysis](https://github.com/cjhutto/vaderSentiment)
- [Gensim LDA Topic Modeling](https://radimrehurek.com/gensim/models/ldamodel.html)
- [PyLDAvis Documentation](https://pyldavis.readthedocs.io/)
- [scikit-learn Clustering](https://scikit-learn.org/stable/modules/clustering.html)

---

<div align="center">

### ⭐ If you found this project helpful, please consider giving it a star!

**Built with ❤️ by [Nainesh Rathod](https://nainesh-20.github.io/)**

*Last Updated: January 2025*

</div>

