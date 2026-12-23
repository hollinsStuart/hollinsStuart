# Hi, I'm Hollins Yu 👋

I'm a software engineer interested in database systems, ML inference, and robot learning. I like tracking down where code spends its time and building tools that make experiments easy to repeat.

[Personal website](https://hollinsyu.com)

## Selected work

### [FlashInfer](https://github.com/flashinfer-ai/flashinfer) · GPU kernel dispatch

I traced a bottleneck in normalization kernel selection to a GPU architecture check that ran on every call. In [PR #9986](https://github.com/flashinfer-ai/flashinfer/pull/9986), I proposed caching the result. In my microbenchmarks, **host-side dispatch time fell from about 16 µs to 2.5 µs per call**. The GPU kernel stayed the same.

### [ManiSkill Diffusion Policy](https://github.com/hryang1130/7606C) · Robot learning

Our team trained RGB-based policies on six manipulation tasks. I maintained two tools for the experiments:

- [maniskill-demogen](https://github.com/hollinsStuart/maniskill-demogen) replays expert demonstrations, filters out failed attempts, and exports paired RGB and state datasets.
- [dp-manip](https://github.com/hollinsStuart/dp-manip) runs training across GPUs, resumes interrupted jobs, and evaluates checkpoints. I also added videos of successful and failed rollouts so we could see where policies went wrong.

[Read the report](https://github.com/hryang1130/7606C/releases/tag/report-pdf) · [Watch the rollouts](https://github.com/hryang1130/7606C#readme)

### [BusTub](https://15445.courses.cs.cmu.edu/) · Database internals

For CMU 15-445, I implemented a buffer pool manager and a concurrent B+ tree in C++. I reduced lock contention and cached the root page ID. With four readers and two writers, throughput on my local B+ tree benchmark rose from **291K to 11.2M operations per second** compared with my first working implementation.

### [TradingAgents](https://github.com/TauricResearch/TradingAgents) · Multi-agent systems

I contributed to this LangGraph project, where analyst, trader, and risk management agents evaluate proposed trades.

## Languages & tools

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

Outside of programming, I’m learning to pour latte art.

---

![GitHub Stats](./profile/stats.svg)

![Top Languages](./profile/top-langs.svg)
