# RobustLab portable demo

Start with `index.html`. The demonstrations, completed-run dashboard, and their required assets are contained in this folder.

For the actual experiment result, open:

`results/baseline_collision_mesh/index.html`

That page explains what passed, why the benchmark stopped after Level 3, how far the robot reached in every saved attempt, and links to the saved result JSON, summary JSON, generated worlds, and native runner logs.

The completed run retained its highest navigation checkpoint but not the robot's full trajectory. The dashboard therefore labels distance as an estimate along the known route. It does not present that estimate as measured odometry. This run did not record videos or frame-level snapshots, so the report states that clearly instead of showing placeholder media. Newly started native runs now retain compact trajectory, position, speed, orientation, timing, and checkpoint telemetry automatically; full video capture can be enabled explicitly for visual-evidence runs.

The pages can be opened directly from disk. If an editor preview still blocks local images, run the following command inside this folder and open `http://localhost:8000`:

```bash
python3 -m http.server 8000
```

The `tiered` catalogues preserve their `previews/../worlds` directory relationship so that the World JSON links continue to work.
