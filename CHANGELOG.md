# Changelog

All notable changes to okbase are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and okbase uses
[Semantic Versioning](https://semver.org/) (see docs/releasing.md for what counts as a
breaking change). This file is generated from commit messages by git-cliff.

## [0.2.8] - 2026-12-23

### Bug fixes

- **deps:** calamine 0.40 and other security updates (#75) (7611e67)

## [0.2.7] - 2026-11-20

### Continuous integration

- **release:** ship the vendored ONNX Runtime third-party notices (#65) (0361b45)

### Dependencies

- **deps:** anydoc 0.2.5 (zip 9) and drop the zip 8 advisory assessment (#62) (b03635a)

## [0.2.6] - 2026-11-15

### Bug fixes

- **deps:** update rmcp, rusqlite and calamine for security advisories (d77b35a)

### Documentation

- show recorded benchmark results in README (2047e0a)

### Continuous integration

- move macOS jobs off the retired macos-14 image (6cf5adc)

## [0.2.5] - 2026-10-18

### Bug fixes

- **cli:** recommend the runnable default adopt preview (b8a096b)

### Build and packaging

- reduce dev and test debug information (6a48185)

### Dependencies

- **deps:** bump the minor-and-patch group across 1 directory with 6 updates (9dbc907)
- **deps:** bump serde-saphyr from 1.3.0 to 2.0.0 (d9fe546)

## [0.2.4] - 2026-10-18

### Bug fixes

- **deps:** update rustls to address session and handshake advisories (dda734f)

### Documentation

- add a dedicated Cargo installation section (dfc680d)

### Build and packaging

- prepare workspace crates for crates.io publishing (8b065bd)
- integrate crates.io into installation and release workflow (92d92be)
- bound ZIP extraction advisory exceptions with audited readers and regression tests (0e56ff2)

### Continuous integration

- validate and publish releases with crates.io Trusted Publishing (2a01305)
- serialize release retries and prohibit asset overwrites (b937ee0)

## [0.2.3] - 2026-10-12

### Bug fixes

- **cli:** direct doctor config failures to okbase.toml (c1d68d8)

### Documentation

- save end-to-end issues and PR release workflow (f229ab2)

### Continuous integration

- bump actions/setup-node (c7b23bc)

## [0.2.2] - 2026-10-11

### Bug fixes

- **cli:** preserve the selected bundle in doctor repairs (0b09fe5)
- **index:** serialize concurrent index synchronization (9fb0360)

### Dependencies

- **deps:** bump the minor-and-patch group with 4 updates (26fdce3)

### Other

- **cli:** isolate onboarding from the surrounding Codex session (0969ab9)

## [0.2.1] - 2026-10-09

### Bug fixes

- **cli:** diagnose invalid state directories and empty bundles (a9475ad)
- **query:** preserve matching lines in overlapping grep context (358759f)
- **cli:** explain removal for script and Cargo installations (a31dca0)

### Documentation

- add an agent-report issue template agents can fill from the CLI (cf7a2b1)
- **cli:** document usage errors outside the JSON contract (cba2fdd)

### Other

- **cli:** compare decoded diagnostic paths on Windows (06ee126)
- **cli:** resolve equivalent executable paths across platforms (7af2e43)
- **cli:** avoid writable executable copies in removal checks (996565b)

## [0.2.0] - 2026-10-04

### Features

- **query:** graph API and okbase graph command (79012a0)
- **web:** okbase view, a read-only web viewer (9ad3dec)

### Bug fixes

- **release:** build okbase-full where ONNX Runtime links (ce208df)
- **release:** okbase-full needs glibc 2.39 on Linux (f6b2eeb)

### Documentation

- commit only the release files, never git commit -a (b549180)
- check the glibc the Linux binaries need after a release (db70668)
- okbase view and the graph API (8335311)

### Continuous integration

- build okbase-full on the release runners (bb46916)
- check that the committed viewer build matches its sources (9350f18)

## [0.1.0] - 2026-10-04

### Features

- **core:** concept model, frontmatter round-trip and OKF validation (a6aa899)
- **standard:** levels L0-L2, foreign field mapping and tag vocabulary (ac7de54)
- **analyze:** folding, Japanese tokenization, stemming and language hints (102a3b6)
- **index:** incremental SQLite index with chunks and full-text search (e256e75)
- **query:** grep, get, list, query, catalog, links, stats with Scope (889680d)
- **lint:** rule engine, standard rules, SARIF output and --fix-safe (7ba9e02)
- **mcp:** stdio MCP server with capability-based tools; okbase facade (b13110a)
- **skills:** okbase-answer skill and agent install for Claude Code and Codex (aa7e99e)
- **cli:** okbase command-line interface (12ccafa)
- **data:** datasets module — CSV/TSV/XLSX as read-only SQL (242e5f0)
- **adopt:** turn plain markdown folders into OKF bundles (ad1d14e)
- **skills:** okbase-curate and okbase-adopt skills; unreviewed-generated lint (11948c3)
- **vocab:** okbase vocab — tag usage and vocabulary suggestion (48160be)
- **analyze:** download the Japanese dictionary on first use (3fb59c0)
- **embed:** opt-in embeddings crate — local ONNX models and API (b82ff0f)
- **search:** semantic search and retrieval behind the embed module (8876988)
- **mcp:** streamable HTTP transport and router() for hosts (21ffbdb)
- **embed:** EmbeddingGemma fp32 option, 2048-token inputs, license accepted once (59419e6)
- **cli:** okbase advise recommends a setup per bundle (d4a52e3)
- **embed:** custom ONNX models (custom:<name>) (8a18314)
- **tune:** agent-written questions for fine-tuning, embed eval (9261958)
- **tune:** train, export, eval gate, activate and rollback (6ce5ed4)
- **agent:** many bundles, shared servers, uninstall, status, clean (a7f7dab)
- **cli:** machine contract, okbase onboard, help --agent (903a1f5)
- **cli:** okbase doctor (ee9d65c)
- agent bootstrap (README for agents, llms.txt, okbase-setup skill) (6167059)
- **core:** respect .gitignore and skip dependency folders (U1) (11bc53a)
- docs-site and vault profiles; adopt keeps sites working (U2, U5, U6) (7ac51a3)
- okbase scan; onboard plans for the folder it is in (U3, U4) (1db3ab0)
- okbase init, okbase new and the okbase-author skill (U7) (1d129c6)
- **convert:** okbase-convert, a controlled wrapper over anydoc, pdf-inspector and htmd (I1) (90f8603)
- **index:** read PDF, Office and HTML documents directly (I2) (3bf8b0d)
- okbase import (plan, write, status, OCR by agents) (I3) (f9e9979)
- source documents in scan, onboard, doctor; okbase-import skill (I4) (7354629)
- **import:** ocr-next hands agents the scanned page image (0ea2323)
- **eval:** okbase-eval lexical replays real agents' tool calls (a3f4ff5)
- **convert:** export CCITT Group 4 scans as PNG (565455d)
- **mcp:** answer rules as server instructions; smaller tool list (54c79a7)
- **cli:** onboard ends with a report for the user (5e8e17d)

### Bug fixes

- **analyze:** calibrated token estimate; v0.3 retrieval evals (ea67a4b)
- **tune:** Vietnamese syllables, exact rollback, tune setup (d2b3b41)
- **mcp:** see edits during a session; Codex installs per project (c07acae)
- findings of the agent onboarding spike (S13) (be73fa6)
- findings of the real-folder agent runs (S13b) (844bc30)
- **mcp:** kb_query reads <field>_from/<field>_to as a range (21e45bc)
- **eval:** inherit okbase-mcp features from the workspace (471c898)
- findings of the readiness audit and the Codex spikes (b98cebf)
- keep LF line endings on checkout (Windows) (a463959)
- **cli:** run on a 16 MB stack (Windows main thread overflowed) (c99c73c)
- **skills:** compare Codex project paths loosely; Windows-safe test (cb2b76e)
- **adopt:** init's vocabulary example uses only the bundle's languages (405df5c)
- **install:** point to a source install when no release exists (e104076)

### Refactoring

- [**breaking**] rename the project to okbase (Open Knowledge base) (f64eda3)

### Documentation

- **eval:** v0.1 acceptance results — 93% on bundle L (bcc0c70)
- English design document (translation of PLAN.md v2.1) (1c37792)
- **eval:** v0.2 eval results — S5 x20, S9, S8 (2704967)
- **spikes:** S11 EmbeddingGemma LoRA fine-tune results (0112c6d)
- S11 pipeline, retrain policy and trade-offs (8252022)
- plan for okbase advise and embedding fine-tuning (3fd2920)
- **spikes:** S11 phase 0, tuned model as ONNX Q4 through okbase (562cc27)
- usage for small, medium and large projects (e861399)
- plan for agent-driven onboarding (56be651)
- plan for real-world folders (software repos, empty, partial OKF, nested bundles) (76a354f)
- conventions for end-user and agent-friendly tools (ce24bf9)
- usage for real folders, profiles, ignore rules, CI and bots (U8) (7626a83)
- **spikes:** S10-lite, light document import with anydoc and htmd (0434d20)
- plan for document import (anydoc + htmd, direct reading, agent OCR) (85411e1)
- **spikes:** I5, agents on a folder of source documents (4ba28cb)
- **spikes:** S14 page-image benchmark; spike index and quick numbers (992b919)
- roadmap status, handoff status and commit references (394ed94)
- cite the CCITT G4 commit (bedbc52)
- default binary size target is 100 MB (a47e890)
- **spikes:** S7 and S13 with Codex (9fd98d3)
- privacy, troubleshooting, FAQ, environment variables; fix stale facts (0c268fa)
- **spikes:** S13 with Codex after the sandbox fix (548b958)
- all documentation in English (708751d)
- okbase everywhere; the name in AGENTS.md; experiment results in the README (6872742)
- agent-first README: paste a prompt, the agent sets okbase up (38bed31)
- a shorter README: tables and key points, details on other pages (9b5866f)
- runbook for fixing open issues in batches (046d3ba)
- **runbook:** verify installer changes; say which checks did not run (1dd793f)
- runbook for merging pull requests and cutting releases (b4b4ba5)
- **runbook:** gh commands that work on older gh versions (ff6c99e)
- drop the pre-release note for the first release (22c841e)

### Build and packaging

- okbase-full no longer embeds the Japanese dictionary (cedaf9c)

### Continuous integration

- release workflow, curl installer, changelog and OSS templates (1b27525)
- newer release actions; dependabot ignores the MSRV toolchain and rcdom (4a0b1e4)

### Dependencies

- **deps:** raise minimums to the latest releases; accurate converter names (11af680)

### Other

- bootstrap workspace, licenses and CI (5fc83bc)
- add OKF sample and OpenClaw docs fixtures (4187c14)
- add synthetic business fixture from the biz-meta spike (8be25a5)
- add multilingual fixture from the embed-bench spike (e98647c)
- **eval:** v0.1 acceptance harness; SQLite busy timeout (6499968)
- ignore Python caches (37f287b)
- **eval:** v0.2 eval harness (S5 x20, S9 skill, S8 adopt) (38dc7c1)
- okbase-full in CI, build features in modules/dict status, README (45bcfae)
- **deny:** record ttf-parser (unmaintained) via pdf-inspector (d0eba82)
- raise MSRV to 1.89 for serde-saphyr 1.3 (376c416)
- **tune:** pin peft 0.21.2 (2795a79)
- **cli:** give each test its own install registry (Windows) (8f9b9c7)
- **tune:** platform-neutral path check; CI shows every failing test (3fb555e)


