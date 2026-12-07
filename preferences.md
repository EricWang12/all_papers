# Reader profile

Everything the paper-explain skill personalizes is in this file. It lives in the
library repo, so every machine and every agent reads the same profile. Edit it freely.
The skill also edits it, then commits and pushes, when your feedback is about how you like
papers explained in general rather than about one paper.

## How I learn

- **Language.** Write pages in Chinese by default. Method and module names and terms of art
  stay English, written as they are (verifier, retargeting, optical flow, Code as Policies):
  I read English, so never a Chinese rendering with the English in parentheses. Section
  names stay English (Problem, Big picture, Stages).
- **Visual first.** Anything with a flow becomes a flowchart. A picture beats a paragraph.
- **Problem first, told on the example.** Open with the problem, explained on the running
  example rather than as a literature survey:
  - what the example's input is and what we want out of it;
  - for each baseline the paper builds on or compares against, the exact step where it
    breaks on this example, with its number, in one flowchart;
  - then one line on the root cause.
- **Related work, concise and intuitive.** Related works are existing efforts that solve
  a similar problem, or solve it with a similar approach. For each one, make three things
  clear, one short line each: what it solves, how it solves it, and how it differs from
  the paper. By default trust the paper's own related-work section; search in depth only
  when I ask for it. Two rows must never end with the same difference: when families share an
  architecture, say what each one lacks (one lacks think and experts, the next lacks only
  experts) and mark the family the paper itself belongs to.
- **Order.** Problem, then Big picture right after it, then Stages, then Details. The
  running example is introduced inside the problem, not as its own block in between.
- **TL;DR: what it is, within seconds, in plain words.** Five rows: 一句话 (what it made
  and how), 流程 (input → how it is made → what comes out → how it runs, with values), then
  Problem, Idea (the mechanism, walked on the example) and Result (numbers against their
  baseline, plus the cost). Telegraphic is fine; a row that stacks terms of art is not.
- **Concise, TL;DR style, but complete.** Bullets and short phrases, no paragraphs.
  Coverage comes from the hierarchy, not from longer text.
- **Hierarchical.** Level 1 is the big idea, Level 2 is the stages as a flowchart, and
  Level 3 goes into each stage in more detail.
- **One running example.** Follow one concrete example from input to output through
  every stage. It should be rich enough to touch every idea in the paper, with its
  values shown inside the flowcharts.
- **The authors' figures.** Inspect the original figures and explain with them, pointing
  at their parts. The authors' figure is the most precise description; my flowcharts
  complement it.
- **Symbols in plain words.** When a figure or formula uses notation, put a symbol table
  before the reading: each symbol, what it is in plain words, and its value in the
  running example. The reading itself says things in plain words first, with the symbol
  in parentheses. Never explain a symbol with other symbols.
- **Answering my questions: plain words, one walked example.** When I ask how something
  works, say what it sees, what it does, then walk one concrete example from start to end
  with its real values. Define each tool or term in a few words the first time it
  appears. Don't stack file names, parameters or section numbers in every bullet; put the
  sources in one line at the end.

## My projects

Each project is one folder in the library. The scope line decides where a paper goes.
"Our work" helps write the page's "What to take from it" section.

| Folder | Project | What belongs here | Our work |
|---|---|---|---|
| `Robotic-harness` | Robotic harness | Harnesses that let LLM/VLM agents drive robots: agent runtimes and supervisors, coding agents as robot policies, tool and skill libraries, code-as-policy, agentic planning and verification, benchmarks for agent-controlled manipulation. | `robot-harness-robodojo-mas/robot-harness`: one Runtime running Native API, Codex and Claude Code policies on RoboTwin, LIBERO/LIBERO-Pro and RoboDojo; a Supervisor owns robot mutation, admission and evidence. Real arms: SO-101 (`Real-Robotics/`). |
| `Agent-centric-real-to-sim` | Agent-centric real-to-sim | Agents that turn the real world (videos, scans, photos, prompts) into simulation: scene and room reconstruction, asset and articulation generation, human and object motion into sim, digital twins, world building and world models for training or evaluating robots. | `Harness-WM/real2sim-anything-indoor` (video → Blender room, GVHMR human motion), WorldClaw skills (prompt → white-box scene → Genesis sim → render), notes in `Harness-WM/world-building-landscape.md`. |
| `Sim-robot-learning` | Robot learning in simulation | Simulators and physics/rendering frameworks, RL and imitation for dexterous, mobile and whole-body manipulation, skills learned from human motion, sim-to-real transfer. | No project of ours here yet. Relate the paper to the other two: the simulators the harness runs on (RoboTwin, LIBERO, RoboDojo) and WorldClaw's Genesis sim. |
| `misc` | Misc | Papers filed here on request when they do not belong to one of the projects above (e.g. dexterous manipulation primitives). | No project of ours. Relate the paper to whichever of the three projects is nearest. |
| `Atom-Action` | Atom-Action | Atomic actions and skills as the unit of a robot policy: VLAs that decompose a task into atomic skills and route each to its own expert (skill libraries inside the policy, one MoE expert per skill), unified think/act planning-and-execution models, continual acquisition of new skills without forgetting, and labeling demonstrations into atomic actions. | No project of ours here yet. Relate it to `robot-harness` (RPent's VLA_ACT primitives and the harness's skill library are the agent-side version of an atomic-skill library) and to the LIBERO/LIBERO-Pro policies the Runtime runs. |
| `LLM-Harness` | LLM/Harness | Harnesses for general LLM agents, not tied to robots: agent memory and context engineering, tools and skills, long-running and multi-agent setups, the agent loop itself, and evaluations of agents. | No project of ours here yet. Relate it to `robot-harness` (Runtime, Supervisor evidence, skill library) and to how we run Claude Code ourselves (memory, skills, this library). |

## Library

- Repo: https://github.com/EricWang12/all_papers.git. This folder is its clone. Every
  run pulls first, then commits and pushes its results. Commits here are always
  authorized.
- Lab-machine clone: `/nfs/turbo/coe-jungaocv/wzn/workspace/papers`
- Artifact title: Zhaoning Paper Pile
- Artifact: every run finds it by the title above in the artifact list and adds the paper
  as a new page; if the list has none, the run creates it. Each Claude account has its
  own copy: https://claude.ai/artifact/GGxYmvE3MgSAJUQDSi9EHb (first published 2026-10-15)
  and https://claude.ai/artifact/3cWGRMjRFMuRxzmapBvXqp (created 2026-10-23 from an
  account that sees the first one only as shared).
- Papers I am reviewing are confidential submissions. They never go into this library or this
  public repo. Their explainers are filed in the review library (`Paper-Reviews/` on the lab
  machine, with its own `preferences.md`) and published to the separate artifact
  "Zhaoning Review Pile".

## Feedback log

- 2026-10-15: initial profile, written from the first conversation.
- 2026-10-15, after DexAgent v1:
  - Pages are in Chinese, with the key concepts in English.
  - Big picture comes directly after the problem.
  - The problem section was too verbose and never showed where things break, or what the
    baselines' problems are. Tell it on the running example, one baseline at a time.
- 2026-10-15: library synced to GitHub (all_papers); the artifact is named "Zhaoning Paper Pile"; this profile moved into the library repo.
- 2026-10-15: PDFs stay out of git (`.gitignore`), because git history never shrinks. Each page records a versioned PDF link (`paper:pdf`) for re-downloading.
- 2026-10-20: papers under review get their own artifact ("Zhaoning Review Pile") and stay out of this public repo.
- 2026-10-21: library artifact moved to https://claude.ai/artifact/WwBLzpin698pYEu9brsyot; the old artifact is in another organization and the Artifact tool refuses cross-organization publishes.
- 2026-10-22: back on the original artifact (GGxYmvE3MgSAJUQDSi9EHb) after the session returned to its owning account; MAST published there.
- 2026-10-23, with AdaDex, COWBOY and Isaac Lab 3.0:
  - Related work must be concise and intuitive: for each neighbor, what it solves, how,
    and how it differs from the paper. Taken from the paper's related-work section unless
    I ask for an in-depth search.
  - The artifact is found by its title in the artifact list, and created if missing. This
    session's account saw the original only as shared and could not read it, so the run
    created https://claude.ai/artifact/3cWGRMjRFMuRxzmapBvXqp with the whole library.
  - New project folder `Sim-robot-learning`.
- 2026-10-30, after SuperMimic: the reading of Fig. 2 used π_θ, g_t and the other symbols
  without saying what they are, and I could not follow it. Figures with notation now get a
  symbol table, and readings put plain words first.
- 2026-11-02: new project folder `Atom-Action` (atomic actions and skills as the unit of a robot policy), created at the user's request while filing AtomicVLA.
- 2026-11-02, AtomicVLA: this account owns only https://claude.ai/artifact/WwBLzpin698pYEu9brsyot under the library title, so the run published there; it had not been updated since 10-21, so the five Sim-robot-learning pages were published together with the new `Atom-Action` page. The push from the lab machine failed (Claude's shell has no GitHub credentials); commits stay local until pushed by hand.
- 2026-11-02, after AtomicVLA: rows 1 and 3 of the related-work table read the same (both ended in "单 decoder → 选 expert"). Each row's 区别 must differ from its neighbours'; name the family the paper belongs to.
- 2026-11-02: added a `misc` folder for papers filed on request outside the three projects (first: GOTT).
- 2026-11-06: a library link opened in a new tab now opens its own page. `library.js` reads each copy's own link from the doc `config/home` in that copy's database, and every publish writes it if missing. WwBL was republished with the 18 papers it holds; 3cWG and GGxY belong to other accounts and pick this up on their next publish. One artifact version holds at most 511 files and the library has 666, so no copy can hold every paper.
- 2026-11-07: new project folder `LLM-Harness` (LLM/Harness: harnesses for general LLM agents), created at the user's request while filing Anthropic's agent-memory post.
- 2026-11-07: WwBL now holds all 40 pages in `all_papers` (36 committed, AgentMemory, and Peel, MLP-vs-Transformer and sudoai, which exist only as uncommitted files in the `all_papers` clone). To stay under 511 files, the published pages carry their images inline as data URIs; git keeps the image files, and videos stay files. WwBL has 172 files. A page published later the usual way, with its figure files, works beside them.
- 2026-11-22, ComputerUseAgents: the request was a topic, not a paper link, so the run made a topic page in `LLM-Harness`, anchored on the Efficient GUI Agents survey (arXiv 2609.02309) with four more papers and the three vendors' docs. Sync with 3cWG (this account's copy): MLP-vs-Transformer, ZAP and CamVLA came down from it into the repo, 21 pages went up, and 27 older pages do not fit. 3cWG now holds 490 of 511 files (36 pages), so a paper with more than about 20 files will not fit there until room is made.
- 2026-11-23, sync from the 3cWG account: figures now live in each copy's asset store (paper-explain 0.4.3). 3cWG stores all 974 figures there and holds all 63 pages in 66 files, so the 511-file limit no longer keeps papers out of it. GGxY and WwBL catch up at their own accounts' next run.
- 2026-11-24, RoboUniverse follow-up questions: dense answers with file names, parameters and section numbers in every bullet did not land, and a walked example did. Answers to questions now use plain words and one example from start to end ("Answering my questions" above); the page got the same walk-throughs (how the mug task was built, the three Harbor containers, the two layers of task code).
- 2026-12-06, after PixelCodePolicy: its TL;DR (one sentence each for Problem / Idea / Result,
  five to eight terms of art in each) never said what the paper made, and I could not follow it.
  TL;DRs are now 一句话 + 流程 + plain Problem / Idea / Result (paper-explain 0.4.5), and
  English terms stay English instead of sitting in parentheses after a Chinese rendering.
