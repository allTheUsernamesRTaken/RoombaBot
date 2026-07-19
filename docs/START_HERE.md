# Rover: Start Here

This document is the execution entry point for Rover. Its purpose is to prevent the project from turning into a large speculative architecture exercise before the risky hardware assumptions have been tested.

The immediate objective is **not** autonomous navigation or an LLM demo. It is to prove that the proposed development environment and sensor path work, then build a safe mobile base.

## Product and portfolio objective

> A Roomba you talk to that knows where your stuff is.

Priority order:

1. A finished, reliable, measurable system suitable for general SWE applications.
2. A compelling 60–90 second demo.
3. Clean safety, networking, observability, and test boundaries.
4. Architectural extensibility.
5. Feature count.

Do not add a subsystem merely because it sounds impressive. Every subsystem must improve the pitch, measurable engineering evidence, or demo reliability.

## Working decisions for the next two weeks

These are reversible working decisions, not permanent architectural law. Change one only after recording the evidence that motivated the change.

| Area | Working decision | Status |
|---|---|---|
| Robot | Roomba 500 through the Open Interface, always in OI Safe mode | Fixed safety constraint |
| Motor safety | A dedicated ESP32 owns command expiry, heartbeat, bump/cliff response, and motor stop | Fixed safety constraint |
| Main compute | Off-robot Windows 11 laptop | Fixed physical constraint |
| ROS environment | ROS 2 Jazzy in WSL2 Ubuntu 24.04 with mirrored networking | Provisional; test immediately |
| Primary sensor head | iPhone 12 Pro running the free Record3DStream App Store app | Provisional; test immediately |
| Phone transport | Phone streams directly to the laptop over local Wi-Fi | Working decision |
| Phone integration | Wrap the third-party ROS driver behind Rover-owned topics, health checks, recordings, and tests | Working decision |
| Additional lidar | Do not purchase one yet | Deferred until sensor evaluation |
| Ultrasonic/ToF sensors | Do not purchase yet; consider later for near-field redundancy | Deferred |
| Custom iOS app | Build only if measured limitations justify replacing the external app, or after the core demo works | Deferred |
| LLM/MCP | High-level actions only; no direct velocity control | Fixed control-boundary constraint |
| Person following/backend/model routing | Stretch work after the core semantic-navigation demo | Deferred |

Record3DStream and its companion code:

- App: <https://apps.apple.com/ca/app/record3dstream-pathon/id6761314229>
- SDK, ROS 2 Jazzy driver, calibration tools: <https://github.com/PathOn-AI/pathon_opensource/tree/main/iphone_sensor_suite/Record3DStream>

Because this is a young third-party project, pin the upstream commit used in every experiment and keep Rover's downstream interfaces independent of its custom protocol.

## The first checkpoint: prove the sensor path

This checkpoint is intentionally before Nav2, object detection, voice, or custom firmware. It is free, fast, and retires several foundational risks.

### 1. Capture an environment inventory

Create `docs/lab-notes/environment.md` and record:

- Windows version and build.
- WSL version and networking mode.
- Ubuntu version.
- ROS distribution and middleware implementation.
- iPhone model, iOS version, free storage, and battery health if available.
- Wi-Fi router/access-point model and whether the laptop and phone are on the same LAN.
- ESP32 board model.
- Exact Roomba model number.
- Links and commit hashes for every third-party repository tested.

Do not put secrets, Wi-Fi passwords, device identifiers, or API keys in the repository.

### 2. Prove WSL networking before ROS complexity

Use WSL2 mirrored networking. Establish that:

- The phone can connect to a simple server in WSL over the LAN.
- WSL can receive sustained traffic without Windows Firewall silently blocking it.
- The connection survives for at least 15 minutes.
- Round-trip latency and packet loss are recorded.

If this fails, test the same receiver directly on Windows. That separates an app/network problem from a WSL problem.

### 3. Prove the iPhone stream in layers

Do not start with the full navigation launch file.

1. Install Record3DStream on the iPhone.
2. Pin the PathOn repository commit used for the experiment.
3. Run its smallest Python receiver and confirm that RGB, depth, confidence, pose, intrinsics, and IMU data are present.
4. Run the ROS 2 Jazzy driver.
5. Inspect the documented topics and TF frames.
6. Visualize RGB, depth, point cloud, pose, and synthetic `LaserScan` in RViz or Foxglove.
7. Record at least one stationary dataset and one hand-carried motion dataset.
8. Replay the recording without the phone connected.

Do not assume a published topic is correct merely because it exists. Check units, frame IDs, orientation, timestamps, and whether messages stop or become invalid when ARKit tracking degrades.

### 4. Measure the stream

Measure rather than describe:

| Metric | Initial pass criterion |
|---|---:|
| Continuous runtime | 15 minutes without manual restart |
| RGB rate | At least 15 Hz sustained |
| Depth rate | At least 10 Hz sustained |
| Pose availability | Present during normal textured indoor motion |
| End-to-end frame age | Record p50 and p95; no hard threshold until measured |
| Dropped/reordered messages | Count and report |
| Reconnect after Wi-Fi interruption | Returns without reinstalling/restarting the entire stack |
| Thermal behavior | No unusable throttling during the 15-minute run |
| Replay | Core visualization works from recorded data with the phone disconnected |

These are feasibility criteria, not final performance requirements. The first run establishes the baseline used to set real thresholds.

### 5. Test the intended mounting geometry

Temporarily mount the iPhone securely. Do not drive the robot near stairs.

- Ensure the rear camera and LiDAR are unobstructed.
- Test the phone vertically and at the proposed tilt.
- Publish a measured `base_link -> camera_link` transform.
- Use the upstream ArUco calibration tooling as a starting point.
- Inspect the floor blind zone and the effect of mast vibration.
- Rotate or manually move the robot while recording tracking state, pose, depth, and point cloud.
- Verify that any synthetic `LaserScan` is produced in a gravity-aligned robot frame rather than naïvely sliced in a tilted camera frame.

### Sensor checkpoint exit decision

Create `docs/decisions/0001-phone-sensor-path.md` with exactly one outcome:

- **Adopt:** The iPhone stream is good enough for the next milestone.
- **Adopt with limitations:** Continue, but list limitations and compensating controls.
- **Reject:** Record the failed criteria and choose a fallback.

Potential fallbacks, in order:

1. Modify or wrap the laptop-side open-source driver.
2. Try another existing iPhone streaming app.
3. Use the Motorola for RGB and add a documented depth/mapping sensor.
4. Build a custom ARKit app only when the missing capability is explicit.

Do not purchase a 360-degree lidar solely because the first test is imperfect. Purchase one only when a measured limitation blocks an acceptance criterion.

## The second checkpoint: safe mobile base

The sensor work and safe-base work are independent. Once the sensor feasibility run is recorded, the safe base becomes the primary implementation focus.

### Safety rules

- Perform initial drive-command tests with the wheels raised and the robot physically restrained.
- Verify the exact Roomba Open Interface connector pinout from an authoritative manual before applying power.
- Level-shift the Roomba's 5 V transmit signal before connecting it to a 3.3 V ESP32 input.
- Verify buck-converter output with a meter before connecting the ESP32 or phone.
- Never depend on the laptop, ROS, Wi-Fi, an LLM, or a phone for the emergency stop path.
- Do not implement normal motion before command expiry and heartbeat-stop behavior exist.

### Firmware state machine required before floor driving

At minimum:

```text
BOOT
  -> OI_INITIALIZING
  -> SAFE_IDLE
  -> DRIVING

Any state
  -> FAULT_STOPPED on bump, cliff, invalid packet, watchdog expiry,
     OI state loss, or explicit emergency stop

FAULT_STOPPED
  -> SAFE_IDLE only through a deliberate, validated reset sequence
```

The ESP32 must apply velocity/radius clamps, command sequence checks, and a short command lease. Receiving one valid command must never authorize indefinite motion.

### Safe-base exit criteria

- Teleoperation uses OI Safe mode.
- Bump and cliff events stop motion locally.
- Laptop heartbeat loss stops motion within a measured bound.
- Stale, malformed, duplicated, and out-of-order commands do not cause uncontrolled motion.
- Reconnection does not resume the previous velocity.
- Battery and OI state are visible in the dashboard.
- A recorded or fake-hardware test exercises every safety-state transition.
- A short demo shows teleoperation, telemetry, and deliberate communication loss.

## Do not build these yet

Until both checkpoints above have evidence-backed exit decisions, do not spend implementation time on:

- Nav2 tuning.
- Semantic object memory.
- LLM routing.
- MCP clients.
- Person following.
- Scheduled patrols.
- Cloud telemetry.
- A custom iOS application.
- A polished frontend.
- Additional sensor purchases.

Sketching downstream interfaces is acceptable. Treating them as finalized is not.

## Documentation workflow

Use the prompts in [PLANNING_PROMPTS.md](PLANNING_PROMPTS.md) in order. Do not ask one LLM to generate the entire design in a single pass.

For every planning document:

1. Give the LLM this file, all earlier accepted documents, and relevant lab evidence.
2. Request one bounded document.
3. Review every claim marked `FACT`, `ASSUMPTION`, or `OPEN QUESTION`.
4. Reject invented hardware facts and unjustified precision.
5. Commit the document separately from implementation changes.
6. Update the decision ledger when evidence changes a working decision.

The project should alternate between planning and evidence:

```text
small plan -> experiment -> recorded evidence -> decision -> implementation
```

It should not proceed as:

```text
large speculative plan -> more speculative plans -> rewrite everything
```

