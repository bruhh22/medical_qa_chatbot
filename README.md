# 🏥 Medical Q&A Chatbot (Task‑4)

A specialized **Medical Question & Answer Chatbot** built using the **MedQuAD Dataset** with:
- **Medical Entity Recognition** (SciSpaCy)
- **Text Retrieval** (TF‑IDF, BM25, Semantic Search)
- **Streamlit Web App Interface**
- **Optional Ngrok support for Google Colab deployment**

---

## 📌 Features
- **MedQuAD Dataset Integration** – loads and preprocesses verified medical Q&A pairs.
- **Retrieval-based Search** – TF‑IDF, BM25, Sentence Transformers, and Hybrid ranking for optimal results.
- **Medical NER** – Detects diseases, symptoms, and treatments using **SciSpaCy**.
- **Streamlit UI** – Interactive, user‑friendly interface for asking questions.
- **Modular Structure** – Easy to update and maintain.

---

## 📂 Project Structure
Task-4/
│── app.py # Streamlit web app
│── data_loader.py # Load & preprocess MedQuAD dataset
│── text_retrieval.py # Retrieval algorithms (TF-IDF, BM25, Semantic Search, Hybrid)
│── entity_recognition.py # Medical entity recognition using SciSpaCy
│── config.py # Configuration & constants
│── requirements.txt # Dependencies
│── setup.sh / setup.bat # Setup scripts for Linux/Mac & Windows
│── README.md # Project documentation
│── data/ # Dataset (after download & processing)
│── models/ # NLP models (auto-downloaded)

text

---

## 🛠 Installation & Setup

### 1️⃣ Clone or Extract Project
If downloaded as zip, extract into a folder
git clone <your-repo-url>
cd Task-4

text

### 2️⃣ Create and Activate Virtual Environment
python -m venv venv

text
- **Windows:**
venv\Scripts\activate

text
- **Mac/Linux:**
source venv/bin/activate

text

### 3️⃣ Install Dependencies
pip install -r requirements.txt

text

### 4️⃣ Download SciSpaCy Model
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.1/en_core_sci_sm-0.5.1.tar.gz

text

---

## ▶️ Running the Application

### **Option 1: Local (Recommended)**
streamlit run app.py

text
Open the URL shown in your terminal, e.g.:
http://localhost:8501

text

### **Option 2: Google Colab (with Ngrok)**
Install Ngrok:
!pip install pyngrok

text
Run in Colab:
from pyngrok import ngrok
ngrok.set_auth_token("YOUR_NGROK_TOKEN")
public_url = ngrok.connect(8501)
!streamlit run app.py &

print(public_url)

text
Click the `public_url` link to open the app.

---

## 💡 How It Works
1. **Data Loading** – `data_loader.py` parses the MedQuAD dataset from XML into a structured DataFrame.
2. **Answer Retrieval** – `text_retrieval.py` supports:
   - **TF-IDF**: keyword matching
   - **BM25**: relevance ranking
   - **Semantic Search**: meaning-based search using Sentence Transformers
   - **Hybrid**: combines all methods for best results
3. **NER (Medical Entity Recognition)** – `entity_recognition.py` uses SciSpaCy to detect symptoms, diseases, and treatments.
4. **User Interface** – `app.py` (Streamlit) displays an input form, retrieved answers, and detected medical entities.

---

## 📊 Example Usage
**User:**  
> What are the symptoms of diabetes?

**Bot Answer:**  
- "Common symptoms of diabetes include excessive thirst, frequent urination, unexplained weight loss, blurred vision, and fatigue."

*Entities Detected:*  
- Disease: `Diabetes`  
- Symptoms: `excessive thirst`, `frequent urination`, `blurred vision`, `fatigue`

---

## ⚠️ Disclaimer
> This chatbot is for **educational & research purposes only**.  
> It is **not a substitute** for professional medical advice or diagnosis.

---

## 🧑‍💻 Author
**Your Name** – Machine Learning & NLP Enthusiast