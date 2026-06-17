# 📈 AI Equity Research Agent & Financial Modeler

An automated financial analysis pipeline that bridges AI and quantitative finance. The agent ingests financial statements, SEC filings, and earnings call transcripts via RAG (Retrieval-Augmented Generation), performs deterministic valuation modeling, and drafts institutional-grade investment research reports.

---

## 📊 Project Highlights
* **Deterministic Valuation**: Separates mathematical modeling from LLM drafting, routing calculations through a robust Python engine to eliminate LLM math hallucinations.
* **Banking-Specific DCF**: tailors valuation to banks by implementing a **Free Cash Flow to Equity (FCFE)** model with Basel III CET1 regulatory capital restrictions (deposits treated as operational inputs rather than standard debt).
* **Multi-Model Blend**: Blends FCFE, Gordon Growth, and Price-to-Book (P/B) multiple valuations to generate a final objective price target.
* **Agentic Writing**: Orchestrates an LLM agentic workflow to draft sections like the investment thesis, business overview, risks, and industry outlook.
* **Automated Exporters**: Automatically formats and exports final reports to Markdown, PDF, and WordPress draft formats.

---

## 🛠️ Tech Stack & Services
* **Artificial Intelligence**: LLM Orchestration, RAG (Retrieval-Augmented Generation)
* **Finance**: yfinance (Yahoo Finance API), SEC annual reports, Earnings transcripts
* **Languages & Libraries**: Python, Pandas, NumPy, ReportLab (PDF export)

---

## ⚙️ How it Works

1. **RAG Ingestion**: Ingests the target ticker's historical reports and transcripts.
2. **Quantitative Valuation**: Runs a Python DCF script to calculate FCFE, CET1 levels, Gordon growth, and P/B multiples.
3. **Drafting Section by Section**:
   * **Slide 17 (DCF Valuation)**: Explains valuation metrics and final blended target.
   * **Slide 18 (Balance Sheet Projection)**: Details balance sheet forecasts (e.g., Asset growth, Loan growth) linked to future Book Value.
4. **Synthesis & Validation**: Integrates qualitative research with mathematical price targets, verifying that the text aligns perfectly with the quantitative output.

---

## 📁 Repository Structure
* `/` - Root folder containing the project overview and reports.
* `LLm Project.docx` - Conceptual design slides and Q&A preparations for technical/financial reviews.
