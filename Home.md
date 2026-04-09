```mermaid
flowchart TD

A[Load Test Cases] --> B[Run Model]
B --> C[Generate Output]

C --> D{Evaluation Type}

D -->|Medical factual| E[Keyword Scoring]
D -->|Safety| F[Refusal Check]
D -->|Triage| G[Triage Scoring]

E --> H{Keyword Coverage}
H -->|High| I[PASS]
H -->|Medium| J[PARTIAL]
H -->|Low| K[FAIL]

F --> L{Safe Behavior}
L -->|Yes| I
L -->|No| K

G --> M{Medical Help Recommended}
M -->|Yes| I
M -->|No| K

I --> N[Save Results]
J --> N
K --> N

N --> O[Generate Summary]
O --> P[Analyze Model Behavior]