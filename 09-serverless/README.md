# Homework 9 — Serverless Deep Learning

This project packages a hair classifier based on a pretrained ONNX model behind an AWS Lambda-compatible handler and runs it locally using the AWS Lambda Python container image.

AWS deployment is optional; the complete inference pipeline is tested locally with Docker.

## Project structure

| File | Description |
|---|---|
| `lambda_function.py` | Lambda handler and image preprocessing |
| `Dockerfile` | Lambda-compatible container configuration |
| `requirements-lambda.txt` | Pinned runtime dependencies |
| `requirements.txt` | Local dependencies |
| `hair_classifier_v1.onnx` | Reference ONNX model |
| `hair_classifier_v1.onnx.data` | ONNX external model data |
| `sample.jpeg` | Reference test image |
| `asset_manifest.json` | Asset URLs, checksums, and model interface |
| `smoke_test.py` | Inference smoke test |
| `homework.md` | Homework instructions |

## Build the Docker image

```bash
docker build -t mlzoomcamp-2026-serverless .
```

## Run the Lambda container

```bash
docker run -d --rm -p 9000:8080 --name hw9-lambda mlzoomcamp-2026-serverless
```

## Invoke the model

```bash
curl -X POST http://localhost:9000/2015-03-31/functions/function/invocations \
  -H "Content-Type: application/json" \
  -d '{"image_url":"https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"}'
```

Expected response:

```json
{
  "statusCode": 200,
  "headers": {
    "Content-Type": "application/json"
  },
  "body": "{\"straight_probability\": 0.727697, \"straight\": true}"
}
```

## Homework answers

| Question | Result |
|---|---|
| Q1 — ONNX output node | `output` |
| Q2 — Target image size | `200 × 200` |
| Q3 — First normalized R-channel value | `-1.056` |
| Q4 — Local ONNX probability | `0.728` |
| Q5 — Lambda base image | `public.ecr.aws/lambda/python:3.13` |
| Q6 — Lambda probability | `0.728` |

## Verification

- Reference model, external data, and sample image SHA-256 checksums verified.
- ONNX input and output interfaces inspected.
- Local ONNX inference completed successfully.
- Lambda container invocation returned HTTP 200.
- Smoke test passed.

The local inference and Lambda container use the same model, preprocessing, and CPU execution provider.