## StockAgent: LLM-Driven Multi-Agent Stock Trading Simulator

StockAgent is a **multi-agent stock trading simulation system driven by large language models (LLMs)**. It is designed to study how investors’ trading behaviors and profitability change under different **external factors**, such as:

- **Macroeconomic conditions** (e.g., interest rate changes, monetary policy)
- **Policy changes and regulations**
- **Company fundamentals and financial reports**
- **Global events and news**

Unlike traditional backtesting or rule-based simulators, StockAgent uses **LLM-based agents** that reason, communicate, borrow, and trade in a stylized stock market. The framework aims to:

- **Simulate realistic trading behavior** under changing environments  
- **Quantify the impact of external factors** on trading and price dynamics  
- **Avoid test set leakage**, ensuring agents cannot use prior knowledge about the evaluation period  
- **Provide insights for LLM-based investment advice and stock recommendation**

---

## Key Features

- **Multi-agent LLM market**: Multiple heterogeneous agents (e.g., conservative, aggressive, balanced, growth-oriented) interact, borrow, and trade two stocks (`A` and `B`).
- **External factor modeling**:
  - Quarterly **financial reports** for each stock (fundamentals).
  - **Policy / macro events** (e.g., loan rate changes) injected at specific dates.
  - Forum-style **information exchange** between agents via natural language.
- **Loan and leverage dynamics**:
  - Agents decide whether to take loans of different maturities and interest rates.
  - Loan repayment and interest schedules can trigger bankruptcies or forced deleveraging.
- **Avoiding test-set leakage**:
  - Agents only see information generated within the simulation (financial reports, events, forum messages, price history).
  - No direct access to future or out-of-simulation data, reducing the risk of models exploiting prior real-market knowledge.
- **Pluggable LLM backends**:
  - Supports OpenAI GPT models (`gpt-*`) via `openai` API.
  - Supports Google Gemini models (`gemini-*`) via `google.generativeai`.
- **Rich logging and recording**:
  - Records stock prices, trades, agent daily states, and next-day estimates.
  - Custom logger under `log/custom_logger.py`.

---

## Project Structure

High-level relevant files:

- `main.py` – Entry point; runs the full market simulation loop.
- `agent.py` – Defines the `Agent` class (LLM-driven trading/loan behavior, posting, and estimation).
- `stock.py` – Stock price dynamics and financial report generation.
- `secretary.py` – Parses, validates, and constrains LLM outputs (loan decisions, trade actions, estimates).
- `record.py` – Utilities to record stocks, trades, and agent states to files (e.g., CSV/Excel).
- `util.py` – Global configuration (number of agents, dates, events, financial reports, loan parameters, API keys).
- `prompt/agent_prompt.py` – Prompt templates for agent decision-making and communication.
- `log/custom_logger.py` – Logging configuration.
- `requirements.txt` – Python dependencies.

---

## How It Works (Conceptual Overview)

1. **Initialization**
   - The simulation creates a `Secretary` and two `Stock` objects (`A` and `B`) with initial prices and parameters.
   - A population of LLM-driven `Agent` instances is constructed, each with:
     - Random initial portfolios (cash, stock holdings, debt).
     - A personality (e.g., conservative, aggressive).
     - Access to an LLM backend (GPT or Gemini).

2. **Daily loop**
   - For each simulated trading day:
     - Loan repayment and interest payments are processed.
     - Bankrupt agents are resolved and potentially removed from the market.
     - Pre-scheduled **macro / policy events** (e.g., interest rate changes) may occur and are broadcast as messages.
     - Each agent decides whether to **take a new loan** based on prompts that include its state and (optionally) recent forum messages and prices.

3. **Intra-day trading sessions**
   - Each day has several trading sessions.
   - Within each session:
     - Agents are randomly ordered.
     - Each agent receives a prompt describing:
       - Current day/session.
       - Its holdings and cash.
       - Current prices and order books (`stock_a_deals`, `stock_b_deals`).
       - Financial reports when applicable (on reporting days).
     - The LLM produces an **action**: buy, sell, or no action, including stock, amount, and price.
     - The system validates the action via the `Secretary` and then attempts to clear it against the order books. If matched, trades are executed and recorded.
     - At the end of each session, stock prices are updated from the last trade.

4. **End-of-day communication and estimation**
   - After all sessions:
     - Each agent generates a **next-day estimate** (e.g., whether they intend to buy/sell/loan) using an LLM prompt.
     - Agents also **post forum messages** that will be visible in subsequent decision prompts.
     - Records (prices, trades, agent states, estimates) are written out for analysis.

5. **Analysis**
   - By running simulations under different:
     - Macro / policy scenarios,
     - Financial report paths,
     - Agent model choices (e.g., different LLMs),
   - You can analyze:
     - Trading behavior patterns.
     - Price reaction rules and volatility.
     - Profitability distribution across agents and strategies.

---

## Installation

### 1. Environment

- **Python**: Recommended Python 3.8–3.10.
- Create and activate a virtual environment (optional but recommended):

```bash
python -m venv .venv
.\.venv\Scripts\activate  # on Windows
# source .venv/bin/activate  # on macOS / Linux
```

### 2. Install Dependencies

From the project root:

```bash
pip install -r requirements.txt
```

You will also need:

- `google-generativeai`
- `procoder`

If they are not already installed, run:

```bash
pip install google-generativeai procoder
```

---

## Configuration

Most configuration is in `util.py`:

- **API keys**:
  - `OPENAI_API_KEY` – Set to your OpenAI API key if using GPT models.
  - `GOOGLE_API_KEY` – Set to your Google Generative AI API key if using Gemini models.
- **Market settings**:
  - `AGENTS_NUM`: Number of agents.
  - `TOTAL_DATE`: Number of trading days to simulate.
  - `TOTAL_SESSION`: Trading sessions per day.
- **Initial conditions**:
  - `STOCK_A_INITIAL_PRICE`, `STOCK_B_INITIAL_PRICE`.
  - `MAX_INITIAL_PROPERTY`, `MIN_INITIAL_PROPERTY`.
- **Loan system**:
  - `LOAN_TYPE`, `LOAN_TYPE_DATE`, `LOAN_RATE`.
  - `REPAYMENT_DAYS`.
- **Financial reports and events**:
  - `FINANCIAL_REPORT_A`, `FINANCIAL_REPORT_B`: Quarterly fundamentals for each stock.
  - `SEASON_REPORT_DAYS`: Financial report release days.
  - `EVENT_1_DAY`, `EVENT_2_DAY`, `EVENT_1_MESSAGE`, `EVENT_2_MESSAGE`, and associated `EVENT_*_LOAN_RATE` for policy shocks.

**Important**: Do not commit real API keys. Keep `util.py` untracked or use environment variables / a separate config file in production settings.

---

## Running a Simulation

From the project root:

```bash
python main.py --model gemini-pro
```

or, for an OpenAI model (example):

```bash
python main.py --model gpt-4.1
```

Arguments:

- `--model`: Name of the LLM model to use.  
  - If it contains `"gpt"`, the system will route to the OpenAI API.  
  - If it contains `"gemini"`, it will use the Gemini API.

Simulation outputs (logs, trade records, price series, agent records) will be stored under logging and record paths defined in `log/` and `record.py`.

---

## Research Usage

StockAgent is intended as a **research framework** for:

- Studying **LLM agents’ trading behavior** and their sensitivity to:
  - Macroeconomic shocks and policy changes,
  - Company-specific fundamentals,
  - Peer communication and sentiment.
- Evaluating different **LLM models** under identical market conditions.
- Investigating how **removing prior knowledge** about test data affects strategy quality and overfitting risks.

Patterns discovered in simulations can inform:

- Design of **LLM-based investment assistants**.
- Construction of **recommendation systems** for stocks that consider macro, fundamental, and behavioral factors.

---

## Limitations & Notes

- This is a **simplified, stylized market**; it is not intended for direct trading or financial advice.
- The environment abstracts away many real-world market microstructure details.
- LLM outputs are constrained by prompt design and the `Secretary` checks, but can still produce noisy or unexpected behavior.

---

## Disclaimer

StockAgent is for **research and educational purposes only**.  
It does **not** constitute financial advice, and the authors and contributors are **not responsible** for any decisions made based on insights derived from these simulations.

