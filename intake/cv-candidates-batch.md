# CV candidates from Max's wiki and the conductor's list: short verdicts

Date: 2026-12-05. Link: one per row. Found by: Max's wiki catalogs and the conductor's web list (`data/cv-mentor/08-wiki-tools.md`, `10-tool-candidates.md`, private). Status: closed.
Inputs read: the GitHub REST API, repository pages and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run. One row per candidate that did not need a card of its own; each row covers the five criteria in short.

## What it is

The rest of the candidate list for the CV architectures, judged together because none of them is needed by a v1 architecture now.

## Criteria

| Candidate | Finding (relevance, overlap, conflict, maturity, risk) | Verdict | Source |
|---|---|---|---|
| Ultralytics YOLO | already used in the course; AGPL-3.0: code that ships with it inherits AGPL, so public repositories must say so or use the paid license (not checked); pushed 2026-12-05 | adopt, in use; license line in every public README that uses it | [doc: api.github.com/repos/ultralytics/ultralytics, checked 2026-12-05; attribution of the API answer is low confidence] |
| SAHI | tiled inference for small objects; overlaps supervision; license file exists, type not verified | idea, later: decide against supervision at brick 1.5 | [doc: github.com/obss/sahi, checked 2026-12-05] |
| COCO metrics: faster-coco-eval, pycocotools | standard detection metrics; faster-coco-eval Apache-2.0; pycocotools license not shown on the page, 401 open issues | adopt, later: faster-coco-eval with the first detection experiment | [doc: github.com/MiXaiLL76/faster_coco_eval; github.com/cocodataset/cocoapi, checked 2026-12-05] |
| CVAT, Label Studio | annotation tools; CVAT MIT, Label Studio Apache-2.0; both run as servers | idea, later: when a dataset needs new labels | [doc: github.com/cvat-ai/cvat; github.com/HumanSignal/label-studio, checked 2026-12-05] |
| GeoDeep | detection on georeferenced rasters with ONNX models; AGPL-3.0; downloads models by id into `~/.cache/geodeep` on first use | not-relevant: Drone SR works on video frames, not georeferenced rasters | [doc: github.com/uav4geo/GeoDeep, checked 2026-12-05] |
| Tesseract (Mirage), Material Maker, PartUV, ComfyUI MatAnyone and other 3D tools | synthetic scenes, textures, UV, matting; not verified by the wiki's own rule | not-relevant now; input for stage H (synthetic data) | Max's wiki `catalog-3d-vfx` |
| CV skills in Claude skill marketplaces | weak; one graded D by the conductor's search | reject: cv-core's own skills cover the procedures | conductor web list, 2026-12-05 |
| hol-guard, SkillSpector, OpenSandbox | checks before execution, skill scanning, sandbox; not verified | idea: postponed row in cv-core threat model (scan third-party skills before install) | Max's wiki `catalog-agents`; cv-core `docs/harness.md` |
| Context Mode, OpenWiki, Understand Anything | context outside the window, repository wiki, knowledge graph; not verified | not-relevant to v1: the wiki and hub-lookup cover it | Max's wiki `catalog-mcp`, `catalog-claude-code` |
| Max's install-guard hook and `library` skill | ask before installs; search Max's library before writing a tool | adopt: Max's own; reuse the pattern in the orchestrator and cv-lab (stages D, E) | Max's wiki `pipelines/library-setup` |

## Verdict

Mixed, per row. None blocks stage C, D or E; the adopted rows are used when their sign appears.

## What to take

- A license line for AGPL tools in public READMEs (Ultralytics, GeoDeep).
- The install-guard pattern for stages D and E.

## Max

