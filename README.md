# serving-stack — W2D2: wrap the model

An OpenAI-compatible `/v1` API in front of a local language model, running on CPU.
This is the week-2 day-2 lab: yesterday the model ran in a notebook; today it sits
behind an HTTP service in the exact shape the OpenAI client (and the cohort's week-4
agents) expect.

**Model:** `Qwen/Qwen2.5-0.5B-Instruct` (~0.5B params, loads and generates on CPU in
seconds once cached)
**Runtime:** CPU only. Generation blocks the event loop this week — that is expected;
week 3's engine owns concurrency.

---

## What it exposes

| Method | Route | Purpose |
| ------ | ----- | ------- |
| `GET`  | `/health` | Liveness/readiness. Returns `{"status":"ok","model":"<id>"}` without running the model. |
| `GET`  | `/v1/models` | Lists the served model id in OpenAI's `{"object":"list","data":[...]}` shape. |
| `POST` | `/v1/chat/completions` | Non-streaming chat completion: applies the chat template, generates, and returns an OpenAI-compatible completion with token usage. |

Streaming (Server-Sent Events) is an optional delta step and is **not** implemented in
this version. The verifier probes for it and reports its absence without failing.

---

## Setup

Environment is a conda env with pip-installed dependencies. Torch is pinned to the
CPU wheel (this is a local install, not Colab).

```powershell
conda create -n serving_w2_d2 python=3.11 -y
conda activate serving_w2_d2
pip install --index-url https://download.pytorch.org/whl/cpu --extra-index-url https://pypi.org/simple -r requirements.txt
```

The two `--index-url` flags matter: the first points pip at PyTorch's CPU-only wheel
index (so `torch` is the slim CPU build, not the multi-GB CUDA one); the second sends
everything else to normal PyPI.

### Pinned dependencies

```
fastapi==0.115.4
uvicorn[standard]==0.32.0
pydantic==2.9.2
transformers==4.46.3
torch==2.5.1
accelerate==1.1.1
openai==1.54.4
httpx==0.27.2
```

The two load-bearing pins:

- **`transformers==4.46.3`** — an unpinned install resolves to 5.x, which changed what
  `apply_chat_template` returns and produces a 500 on the first real completion (the
  server stays healthy the whole time, which makes it miserable to debug).
- **`httpx==0.27.2`** — httpx 0.28 removed the `proxies` argument the `openai` client
  hardcodes, which breaks the client on construction. Pinning 0.27.2 keeps
  `client_test.py` working.

> **Note:** these versions were reconstructed to be a mutually compatible set because
> `PINS.md` was unavailable at build time. When the official `PINS.md` is provided,
> diff it against this list and reconcile any differences.

---

## Run

```powershell
conda activate serving_w2_d2
uvicorn main:app --host 0.0.0.0 --port 8000
```

Leave this running. First launch may pause a few minutes while the Qwen weights
download into the Hugging Face cache; subsequent loads are fast.

---

## Test each route (PowerShell)

On Windows PowerShell, `curl` is an alias for `Invoke-WebRequest` and does **not**
accept curl flags. Use `curl.exe` for real curl, or `Invoke-RestMethod` for the
native tool. Do not paste the bash multi-line curls (the `\` line-continuations and
`-d '...'` quoting break in PowerShell).

**/health**

```powershell
curl.exe -s http://localhost:8000/health
```

**/v1/models**

```powershell
curl.exe -s http://localhost:8000/v1/models
```

**/v1/chat/completions** (single-quoted JSON body, no escaping needed):

```powershell
Invoke-RestMethod -Uri http://localhost:8000/v1/chat/completions -Method Post -ContentType "application/json" -Body '{"model":"Qwen/Qwen2.5-0.5B-Instruct","messages":[{"role":"user","content":"Say hello in one word."}],"max_tokens":16}'
```

To inspect the nested message content directly:

```powershell
(Invoke-RestMethod -Uri http://localhost:8000/v1/chat/completions -Method Post -ContentType "application/json" -Body '{"model":"Qwen/Qwen2.5-0.5B-Instruct","messages":[{"role":"user","content":"Say hello in one word."}],"max_tokens":16}').choices[0].message
```

**Standard openai client** (proves the contract holds with only a `base_url` swap):

```powershell
conda activate serving_w2_d2
python client_test.py
```

---

## Verification

The green check is `verify.py`, which exercises all three routes and prints exactly
one final line: `GREEN CHECK: PASS` or `GREEN CHECK: FAIL (<reason>)`. It checks
`/health` (200 + model id), `/v1/models` (lists the id), and a non-streaming
completion (all fields present, `object == "chat.completion"`, non-empty assistant
content, valid `finish_reason`, positive `completion_tokens`, and
`total_tokens == prompt_tokens + completion_tokens`).

```powershell
python verify.py                      # defaults to http://localhost:8000
python verify.py http://localhost:8001   # or point it at another port
```

### Screenshot 1 — verify.py green check

_The full `verify.py` output ending in `GREEN CHECK: PASS`, showing the model id,
completion content, usage line, and the streaming probe note._

<!-- Save the screenshot as screenshots/verify.png, then it will render below. -->

![verify.py GREEN CHECK: PASS](images/verify.png)

---

## Known limitations

- **Blocks the event loop.** `model.generate` runs synchronously, so the server
  handles one generation at a time. Two concurrent clients will appear to hang.
  This is expected for week 2; week 3's engine owns concurrency. Named, not solved.
- **No streaming.** `req.stream` is accepted by the schema but the SSE response path
  is not implemented. Optional delta step.
- **No auth.** The `api_key` is required by the openai client but ignored by the
  server this week.
- **Model id not yet validated.** The route echoes back `req.model` rather than
  rejecting unknown ids with a 400; tightening this to `model_not_found` is a later step.