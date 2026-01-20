# CLAW-2026-Track-B

## Project Title
BDH-Inspired Continuous Narrative Consistency Reasoning

## Description
This project addresses long-context narrative consistency checking by maintaining
a persistent internal state inspired by the Baby Dragon Hatchling (BDH) architecture.
The system evaluates whether a hypothetical backstory is globally compatible with
a long-form narrative.

## Architecture Overview
- Long narratives are split into chronological chunks
- Each chunk incrementally updates a persistent latent state
- Sparse updates ensure irreversible constraint accumulation
- Final state is compared with the backstory to produce a binary consistency decision

## Tech Stack
- Python
- NumPy
- Pandas
- BDH-inspired reasoning architecture

## Repository Structure
CLAW-2026-Track-B/
├── code/
│   ├── main.py
│   ├── bdh_state.py
│   ├── embeddings.py
│   └── requirements.txt
├── report/
├── results.csv
└── README.md

## Setup Instructions
```bash
pip install -r code/requirements.txt
python code/main.py





