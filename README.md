# Low-Latency Trading System — Notebook Prototype

This repository contains one Jupyter notebook with code and configuration examples for a small simulated trading architecture.

## Topics in the notebook

- Synthetic multi-asset tick generation.
- ZeroMQ message passing.
- A simple mean-reversion strategy.
- Simulated order execution and a basic order book.
- Position and exposure checks.
- PostgreSQL trade-record schema.
- A FastAPI monitoring example.
- Docker and Docker Compose configuration snippets.

## Use the clean copy

Open [Low_Latency_System_Prototype_Clean.ipynb](Low_Latency_System_Prototype_Clean.ipynb) for new work. It clears saved cell outputs and replaces the hard-coded PostgreSQL password in the Compose example with an environment-variable placeholder. The original notebook is retained for reference.

## Important limitations

The notebook is an architecture sketch, not a complete multi-file application. The tick stream is simulated, and no exchange feed, broker, or live order execution is connected. The notebook does not provide a reproducible latency benchmark; no microsecond or millisecond performance claim is made.

The database example expects credentials through environment variables. Do not use sample credentials or expose a PostgreSQL port publicly. Review each cell before running it, and use synthetic data only.
