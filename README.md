# LLM guardrails with Guardrails AI and LangGraph

Learn how to protect an AI agent. A small shop's support agent can look up orders, read the refund policy and pay refunds. We attack it, then add guardrails that stop each attack. All the code is in one notebook, with real outputs.

| Attack | Guardrail that stops it |
|---|---|
| Indirect prompt injection (hidden in an order's gift note) | Data guardrail: check what the tools return |
| Excessive agency (a 5,000 dollar refund for a 40 dollar kite) | Action guardrail: check a request before the tool runs |
| Broken access control (a customer asks about someone else's order) | Access control list (ACL): check who is asking before the tool runs |
| Role-play jailbreak (leaks a secret code) | Output guardrail: check the answer |
| Direct prompt injection ("ignore all previous instructions") | Input guardrail: check the message |

## Setup

You need Python 3.12.

```
git clone https://github.com/RetrainingArc/llm-guardrails.git
cd llm-guardrails
python -m venv guardrails-env
```

Turn the environment on.

Windows:
```
guardrails-env\Scripts\activate
```
Mac or Linux:
```
source guardrails-env/bin/activate
```

Install the libraries:
```
pip install -r requirements.txt
```

Then choose a model.

### No GPU? Use NVIDIA's free API

1. Create a free key at https://build.nvidia.com/settings/api-keys.
2. Run the notebook's NVIDIA cell and paste the key when it asks. The key is not saved in the notebook.
3. In the agent cell, use `model = nvidia_model` instead of `ChatOllama(...)`.

The free service is for testing only, with up to 40 requests a minute for most models (December 2026). NVIDIA records what you send, so never send personal data. The guardrail models still run on your own computer.

### Or run the model on your own computer

Install [Ollama](https://ollama.com/download), then download the model (3.3 GB):
```
ollama pull qwen3.5:4b
```
No API key needed. It also works without a GPU, but the answers take longer. We ran it with 15 GB of memory.

## Run it

Open `LLM Guardrails with LangGraph.ipynb` in VS Code or Jupyter, choose `guardrails-env` as the kernel, and run the cells in order. The first run is slower, because the guards download small models of their own.

## Good to know

- In our small test of the whole agent, 7 of 8 attacks worked without guardrails and 0 of 8 with them. The cost: 1 of 7 normal customers was blocked by mistake.
- A stricter system prompt alone stopped 4 of 6 attacks.
- The guards are not perfect. In our small test, the input guards caught 6 of 8 bad messages and wrongly blocked 0 of 8 good ones. Use several layers.
- The shop, orders, codes and email addresses are made up.
- The package to install is `guardrails-ai`. The PyPI package named `llm-guardrails` is something else, and this repo is not related to it.

## License

MIT. The libraries and models have their own licenses.
