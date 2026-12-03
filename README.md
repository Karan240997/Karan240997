# Sai Karan Kondapalli

I design and build reliable data platforms and ML infrastructure. My engineering case studies show how systems behave under duplicate delivery, late data, constrained GPU capacity, and partial failures. Each project documents the decision, what was tested, and what the evidence supports.

## Selected engineering work

### Inference and model optimization

- [Graph export across five Hugging Face families](https://github.com/Karan240997/inference-black-box/tree/main/inference-labs/export-guard/hf-matrix). All five small models passed strict export. Reloaded CPU graphs matched eager outputs at 20 held-out model/shape pairs.
- [Paged KV decode in Triton](https://github.com/Karan240997/inference-black-box/tree/main/inference-labs/paged-kv-decode-attention). Follow one token through scattered cache pages, split softmax and FP32 reduction. The lab includes numerical checks, an arithmetic-intensity analysis and a CUDA-event harness for hardware measurements.
- [Reproduce the inference experiments](https://github.com/Karan240997/inference-black-box/tree/main/inference-labs). Inspect seed-level INT4 quantization errors, two-rank residual storage, and paired CPU diffusion timings.

### Payments and risk

- **[Transaction Risk Lab](https://github.com/Karan240997/transaction-risk-lab#shadow-review-capacity-deadline-replay)**: Same aggregate counts, different cases. Timed dispatch rules out hindsight reviews and duplicate capacity charges; the model remains on hold.
- **[Payment Reconciliation Warehouse](https://github.com/Karan240997/payment-reconciliation-warehouse#incident-drill-a-smaller-refresh-double-counts-the-same-capture)**: A destination-only refresh double-counts a moved capture. Replace both affected dates without losing unrelated balances.
- **[Payment Lifecycle Service](https://github.com/Karan240997/payment-lifecycle-service#incident-drill-two-identical-202s)**: Two identical pending responses hide different processor states. Retry the original operation to recover exactly one capture effect in the lab.
- **[Dispute Evidence Agent](https://github.com/Karan240997/dispute-evidence-agent#failure-case-the-right-amount-on-the-wrong-capture)**: An equal amount is not evidence for the disputed capture. Require its exact reference and provenance before citing settlement.

### Data and ML infrastructure

- **[Midnight Drop](https://github.com/Karan240997/midnight-drop)**: Crash and recover a synthetic ticket-sale pipeline. The [Incident Desk](https://midnight-drop-incident-desk.saikondapalli24.chatgpt.site) pairs an interactive drill with captured local Kafka, SQLite and dbt evidence.

- **[Inference Black Box](https://github.com/Karan240997/inference-black-box)**: A lower p95 can hide more unserved requests. Compare policies in the [hosted incident replay](https://inference-black-box-demo.saikondapalli24.chatgpt.site/) and inspect the Kafka recovery trace. The serving workload is simulated.

- **[GPU Capacity Allocation Simulator](https://github.com/Karan240997/Karan240997.github.io/tree/main/projects/gpu-capacity-allocation-simulator)**: A reproducible Python experiment comparing placement heuristics under rack locality, power budgets, and fragmentation constraints. Synthetic workload; no GPU hardware or production claims.

## Engineering focus

- **Data engineering:** Replay-safe ingestion, incremental modeling, data-quality checks, and reconciliation that catches errors even when headline totals agree.
- **ML infrastructure:** Inference admission and scheduling, service-level objectives, resource isolation, and recovery under load.
- **GPU platforms:** Capacity and placement trade-offs, with Kubernetes serving and Slurm batch orchestration as portfolio tracks.
- **Operator applications:** Interactive incident drills that expose decisions and evidence, not just charts.

[LinkedIn](https://www.linkedin.com/in/saikaran/)
