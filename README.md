# GenAI Consulting Workflow Evaluation

Synthetic-data learning project built to practise the skills in the target job description. Not production or employer work.

Evaluates GenAI workflow outputs for accuracy, evidence, refusal behaviour and review effort, measuring whether automation genuinely helps consultants or creates hidden rework.

## Stack
GenAI, Python, Prompt Evaluation, Guardrails

## Architecture
```mermaid
flowchart LR
 A[Synthetic input] --> B[Validation and scoring]
 B --> C[Guardrails and evaluation]
 C --> D[Ranked output and monitoring]
```

## Run
`python main.py` and `python -m pytest test_main.py -v`

## Limitations
Synthetic examples only; thresholds need real data, stakeholder review and security approval before operational use.
