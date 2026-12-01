# rl-paper-refiner

English · [简体中文](README_zh.md)

An instruction-only Agent Skill for editing Chinese and English reinforcement learning manuscripts, theses and research reports. It checks wording against the research setting. For example, a higher mean return on a reported task can support a comparison on that task, while a claim of statistical significance requires additional evidence.

## Scope

Use it to revise a full manuscript, translate a passage, audit technical terminology, reorganize an argument or align results across prose and tables. Its bilingual lexicon covers classical and deep RL, on- and off-policy learning, offline learning and evaluation, policy gradients, value estimation, world models, distributional methods, exploration, theory, multi-agent and hierarchical methods, constraints, risk, robotics, representation, generalization, adaptation, imitation, meta-learning and preference-based language model training. Cross-disciplinary papers can use several modules.

## Install and invoke

From this project's root in a POSIX shell, link the checkout into the Codex user skill directory. Keep the checkout available at the same location. For repository-scoped installation, place the skill folder under the target repository's `.agents/skills/` instead.

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD" "$HOME/.agents/skills/rl-paper-refiner"
```

Open a Codex session and select the skill with `$rl-paper-refiner`, followed by the request and the manuscript or excerpt. If discovery has not refreshed, restart the session. Other Agent Skills clients can load the complete folder through their documented local skill mechanism. Client discovery paths vary. The skill needs a host that can read Markdown references. It has no executable runtime or package dependencies. [Codex discovery](https://developers.openai.com/codex/skills) · [Agent Skills specification](https://agentskills.io/specification)

## Example requests

- “Use $rl-paper-refiner to revise this full offline evaluation paper. Preserve the estimator, logging policy and confidence intervals. Return edited LaTeX and flag unresolved issues separately.”
- “Audit the bilingual terminology in this value-based methods section. Check reward, return and value against the definitions and show where each change belongs.”
- “精修这段多智能体论文的中文，保留集中式训练与分散式执行时各智能体可用的信息。”
- “Polish this English convergence argument. Keep each quantifier, assumption and convergence mode.”
- “Reorder the introduction to this exploration paper so the reader understands the sparse-feedback problem before seeing the objective.”
- “Rewrite only the planning subsection. Explain how predictions inform actions using the supplied equations.”

## Contents

```text
SKILL.md                     Editing workflow and routing requirements
agents/openai.yaml           Codex display metadata
references/
  index.md                   Core reading and conditional routes
  terminology/               Bilingual subject tables and usage notes
  writing/                   Style, syntax, argument and section guidance
  examples/                  Hypothetical before-and-after passages
  verification/              Evidence, fidelity, privacy and review
  bibliography.md            Source identifiers and literature search map
README.md / README_zh.md      English and Chinese project guides
LICENSE
.gitignore
```

## Evidence and privacy

The 23 subject tables contain 1,509 classified entries. A source identifier points to reading for a topic. Check the relevant passage in the original work before assigning a definition or citation to a specific term. Retain English where a translation is unsettled and distinguish manuscript-defined names from public terminology. Access to full texts varies by host. The skill cannot resolve missing experimental records or certify proofs.

Edits preserve numerical results, protocols, assumptions, symbols and citation ownership. Potential scientific errors are flagged for the author. Manuscripts and experimental records are used for the current task only. Public literature queries use public terms. Keep unpublished material out of external services without authorization and out of shared skill files and examples.

## Maintaining the knowledge base

Locate the relevant subject in the index. For a proposed addition, provide the original term, definition in context, public source and precise location, Chinese usage where available, and any competing interpretation. Check existing aliases before adding a row. Update the index and bibliography when adding modules or sources. Exercise affected routes with neutral excerpts and compare the scientific content before and after revision. [Reference index](references/index.md)

Project material that the contributors are entitled to license is distributed under the MIT License. Third-party articles, books and other cited material retain their respective rights. [License](LICENSE)
