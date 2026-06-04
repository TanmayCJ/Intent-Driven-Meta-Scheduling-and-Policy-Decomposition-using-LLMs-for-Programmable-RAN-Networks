# Intent-Driven Meta-Scheduling and Policy Decomposition using LLMs for Programmable RAN Networks

A research-oriented AI/ML project that explores how Large Language Models can decompose high-level network intents into programmable RAN scheduling policies. The system combines intent understanding, policy decomposition, fine-tuned language models, and a frontend interface to demonstrate how intelligent automation can support next-generation O-RAN network management.

---

## Overview

Modern Radio Access Networks are becoming increasingly programmable, distributed, and software-defined. However, configuring RAN behavior still requires domain expertise, low-level policy understanding, and manual translation of operator goals into scheduler-level decisions.

This project focuses on an intent-driven approach where a user can express a high-level network objective, such as improving latency, maximizing throughput, improving fairness, or optimizing resource allocation. The system then decomposes that intent into structured network policies that can be used for programmable RAN control.

The project uses a fine-tuned Mistral 7B model for intent decomposition and includes a frontend interface for interacting with the system.

---

## Key Features

* Natural language intent input for RAN network objectives
* LLM-based intent decomposition
* Policy generation for programmable RAN scheduling
* Fine-tuned Mistral 7B model artifacts and configuration support
* Frontend interface for demonstration and interaction
* Modular source code structure for experimentation
* Designed for O-RAN, programmable networks, and AI-assisted network automation research

---

## Project Structure

```txt
Intent-Decomposition-for-O-RAN-Networks-using-QLoRA/
│
├── frontend/                 # User interface for interacting with the system
├── mistral7b_oran_sft/        # Fine-tuned model folder without large model weights
├── src/                       # Core source code for intent decomposition and processing
├── README.md                  # Project documentation
├── .gitignore                 # Ignored files, environments, caches, and model weights
└── .venv/                     # Local virtual environment, not pushed to GitHub
```

---

## Tech Stack

### AI / Machine Learning

* Python
* Large Language Models
* Mistral 7B
* QLoRA / Supervised Fine-Tuning
* Transformers-based workflows
* Intent decomposition
* Policy generation

### Networking Domain

* O-RAN
* Programmable RAN
* Meta-scheduling
* Policy decomposition
* Network intent translation
* Resource allocation objectives

### Frontend

* React / modern frontend stack
* Interactive user interface
* Intent input and output visualization

### Development

* Git and GitHub
* Python virtual environment
* Modular project structure

---

## Problem Statement

Traditional RAN configuration requires network engineers to manually convert high-level objectives into low-level control policies. This creates a gap between what operators want and what the network scheduler needs.

For example, a high-level intent such as:

```txt
Prioritize low-latency traffic for real-time applications during congestion.
```

must be translated into specific scheduling behavior, constraints, and policy parameters.

This project investigates how LLMs can help bridge that gap by automatically decomposing natural language intents into actionable policy representations for programmable RAN systems.

---

## System Workflow

```txt
User Intent
    ↓
Intent Understanding
    ↓
LLM-based Decomposition
    ↓
Policy Component Extraction
    ↓
Meta-Scheduling Policy Generation
    ↓
Programmable RAN Decision Support
```

---

## Example Use Cases

### Low Latency Optimization

Input intent:

```txt
Reduce latency for real-time video traffic during high network load.
```

Expected policy direction:

```txt
Prioritize delay-sensitive traffic, allocate resources to real-time flows, and reduce scheduling delay under congestion.
```

---

### Throughput Maximization

Input intent:

```txt
Maximize throughput for enhanced mobile broadband users.
```

Expected policy direction:

```txt
Allocate more radio resources to high-throughput users while maintaining minimum service guarantees.
```

---

### Fairness-Aware Scheduling

Input intent:

```txt
Ensure fair resource allocation among all users in the cell.
```

Expected policy direction:

```txt
Balance scheduling decisions across users and prevent starvation of low-priority devices.
```

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/TanmayCJ/Intent-Driven-Meta-Scheduling-and-Policy-Decomposition-using-LLMs-for-Programmable-RAN-Networks.git
cd Intent-Driven-Meta-Scheduling-and-Policy-Decomposition-using-LLMs-for-Programmable-RAN-Networks
```

---

### 2. Create a Python virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
.venv\Scripts\activate
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

---

### 3. Install dependencies

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

Otherwise, install the required packages based on the modules used in `src/`.

---

### 4. Run the backend or model scripts

```bash
python src/main.py
```

If your entry point has a different filename, replace `main.py` with the correct script.

---

### 5. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend should start locally, usually at:

```txt
http://localhost:3000
```

or:

```txt
http://localhost:5173
```

depending on the frontend framework used.

---

## Model Folder Note

The `mistral7b_oran_sft/` folder is included to preserve the fine-tuning structure, configuration, tokenizer files, and project context.

Large model files are intentionally not pushed to GitHub, including files such as:

```txt
*.bin
*.safetensors
*.pt
*.pth
*.ckpt
*.onnx
*.gguf
```

This keeps the repository lightweight and avoids GitHub file size issues.

If required, model weights can be stored separately using:

* Hugging Face Hub
* Google Drive
* Git LFS
* External model artifact storage

---

## Research Motivation

This project is motivated by the need for intelligent automation in next-generation telecom networks. As O-RAN systems become more flexible and programmable, intent-based control can reduce manual effort and make network operations more adaptive.

LLMs can help by:

* Understanding operator intent
* Extracting constraints and objectives
* Decomposing abstract goals into structured policy components
* Supporting intelligent RAN orchestration
* Enabling more accessible network management interfaces

---

## Future Improvements

* Add structured JSON policy outputs
* Integrate with a simulated RAN scheduler
* Add evaluation metrics for generated policies
* Compare base LLM vs fine-tuned LLM outputs
* Add latency, throughput, and fairness simulation scenarios
* Add API endpoints for model inference
* Improve frontend visualization of decomposed policies
* Deploy the system as a full-stack demo
* Add Docker support for reproducible execution
* Store model artifacts using Hugging Face or Git LFS

---

## Repository Status

This project is under active development as part of an AI/ML and MLOps-focused exploration of programmable RAN networks.

Current focus:

* Organizing full project codebase
* Preserving fine-tuned model structure without large weights
* Improving frontend demonstration
* Preparing the project for deployment and documentation

---

## Author

**Tanmay C Jain**

AI Engineer • Game Developer • Product Builder • DevOps/MLOps Enthusiast

GitHub: [TanmayCJ](https://github.com/TanmayCJ)

---

## License

This project is intended for academic, research, and demonstration purposes. Add a license file before public reuse or distribution.
