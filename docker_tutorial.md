# Docker Architecture & Containerization

*Comprehensive Technical Reference & Workflow Tutorial*

| Isolation Model | Boot Speed | Overlay2 Storage | OCI Runtime |
|---|---|---|---|
| **Shared Kernel** | **< 1 Second** | **Copy-on-Write** | **runc / crun** |
| OS-Level Virtualization | vs. Minutes for VMs | Read-Only Base Layers | Namespaces & Cgroups |

## Contents

- [1. Virtual Machines vs. Docker Containers](#1-virtual-machines-vs-docker-containers)
- [2. Docker Engine Architecture & Low-Level Execution Pipeline](#2-docker-engine-architecture--low-level-execution-pipeline)
- [3. Layer Stacking & Copy-on-Write (CoW) Storage](#3-layer-stacking--copy-on-write-cow-storage)
- [4. Practical Multi-Stage Docker Builds](#4-practical-multi-stage-docker-builds)

## 1. Virtual Machines vs. Docker Containers

A central point of confusion when learning containerization is how Docker differs from traditional Virtual Machines (VMs). The core technical distinction lies in the boundary of isolation: **VMs isolate hardware, while containers isolate operating system processes.**

| Dimension | Virtual Machine (VM) | Docker Container |
|---|---|---|
| Virtualization Level | Hardware emulation via Hypervisor (KVM, VMware) | OS Kernel sharing via Linux kernel primitives |
| Operating System | Full Guest OS (kernel, daemons, drivers) per VM | Shared Host OS Kernel; no guest OS to boot |
| Boot Time | Slow (tens of seconds to several minutes) | Instantaneous (milliseconds to under a second) |
| Memory Overhead | Heavy (1–4 GB minimum for guest OS idle memory) | Minimal (megabytes; only application runtime) |
| Storage Footprint | Gigabytes per VM image (full OS disk image) | Megabytes (only app binary & direct libraries) |
| Isolation Security | Hard hardware-level isolation via hypervisor | Process-level isolation via Namespaces & Cgroups |

**Figure 1: Resource Overhead & Startup Performance Comparison (VMs vs. Containers)**

| Metric | Virtual Machine | Docker Container |
|---|---:|---:|
| Minimum RAM | 2048 MB | 20 MB |
| Disk Storage | 20000 MB | 200 MB |
| Startup Time | 45.0 s | 0.8 s |

### The Real-World Analogy

**Virtual Machines = Standalone Houses:** Imagine constructing separate standalone houses inside a giant warehouse. Each house requires its own foundation, plumbing, electric generator, and heating system. Building 5 apps requires 5 entire standalone houses.

**Containers = Apartments in a Complex:** Imagine an apartment building. All apartments share the building's main foundation, plumbing, and power grid (**Host OS Kernel**). However, each apartment has a locked door, private rooms, and separate utilities (**Namespaces & Cgroups**). Leasing 5 rooms is far more efficient than building 5 complete houses.

## 2. Docker Engine Architecture & Low-Level Execution Pipeline

Docker follows a client-server architecture. When a developer executes a command, it travels through several specialized layers down to the Linux kernel primitives that establish process boundaries.

| Component | Architectural Role & Functionality |
|---|---|
| **Docker CLI** | Command Line Interface (`docker build`, `docker run`). Translates user intent into REST API HTTP requests. |
| **dockerd (Engine)** | Background daemon handling high-level coordination: REST API endpoint, port mapping, volume management, & BuildKit. |
| **containerd** | Daemon managing full container lifecycle: pulling images, expanding overlay layers, snapshotting, & spawning shims. |
| **containerd-shim** | Small process keeping container standard I/O (stdin/stdout) open. Allows dockerd/containerd restarts without stopping containers. |
| **runc / crun** | OCI compliant low-level runtime. Interacts directly with Linux kernel syscalls to build namespaces/cgroups, then exits. |
| **Linux Kernel** | Enforces isolation via Namespaces (PID, NET, MNT, IPC, UTS, USER) and resource limits via Control Groups (cgroups). |

### Step-by-Step Execution Journey: From `docker run` to Process Execution

1. **CLI Request:** Executing `docker run -d -p 8080:80 nginx` sends a REST API call to `dockerd` over `/var/run/docker.sock`.
2. **Engine Coordination:** `dockerd` resolves port mappings, volume mounts, and network plugins, then forwards an OCI specification to `containerd` via gRPC.
3. **Lifecycle & Snapshot:** `containerd` unpacks the read-only image layers, mounts a writable layer using overlay2, and spawns a `containerd-shim`.
4. **Low-Level Execution:** `containerd-shim` invokes `runc`. `runc` issues kernel system calls: creates PID (process tree), NET (virtual interface), and MNT (mount table with `pivot_root`) namespaces, assigns cgroup memory/CPU caps, executes `execve()` to start the container process, and exits.

## 3. Layer Stacking & Copy-on-Write (CoW) Storage

Docker images are built as a stack of immutable, read-only layers. Each layer represents a file system delta created by instructions in a Dockerfile.

**How Layers Copy Files Without Duplication:**

1. **Union File System (overlay2):** Mounts all read-only image layers into a single unified root filesystem view.
2. **Temporary Writable Layer:** During image creation or container startup, a thin writable layer is placed on top of the read-only stack.
3. **Copy-on-Write (CoW):** When a process reads a file, it reads directly from the lower read-only layer (no copying). When a process modifies or deletes a file from a lower layer, the Union FS copies that specific file up into the writable layer first and performs the edit there. The original lower read-only layer remains completely untouched.
4. **Freezing the Delta:** When `docker build` completes an instruction, BuildKit snapshots the writable layer's changes, commits it as a new immutable read-only layer, and discards the container.

## 4. Practical Multi-Stage Docker Builds

In a single-stage build, build tools, compilers, and source code are baked into the final image, resulting in bloated file sizes and security risks. Multi-stage builds solve this by allowing multiple `FROM` instructions in a single Dockerfile, enabling developers to copy only compiled artifacts into a clean runtime stage.

### What Happens During `docker build`

Example: `docker build -t myapp:1.0 .`

1. **Build request:** The CLI hands the build to BuildKit, using `.` as the build context. Files listed in `.dockerignore` are excluded.
2. **Parse the Dockerfile:** BuildKit turns the instructions into a dependency graph, so independent stages can run in parallel.
3. **Check the cache:** Unchanged steps are reused. Once a step changes, the steps that depend on it are rebuilt.
4. **Execute steps:** `RUN` instructions execute in temporary containers. Filesystem changes are saved as layers, while instructions like `CMD` and `EXPOSE` only update image metadata.
5. **Export the image:** The final stage becomes the image and is tagged `myapp:1.0`.

### Example Multi-Stage Dockerfile

```dockerfile
# STAGE 1: Heavy Build Environment
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /myapp ./cmd/api

# STAGE 2: Minimal Runtime Environment
FROM alpine:latest AS runner
RUN adduser -D appuser
USER appuser
WORKDIR /home/appuser
COPY --from=builder /myapp /home/appuser/myapp
EXPOSE 8080
CMD ["/home/appuser/myapp"]
```

**Figure 2: Final Image Disk Size Reduction using Multi-Stage Build Pattern**

| Build Pattern | Contents | Final Image Size |
|---|---|---:|
| Single-Stage | Compiler + Source | 350 MB |
| Multi-Stage | Binary + Alpine | 15 MB |

### Key Benefits & Layer Caching Best Practices

- **Order Instructions by Frequency of Change:** Place rarely changed instructions (base image, dependency installs) at the top of the Dockerfile. Copying dependency files (`go.mod`/`package.json`) before app source code ensures Docker reuses cached layers during rebuilds.
- **BuildKit Cache Mounts:** Use `RUN --mount=type=cache,target=/root/.cache/go-build` to persist compiler caches across builds without creating extra image layers.
- **Minimal Security Surface:** The final runtime image excludes compilers, package managers, and source code, eliminating potential exploit vectors.

### Dockerfile Commands Explained

#### `FROM`

Sets the base image and starts a new build stage. `AS` names the stage so later stages can copy from it.

```dockerfile
FROM golang:1.22-alpine AS builder
```

#### `COPY`

Copies files from the build context into the image. With `--from`, it copies from another stage instead.

```dockerfile
COPY go.mod go.sum ./                       # dependency files into WORKDIR
COPY . .                                    # the rest of the build context
COPY --from=builder /myapp /home/appuser/myapp   # binary from the builder stage
```

#### `CMD` vs. `ENTRYPOINT`

| | `CMD` | `ENTRYPOINT` |
|---|---|---|
| Purpose | Default command or default arguments | The executable the container always runs |
| `docker run image <args>` | `<args>` replace `CMD` | `<args>` are appended (exec form) |
| How to override | Add a command after the image name | Use the `--entrypoint` flag |

They can be combined:

```dockerfile
ENTRYPOINT ["ping"]
CMD ["localhost"]
```

- `docker run image` runs `ping localhost`.
- `docker run image example.com` runs `ping example.com`.

Prefer the exec (JSON array) form shown above. With the shell form, `ENTRYPOINT ping`, `CMD` and run arguments are ignored, and stop signals may not reach your process.

#### The `/app` Folder (`WORKDIR /app`)

`/app` is a naming convention, not a special Docker folder. `WORKDIR /app` creates it if it doesn't exist and makes it the current directory for the instructions that follow, such as `RUN`, `COPY` and `CMD`. So in `COPY . .`, the second `.` means `/app`.

In the example above, `/app` exists only in the `builder` stage. The final image contains the compiled binary in `/home/appuser`, not the source code in `/app`.
