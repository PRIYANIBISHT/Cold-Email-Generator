📧 Cold Email Generator (AI-Powered)

An AI-powered Cold Email Generator that automates personalized email creation for job applications.
It scrapes job postings, extracts key requirements using LLMs, matches them with your portfolio, and generates tailored cold emails that highlight your most relevant projects.

✨ Features

🔍 Job Scraping – Extracts job descriptions directly from career pages.

🧠 Information Extraction – Uses LLMs to identify role, required skills, and experience.

📂 Portfolio Matching – Stores portfolio projects in a vector database (ChromaDB) and finds the best matches.

📝 Cold Email Generation – Generates customized cold emails based on matched skills and projects.

🎨 Interactive UI – Powered by Streamlit for a smooth user experience.

🚀 Tech Stack

Frontend / UI: Streamlit

AI / NLP: LangChain
, Groq LLM

Vector Database: ChromaDB

Data Handling: Pandas

Environment Management: Python-dotenv

📂 Project Structure
📦 cold-email-generator
 ┣ 📜 main.py           # Entry point for Streamlit app
 ┣ 📜 chains.py         # Defines LangChain pipelines
 ┣ 📜 portfolio.py      # Handles portfolio CSV loading
 ┣ 📜 utils.py          # Helper functions
 ┣ 📜 my_portfolio.csv  # Portfolio dataset
 ┣ 📜 requirements.txt  # Dependencies
 ┗ 📜 README.md         # Project documentation

⚙️ Installation

Clone the repository

git clone https://github.com/your-username/cold-email-generator.git
cd cold-email-generator/app


Create & activate virtual environment

python -m venv venv
venv\Scripts\activate   # On Windows
source venv/bin/activate # On Mac/Linux


Install dependencies

pip install -r requirements.txt


Set environment variables
Create a .env file in the project root and add your keys:

OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key

▶️ Usage

Run the Streamlit app:

streamlit run main.py


Then open http://localhost:8501
 in your browser.

📊 Example Workflow

Enter a job posting URL.

System extracts role, experience, and skills.

Portfolio projects are matched using semantic search (ChromaDB).

A personalized cold email is generated, highlighting your best projects.

📌 Example Output

Input Job Posting:
Role: Data Analyst, Skills: Python, SQL, Machine Learning

Generated Email:
"Dear Hiring Manager, I came across your opening for a Data Analyst role... I’ve previously built an ML-powered dashboard that..."

🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to change.

📜 License

This project is licensed under the MIT License.

## 📌 Author
Priyani Bisht  
- [LinkedIn Profile](https://www.linkedin.com/in/priyani-bisht-13a478266/)  

---

