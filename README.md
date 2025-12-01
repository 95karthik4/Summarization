# 📝 Text Summarization: AI-Powered Content Condensation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![Library](https://img.shields.io/badge/Lib-Summa-orange) ![Library](https://img.shields.io/badge/Lib-Sumy-yellow) ![NLP](https://img.shields.io/badge/Field-Natural%20Language%20Processing-green)

### 📚 Project Overview
In a world of information overload, the ability to quickly digest long-form content is invaluable. This project explores **Automatic Text Summarization** techniques to reduce the reading time of a document while retaining its core meaning.

I compared various **Extractive Summarization** algorithms (which select the most important existing sentences) to find the best method for summarizing a narrative explanation of **Neural Networks**.

---

### 🧠 Algorithms Tested
I implemented and benchmarked multiple NLP libraries to determine which produced the most coherent summary:

1.  **Sumy (Luhn's Algorithm):** A heuristic method that scores sentences based on the frequency of significant words.
2.  **Summa (TextRank):** A graph-based algorithm similar to Google's PageRank. It determines sentence importance based on similarity to other sentences in the text.

---

### 🏆 Key Results
The input text was a dialogue-based story explaining **Neural Networks** to a child using a "Lion vs. Dog" analogy. 

| Model | Verdict | Reasoning |
| :--- | :--- | :--- |
| **Summa (TextRank)** | **Winner** 🥇 | Best captured the flow of the analogy and the technical definition without losing context. |
| Sumy (Luhn) | Runner Up | Good, but occasionally selected disjointed sentences that broke the narrative flow. |

#### 📄 Sample Output (Best Model)
* **Original Context:** A father teaching his daughter how neurons work by identifying features of animals.
* **Generated Summary:**
> *"What I was actually doing here was teaching her neural network (brain) the features of a lion like exactly how Machine Learning Engineers would train the machine to learn new features. The neurons grouped together with features like face, body, legs, tail and a beard forms a lion. Once all the features are there, the neurons will send a signal that the picture you are looking at is a lion and not a dog. Neural network is a group of neuron friends identifying lions and dogs."*

---

### 🛠️ Setup & Usage
1.  **Install Dependencies:**
    ```bash
    pip install summa sumy
    ```
2.  **Run the Analysis:**
    Open `karthik_task5_Summarization.ipynb` in Jupyter Notebook.
3.  **Input:**
    The text corpus is defined directly within the notebook.

---

### 👨‍💻 About the Author
**Karthik Kunnamkumarath**
*Aerospace Engineer | Project Management Professional (PMP) | AI Solutions Developer*

I combine engineering precision with data science to solve complex problems.
* 📍 Toronto, ON
* 💼 [LinkedIn Profile](https://linkedin.com/in/4karthik95)
* 📧 Aero13027@gmail.com

---

### 💻 Code Snippet: TextRank Implementation
Here is how I used the `Summa` library to generate the winning summary:

```python
from summa import summarizer

# The input text (A story about Neural Networks)
text = """... (Long text about lions, dogs, and neurons) ..."""

# Generate summary (limiting to ~50 words or a ratio of the original text)
summary = summarizer.summarize(text, ratio=0.2)

print(summary)
