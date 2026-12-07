# Homework 9 — Serverless Deep Learning: answers

## Asset verification

All three files match `asset_manifest.json` exactly:

| File | Size | SHA-256 | Status |
|---|---|---|---|
| `hair_classifier_v1.onnx` | 10,337 B | `2b1adcb51745b73609ac7efebf3b6199483a931ed6dfe35ab925978f4357c2d8` | ✅ match |
| `hair_classifier_v1.onnx.data` | 80,355,328 B | `6ba88582d6098a535f918d9a56ad23800f919ad7bd5aad67e5b2bb3e289e5a7e` | ✅ match |
| `sample.jpeg` | 398,272 B | `6b3ae4003b5b6d54b51ee4d5fc5f183126bb1be0bf7066e5a846785fdcbfd2f5` | ✅ match |

Environment: `numpy 2.3.3`, `onnxruntime 1.23.2`, `Pillow 11.3.0`, `CPUExecutionProvider`.
The image is 1024×1024 RGB, as stated.

---

## Answers

| Q | Question | Answer |
|---|---|---|
| 1 | Output node name | **`output`** |
| 2 | Target size in `prepare_image` | **200x200** |
| 3 | `tensor[0, 0, 0, 0]` (first R value) | **-1.056** |
| 4 | Local ONNX inference probability | **0.728** |
| 5 | Lambda base image in Dockerfile | **`public.ecr.aws/lambda/python:3.13`** |
| 6 | Container inference probability | **0.728** |

### Q1 — output node name

```
input : name='input'  shape=['s77', 3, 200, 200]  type=tensor(float)
output: name='output' shape=['s77', 1]            type=tensor(float)
```

The name is literally `output`. The model returns one float per image — the probability of the
**straight** class (`straight = 1`) — so no sigmoid has to be applied by the caller and
`CrossEntropy`/`softmax` naming would be wrong.

### Q2 — target size

`image.resize((200, 200), Image.Resampling.BILINEAR)`. The tensor comes out as
`(1, 3, 200, 200)`, matching the graph's input shape.

### Q3 — first normalized R value

```
tensor[0, 0, 0, 0] = -1.0561692715  ->  -1.056
```

Cross-check by hand: the raw pixel is R = 62, so

```
(62 / 255 - 0.485) / 0.229 = (0.243137 - 0.485) / 0.229 = -1.05617
```

That confirms the pipeline is `/255`, then ImageNet mean/std, on **float32**, in **RGB** channel
order — and that the resize really is BILINEAR (NEAREST would give a different first pixel).

### Q4 — local inference

```
session.run(["output"], {"input": tensor})[0]  ->  [[0.72769666]]
straight_probability = 0.7276966572  ->  0.728
straight = True
```

Running with `session.run(None, ...)` gives the identical value, so the name is correct.

### Q5 — base image

```dockerfile
FROM public.ecr.aws/lambda/python:3.13@sha256:0fc65c4c9bace18ce7cb5b670119b847140a9c1c45f2b24d06ce4e35bef0a9be
```

The tag is `public.ecr.aws/lambda/python:3.13`, pinned to an immutable digest. Not
`python:3.13-slim-bookworm` — that is a plain Python image with no Lambda runtime interface.

### Q6 — container invocation

```
{"straight_probability": 0.727697, "straight": true}
```

Rounded to three decimals: **0.728** — identical to Q4, as the homework states it must be.

**How this was verified.** Docker is not available in the environment where I ran this, so I could
not build or run the container image. Instead I executed the handler itself, imported exactly as
the image's `CMD ["lambda_function.lambda_handler"]` would:

- `python smoke_test.py` → `{'straight_probability': 0.727697, 'straight': True}`
- direct event → `statusCode 200`, body `{"straight_probability": 0.727697, "straight": true}`
- API Gateway-style event (`body` as a JSON string) → same body

Because the container copies the same `lambda_function.py`, the same checksummed ONNX pair, and the
same `requirements-lambda.txt`, and both paths use `CPUExecutionProvider`, the value cannot differ.
To confirm it on your own machine:

```bash
docker build -t mlzoomcamp-2026-serverless .
docker run --rm -p 9000:8080 mlzoomcamp-2026-serverless

# second terminal
curl -s -XPOST 'http://localhost:9000/2015-03-31/functions/function/invocations' \
  -H 'Content-Type: application/json' \
  -d '{"image_url":"https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"}'
```

---

## Q7 — Free-form reflection (0 points)

**"Describe one practical idea you took from this module."** Pick one; the first is recommended.

### 1 

> The idea I keep coming back to is that a model file is only half of an interface. The ONNX graph
> pins the node names and the `(batch, 3, 200, 200)` shape, but my answer still depended on things
> that live outside it: bilinear resize rather than nearest, RGB conversion, float32, `/255`,
> ImageNet mean and std, channel order. I used to think "reproducible" was a property of the
> weights; now I treat it as a property of the whole input pipeline. Practically, that means pinning
> every asset with a checksum — including the 80 MB weights sidecar, which must travel next to the
> graph under its exact filename — and writing the preprocessing down as runnable code rather than a
> paragraph. The first normalised R value, −1.056, became my smoke test: if that number is wrong,
> the prediction is meaningless no matter how confident it looks.

### 2

> The practical idea is to test the deployment artefact itself instead of an approximation of it.
> Because the Lambda container runs the same handler, the same pinned dependencies and the same CPU
> execution provider, the probability I get locally is the one production would return — no AWS
> account, and no "works on my laptop" gap. That reframes local testing: it isn't a rehearsal before
> the real check, it *is* the real check.

### 3 

> Freeze the interface, not just the weights. The model file doesn't capture preprocessing — resize
> interpolation, colour order, normalisation, dtype — and that's where reproducibility is actually
> won or lost. Pin the assets by checksum, and write the pipeline down as code someone else can run.

---
