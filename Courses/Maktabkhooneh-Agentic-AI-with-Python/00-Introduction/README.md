<div align="center">

# 🚀 Chapter 00 · Introduction

**From the instructor's first API examples to local provider experiments**

Agentic AI with Python · Alireza Akhavanpour · Maktabkhooneh

[📚 Lessons](./Lessons/README.md) · [🧪 Exercises](./Exercises/README.md) · [🎓 Course overview](../README.md) · [🔗 Original course code](https://github.com/Alireza-Akhavan/Agentic_AI)

</div>

---

## 🧭 Chapter overview

This directory collects the introductory API materials used while following [Alireza Akhavanpour's Agentic AI with Python course on Maktabkhooneh](https://maktabkhooneh.org/course/آموزش-agentic-ai-پایتون-mk15783/).

The current files focus on the foundation needed before building agents: credentials, provider endpoints, model requests, generated text, and configuration through `.env`. The lesson notebooks demonstrate **Chat Completions**; the separate practice notebook explores the **Responses API** through AvalAI and GapGPT.

These examples establish API access patterns. The chapter's current notebooks do not implement an autonomous agent, tool loop, memory system, or multi-agent workflow.

## ✍️ Authorship at a glance

| Material | Origin and role |
| :--- | :--- |
| `Lessons/00_01_openai_api_tutorial.ipynb` | Original instructor notebook, copied verbatim from Alireza Akhavanpour's repository |
| `Lessons/00_02_openai_api_dotenv.ipynb` | Original instructor notebook, copied verbatim from the same source |
| `Exercises/00_API.ipynb` | Repository maintainer's separate practice notebook; English explanations and comments were added with assistant support |
| Chapter and folder READMEs | Local navigation, setup guidance, and explanatory documentation |

**The copied lesson code and original explanations are credited to Alireza Akhavanpour and the original contributors.** They are not independent reimplementations by this repository's maintainer. This is a personal learning repository, not the instructor's official repository.

Both lesson files were verified byte-for-byte against upstream commit [`ac9a9b0`](https://github.com/Alireza-Akhavan/Agentic_AI/tree/ac9a9b08114c49a4c1b671821d0e4c3e1e137a7e) on **December 12, 2026**. See the [lesson guide](./Lessons/README.md#-authorship-and-source) for direct source links. Attribution does not replace applicable upstream notices or terms.

## 📁 Directory map

```text
00-Introduction/
├── README.md
├── Lessons/
│   ├── README.md
│   ├── 00_01_openai_api_tutorial.ipynb
│   └── 00_02_openai_api_dotenv.ipynb
├── Exercises/
│   ├── README.md
│   └── 00_API.ipynb
└── Mini-Projects/
    └── README.md
```

Local `.env` files and virtual environments are omitted from this tracked-content map.

| Directory | What is currently available | Start here |
| :--- | :--- | :--- |
| **Lessons** | Two original course notebooks and their local reading/setup guide | [Lesson README](./Lessons/README.md) |
| **Exercises** | API practice with AvalAI, GapGPT, configuration, and a custom transport example | [Exercise README](./Exercises/README.md) |
| **Mini-Projects** | A placeholder README; no mini-project implementation is currently present | [Mini-project area](./Mini-Projects/README.md) |

## 📓 Notebook index

| Order | Notebook | Main focus |
| :--- | :--- | :--- |
| 1 | [First API tutorial](./Lessons/00_01_openai_api_tutorial.ipynb) | Client construction, Persian messages, direct-style and gateway examples, text extraction, token usage |
| 2 | [Configuration with dotenv](./Lessons/00_02_openai_api_dotenv.ipynb) | Moving credentials into `.env`, loading environment defaults, and sending a Chat Completions request |
| 3 | [API practice](./Exercises/00_API.ipynb) | Explicit provider configuration, Responses requests, reasoning options, and an advanced HTTP transport experiment |

File presence and saved outputs do not establish that the lessons have been completed or that every example currently runs against a provider. The index describes content, not a completion claim.

## 🛤️ Suggested learning sequence

1. **Read the first lesson.** Identify the credential, endpoint, model name, message roles, returned text, and token-usage fields. Its inline keys are placeholders.
2. **Prepare the environment-based lesson.** Follow the [Lessons README](./Lessons/README.md) for dependencies, `.env`, and the original import-order caveat before execution.
3. **Run one intended provider path.** A client-ready print is not an API test; inspect a newly returned response.
4. **Explore the practice notebook.** Follow the [Exercises README](./Exercises/README.md), configure its distinct variable names, and run examples selectively.
5. **Compare the API interfaces.** Trace how Chat Completions and Responses represent inputs and return text.

A suitable Python environment, notebook kernel, and provider credentials are needed for live requests. Model access, endpoint compatibility, and charges depend on the selected provider. Full installation commands are maintained in the folder guides.

## 🔐 Configuration boundaries

The lesson and exercise notebooks use **different environment-variable conventions**:

| Area | Configuration | API interface | Text extraction |
| :--- | :--- | :--- | :--- |
| Lesson 01 | Inline placeholder credentials; explicit gateway URL in its gateway example | `client.chat.completions.create(...)` | `response.choices[0].message.content` |
| Lesson 02 | `OPENAI_API_KEY` and optional `OPENAI_BASE_URL`, loaded from `.env` | `client.chat.completions.create(...)` | `response.choices[0].message.content` |
| Practice | `AVALAI_API_KEY`, `AVALAI_BASE_URL`, `GAPGPT_API_KEY`, `GAPGPT_BASE_URL` | `client.responses.create(...)` | `response.output_text` |

Keep a lesson `.env` in `Lessons` and an exercise `.env` in `Exercises` when following the supplied setup guides. These sibling directories do not automatically share an adjacent configuration file. A notebook's kernel working directory and inherited environment also affect configuration loading.

Never commit real keys or sensitive outputs. The first lesson's explicit placeholder arguments are not replaced simply by adding `.env`; the second lesson is the environment-based example.

## ⚠️ Notes before execution

- **Original import order:** The second lesson's `.gitignore` cell uses `os` before the later import cell. Read the [documented execution workaround](./Lessons/README.md#-execution-notes-for-the-original-code). The original code is preserved.
- **File writes:** That `.gitignore` cell creates or updates a file in the kernel's working directory.
- **Notebook state:** Reused `client` and `response` variables refer to the most recently executed assignments. Initialize the intended provider before each request and use a fresh kernel when changing notebooks.
- **Provider support:** Model names, reasoning options, and compatibility with Chat Completions or Responses must be checked with the selected service.
- **Advanced transport:** The practice notebook imports `httpx2` in its final example. Verify the intended dependency and SDK compatibility before running it.
- **Output interpretation:** Generated country-name answers are prompt demonstrations, not verified historical findings. Story-format instructions are not enforced by Python validation.

## 🎯 Concepts to take away

After studying and running the relevant examples, you should be able to explain:

- How a secret key differs from an API base URL and a model identifier.
- How `.env`, process variables, and client initialization interact.
- Why creating a client is different from receiving a successful API response.
- How the two API interfaces represent input and generated text.
- How notebook state and execution order can affect provider selection.
- How original course materials and personal practice are attributed separately.

These are learning objectives rather than a record of demonstrated mastery.

## 📚 Sources and navigation

- [Course page — Agentic AI with Python](https://maktabkhooneh.org/course/آموزش-agentic-ai-پایتون-mk15783/).
- [Alireza Akhavanpour — GitHub profile](https://github.com/Alireza-Akhavan).
- [Original Agentic_AI repository](https://github.com/Alireza-Akhavan/Agentic_AI).
- [Lesson guide and pinned source links](./Lessons/README.md).
- [Exercise setup and troubleshooting](./Exercises/README.md).
- [Official OpenAI Python SDK documentation](https://developers.openai.com/api/reference/python).
- [Back to the course overview](../README.md).
