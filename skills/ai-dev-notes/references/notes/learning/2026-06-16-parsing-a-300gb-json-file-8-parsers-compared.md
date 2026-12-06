---
title: Parsing a 300GB JSON file with 8 different parsers
summary: A benchmark showing how parser choice (built-in, ujson, orjson, C-based, SIMD, parallel SIMD, GPU) changes throughput by large factors on a 300GB JSON file.
tags: [python, json, performance, benchmark, simdjson, orjson, ujson, gpu, programming]
source_url: https://www.instagram.com/reel/DZp1AMCE9BD/
author: "@lewismenelaws"
posted: 2026-06-16
use_when: processing very large JSON or JSONL files; choosing a JSON parser in Python; optimising data-ingestion speed
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
The creator runs a 300GB JSON file through eight approaches on a DGX Spark. Loading everything into memory crashed; streaming with Python's built-in library was slow; faster native parsers helped progressively; SIMD plus multiple threads finished the whole file in under a minute; an experimental GPU parser was faster still. His takeaway: the parser matters as much as the language.

## Key points
Results as spoken (10 million records unless noted; the file is about 270 million records):
1. **Load all into memory:** crashed immediately.
2. **Python built-in `json` (streaming):** over 33 s, about 303,000 records/s.
3. **ujson (C-based):** 26.9 s, about 400,000 records/s.
4. **orjson (Rust-based):** 18.9 s, about 500,000 records/s.
5. **cjson (C):** almost 600,000 records/s.
6. **simdjson (single thread):** described as "insane"; the number is not stated in the transcript.
7. **simdjson in parallel:** the whole 270 million records in under a minute (he says 48 seconds).
8. **cuDF-style GPU parsing ("QDF" in the transcript, experimental):** CPU workers strip columns into RAM, then the GPU parses JSON in batches; needs a free GPU. Claude explained how it works in the video.
- Conclusion: picking a faster language helps, but the parser itself is a huge factor.

## Details
**Tools & links mentioned**
- Python `json`, ujson, orjson, cjson, simdjson, a GPU parser (likely RAPIDS cuDF; the name is garbled in the transcript)
- Hardware: NVIDIA DGX Spark (chosen for its memory)

**How to apply**
- For big JSON in Python: stream instead of loading; try orjson as an easy upgrade; for the extreme case use simdjson with several workers, or a GPU-based parser if you have a free GPU.

Note: numbers are from one machine and one dataset; no code or repo link is given.

## Review 2026-12-06
- The video and the parsers (ujson, orjson, cJSON, simdjson, cuDF) are confirmed; "QDF" in the video is NVIDIA RAPIDS cuDF. There is no public benchmark repo; numbers come from one machine. Sources: https://github.com/simdjson/simdjson, https://github.com/ijl/orjson, https://github.com/rapidsai/cudf
