
# 📊 Data Analyst Agent (Streamlit + Agno + DuckDB)

An AI-powered **Data Analyst Agent** built with **Streamlit**, **Agno Agents**, **DuckDB**, and **OpenAI GPT-4o** that allows users to upload CSV/Excel files and query them using natural language.

The agent automatically:

* Preprocesses data
* Loads it into DuckDB
* Generates SQL queries
* Executes analysis
* Returns clear, formatted results

---

## 🚀 Features

* 📁 Upload CSV or Excel files
* 🧹 Automatic data preprocessing

  * Handles missing values
  * Parses dates
  * Converts numeric columns
  * Escapes string quotes safely
* 🗄️ Loads data into DuckDB
* 🤖 AI Agent powered by GPT-4o
* 🧠 Natural language to SQL conversion
* 📊 Interactive dataframe preview
* 📝 Markdown-formatted responses

---

## 🏗️ Architecture Overview

```text
User Upload → Pandas Preprocessing → Temporary CSV
        ↓
   Load into DuckDB
        ↓
   Agno Agent (GPT-4o)
        ↓
 Natural Language → SQL Query
        ↓
  DuckDB Execution → Response
        ↓
    Streamlit Output
```

---

## 📂 Project Structure

```
.
├── app.py              # Main Streamlit application
├── README.md           # Project documentation
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/data-analyst-agent.git
cd data-analyst-agent
```

### 2️⃣ Create virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

### 3️⃣ Install dependencies

```bash
pip install streamlit pandas duckdb agno openai
```

---

## 🔑 Required API Key

You need an **OpenAI API Key**.

Get it from:
👉 [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)

The app will prompt you to enter it in the sidebar.

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The app will open in your browser at:

```
http://localhost:8501
```

---

## 📊 How It Works

### 1️⃣ File Upload

Supports:

* `.csv`
* `.xlsx`

### 2️⃣ Data Preprocessing

The app:

* Reads file into Pandas
* Replaces `NA`, `N/A`, `missing`
* Converts date columns automatically
* Attempts numeric conversion
* Escapes string quotes
* Saves to a temporary CSV

### 3️⃣ DuckDB Loading

The cleaned dataset is loaded into DuckDB as:

```sql
uploaded_data
```

### 4️⃣ AI Agent Initialization

The agent is configured as:

* Model: `gpt-4o`
* Tools:

  * DuckDbTools
  * PandasTools
* System Instruction:

  > Use the `uploaded_data` table to answer user queries. Generate SQL queries using DuckDB tools.

### 5️⃣ Query Execution

User enters:

```text
What is the average sales per region?
```

Agent:

* Converts to SQL
* Executes via DuckDB
* Returns formatted answer

---

## 💡 Example Queries

* "Show top 10 rows"
* "What is the total revenue?"
* "Group sales by region"
* "Find rows where profit is negative"
* "What is the average value per month?"

---

## 🧠 Technologies Used

* **Streamlit** – UI Framework
* **Pandas** – Data preprocessing
* **DuckDB** – In-memory analytical database
* **Agno Agent Framework** – Tool-based LLM orchestration
* **OpenAI GPT-4o** – Natural language reasoning

---

## 🔍 Agent Configuration

```python
data_analyst_agent = Agent(
    model=OpenAIChat(id="gpt-4o"),
    tools=[duckdb_tools, PandasTools()],
    system_message="You are an expert data analyst...",
    markdown=True,
)
```

The agent:

* Translates NL → SQL
* Uses DuckDB for execution
* Returns markdown-formatted output

---

## 🛠️ Error Handling

The app gracefully handles:

* Unsupported file formats
* API key missing
* Invalid user queries
* Data parsing errors

---

## 📌 Limitations

* Requires OpenAI API key
* Large datasets may increase token usage
* Only supports CSV and XLSX files
* No authentication system

---

## 🚀 Future Improvements

* Add local LLM support
* Add chart generation
* Add data profiling summary
* Add multi-table support
* Add caching for large datasets
* Add downloadable results

---

## 🧪 Example Workflow

1. Upload `sales.xlsx`
2. Ask:

   ```
   Show total sales by month
   ```
3. Agent generates SQL:

   ```sql
   SELECT month, SUM(sales)
   FROM uploaded_data
   GROUP BY month;
   ```
4. Results displayed in Streamlit

---

## 📈 Ideal Use Cases

* Business analytics
* Exploratory data analysis
* Non-technical data querying
* Rapid SQL prototyping
* AI-powered BI interface

---

## 🧑‍💻 Author

Built for AI + Data + Agentic workflow experimentation.

---
