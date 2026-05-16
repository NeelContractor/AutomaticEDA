# AutomateEDA — Agentic EDA Pipeline

An AI-powered automated Exploratory Data Analysis (EDA) tool that uses LangChain agents with OpenRouter's free LLM models to analyze any CSV dataset.

## How It Works

1. **Load a CSV** — point the pipeline at any dataset (e.g., `train.csv`)
2. **Agent-driven analysis** — a LangGraph `create_react_agent` agent equipped with EDA tools inspects the data step by step
3. **Generates a written report** — the agent produces a summary of key findings, distributions, outliers, correlations, and more

### EDA Tools Available to the Agent

| Tool                       | Description                                             |
| -------------------------- | ------------------------------------------------------- |
| `get_shape`                | Returns number of rows and columns                      |
| `get_dtypes`               | Data types + null counts and percentages                |
| `get_summary_stats`        | Descriptive statistics (mean, std, min, max, quartiles) |
| `detect_outliers`          | IQR and Z-score outlier detection for a numeric column  |
| `get_correlations`         | Correlation matrix for all numeric columns              |
| `get_value_counts`         | Value counts (top 10) for a categorical column          |
| `plot_distribution`        | Histogram + KDE plot saved to disk                      |
| `plot_correlation_heatmap` | Correlation heatmap saved to disk                       |

## Getting Started

### Prerequisites

- Python 3.11+
- An OpenRouter API key ([get one free](https://openrouter.ai/keys))

### Setup

```bash
# Clone the repo
git clone <repo-url>
cd AutomateEDA

# Install dependencies
pip install pandas matplotlib seaborn scipy langchain-openai langchain-core langgraph python-dotenv

# Add your OpenRouter API key
echo "API_KEY=your_key_here" > .env
```

### Usage

Open and run the notebook:

```bash
jupyter notebook main.ipynb
```

The pipeline will:

1. Load `train.csv` (Titanic dataset included by default)
2. Run the agent through shape → dtypes → stats → outliers → correlations → plots
3. Print a final EDA report with key findings

### Configuration

In the second code cell of `main.ipynb`, you can:

- **Change the model** — swap `MODEL` to any [free OpenRouter model](https://openrouter.ai/models) (e.g., `meta-llama/llama-3.3-70b-instruct:free`)
- **Use a different dataset** — call `run_eda_pipeline("your_file.csv")` with any CSV path

## Project Structure

```
AutomateEDA/
├── main.ipynb      # Jupyter notebook with the full pipeline
├── train.csv       # Sample Titanic dataset
├── .env            # API key (not committed to git)
└── README.md       # This file
```

## Notes

- The notebook uses OpenRouter's free tier — no credit card required.
- Generated plots (e.g., `plot_*.png`, `plot_correlation_heatmap.png`) are saved to the project directory.
- All kernel output cells are cleared before commit — run the notebook from scratch to see results.
