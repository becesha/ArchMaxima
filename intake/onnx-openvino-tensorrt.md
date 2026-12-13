# ONNX, OpenVINO, TensorRT: adopt, later: for the edge brick (1.5)

Date: 2026-12-05. Link: https://github.com/openvinotoolkit/openvino. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

Export of a trained model to ONNX and fast inference on CPU or NPU (OpenVINO) or NVIDIA GPU (TensorRT).

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | edge deployment of cv-lab models (brick 1.5, INT8 on an NPU) | `09`, timeline |
| Overlap with what the hub has | ONNX was used in the course; nothing in the hub | Max's wiki |
| Conflict with hub rules | none |  |
| Maturity: age, pace, open issues | OpenVINO Apache-2.0, pushed 2026-12-05; TensorRT open parts Apache-2.0, the binaries come from NVIDIA and their license was not stated on the page; onnxruntime not verified (the API answered 404) | [doc: GitHub API and github.com/NVIDIA/TensorRT, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | vendor binaries; TensorRT engines are tied to the GPU and version | TensorRT README |

## Verdict

`adopt, later`. Needed only when a model goes to an edge board; T1 does not.

## What to take

At brick 1.5: one experiment per target (FP32 vs INT8) with the same `config.yaml`; record the runtime versions in `ENV.md`. Re-check onnxruntime and the TensorRT license then.

Knowledge page: none; this short intake keeps the facts in the card (decisions log of the CV plan, 2026-12-05).

## Max

