# Sathvik Bhaskar

**Software developer focused on backend and full-stack engineering.**

I like problems where the algorithm and the interface both matter: deciding which work gets scheduled, keeping redirects fast, and making complex workflows easy to use. I practice data structures and algorithms in C++ and am building experience in applied machine learning.

[Portfolio](https://sathvikbhaskar.github.io/sathvik-bhaskar-portfolio/) · [LinkedIn](https://www.linkedin.com/in/sathvik-bhaskar/) · [LeetCode](https://leetcode.com/u/sathvikbhaskar/)

## Selected software projects

### [OrbitMesh](https://github.com/SathvikBhaskar/OrbitMesh) · Full-stack scheduling research

A React dashboard and TypeScript API for scheduling synthetic satellite contact windows. A rule-based selector chooses between first-come, first-served and priority scheduling. The repository includes a timeline demo, a PostgreSQL integration check, and [archived results you can recalculate](https://github.com/SathvikBhaskar/OrbitMesh#recalculate-the-archived-experiment).

**Stack:** React, TypeScript, Express, PostgreSQL.

### [Ignis](https://github.com/SathvikBhaskar/DB) · C++ storage engine

An embedded key-value store built around a write-ahead log and a log-structured merge tree. The [live engine tour](https://ignis-playground.onrender.com/#tour) shows how the real C++ engine writes data, compacts disk tables, and recovers a write after an abrupt exit.

**Stack:** C++20, CMake.

### [URL Shortener](https://github.com/SathvikBhaskar/URL-Shortener) · Backend performance

Uses Redis for warm redirects and batches click analytics through Kafka so redirects don’t wait on the broker. The [benchmark write-up](https://github.com/SathvikBhaskar/URL-Shortener/blob/main/docs/benchmark.md) reports **875 requests/s at 177 ms p95** for warm redirects in a local, single-replica test.

**Stack:** Python, FastAPI, PostgreSQL, Redis, Kafka, k6.

### [EasyPDF](https://github.com/SathvikBhaskar/PDF-converter) · Document tools

A Flask web app for converting, merging, splitting, and rearranging PDFs. The page organizer turns page selection and ordering into a drag-and-drop workflow.

**Stack:** Python, Flask, JavaScript, PyMuPDF, Docker.

## Problem solving and applied ML

- **Algorithms:** [C++ and SQL practice log](https://github.com/SathvikBhaskar/leetcode), including dynamic programming, graphs, and trees.
- **Applied ML:** Experimenting with text classification and retrieval. My focus is on baselines, held-out evaluation, and documenting what actually improves.

**Additional research:** Implemented a 256-point Number Theoretic Transform in Verilog as part of Dilithium post-quantum cryptography research.
