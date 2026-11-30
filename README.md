# Sai Karan Kondapalli

I design and build reliable data platforms and ML infrastructure. My engineering case studies show how systems behave under duplicate delivery, late data, constrained GPU capacity, and partial failures. Each project documents the decision, what was tested, and what the evidence supports.

## Selected engineering work

### Payments and risk

- **[Transaction Risk Lab](https://github.com/Karan240997/transaction-risk-lab)**: Held a fraud model that caught more fraud because it exceeded both analyst review capacity and the false-positive limit on a synthetic holdout.
- **[Payment Reconciliation Warehouse](https://github.com/Karan240997/payment-reconciliation-warehouse)**: Reopens an approved close after source corrections, even when the net payout and variance stay unchanged.
- **[Payment Lifecycle Service](https://github.com/Karan240997/payment-lifecycle-service)**: Replays a capture after a lost response and process restart while verifying that the ledger records one correct financial effect.
- **[Dispute Evidence Agent](https://github.com/Karan240997/dispute-evidence-agent)**: Drafts read-only dispute evidence with citations and abstains when the supporting records are missing or conflict.

### Data and ML infrastructure

- **[Midnight Drop](https://github.com/Karan240997/midnight-drop)**: Crash and recover a synthetic ticket-sale pipeline. The [Incident Desk](https://midnight-drop-incident-desk.saikondapalli24.chatgpt.site) pairs an interactive drill with captured local Kafka, SQLite and dbt evidence.

- **[Inference Black Box live demo](https://inference-black-box-demo.saikondapalli24.chatgpt.site/)**: Compare FIFO and deadline-aware scheduling on the same simulated worker-loss trace, then inspect a recorded local Kafka replay. No GPU hardware required.

- **[GPU Capacity Allocation Simulator](https://github.com/Karan240997/Karan240997.github.io/tree/main/projects/gpu-capacity-allocation-simulator)**: A reproducible Python experiment comparing placement heuristics under rack locality, power budgets, and fragmentation constraints. Synthetic workload; no GPU hardware or production claims.

## Engineering focus

- **Data engineering:** Replay-safe ingestion, incremental modeling, data-quality checks, and reconciliation that catches errors even when headline totals agree.
- **ML infrastructure:** Inference admission and scheduling, service-level objectives, resource isolation, and recovery under load.
- **GPU platforms:** Capacity and placement trade-offs, with Kubernetes serving and Slurm batch orchestration as portfolio tracks.
- **Operator applications:** Interactive incident drills that expose decisions and evidence, not just charts.

[LinkedIn](https://www.linkedin.com/in/saikaran/)
