# Reverse Engineering Research & Taxonomy

**Goal:** given an unfamiliar *real compiled program*, discover what is interesting about it and minimize the total cost of reaching a defensible, useful understanding. The project automates cheap structural work so an LLM can spend more of its budget framing questions, comparing hypotheses, choosing discriminating evidence, updating beliefs, and explaining what matters. It is a research/education experiment, **not** a claim of a finished autonomous reverse-engineering assistant.

**Status:** experimental. Different scripts belong to different investigations; do not assume the whole repository is one working pipeline. Findings and heuristics are hypotheses until independently checked.

## Start here

Do **not** try to memorize the toolkit's command set. If you are exploring an unfamiliar target, start with its structural brief; if you already have a question, use the investigation context. Neither is a substitute for a durable map of the whole target.

```
python cli.py investigation new "How does this program dispatch work?" --target mgba \
  --stop "the dispatch mechanism is supported by discriminating evidence"
python cli.py context
```

`context` is the entry point for a focused investigation. It combines the state that should change the next reasoning step: active question and parent goal, live hypotheses and recent evidence, consequential uncertainties, stopping condition, a small cross-cost structural option set, and the available escalation families. Rich calltrees, P-Code, pseudocode and full briefs remain underneath for selective descent. The existing brief and context commands do not yet provide complete, reusable coverage of every source region. See the discovery principle below.

| I want to… | Start with | Why |
| --- | --- | --- |
| Give an LLM the smallest sufficient investigation context | `python cli.py context` / `--json` | Combines question, hypotheses, recent evidence, stopping rule and bounded structural options without flooding context |
| Preserve or update the active question, hypotheses and stopping rule | `python cli.py investigation` / `python cli.py status` | Keeps the investigation question-relative across tools and sessions |
| Try the dynamic classifier on a particular binary/function | `python cli.py --help`; inspect `cli.py` examples | The current classifier's command entry point; execution is platform/dependency-specific |
| Get the compact structural map for an analyzed binary | `python cli.py brief [label]` | Bounded LLM packet: overview, structurally novel candidates, interpretation and an explicit coverage boundary; inherits the active target when possible |
| Understand how machine-code structure is categorized | [TAXONOMY.md](TAXONOMY.md) | Function archetypes, graph motifs, limitations and investigation priorities |
| Understand the P-Code experiments | [PCODE_PIPELINE.md](PCODE_PIPELINE.md) | Lifting, clustering and corpus-level analysis |
| Investigate *stripped* binaries where names are not available | [STRIPPED_ANALYSIS_DESIGN.md](STRIPPED_ANALYSIS_DESIGN.md) | Hypotheses and proposed research, **not** a guaranteed implemented workflow |
| Browse accumulated binary-specific explanations | [briefs/](briefs/) | Per-target research briefs, not interchangeable proof of behavioral correctness |

Run commands from the repo root. Some scripts assume Windows, Ghidra, preexisting artifacts, binaries, configured paths, or other external dependencies. A missing prerequisite is **not** evidence that the technique itself failed. Read the command's header and explicit errors before proceeding. Never execute an unknown binary outside an appropriately isolated environment.

## How to investigate a binary

1. **Explore or frame the investigation.** When the question is not yet clear, orient broadly and let the system suggest questions. Record the question, parent purpose, what a useful result must enable, plausible hypotheses and an explicit stopping condition. During focused work, ask another question when its answers could change evidence selection or the final decision. During discovery, look for unfamiliar capabilities and relationships even when their usefulness is not yet clear.
2. **Orient cheaply.** Use the structural brief and other deterministic summaries to understand the landscape before reading functions locally. Structural novelty estimates investigation cost/uncertainty; it is **not** semantic importance.
3. **Choose by expected value.** In focused work, filter structural candidates through the active question. During discovery, preserve a broad map rather than ranking everything against that question. Prefer evidence that most cheaply separates live hypotheses rather than accumulating observations indiscriminately.
4. **Escalate adaptively.** Move from static evidence to targeted classification/simulation, state recovery, memory or runtime observation only when the cheaper layer cannot resolve a consequential uncertainty.
5. **Update beliefs explicitly.** Record observations separately from interpretations; mark hypotheses supported, weakened or rejected rather than silently replacing them.
6. **Stop and explain.** Stop when the intended decision/understanding is supported well enough, competing hypotheses are practically equivalent, or the next experiment is not worth its cost. Preserve residual uncertainty and state what new evidence or change would justify reopening the branch.

**Stopping rule:** stop investigating when the question is answered to an appropriate confidence level, the next experiment is not worth its cost, or an explicit blocker has been reached. A comprehensively classified binary is not automatically an educational success.

## Where the work lives

- **Operational spine:** [cli.py](cli.py) + [investigation.py](investigation.py). The question/hypotheses/stop rule govern which evidence is worth collecting.
- **Structural orientation:** `python cli.py brief [label]` is the normal surface. [structural/](structural/) contains the persisted extractor → normalizer → grammar → clustering → WL implementation and should normally remain invisible to the LLM. Use `--rebuild-corpus` only when the evidence substrate needs refreshing.
- **Structural extraction:** [structural/](structural/) contains Ghidra extraction, PE/ELF/archive readers, P-Code lifting, grammar/clustering/WL and brief generation. These are deterministic evidence-producing mechanisms beneath the `brief` surface.
- **Targeted escalation:** [dynamic/](dynamic/) contains behavioral execution, simulation, state/memory observation, vtable recovery and runtime escalation. [reasoning/](reasoning/) contains LLM semantic naming, concrete trace reasoning and understanding-hole maps. These answer specific uncertainties; they are not a mandatory pipeline.
- **Evidence:** [evidence/](evidence/) contains optional target configuration/oracles, the cross-layer knowledge bus and accumulated observation corpus. Local investigation state, [briefs/](briefs/) and [TAXONOMY.md](TAXONOMY.md) are higher-level evidence/navigation artifacts. Target-specific facts are configuration, not project architecture.
- **Research on better routing:** [research/structural_signals/](research/structural_signals/) studies geometry, convergence, GF(2), spectral and related signals; [research/validation/](research/validation/) audits whether the measurement pipeline itself is trustworthy. Research earns operational adoption only if it improves downstream decisions/understanding per cost.
- **Quarantined investigation scripts:** [potential_deletion/](potential_deletion/) holds superseded, one-off, debugging and ambiguous experiments moved without deleting their contents. They are **not** active entry points. Review each for reusable evidence, overlap, or genuine obsolescence before rescue or deletion. Because some scripts assume the old root-relative imports and specific local files, relocation is not a promise that they run unchanged.
- **Reference data:** [CWE/](CWE/) contains a large upstream CWE dataset plus utilities; it is not part of the default binary-learning loop.
- **Design history:** [STRIPPED_ANALYSIS_DESIGN.md](STRIPPED_ANALYSIS_DESIGN.md) and [PCODE_PIPELINE.md](PCODE_PIPELINE.md). Distinguish plans from demonstrated outcomes.

## Research principles

- **Questions and exploration guide each other.** A question can guide tool selection, but exploring the system can also guide the selection of questions. Do not deploy a sophisticated algorithm merely because it exists.
- **Observation before assertion.** Say what an instrument measured, what you infer, and what would falsify that inference.
- **Abstain explicitly.** `unresolved` is more useful than an attractive but unverified function name.
- **Budget globally.** Static scoring and taxonomy help route scarce attention; deep dynamic analysis is only justified when it changes the answer.
- **Optimize the surface area of discovery.** Bounding context should not mean narrowly filtering information according to the question we happen to be asking. Often we do not yet know what questions are worth asking. During an exploratory pass, cheaply map and index the broader system so future investigators can discover interesting mechanisms, relationships and questions without repeatedly examining the original files or rerunning instrumentation. Preserve complete evidence underneath; spend expensive reasoning selectively. A good map should help a fresh investigator discover new questions even when the original files are temporarily unavailable. The [Microsoft source atlas](https://github.com/JadanPoll/microsoft/tree/main/source_atlas) is a later example: coarse zones, landmarks, full-coverage tiles and known paths, tied to retained originals. These are navigation aids, not proof of behavior.
- **Make failures useful.** Distinguish whether a task ran, whether it collected what was expected, and what the evidence establishes. Return a small copyable outcome with unmet expectations and reasons, separate from the discovery map and full evidence. A successful command is not necessarily a successful experiment.
- **Make the interface subtractive.** If an operation is not obvious in a live demo, or a returning user would not remember or care how to use it in a month, simplify its exposure. Let the toolkit absorb implementation details; keep specialized capabilities discoverable for an LLM without forcing humans to memorize them. Show progress and failures plainly. Automate mechanical work incrementally; human feedback can expose waste that premature automation hides.
- **Make results discoverable.** A future reader should be able to find the relevant binary, question, evidence, and next step without reconstructing the entire project's history.
- **Prioritize educational value.** A small convincing case study of an unknown binary matters more than many impressive-looking unsituated metrics.

**Consolidation criterion:** every component must improve at least one of: question framing, orientation, relevance estimation, uncertainty reduction, evidence quality, reusable learning, or investigation cost. Specialized capabilities may remain numerous for an LLM, but they must be cheaply rediscoverable and should not occupy the main operational path. Research may remain valuable without being runtime machinery. A component that produces interesting output but never changes a downstream decision, belief, stopping point or explanation has not earned operational existence.

**Milestone worth expanding for others:** on a previously unseen stripped binary, independently produce a useful, evidence-backed explanation of a nontrivial subsystem, including a successful discriminating check, with limited manual guidance. Until that is repeatable, prefer experiments and minimal maintenance over more infrastructure.

## Later methodological references

The [Richer Scientific Method](https://github.com/JadanPoll/Learning_Visualizations_Taxonomy/blob/main/Navigationals/The_Richer_Scientific_Method.md), [Richer Engineering Method](https://github.com/JadanPoll/Learning_Visualizations_Taxonomy/blob/main/Navigationals/The_Richer_Engineering_Method.md) (especially REM-04.03), and [Microsoft research audit](https://github.com/JadanPoll/microsoft/blob/main/source_atlas/RESEARCH_PROCESS_AUDIT_2026-11-17.md) develop these ideas further. These guide future improvements; the existing CLI and experimental scripts are not yet a demonstration of the desired human interface.
