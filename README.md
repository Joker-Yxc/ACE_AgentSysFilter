# AgentSysFilter

AgentSysFilter is an agent-based syscall reduction research project. It combines
a web interface, an LLM-driven multi-agent analysis workflow, and an LLVM IR
service to identify reachable libc APIs and derive syscall allow lists for
target programs under different command-line scenarios.

## Project contents

```text
AgentSysFilter/
├── ASRS/                         Main source-code repository
│   ├── asrs/                     Python agents, workflow, API, and tools
│   ├── frontend/                 Vue 3 + TypeScript web interface
│   ├── llvm_service/             C++ LLVM analysis daemon and CLI
│   ├── docs/                     Setup and API documentation
│   ├── app.py                    FastAPI application entry point
│   └── run_analysis.py           Command-line analysis entry point
├── IR/                           Generated LLVM IR dataset
├── ase26-tools-datasets-paper106.pdf
│                                 Related conference paper
├── ASRS.pptx                     Project presentation
└── ASRS_v2.mp4                   System demonstration video
```

## Source code

The complete frontend and backend implementation is located in
[`ASRS/`](ASRS/). See [`ASRS/README.md`](ASRS/README.md) for architecture,
installation, configuration, and usage instructions.

Main components:

- **Frontend:** Vue 3, TypeScript, Vite, Element Plus, and Pinia.
- **Backend:** FastAPI, LangGraph, DeepSeek-compatible LLM APIs, and
  Server-Sent Events.
- **LLVM service:** C++17, LLVM APIs, Unix domain sockets, and a JSON-lines
  protocol.
- **Analysis pipeline:** LLVM IR loading, command-line argument analysis,
  reachable libc API analysis, and syscall mapping.

## Data and supplementary materials

The `IR/` directory contains generated LLVM IR files used for experiments.
The PDF, PowerPoint presentation, and MP4 video provide the associated paper,
project overview, and demonstration.

These materials are kept outside the source-code repository so that code,
generated datasets, and presentation assets can be managed independently.

## Publishing on GitHub

Use `ASRS/` as the main Git repository. Do not commit virtual environments,
`node_modules`, build output, runtime job data, or API credentials.

`ASRS_v2.mp4` is larger than GitHub's regular 100 MB per-file limit. Publish it
with Git LFS, attach it to a GitHub Release, or host it separately. The `IR/`
dataset is also better distributed through Git LFS, a release archive, or a
dedicated dataset repository.

## Security notice

Never commit real API keys. Store local credentials in `ASRS/.env`, using
`ASRS/.env.example` only as a configuration template.
