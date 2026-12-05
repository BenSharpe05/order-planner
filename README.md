# Order Planner

An AI agent that turns a messy customer email into a checked, priced delivery plan that a colleague can approve.

Built solo in 3 hours as a case exercise for an AI engineering interview. The scenario is a builders' merchant trade desk, with Travis Perkins as the example company. **All products, prices, stock and customers are invented, and this project has no affiliation with Travis Perkins.**

▶ See it run, with a write-up: https://bensharpe.ben-sharpe.workers.dev/work/order-planner/

## What it does

```
"hiya, can we get 2 pumps and 60 cement,
 keep it under £200, need it by 8am tmrw"
        │
        ▼
   AI agent (Gemini) ──calls──► search_catalog · get_stock_and_delivery · validate_plan
        │
        ▼
  A plan (or options, if it can't be done as asked), with every number checked by code
        │
        ▼
  A colleague approves or rejects it. The agent never contacts the customer.
```

## How it works

- **Agent loop (`agent.py`):** sends the email, the rules and the tool descriptions to the model, runs each tool the model asks for, and repeats until it gives a final answer. It has a step limit so it can't loop forever, and it falls back to another model if one is busy.
- **Tools (`tools.py`):**
  - `search_catalog` finds products.
  - `get_stock_and_delivery` returns stock by location and the delivery services.
  - `validate_plan` checks a plan against stock, cut-off times, deadlines and the delivery budget, and works out every total.
- **The model never does the maths.** The final answer is re-checked with `validate_plan` before it's shown, so every number on screen comes from code, not from the model.
- **When an order can't be met as asked,** it offers options for a person to choose from instead of guessing.
- **Screen (`app.py`):** a Streamlit app that shows the inbox, each step the agent takes as it happens, the plan, and a drafted reply.
- **Data (`data.py`):** a small mock catalogue, stock levels and delivery services.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

**Replay mode** plays back recorded real runs (`recordings/A.json`, `B.json`, `C.json`). It needs no API key and costs nothing.

**Live mode** calls the model. To use it, add a Gemini API key to `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your-key"
```

From the terminal:

```bash
python agent.py --check     # test the key and each model
python agent.py C           # run email C and print each step
python agent.py C --save    # the same, and save the run for replay
```

## Stack

Python, Streamlit, and Google Gemini through its OpenAI-compatible API, with tool calling. Because it uses that API, moving to another provider means changing three settings, not the code.
