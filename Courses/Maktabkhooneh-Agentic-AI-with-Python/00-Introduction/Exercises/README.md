<div align="center">

# 🔌 API Foundations with Python

**Configure securely. Connect deliberately. Understand every response.**

Introduction exercises · Agentic AI with Python · Maktabkhooneh

[📓 Open the notebook](./00_API.ipynb) · [📚 Back to the chapter](../README.md) · [🎓 Course overview](../../README.md)

</div>

---

## 🧭 Overview

This exercise introduces the API layer behind LLM applications: loading credentials, configuring an OpenAI-compatible client, sending a prompt, and reading the generated text.

The annotated [**`00_API.ipynb` notebook**](./00_API.ipynb) contains examples for **AvalAI** and **GapGPT**, followed by an experimental custom HTTP transport. English Markdown explanations and Python comments walk through each step.

> **Scope:** These are small, standalone API experiments. They do not implement an agent loop, tool execution, persistent memory, or a fact-checking system.

## 📑 Contents

- [Learning objectives](#-learning-objectives)
- [Files in this directory](#-files-in-this-directory)
- [Environment setup](#-environment-setup)
- [Configure your .env file](#-configure-your-env-file)
- [Run the notebook](#-run-the-notebook)
- [Understand the examples](#-understand-the-examples)
- [Troubleshooting](#-troubleshooting)
- [Completion checklist](#-completion-checklist)
- [Further reading](#-further-reading)

## 🎯 Learning objectives

By following the notebook, you can learn to:

- Separate private credentials from executable Python code.
- Load settings with `python-dotenv` and retrieve them with `os.getenv(...)`.
- Distinguish an API credential, a provider endpoint, and a model identifier.
- Reuse the SDK interface with a compatible third-party gateway.
- Follow a prompt through `client.responses.create(...)` to `response.output_text`.
- Diagnose configuration, authentication, model-access, and transport problems.

## 📁 Files in this directory

```text
Exercises/
├── 00_API.ipynb   # Annotated API examples and execution walkthrough
├── README.md      # This setup and navigation guide
└── .env           # Local credentials; keep out of version control
```

The `.env` file is local configuration and should not be published to GitHub. Create it if it is missing from your checkout.

## 🛠️ Environment setup

### 1. Open a terminal in this directory

From the repository root:

```bash
cd Courses/Maktabkhooneh-Agentic-AI-with-Python/00-Introduction/Exercises
```

### 2. Create and activate an isolated environment

On Linux or macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install the basic notebook dependencies

```bash
python -m pip install openai python-dotenv ipykernel jupyterlab
```

| Dependency | Purpose |
| :--- | :--- |
| `openai` | API client interface used by the examples |
| `python-dotenv` | Loads `.env` settings into the process environment |
| `ipykernel` | Runs Python cells in a notebook kernel |
| `jupyterlab` | Opens and runs notebooks in the browser |
| `os` | Built-in Python module; no separate installation required |

Use course-provided pinned dependency versions if available. Select this environment as your editor's notebook kernel. If you install or change dependencies after starting a kernel, restart it.

> **🧪 Advanced dependency:** The last example imports `httpx2`. It is not part of this basic installation command. Verify the course's intended package and its compatibility before running that example; see [the transport notes](#5-custom-http-transport).

## 🔐 Configure your `.env` file

Create a plain text file named **`.env`** beside `00_API.ipynb`. Ensure your editor does not silently name it `.env.txt`.

Paste the following template and replace **every placeholder** with the corresponding provider's values:

```dotenv
# AvalAI configuration
AVALAI_API_KEY="REPLACE_WITH_YOUR_AVALAI_API_KEY"
AVALAI_BASE_URL="https://REPLACE_WITH_AVALAI_API_HOST/REPLACE_WITH_API_ROOT"

# GapGPT configuration
GAPGPT_API_KEY="REPLACE_WITH_YOUR_GAPGPT_API_KEY"
GAPGPT_BASE_URL="https://REPLACE_WITH_GAPGPT_API_HOST/REPLACE_WITH_API_ROOT"
```

**The URLs above are placeholders, not working endpoints.** Obtain the actual key and OpenAI-compatible API root from each provider's dashboard and documentation.

| Setting | Meaning | Important detail |
| :--- | :--- | :--- |
| `AVALAI_API_KEY` | Private AvalAI credential | Must belong to the AvalAI account you intend to use |
| `AVALAI_BASE_URL` | AvalAI API root | Use its documented API endpoint, not its website homepage |
| `GAPGPT_API_KEY` | Private GapGPT credential | Must belong to the GapGPT account you intend to use |
| `GAPGPT_BASE_URL` | GapGPT API root | Use the root documented for the required API interface |

### Configuration rules

- Preserve variable names and capitalization exactly as shown.
- Keep each provider's key paired with that provider's endpoint.
- Supply the API root rather than a full `/responses` request URL. Include a version path only if the provider documents it.
- Set both pairs to run both sections, or configure one pair and skip the other provider's cells.
- These examples explicitly read provider-specific variables. Setting only `OPENAI_API_KEY` does not supply those four values.
- Do not put Python code inside `.env`; it contains configuration assignments only.

### How the notebook finds configuration

The initialization cell calls `load_dotenv()` without an explicit file path. In ordinary notebook use, discovery starts from the kernel's working directory and searches upward. Launching Jupyter from this `Exercises` directory helps ensure the adjacent `.env` is found.

An editor may start its kernel elsewhere. If configuration is missing, check the kernel's working directory rather than assuming it matches the notebook's location.

Existing process environment variables take precedence by default. After changing `.env`, restart the kernel and rerun initialization. Also update or remove conflicting variables inherited from your shell or editor.

### Keep credentials private

The repository's `.gitignore` lists `.env`, `.env.*`, and virtual-environment directories. Ignore rules do not remove files already tracked by Git.

Never paste real API keys into notebook cells, saved outputs, screenshots, issue reports, or commits. If a key has been exposed, revoke or rotate it through its provider. You can check whether this local file is tracked without printing its contents:

```bash
git ls-files -- .env
```

When run from this directory, no output means this `.env` is not tracked. This does not inspect earlier Git history.

## ▶️ Run the notebook

Start JupyterLab from this directory:

```bash
python -m jupyterlab
```

Open [**`00_API.ipynb`**](./00_API.ipynb), choose the environment prepared above, and follow this order:

| Step | Action | Why it matters |
| :--- | :--- | :--- |
| 1 | Run the imports and `load_dotenv()` cell | Makes configuration available to the following cells |
| 2 | Run the client initialization for your chosen provider | Assigns credentials and endpoint to `client` |
| 3 | Run that provider's request cell | Sends the prompt and receives a response |
| 4 | Inspect the newly printed text | Confirms what this execution returned |
| 5 | Run other examples selectively | Avoids unintended requests while debugging |

> **💡 Notebook state matters:** Both provider sections reuse `client` and `response`. The last executed assignment wins. Before rerunning an earlier request, rerun its intended provider's client cell so the request goes to the expected endpoint.

Each request sends its prompt to the selected provider and may consume account credit. A stored output is a record of an earlier execution; it does not verify your current environment. The printed “Now connected” messages are local status messages, not authentication or network tests.

## 🔎 Understand the examples

### 1. Configuration and imports

The first cell imports `load_dotenv`, `OpenAI`, and `os`, then loads environment configuration. Later calls to `os.getenv(...)` retrieve each setting; an absent variable returns `None`. The notebook does not add a separate validation layer for these values.

### 2. AvalAI: a nature poem

The AvalAI section constructs a client using `AVALAI_API_KEY` and `AVALAI_BASE_URL`, then requests a short poem with the existing model identifier **`gpt-4o-mini`**.

The call passes a model name and input prompt to `client.responses.create(...)`. The returned object is stored in `response`, and `print(response.output_text)` displays its generated text. Exact wording may differ across executions.

### 3. GapGPT: a country-name prompt

The next section replaces `client` with GapGPT configuration and uses the existing provider-specific model alias **`gapgpt-deepseek-v4.1-flash`**. It also supplies `reasoning={"effort": "none"}`.

Model aliases, Responses API support, and accepted reasoning settings depend on the provider and account. This repository does not establish that these identifiers or options are currently available to every user.

The question about the “oldest country” has no definition supplied and explicitly mentions Iran. The generated answer illustrates an API response; it is not evidence that the historical claim is correct. No research or verification tool is invoked.

### 4. GapGPT: a short bedtime story

A fresh GapGPT client sends a prompt requesting a four-line story. No conversation history or previous response ID is attached, so the earlier country question is not supplied as context.

The four-line constraint is a prompt instruction; Python does not validate the returned line count. The original code's comment about other providers assumes a compatible gateway: using this SDK does not make every provider's native API interchangeable.

### 5. Custom HTTP transport

The advanced example:

1. Imports `httpx2`.
2. Creates `httpx2.Client(...)` with `Accept-Encoding: identity`.
3. Passes that object as the SDK's `http_client`.
4. Creates another GapGPT client and sends another country-name prompt.

The header requests an uncompressed HTTP representation. It does not change model reasoning or guarantee a solution to connection problems.

**Compatibility must be checked:** `httpx2` is the literal module name in the notebook. Do not assume it is the standard `httpx` module, or that its client type is accepted by the installed OpenAI SDK. Verify the intended dependency, its trusted source, and the SDK transport requirements before running. The basic examples can be explored independently of this cell.

This final request omits the explicit `reasoning` setting used earlier. Provider defaults determine the effective behavior. The sample also does not explicitly close its custom HTTP client; a production adaptation should manage that resource's lifetime.

## 🧰 Troubleshooting

| Symptom | Likely area to inspect | Next action |
| :--- | :--- | :--- |
| `ModuleNotFoundError: dotenv` or `openai` | Active kernel environment | Install the corresponding dependency in that environment and restart the kernel |
| Missing API key | Configuration loading | Check `.env` naming, variable spelling, working directory, and inherited environment settings |
| `401` / authentication failure | Credentials | Verify the key, selected provider, and whether the key has been revoked |
| `403` / access denied | Account permissions | Check provider access restrictions and model permissions |
| `404` / route or model not found | Endpoint and model support | Check the API root, Responses API availability, and model alias |
| `400` / invalid request | Parameter compatibility | Check whether the provider/model accepts the supplied fields, including reasoning settings |
| `429` / rate or quota limit | Credit and usage limits | Review provider quota, balance, and retry guidance |
| Timeout / connection failure | Network and service | Inspect endpoint address, DNS, proxy settings, and provider status |
| Missing `responses` attribute | SDK version | Check whether the installed version exposes the Responses API |
| `httpx2` import or client-type error | Advanced transport dependency | Verify the intended package and SDK compatibility before running that cell |
| Request seems to use the wrong provider | Persistent notebook state | Rerun the correct client initialization immediately before the request |

Redact secrets, authorization headers, and private request content before sharing tracebacks or diagnostics.

## ✅ Completion checklist

- [ ] The notebook uses the intended Python environment.
- [ ] Required dependencies are installed in that environment.
- [ ] `.env` contains real configuration for the provider section being run.
- [ ] Initialization and the matching client cell run before the request.
- [ ] A newly executed request returns successfully.
- [ ] Generated factual claims are checked separately when accuracy matters.
- [ ] Credentials and sensitive outputs are excluded from shared files.
- [ ] The advanced transport is used only after its compatibility is understood.

## 📚 Further reading

- [Annotated API notebook](./00_API.ipynb) — detailed explanations next to the executable examples.
- [Official OpenAI Python SDK documentation](https://developers.openai.com/api/reference/python) — SDK reference for the client and response pattern.
- Your provider's own documentation — authoritative source for endpoint URLs, supported models, API compatibility, access, and billing.
- [Introduction chapter](../README.md) · [Course overview](../../README.md).

---

**Next step:** Configure one provider, run its basic example, and follow the request from environment variables to the newly generated text.
