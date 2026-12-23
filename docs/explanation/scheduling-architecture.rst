Resource Scheduling Architecture
================================

Backend.AI separates control-plane scheduling from data-plane container
execution so heterogeneous GPU clusters can serve multiple users fairly.

Control Plane vs. Data Plane
----------------------------

- **Manager (Control Plane):** Authenticates requests, enforces resource
  policies, and tracks cluster-wide capacity.
- **Agent (Data Plane):** Runs on each compute node, spawns isolated
  containers, and reports real-time GPU, CPU, and memory telemetry.
- **Storage Proxy:** Brokers access to persistent vFolders across nodes
  without exposing raw filesystem credentials to user containers.

Fractional GPU Scheduling
-------------------------

When multiple workloads do not require an entire physical GPU,
fractional allocation (``cuda.shares``) partitions compute and memory
quotas across containers. This improves overall GPU utilization while
preserving strict per-session isolation boundaries.
