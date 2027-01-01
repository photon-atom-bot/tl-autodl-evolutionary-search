---
name: tl-autodl-evolutionary-search
description: Use when changing or reviewing this repository’s workflow caller, documentation, or validation scope for the `tl-autodl-evolutionary-search` Transfer-Learning syntax validator.
---

# tl-autodl-evolutionary-search

Use this skill in `photon-atom-bot/tl-autodl-evolutionary-search`, a small consumer repository whose README says it calls the reusable Transfer-Learning validator named `tl-autodl-evolutionary-search`. Its documented check is `python -m py_compile` against upstream `Transfer-Learning/python/autodl/evolutionary_search.py`; that checks syntax/bytecode only, does not import or execute the file, and does not establish behavioral correctness.

## Triggers

Apply this skill when asked to:

- Change, inspect, or explain the consumer’s GitHub Actions workflow or its relationship to the reusable validation suite.
- Update the README’s description of the validator, dispatch constraints, source reference, or validation guarantees.
- Assess whether a proposed check is syntax/static-only or would execute code, test behavior, or affect hardware.

## Workflow

1. Start with the README and the relevant file(s) under `.github/workflows/`; keep investigation limited to the requested change. Do not expand into an upstream code audit unless explicitly requested.
2. Preserve the validator’s narrow contract: it is a syntax/bytecode check, not an import, runtime test, behavior check, or hardware validation. Describe exactly what a proposed check does.
3. When reviewing suite integration, confirm the caller’s dispatch constraints and reusable-workflow reference from the checked-in files. The README currently says the caller is limited to `workflow_dispatch` until the reusable suite workflow is published, and that `@main` is provisional and should be replaced with the immutable commit SHA containing the suite before the first dispatch. Verify current repository state before repeating those statements as current facts.
4. Make the smallest relevant change. Do not invent validator inputs, outputs, APIs, compatibility guarantees, or upstream behavior; base claims on the repository’s documented evidence.
5. Verify safely: use static inspection or syntax/configuration checks appropriate to the files changed. Do not dispatch a workflow or run upstream validation unless explicitly asked. If syntax validation is requested and the documented target source is available, `python -m py_compile` is the stated check; report that it verifies syntax/bytecode only.
6. For performance or benchmark requests, avoid expensive, hardware-affecting, or runtime workloads unless explicitly authorized. Clarify from evidence whether the requested work is actually possible within this syntax-only consumer; do not treat timing or runtime testing as implied by its existing check.

## Scope boundaries

- This repository is a workflow/documentation consumer, not evidence that the upstream implementation has been audited or tested.
- Do not imply that `py_compile` confirms imports, runtime behavior, algorithm quality, performance, or hardware suitability.
- Do not trigger `workflow_dispatch`, execute benchmark workloads, or make external/upstream changes without explicit authorization.
- Do not claim a check passed unless it was actually run; distinguish static review from executed validation.

## Reporting

Summarize the files and exact configuration or documentation evidence reviewed. State each check actually performed and what it establishes. Call out unverified workflow availability, provisional references, or unavailable upstream source when relevant. Clearly label limitations, especially that syntax/bytecode validation is not runtime, behavioral, benchmark, or hardware validation.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
