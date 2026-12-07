# Distributed API Rate-Limiter & Load-Balancer Simulator

<a href="https://bhassakorn-git.github.io/Distributed-API-Rate-Limiter-Load-Balancer-Simulator/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20Simulator-238636?style=for-the-badge" alt="Live Demo"></a>

**Language:** English | [ภาษาไทย (Thai)](README_th.md)

A production-inspired System Design portfolio project demonstrating **API Gateway Rate Limiting** (`Token Bucket`, `Leaky Bucket`, `Sliding Window Counter`) and **Round-Robin Load Balancing with Failover**. Includes a **bilingual (EN / TH)** interactive real-time browser simulator, a typed Python core module with deterministic unit tests, and bilingual (EN / TH) LaTeX architecture whitepapers.

## System Architecture

```mermaid
flowchart LR
    C[API Clients / Traffic Spike] --> GW[API Gateway]
    subgraph GW[API Gateway]
        RL[Rate Limiter\nToken / Leaky / Sliding Window]
        LB[Round-Robin Load Balancer\n+ Health Check]
        RL -- Allowed --> LB
    end
    RL -- Blocked --> R429[HTTP 429 Too Many Requests]
    LB --> S1[Server A]
    LB --> S2[Server B]
    LB --> S3[Server C]
```

## Algorithm Comparison

| Algorithm | Time Complexity | Space Complexity | Burst Handling | Best Use Case |
| :--- | :---: | :---: | :--- | :--- |
| **Token Bucket** | $O(1)$ | $O(N)$ | Allows bursts up to capacity $B$ | Public APIs allowing occasional user bursts |
| **Leaky Bucket** | $O(1)$ | $O(N)$ | Smooths output to fixed leak rate | Protecting fragile downstream databases |
| **Sliding Window Counter** | $O(1)$ | $O(N)$ | Prevents $2\times$ boundary spikes | Strict quota enforcement with low memory |

## Project Structure

```text
api-rate-limiter-simulator/
├── index.html                      # Bilingual (EN/TH) Interactive Web Simulator
├── rate_limiter.py                 # Core Python module (3 algorithms + Round-Robin LB + APIGateway)
├── test_rate_limiter.py            # Deterministic unittest suite (5 tests, zero sleep flakiness)
├── rate_limiter_whitepaper.pdf     # Architecture Whitepaper — English (LaTeX)
├── rate_limiter_whitepaper_TH.pdf  # Architecture Whitepaper — Thai (LaTeX)
├── README.md                       # English documentation
└── README_TH.md                    # Thai documentation
```

## Getting Started

### 1. Run the Interactive Simulator (EN / ไทย)
Open `rate_limiter_simulator.html` (or `index.html` via GitHub Pages) in any modern browser. Use the **`EN | ไทย`** toggle in the top bar to switch UI languages live, adjust traffic RPS, switch between all 3 algorithms, click **Trigger Traffic Spike (+40 req)**, or click any backend server card to simulate server failover.

### 2. Run the Python Unit Test Suite
```bash
python -m unittest test_rate_limiter.py -v
```
Expected output: `Ran 5 tests in 0.001s — OK` (covering burst recovery, multi-client isolation, queue overflow, sliding window boundary spikes, and server failover).
