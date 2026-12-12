<div align="center">

# 📚 Lesson Notebooks · API Fundamentals

**Original course examples by Alireza Akhavanpour**

Agentic AI with Python · Maktabkhooneh · Class.Vision

[🧭 Chapter guide](../README.md) · [🧪 Practice exercises](../Exercises/README.md) · [🔗 Instructor's repository](https://github.com/Alireza-Akhavan/Agentic_AI)

</div>

---

## ✍️ Authorship and source

The two notebooks in this directory are **verbatim copies of Alireza Akhavanpour's course notebooks**, downloaded from his [Agentic_AI repository](https://github.com/Alireza-Akhavan/Agentic_AI). They are retained here as lesson references while following [Agentic AI with Python on Maktabkhooneh](https://maktabkhooneh.org/course/آموزش-agentic-ai-پایتون-mk15783/).

**Credit for the original lesson code and notebook explanations belongs to the instructor and the original contributors.** These files are not independent implementations by this repository's maintainer. This README supplies local navigation, setup guidance, and observations about the preserved examples.

The local notebook files were checked byte-for-byte against upstream commit [`ac9a9b0`](https://github.com/Alireza-Akhavan/Agentic_AI/tree/ac9a9b08114c49a4c1b671821d0e4c3e1e137a7e) on **December 12, 2026**. Both matched exactly at that revision.

| Local notebook | Original source at the verified revision |
| :--- | :--- |
| [00_01_openai_api_tutorial.ipynb](./00_01_openai_api_tutorial.ipynb) | [Instructor's API tutorial](https://github.com/Alireza-Akhavan/Agentic_AI/blob/ac9a9b08114c49a4c1b671821d0e4c3e1e137a7e/00_01_openai_api_tutorial.ipynb) |
| [00_02_openai_api_dotenv.ipynb](./00_02_openai_api_dotenv.ipynb) | [Instructor's dotenv tutorial](https://github.com/Alireza-Akhavan/Agentic_AI/blob/ac9a9b08114c49a4c1b671821d0e4c3e1e137a7e/00_02_openai_api_dotenv.ipynb) |

For upstream updates, consult the instructor's repository. Attribution here does not assign a new license to the copied material; retain the original authorship and any applicable upstream notices or terms.

## 📑 Contents

- [Notebook guide](#-notebook-guide)
- [Environment setup](#-environment-setup)
- [Configure .env for the lessons](#-configure-env-for-the-lessons)
- [Execution notes for the original code](#-execution-notes-for-the-original-code)
- [Lessons versus exercises](#-lessons-versus-exercises)
- [Troubleshooting](#-troubleshooting)
- [References](#-references)

## 📓 Notebook guide

### 01 · First API requests

[**Open `00_01_openai_api_tutorial.ipynb`**](./00_01_openai_api_tutorial.ipynb)

The first notebook walks through:

1. An introduction to API credentials and provider access.
2. Installing the `openai` package.
3. Creating an `OpenAI` client using an inline placeholder key.
4. Sending Persian `system` and `user` messages with `client.chat.completions.create(...)`.
5. Reading generated text through `response.choices[0].message.content`.
6. Creating a second client with an explicit GapGPT endpoint.
7. Inspecting input, output, and total token usage through `response.usage`.

The original direct-client example uses `gpt-4o-mini`; its GapGPT example requests `claude-sonnet-4-6`. These are identifiers present in the copied code, not a guarantee of current model access. The selected provider must support the requested model and Chat Completions interface.

> **🔐 Inline-key example:** `sk-proj-...` and `sk-...` are placeholders. Merely creating `.env` does not replace these explicit arguments, and this notebook does not call `load_dotenv()`. Study the example as supplied; for hands-on credential loading, use the second notebook or the separate exercise. Avoid inserting real credentials into lesson files that will be shared or committed.

### 02 · Environment-based configuration

[**Open `00_02_openai_api_dotenv.ipynb`**](./00_02_openai_api_dotenv.ipynb)

The second notebook moves configuration into `.env`:

1. Installs `openai` and `python-dotenv`.
2. Describes the local environment file.
3. Includes a cell that creates or updates a `.gitignore` entry for `.env`.
4. Imports the dependencies and calls `load_dotenv()`.
5. Constructs `OpenAI()` without explicit credentials.
6. Sends a Persian motivational-sentence prompt using `gpt-4o-mini`.

The client reads its default settings from `OPENAI_API_KEY` and, when provided, `OPENAI_BASE_URL`. Text is returned through the Chat Completions response structure used in the first lesson.

## 🛠️ Environment setup

From the repository root, open a terminal in this directory:

```bash
cd Courses/Maktabkhooneh-Agentic-AI-with-Python/00-Introduction/Lessons
```

Use a dedicated Python environment and install the dependencies:

```bash
python -m pip install openai python-dotenv ipykernel jupyterlab
```

For virtual-environment creation commands on Linux, macOS, or Windows, see the [exercise setup guide](../Exercises/README.md#-environment-setup). Create or select your environment deliberately, then choose its kernel in your notebook editor.

Launch Jupyter from `Lessons`:

```bash
python -m jupyterlab
```

The original notebooks also contain `!pip install ...` cells. The terminal command above makes the interpreter choice explicit; check the selected kernel if an import still fails.

## 🔐 Configure `.env` for the lessons

For the **second** notebook, place `.env` beside the two lesson files:

```text
Lessons/
├── 00_01_openai_api_tutorial.ipynb
├── 00_02_openai_api_dotenv.ipynb
├── README.md
└── .env                              # Local only; never commit credentials
```

### Direct OpenAI configuration

```dotenv
OPENAI_API_KEY="REPLACE_WITH_YOUR_OPENAI_API_KEY"
```

Use the intended account's credentials. For the direct-service example, ensure an unintended `OPENAI_BASE_URL` is not inherited from your shell or editor.

### Compatible gateway configuration

```dotenv
OPENAI_API_KEY="REPLACE_WITH_YOUR_GATEWAY_API_KEY"
OPENAI_BASE_URL="https://REPLACE_WITH_GATEWAY_HOST/REPLACE_WITH_API_ROOT"
```

The URL above is a placeholder. Use the actual API root documented by the selected gateway and pair it with that gateway's key. The first notebook contains a GapGPT endpoint as part of the instructor's example; confirm current endpoint details, model support, access, and billing with the provider before running requests.

| Variable | Used by the dotenv lesson | Relationship to the exercise |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | Default credential for `OpenAI()` | The exercise explicitly reads different provider-specific names |
| `OPENAI_BASE_URL` | Optional endpoint override for `OpenAI()` | The exercise passes `AVALAI_BASE_URL` or `GAPGPT_BASE_URL` explicitly |

**The adjacent `Exercises/.env` is not a substitute for `Lessons/.env`.** They are sibling directories, and the notebooks expect different variable names. Avoid copying configuration blindly between them.

In ordinary notebook use, `load_dotenv()` searches from the kernel's working directory upward. Launching from `Lessons` helps it find the adjacent file. Existing process variables take precedence by default; after changing settings, restart the kernel, resolve conflicting inherited variables, and rerun initialization.

## ▶️ Execution notes for the original code

### Import order in the dotenv notebook

The original `.gitignore` cell calls `os.path.exists(...)` **before the later cell imports `os`**. A clean top-to-bottom run can therefore stop with:

```text
NameError: name 'os' is not defined
```

To follow the lesson without modifying its source, run the existing imports / `load_dotenv()` cell first, then return to the `.gitignore` cell, and continue with client initialization and the request. Load the intended configuration before creating the client. This is an observation about the preserved source, not a claim that the notebook has been fixed.

### Local file writes

The `.gitignore` cell writes a file relative to the **kernel's working directory**. Check that directory before running it. The repository-level `.gitignore` already excludes `.env`; a lesson-directory `.gitignore` is not needed to add the same protection. Ignore rules do not untrack a file committed earlier.

### Stateful execution

Both notebooks reuse `client` and `response`. The first lesson switches from a direct-style client to a gateway client, and its final token-usage cell reads whichever response was assigned most recently. Rerun the matching client and request cells before interpreting output. Use a fresh kernel when changing notebooks to avoid depending on imports or variables left by another lesson.

### Requests and historical outputs

A client-ready message is a local print, not proof of successful authentication. Each request sends its prompt to the selected endpoint and may consume credit. Stored outputs do not confirm a new execution succeeded. Generated text and token counts may differ between runs.

The instructor's original Markdown includes provider, access, and payment references. They are retained as source material; check current service details directly rather than treating historical notebook wording as a current availability guarantee.

## 🔄 Lessons versus exercises

| Area | Purpose | API pattern | Configuration |
| :--- | :--- | :--- | :--- |
| `Lessons/` | Original instructor notebooks preserved for study | Chat Completions: `client.chat.completions.create(...)` | Inline placeholders in lesson 01; `OPENAI_*` defaults in lesson 02 |
| [Exercises/](../Exercises/README.md) | Maintainer's separate practice notebook with added English explanations | Responses: `client.responses.create(...)` | Explicit `AVALAI_*` and `GAPGPT_*` variables |

The two API interfaces have different request and response structures. The lessons use a `messages` list and read `response.choices[0].message.content`; the exercise supplies `input` and reads `response.output_text`. Provider compatibility must be established for the interface actually used.

## 🧰 Troubleshooting

| Symptom | What to inspect |
| :--- | :--- |
| `NameError: os is not defined` in the `.gitignore` cell | Run the existing imports cell first, as explained above |
| Missing `openai` or `dotenv` module | Install in the selected kernel environment and restart it |
| Placeholder key is rejected in lesson 01 | Its explicit inline argument is not populated from `.env`; use the environment-based lesson for local practice |
| Missing key in lesson 02 | Exact `OPENAI_API_KEY` name, `.env` location, and kernel working directory |
| Requests reach an unexpected endpoint | Inherited `OPENAI_BASE_URL`, stale environment settings, and the most recently assigned client |
| Authentication / permission failure | Key-provider pairing and account permissions |
| Unsupported model or parameter | Current provider documentation and the Chat Completions models accessible to the account |
| Rate limit, quota, or timeout error | Provider usage limits, credit, endpoint address, and network conditions |
| Token usage looks unrelated | Which request last assigned `response` in the current kernel |

Redact secrets and private request content from any diagnostics you share.

## 📚 References

- [Alireza Akhavanpour on GitHub](https://github.com/Alireza-Akhavan).
- [Original Agentic_AI repository](https://github.com/Alireza-Akhavan/Agentic_AI) and [verified source revision](https://github.com/Alireza-Akhavan/Agentic_AI/tree/ac9a9b08114c49a4c1b671821d0e4c3e1e137a7e).
- [Agentic AI with Python — Maktabkhooneh](https://maktabkhooneh.org/course/آموزش-agentic-ai-پایتون-mk15783/).
- [Official OpenAI Python SDK documentation](https://developers.openai.com/api/reference/python).
- [Chapter guide](../README.md) · [Practice guide](../Exercises/README.md).
