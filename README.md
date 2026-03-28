# ⚙️ Automated Document Analysis Workflow

An intelligent multi-chain AI application that transforms raw academic reports into concise summaries and actionable counselor insights. Built with **LangChain**, **Google Gemini**, and **Gradio**.

## 🌟 Overview

This application automates the transition from raw teacher notes to structured administrative and counseling data. By chaining two specialized Large Language Model (LLM) tasks, it ensures that critical information is both summarized for records and analyzed for student support.

---

## 🚀 Features

-   **Dual-Chain Architecture**:
    -   **Summarization**: Condenses extensive teacher notes into a single, professional paragraph.
    -   **Analytical Insight**: Acts as a school counselor to identify 3 key risk flags or areas for parental intervention.
-   **Interactive UI**: A sleek, web-based interface built with Gradio for real-time analysis.
-   **Powered by Gemini 2.5 Flash**: Optimized for speed and high-quality reasoning.
-   **Seamless Integration**: Designed to bridge the gap between raw data collection and administrative action.

---

## 🛠️ Workflow Architecture

The following diagram illustrates how data flows through the system:

```mermaid
graph TD
    A[Raw Teacher's Document] --> B(Chain 1: Summarization LLM)
    B --> C[Concise Summary Output]
    C --> D(Chain 2: Analysis & Action LLM)
    C -.-> F((Gradio UI Display))
    D --> E[Actionable Insights & Risk Flags]
    E -.-> F((Gradio UI Display))

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style D fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#bfb,stroke:#333,stroke-width:2px
```

---

## 📋 Prerequisites

Before running the application, ensure you have the following:

-   **Python 3.9+**
-   **Google Gemini API Key**: Obtain one from the [Google AI Studio](https://aistudio.google.com/).
-   **Libraries**: `langchain`, `langchain-google-genai`, `gradio`.

---

## ⚙️ Installation & Setup

### 1. Clone or Copy the Script
Ensure `multi_chain_task_py.py` is in your working directory.

### 2. Install Dependencies
Run the following command in your terminal:

```bash
pip install -qU langchain langchain-google-genai gradio
```

### 3. Configure API Key
The current script is configured for Google Colab (`userdata.get`). To run this locally, modify line 36 in `multi_chain_task_py.py`:

> [!IMPORTANT]
> **Locally (Windows/PowerShell):**
> You should set your API key as an environment variable or hardcode it (not recommended for production).
> ```python
> # Replace lines 35-36 with:
> os.environ["GOOGLE_API_KEY"] = "YOUR_GEMINI_API_KEY"
> ```

---

## 🖥️ Usage

1.  **Launch the App**:
    ```bash
    python multi_chain_task_py.py
    ```
2.  **Access the UI**: Open the local URL provided in your terminal (usually `http://127.0.0.1:7860`).
3.  **Analyze**:
    *   Paste your raw document (e.g., student observations) into the **Raw Document** box.
    *   Click **Run Workflow**.
    *   View the **Automated Summary** and **Counselor Analysis** side-by-side.

---

## 📄 License

This project is intended for educational and administrative purposes within academic environments.

---

> [!TIP]
> **Performance Tip**: Gemini 2.5 Flash is used for its incredible speed. For highly sensitive or complex psychological evaluations, consider upgrading the model to `gemini-1.5-pro` in the script.
