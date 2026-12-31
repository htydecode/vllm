# A10 records for vllm-project/vllm#78781

Each paste-summary.json is the unchanged export from the A10 harness. The official CLI detailed per-request JSON and console logs were not in the exports. The CSV contains all saved run-level metrics. The command transcript uses the recorded server commands and reconstructs client arguments from the hash-matched harness, ports and seeds.

The harness applied the 0b7b8269 to 6e8fe97b candidate as a process-local overlay on vLLM 0.36.0. See the PR for the compatibility adjustment. The earlier diagnostic used a previous patch. Synthetic tests do not evaluate OCR accuracy.

Run from this directory on an A10 with local model weights and fresh output directories. Each script starts its own workers.

### [Official bench serve](sm86-official-01/paste-summary.json)

~~~bash
python3 paddleocr-sm86-bench-serve-v036.txt --model-dir /data/models/PaddleOCR-VL-1.8 --requests 32 --warmups 8 --concurrency 8 --lengths 128 512 1024 --rounds 2 --out ./pr-evidence/sm86-official-01
~~~

[All 12 per-run metric records](official.csv) · [Server and client command transcript](commands.txt)

| Arm | Output | Seed | Requests | Output tok/s | TTFT P95 ms | TPOT P95 ms | ITL P95 ms | E2EL P95 ms |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 128 | 42 | 32 | 990.483 | 842.396 | 6.955 | 3.819 | 1354.202 |
| A | 512 | 42 | 32 | 1875.788 | 854.352 | 3.992 | 3.54 | 2511.5 |
| A | 1024 | 42 | 32 | 2190.272 | 980.23 | 3.524 | 3.542 | 4079.869 |
| A | 1024 | 43 | 32 | 2176.285 | 882.848 | 3.492 | 3.449 | 3909.539 |
| A | 512 | 43 | 32 | 1884.373 | 655.061 | 3.995 | 3.656 | 2236.158 |
| A | 128 | 43 | 32 | 902.621 | 936.02 | 6.396 | 3.779 | 1266.624 |
| B | 128 | 42 | 32 | 988.526 | 856.767 | 7.005 | 3.582 | 1368.569 |
| B | 512 | 42 | 32 | 1883.004 | 862.694 | 4.005 | 3.699 | 2525.931 |
| B | 1024 | 42 | 32 | 2203.409 | 998.337 | 3.464 | 3.43 | 4035.926 |
| B | 1024 | 43 | 32 | 2206.643 | 752.536 | 3.463 | 3.493 | 3792.962 |
| B | 512 | 43 | 32 | 1906.72 | 660.668 | 3.978 | 3.452 | 2227.046 |
| B | 128 | 43 | 32 | 978.042 | 662.798 | 7.185 | 3.728 | 1099.184 |

### [Offline LLM.generate](sm86-offline-c8-01/paste-summary.json)

~~~bash
python3 paddleocr-sm86-offline-c8-v036.txt --model-dir /data/models/PaddleOCR-VL-1.8 --requests 32 --repeats 2 --out ./pr-evidence/sm86-offline-c8-01
~~~

### [Graph coverage](sm86-coverage-01/paste-summary.json)

~~~bash
python3 paddleocr-sm86-coverage-v036.txt --model-dir /data/models/PaddleOCR-VL-1.8 --out ./pr-evidence/sm86-coverage-01
~~~

### [Custom HTTP A then B](sm86-c8-prefill-01/paste-summary.json)

~~~bash
python3 paddleocr-sm86-c8-prefill-v036.txt --model-dir /data/models/PaddleOCR-VL-1.8 --requests 32 --repeats 2 --out ./pr-evidence/sm86-c8-prefill-01
~~~

### [Custom HTTP B then A](sm86-c8-prefill-02/paste-summary.json)

~~~bash
python3 paddleocr-sm86-c8-prefill-v036.txt --model-dir /data/models/PaddleOCR-VL-1.8 --requests 32 --repeats 2 --reverse --out ./pr-evidence/sm86-c8-prefill-02
~~~

### [Earlier diagnostic, previous patch](sm86-fast-01/paste-summary.json)

~~~bash
python3 paddleocr-sm86-fast-v036.txt --model-dir /data/models/PaddleOCR-VL-1.8 --out ./pr-evidence/sm86-fast-01
~~~
