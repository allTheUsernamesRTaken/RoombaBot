# Rover Planning Prompt Pack

Use these prompts one at a time and in order. Each prompt produces a bounded document whose decisions should be based on evidence available at that point.

Do not run every prompt immediately. The later prompts explicitly depend on accepted earlier documents and hardware results.

## Reusable preamble

Paste this before every prompt below:

```text
You are assisting with Rover, a portfolio-focused autonomous home robot built
on a Roomba 500. The product pitch is: "A Roomba you talk to that knows where
your stuff is."

Priority order:
1. A finished, reliable, measurable project suitable for general big-tech SWE
   applications.
2. A compelling 60-90 second demo.
3. Safety, testability, observability, and clean interfaces.
4. Extensibility.
5. Feature count.

Read docs/START_HERE.md and every accepted document or lab result I provide.
Preserve their decisions unless new evidence justifies a change. When you
recommend changing one, identify the conflicting evidence and write a proposed
decision-record entry instead of silently changing the architecture.

Separate statements into FACT, ASSUMPTION, and OPEN QUESTION where ambiguity
matters. Never invent hardware capabilities, benchmarks, protocol behavior, or
test results. Every OPEN QUESTION must include:
- why it matters;
- whether it blocks the next milestone;
- the smallest experiment that resolves it;
- a measurable success criterion;
- a time budget;
- a safe fallback;
- a decision deadline.

Prefer tables, state machines, schemas, and acceptance criteria over long prose.
Keep core scope separate from stretch scope. Design only as far ahead as needed
to avoid rework; fully specify interfaces only for the next implementation
milestone. Do not write production code in this task.
```

## Prompt 1: Project charter and decision ledger

Run now. Output: `docs/00_PROJECT_CHARTER.md`.

```text
Write docs/00_PROJECT_CHARTER.md.

It must contain:
- product pitch and target demo;
- primary user stories;
- portfolio goals for a broad SWE role;
- explicit non-goals;
- immutable safety/physical constraints;
- reversible working decisions;
- a decision ledger with status: proposed, adopted, rejected, superseded;
- definition of vertical-slice v1 and polished v1;
- criteria for adding a feature or purchasing hardware;
- a scope budget that limits simultaneous active subsystems;
- completion criteria that are observable rather than aspirational.

Do not produce a full architecture. Identify contradictions with START_HERE.md
instead of resolving them silently.
```

## Prompt 2: Feasibility experiments

Run now, then execute the experiments before proceeding to architecture. Output: `docs/01_FEASIBILITY.md`.

```text
Write docs/01_FEASIBILITY.md as an executable experiment plan.

Cover at least:
- WSL2 mirrored networking and Windows Firewall;
- Record3DStream Python and ROS 2 Jazzy paths;
- RGB/depth/pose/IMU timestamps, rates, drops, latency, reconnect, and thermal
  behavior;
- iPhone mounting, extrinsic calibration, vibration, blind zone, and ARKit
  tracking degradation;
- exact Roomba model and Open Interface capability probe;
- availability and behavior of encoder versus distance/angle packets;
- OI sleep, wake, Safe-mode reinitialization, and dock behavior;
- ESP32-to-laptop Wi-Fi latency and dropout behavior.

For each experiment provide prerequisites, safe procedure, data to record,
metric, pass/conditional-pass/fail thresholds, maximum time budget, cleanup,
fallback, and the architectural decision it controls.

End with a one-page results template. Do not claim that any experiment has
passed until actual evidence is supplied.
```

## Prompt 3: Safety case and firmware behavior

Run after the exact Roomba/OI facts have been recorded. Output: `docs/02_SAFETY_AND_FIRMWARE.md`.

```text
Using the accepted feasibility results, write
docs/02_SAFETY_AND_FIRMWARE.md.

Specify:
- safety boundary and threat/fault model;
- which failures are handled by firmware versus laptop software;
- firmware state machine including boot, OI initialization, idle, driving,
  fault-stop, docked/sleeping, wake/reinitialization, and reconnect;
- command lease, heartbeat, velocity/radius clamps, sequence handling, and
  fail-closed defaults;
- bump/cliff behavior and recovery policy;
- exact OI opcodes and packets only where verified from authoritative material;
- electrical assumptions and checks without pretending the document replaces
  qualified electrical review;
- concurrency/task model and worst-case stop latency budget;
- unit, transition, fault-injection, bench, and floor-test matrices;
- evidence required before first floor drive.

Explicitly prohibit automatic motion resumption after reconnect or reset.
```

## Prompt 4: Interfaces, frames, and time

Run after the sensor and Roomba feasibility decisions. Output: `docs/03_INTERFACES.md`.

```text
Write docs/03_INTERFACES.md for the next two milestones only.

Specify:
- component boundary diagram;
- TF frame tree and ownership of each transform;
- Rover-owned ROS topics, services, and actions with type, units, expected rate,
  QoS, frame, and producer/consumer;
- adapter boundary around Record3DStream so the rest of Rover does not depend
  on its custom protocol;
- ESP32 wire framing, versioning, length, checksum/CRC, sequence number,
  monotonic timestamp, acknowledgements, and error handling;
- time-domain model across iPhone, ESP32, WSL, and recorded bags;
- clock-offset measurement and timestamp conversion strategy;
- health/status schema and structured failure reasons;
- compatibility and versioning rules;
- fake-hardware and rosbag replay contracts.

Do not expose wheel velocity through MCP. Mark future semantic-command APIs as
drafts rather than fully specifying them.
```

## Prompt 5: Sensor, mapping, and localization design

Run only after real phone recordings exist. Output: `docs/04_SENSOR_AND_LOCALIZATION.md`.

```text
Using the supplied phone recordings and measurements, write
docs/04_SENSOR_AND_LOCALIZATION.md.

Compare the evidence-backed options for:
- wheel odometry;
- ARKit pose as local odometry;
- ARKit relocalization/jump handling;
- confidence-filtered phone depth to PointCloud2;
- gravity-aligned PointCloud2 to LaserScan conversion;
- local obstacle costmaps versus persistent occupancy maps;
- ownership of odom->base_link and map->odom;
- dock/fiducial alignment for cross-session localization;
- near-field blind-zone mitigation;
- optional ultrasonic/ToF or 360-degree lidar fallback.

Include the exact data flow, frame math, calibration artifacts, covariance and
tracking-quality policy, jump detection/recovery state machine, evaluation
protocol, and a sensor-purchase decision gate.

Do not assume that Nav2 creates maps. Name the component responsible for each
map and transform. Do not recommend purchasing a sensor without tying it to a
failed measured criterion.
```

## Prompt 6: Milestones and acceptance tests

Run after the first four documents are accepted. Output: `docs/05_MILESTONES.md`.

```text
Write docs/05_MILESTONES.md.

Create the smallest sequence of independently demonstrable milestones from:
- safe mobile base;
- sensor streaming and replay;
- visible-object detection;
- controlled visible-object approach;
- mapping and coordinate-goal navigation;
- semantic memory and cross-session retrieval;
- voice/typed high-level command path;
- optional MCP adapter.

For each milestone provide:
- user-visible outcome;
- prerequisites and explicitly excluded work;
- implementation slices no larger than a few days;
- quantitative acceptance criteria;
- automated, replay, fault-injection, bench, and floor tests;
- data/rosbag evidence to retain;
- a 60-90 second demo script;
- rollback and de-scope trigger;
- the precise resume claim the evidence could eventually support.

Do not include person following, serverless telemetry, model-tier routing, or a
custom iOS app in the critical path.
```

## Prompt 7: Evaluation and reproducibility

Run before declaring the first milestone complete. Output: `docs/06_EVALUATION.md`.

```text
Write docs/06_EVALUATION.md as a reproducible test protocol.

Cover:
- named test environments and route layouts;
- trial counts and failure definitions;
- stop latency, packet loss, reconnect, frame age, VIO/odom drift, detection,
  approach, navigation, and semantic-retrieval metrics;
- baseline-versus-improvement comparisons;
- rosbag recording topic sets, QoS overrides, metadata, and naming;
- deterministic replay and fake-hardware fixtures;
- result tables with confidence intervals where appropriate;
- regression thresholds;
- how to avoid selecting only successful demo runs;
- artifact retention that lets another developer reproduce each claim.

Do not fabricate baseline values. Provide empty tables and commands/procedures
for collecting them.
```

## Prompt 8: Semantic memory and command boundary

Run only after visible-object approach and coordinate navigation work. Output: `docs/07_SEMANTIC_COMMANDS.md`.

```text
Write docs/07_SEMANTIC_COMMANDS.md.

Design:
- object observation and entity schemas;
- label normalization, confidence, pose covariance, timestamps, supporting
  frame reference, stale state, and detector version;
- duplicate fusion, contradictory observations, moving objects, and expiry;
- generation of safe viewing/approach poses rather than object-centroid goals;
- deterministic command grammar and typed intents;
- long-running ROS action lifecycle, cancellation, timeout, idempotency, and
  structured errors;
- LLM tool validation and admission control;
- MCP as an optional adapter with local authentication, audit log, and
  single-controller lease.

Keep velocity commands below the high-level action boundary. Define evaluation
cases for ambiguous, unsafe, unsupported, and stale-object requests.
```

## Prompt 9: BOM and purchase gates

Run after feasibility experiments, not before. Output: `docs/08_BOM.md`.

```text
Write docs/08_BOM.md using current evidence and current prices from cited
sources.

Separate:
- already owned;
- required now;
- required only after a passed milestone;
- optional reliability upgrade;
- stretch hardware.

For each purchase include purpose, interfaces, electrical requirements,
software/driver maturity, total landed-cost range, cheaper alternative, failure
mode, and the measured criterion that authorizes the purchase.

Explicitly compare no additional range sensor, fixed ultrasonic/ToF,
multizone ToF, salvaged rotating vacuum lidar, and commercial 2D lidar. Do not
treat a single-ray distance sensor as equivalent to a 360-degree scanner.
```

## Prompt 10: Portfolio and demo package

Run after measurements exist. Output: `docs/09_PORTFOLIO.md`.

```text
Write docs/09_PORTFOLIO.md using only supplied evidence.

Produce:
- a 60-90 second primary demo storyboard;
- a longer technical-demo outline;
- architecture diagram annotations aimed at general SWE interviewers;
- README structure;
- measurement plots/tables worth publishing;
- likely interview questions and evidence-backed answers;
- resume bullets in problem/action/result form;
- a claim-to-evidence table linking every number to a test artifact.

Clearly label unearned future bullets as DRAFT / NOT YET SUPPORTED. Do not claim
that Rover's team built Record3DStream, Nav2, ARKit, ROS 2, or other external
dependencies. Emphasize integration, boundaries, validation, improvements, and
measured results that belong to this project.
```

## Per-milestone implementation prompt

Use this only after the corresponding design and acceptance criteria are accepted:

```text
Implement only milestone <NAME> from docs/05_MILESTONES.md.

First read START_HERE.md, the project charter, relevant decision records,
interfaces, safety document, and evaluation protocol. Inspect the current
repository and preserve unrelated user changes.

Before editing, report:
- the smallest vertical implementation slice;
- assumptions already supported by evidence;
- unresolved blockers;
- files expected to change;
- tests that will prove completion.

Then implement, test, and collect the required evidence. Do not implement later
milestones, speculative abstractions, or stretch features. Do not weaken safety
behavior to make a demo pass. If hardware is unavailable, implement replay/fake
hardware support and state exactly which physical acceptance tests remain.

Finish by updating the milestone evidence table and decision ledger. Never mark
the milestone complete unless every required acceptance criterion has passed or
is explicitly recorded as pending hardware validation.
```

