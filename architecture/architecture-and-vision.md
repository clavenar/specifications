# Clavenar OS — Architecture and Vision
## Infrastructure for autonomous intelligence

**Architecture and vision — draft 0.251 — 5 December 2026**

**Project name:** Clavenar OS  
**Umbrella brand:** Clavenar — clavenar.io  
**Native CPU targets.** RV64 on QEMU `virt` is the reference platform. AMD64 boots on the QEMU PC with TCG or KVM. A Linux host with KVM can run a disposable AMD64 Goal Machine and review its declared output.

> Intelligence is untrusted. Authority is explicit. Autonomy is bounded. State is reversible where possible. Execution is accountable.

**Cross-distribution baseline, 3 December 2026.** Core `d89d3347` produced kernel 0.10.294 and `clv-abi` 0.0.228. Its signed RV64, AMD64 and Hosted archives share a source revision, an ABI source digest and a workspace lockfile. RV64 TCG, AMD64 TCG and AMD64 KVM each passed 153 policy cases and 222 network cases on Debian 13 and Ubuntu 26.04. The paired runs checked all four native upgrade directions from 0.10.269. [Release qualification](https://github.com/clavenar/core/blob/a1a0a08e/ROADMAP.md#core-010294-paired-qualification)

Offline verification matched the same 34 release and SDK archives, with 57 native job receipts and eight VM snapshots per environment. The Ubuntu lab used nested KVM. Every VM recovered the queued WASI reply and a read-only journal under delegated Linux resource limits. A later replay used the original native WASI workers from all 13 retained SDK pairs on each reference native profile. Nine pairs produced the expected result. The four workers with exact-version checks refused the newer ABI before reading input. Both signed host reports recorded ext4 for native journal measurements. [Paired deployment verifier](https://github.com/clavenar/core/blob/ff0259f2/README.md#verify-one-deployment-revision) · [Original SDK worker checks](https://github.com/clavenar/core/blob/67aab2a1/tests/verify_deployment_release.py)

The Core 0.11.280 paired Ubuntu run checked 169 Native policy cases, 256 network cases and eleven Virtual recovery profiles, including QEMU microVM and Firecracker. Offline verification checked all fourteen goal creation layouts and both writable-page ceilings in the Confidential checkpoint handoff. Separate Ubuntu runners reproduced a twelve-row classifier result from the signed Core 0.11.132 packages. [Paired Ubuntu deployment](https://github.com/clavenar/core/actions/runs/47533328821) · [Distributed verification](https://github.com/clavenar/core/actions/runs/47424875992)

Hosted retains approved input receipts through release switching and reissues the same approved bytes after rollback. The paired run checked same-schema switching and direct migrations from schemas 14 and 15 to schema 16. Each migration restored the approved pre-upgrade backup and reactivated the preserved upgraded ledger. The Hosted KVM profile retains the classifier result and measures guest CPU separately from Linux cgroup usage. The Core 0.10.202 GitHub runner independently checked systemd restart, backup recovery and guarded selection. [Hosted installation and recovery](https://github.com/clavenar/core/blob/bcc6a28c/README.md#switch-or-roll-back-an-installed-hosted-release) · [Hosted CI run](https://github.com/clavenar/core/actions/runs/47115470581)

Earlier builds demonstrated standalone classifier and checkpoint recovery with the NIC and host service device disabled, bounded userspace reflexes on both native targets, and a Hosted organizer using live Ollama and MCP with independent review and offline audit. [Native 0.4.199 acceptance](https://github.com/clavenar/core/blob/5dcc9a4deaa4ce4633e67acb15fe023e2efdb963/tests/verify_native_bundle.py) · [Standalone reflex](https://github.com/clavenar/core/blob/4169c41423cbe12f22db50f301167ec6411e46a9/docs/qemu-walkthroughs.md#verify-a-bounded-userspace-reflex) · [Hosted 0.5.199 organizer](https://github.com/clavenar/core/blob/a5bfbd3591b78fcc5734273a9faabd128bc7ee3d/tests/verify_hosted_organizer.py)

## 1. Executive summary

Clavenar OS is a capability-based operating system written in Rust for bounded, observable and reversible autonomous workloads. The kernel treats agents and their goals as first-class system entities with explicit authority and resource limits.

A conventional OS manages processes, memory, files, devices and CPU time. Clavenar OS would additionally coordinate goal lifetimes, delegated authority, agent communication, events, inference budgets, action quotas, approval requests, checkpoints and provenance. The model is a fallible planner, not a trusted security component.

The central research question is whether a clean-slate operating system can provide these guarantees more consistently, with a smaller auditable security boundary and less integration complexity, than an equivalently hardened Linux-hosted agent runtime.

The native kernel and its userland are the primary engineering deliverables. RV64 on QEMU `virt` with OpenSBI is the reference target. AMD64 boots on the QEMU PC under TCG and KVM. Clavenar Virtual runs this kernel as a guest. Disposable AMD64/KVM Goal Machines are the first proposed commercial native deployment. The Clavenar Hosted Linux daemon supervises static Linux and Wasm workers and can launch an approved AMD64/KVM Goal Machine for a declared workload. Physical RISC-V boards, robotics, hardware co-design and a dedicated Rust VMM are longer-term options.

Clavenar is not an agent-only OS. Conventional tools, services and native applications are essential; agents use these deterministic components to perform work efficiently. Three complementary execution models define the platform: imperative programs, goal-driven agents, and verified reactive policies (Agentic Reflex Architecture). MCP is a core user-space interoperability standard, not a privileged protocol or security boundary. Agent definitions combine detailed instructions, skills, workflows, requested capabilities, budgets and lifecycle settings.

### 1.1 Architecture decisions at a glance

| Decision | Chosen direction |
|---|---|
| Primary deliverable | Native Rust OS, RV64 first. Bootable kernel from phase 0; isolated conventional userland at v0.1. |
| Initial commercial native target | AMD64/KVM Goal Machines: separate guest OS per goal, with narrowly mediated host services. |
| Kernel boundary | Deterministic memory, capability, lifecycle and resource mechanisms; no LLM, JSON-RPC, HTTP or TLS in privileged code. |
| Agent model | Goal-scoped authority and budget, ordinary processes and tools, detailed versioned definitions and deterministic workflows. |
| Reflexes | Bounded event-driven policies; prove the semantics in user space before moving selected actions into the kernel. |
| Interoperability | MCP in user space; shared SDK and policy contracts across Hosted, Virtual and Bare Metal. |
| Inference | Provider-independent `modeld`; mock first, then restricted host bridge; native HTTPS at v0.7. |
| Virtualization | QEMU/TCG for RV64 development; QEMU/KVM for AMD64 deployment; optional direct-KVM VMM only after measurement. |
| Licensing | Prefer Apache 2.0 for the open core, subject to license and governance review. |

Sections 2–17 define the common architecture. Sections 18–20 and 25–27 cover research, threats and positioning. Sections 28–36 develop the subsystem and deployment designs. The roadmap defines release gates and the demonstration scenarios link to reproducible evidence. Document revisions and software releases are versioned independently. [Development roadmap](#23-development-roadmap) · [Demonstration scenarios](#241-demonstration-scenario) · [Earlier RV64 baseline](#21-rv64-prototype-and-verification-baseline)

## 2. Design philosophy

- **Everything is a resource.** Files, directories, devices, channels, memory, processes, models, snapshots and goals have explicit identities and lifetimes.
- **Every agent has a purpose.** Goals bind work to a structured policy, a budget, a deadline and a supervision tree.
- **Every action requires authority.** Capabilities grant specific rights, with no ambient access to unrelated resources.
- **Autonomy is bounded.** CPU, memory, storage, inference, spending and delegated work are limited by enforceable quotas.
- **Consequential operations are accountable.** Record the authenticated caller. Goal-owned work carries the goal identity and, when an agent acts, its identity as well.
- **Changes are reversible where practical.** Filesystem operations can be staged, inspected, committed or discarded. Irreversible external actions need separate authorization.
- **The kernel is deterministic in its enforcement.** Reasoning, model inference and interpretation of human goals occur in user space; the kernel enforces machine-readable policies. This does not imply that every execution schedule is deterministic.
- **Rust first.** Minimize and audit unsafe code, use typed handles, and favor explicit ownership and lifetime management.
- **Small and composable.** Keep trusted mechanisms small, move policy and services outside the kernel where practical, and avoid unnecessary compatibility baggage.
- **Observable by design.** Provide inspection, tracing, resource accounting and controlled replay interfaces.

## 3. What makes an OS agent-native?

| Conventional operating system | Agent-native Clavenar OS |
|---|---|
| Process and thread | Agent, goal, process and thread |
| Process control block | Process and agent control blocks |
| Program arguments | Goal, policy and constraints |
| CPU scheduling | CPU scheduling plus user-space inference and goal scheduling |
| Virtual memory | Virtual memory plus separately managed agent context |
| Files and application databases | Files, versioned resources and persistent agent state |
| Users, permissions and security policies | Explicit resource and action capabilities |
| IPC and signals | Typed IPC, events, delegation and supervision |
| CPU and memory quotas | Computational, inference, monetary and action budgets |
| Process checkpoint | Logical agent checkpoint and optional process checkpoint |
| System and application logs | Goal-to-action provenance |
| Command shell | Command and goal-oriented shell |

An agent is not necessarily a single process. An agent identity may be associated with one or more execution contexts over its lifetime. A goal may own several agents and child goals. Ordinary processes remain necessary for deterministic programs and services.

## 4. System architecture

```mermaid
flowchart TD
    Operator["Operator"] --> Services["Trusted user services: goals, approvals, storage and brokers"]
    Agents["Agents and tools in user mode"] -->|typed requests| Services
    Model["Model or external tool"] -->|untrusted results| Services
    Agents -->|syscalls| Kernel["Native kernel: address spaces, handles, scheduling and IPC"]
    Services -->|syscalls and IPC| Kernel
    Kernel --> Platform["Firmware and platform hardware or virtual devices"]
```

**Figure 4.** Proposed Native architecture. User-mode brokers hold service credentials and enforce goal policy. The kernel checks access to the objects it controls.

The prototype keeps scheduling, syscall dispatch and RamFS in one supervisor kernel. User tasks already have separate address spaces and bounded parent/child messages. Moving a filesystem or policy service into its own process will also require service endpoints, explicit delegation and recovery of committed state with current authority.

### 4.1 Trusted versus untrusted components

| Component | Responsibility |
|---|---|
| Kernel | Memory isolation, scheduling, handle validity, rights checks, bounded queues, revocation and resource enforcement |
| Trusted runtime services | Goal policy compilation, trusted inference accounting, approval UI, transactional storage, durable audit and recovery |
| Agent program | Planning, reasoning, selecting tools, proposing actions |
| Model | Producing suggestions and structured action proposals; never granting itself authority |
| External service bridge | Mediated inference, MCP and explicitly authorized artifact/approval services; no unrestricted host shell or generic network proxy |
| Human/operator | Defines authority, approves sensitive actions, inspects results and controls lifecycle |

The trusted computing base (TCB) includes every component whose compromise can violate the stated guarantee, not just the kernel. Native deployments depend on the processor, firmware, kernel and applicable trusted services. Virtual deployments also depend on the host Linux kernel, KVM or TCG, the VMM, host launcher, policy brokers and artifact publication path. Hosted deployments depend on Linux and the trusted sandbox/control-plane services. Isolate model inference and untrusted tools from these enforcement components. Section 26 defines the threat model.

## 5. Resource and capability model

Replace ambient filesystem and device authority with opaque, kernel-managed handles. A handle is an index or encoded identifier in a per-process capability table; user programs cannot manufacture additional authority by guessing a handle number. Generation counters can prevent stale handles from referring to newly allocated objects.

Illustrative Rust types:

```rust
pub type ObjectId = u64;
pub type AgentId = u64;
pub type GoalId = u64;
pub type ProcessId = u64;

pub enum Resource {
    File(ObjectId),
    Directory(ObjectId),
    Process(ProcessId),
    Agent(AgentId),
    Goal(GoalId),
    Channel(ObjectId),
    Memory(ObjectId),
    Device(ObjectId),
    Model(ObjectId),
    Snapshot(ObjectId),
}

pub struct Rights(pub u32);
impl Rights {
    pub const READ: u32 = 1 << 0;
    pub const WRITE: u32 = 1 << 1;
    pub const EXECUTE: u32 = 1 << 2;
    pub const TRANSFER: u32 = 1 << 3;
    pub const CREATE: u32 = 1 << 4;
    pub const DELETE: u32 = 1 << 5;
    pub const INSPECT: u32 = 1 << 6;
    pub const DELEGATE: u32 = 1 << 7;
}

pub struct Capability {
    pub resource: Resource,
    pub rights: Rights,
    pub goal: GoalId,
    pub generation: u64,
}
```

These fields describe a protected table entry. A caller presents an opaque handle and the handler resolves it in that caller's table. Copying an object ID or a serialized rights mask conveys no authority. The capability specification must also define object lifetimes, derivation lineage and the ordering of revocation against use.

### 5.1 Capability rules

- Default deny: a newly created agent receives no filesystem, network, device or inference authority unless explicitly granted.
- Rights attenuation: a derived capability can grant only a subset of its source rights.
- Delegation: children receive only authority that the parent is permitted to delegate.
- Goal scoping: capabilities can expire at a deadline or when the associated goal ends.
- Revocation: define handle-local close separately from recursive authority revocation. Maintain derivation lineage and check the live goal/capability generation at each authorization boundary. Revocation prevents new grants and new use of revoked rights; it cannot erase data already read. In-flight operations need a documented cancel, drain or reconcile outcome.
- Directory confinement: `open_at` resolves paths relative to an authorized directory handle. Prevent escape through `..`, absolute paths, symlinks, mounts or rename races as applicable.
- Object lifetime: handles cannot silently refer to recycled objects after deletion or restart.
- No ambient bypass: raw device access, arbitrary memory mapping, unrestricted networking, generic proxy tools and privileged IPC must not circumvent restrictions.

The boot shell owns raw UART input and uses a blocking console read at the prompt. Workloads receive stdin through pipes attached at launch. [Console calls](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#console-and-timer-calls)

Only the boot shell starts with a RamFS working directory (`/`). The initial `hello` task and a plain child start with an empty RamFS handle table and no working directory. A directory grant lets a child use read-only `open_at` within that tree. A goal owner can grant one regular file for reading, restrict delegation and revoke the derived handles. A rename goal can grant staging rights on up to two files. With `--read-under`, even an explicitly granted file must be linked inside the permitted tree at read time. RamFS checks the resolved object on every read by a goal member, including a delegated helper. [Launch and handle initialization](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/native/kernel/src/scheduler.rs) · [Read confinement in QEMU](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#limit-file-reads-to-a-directory)

### 5.2 Intent-based security

Goal-scoped policies answer whether a specific operation is allowed for a particular authorized task, rather than merely whether the user account has permission to access a resource.

```rust
// Conceptual policy, with types to be defined by the implementation.
struct GoalPolicy {
    goal: GoalId,
    resources: CapabilitySet,
    allowed_actions: ActionSet,
    deadline_ticks: u64,
    max_cost_usd_micros: u64,
    requires_approval: ActionSet,
}
```

For a goal such as “summarize the documents in /home/reports”, grant read access to that directory and no write/delete authority. Do not treat the natural-language sentence as an enforceable permission specification. A trusted service and/or human must translate the goal into explicit constraints.

The proposed **Goal Contract Enforcement Architecture (GCEA)** defines how that translation is checked. A planner proposes a contract. A trusted authorizer binds its version, resource scope, permitted effects and limits to the caller's delegable rights. At dispatch the resource handler checks the live grant, remaining budget and applicable preconditions. A backend must reject a contract if it cannot enforce a mandatory condition.

For a file organizer, one checkable condition could permit renaming files within the assigned directory while requiring every input file's contents to survive. A trusted storage service can compare the input snapshot with the staged result independently of the planner. Publication requires that check to pass on the exact diff under review. Claims such as “the files are organized well” remain for the reviewer. [Goal contract responsibilities](../engineering/repository-layout.md#42-goal-contract-enforcement-architecture-gcea)

## 6. Agents and goals as first-class objects

### 6.1 Agent control block

```rust
pub enum AgentState {
    Ready,
    Running,
    WaitingForModel,
    WaitingForEvent,
    WaitingForApproval,
    Suspended,
    Completed,
    Failed,
    Cancelled,
}

pub struct AgentBudget {
    pub cpu_ticks: u64,
    pub memory_pages: usize,
    pub tokens: u64,
    pub tool_calls: u64,
    pub child_agents: usize,
}

pub struct AgentControlBlock {
    pub id: AgentId,
    pub parent: Option<AgentId>,
    pub goal: GoalId,
    pub state: AgentState,
    pub priority: u8,
    pub budget: AgentBudget,
    pub checkpoint_id: Option<u64>,
}
```

This is a logical view of an agent. Each associated process records its agent ID, so an agent can have zero or more live processes. In the Native design the kernel protects identity, process association and local resource limits. The runtime records why an agent is waiting, its definition version, model context and checkpoints. Brokers own reservations and settlement for external spending. Wire representations use fixed-width values and specified units (Section 7).

### 6.2 Goal descriptors

A goal descriptor could be the defining abstraction of Clavenar OS, analogous in spirit to a file descriptor but representing an authorized scope of work.

```mermaid
flowchart LR
    accTitle: Goal descriptor
    accDescr: Goal 42 brings its owner, policy, capabilities, budgets, participants, events, private transaction and audit references together.
    Goal["Goal #42"] --- Authority["Identity and owner<br/>Structured policy and deadline<br/>Authorized capabilities"]
    Goal --- Work["Resource and economic budgets<br/>Attached agents and child goals<br/>Event subscriptions and pending operations"]
    Goal --- State["Private filesystem transaction<br/>Audit and checkpoint references"]
```

**Figure 6.2.** A goal descriptor holds the authority, participants and state for one goal.

Illustrative user-space API:

```rust
let goal = goal_create("Organize project files", policy, budget)?;
goal_attach(agent, goal)?;
goal_start(goal)?;
let outcome = goal_wait(goal)?;
if outcome.completed() {
    // The reviewer uses its separately granted handle for this goal.
    let diff = goal_diff(review_handle)?;
    goal_commit(review_handle, diff.version())?;
}
```

Explicitly cancelling a goal should propagate cancellation to its children, revoke the relevant authority, cancel supported in-flight requests, release resources, discard uncommitted changes and retain authorized audit history. Closing a handle should normally release a reference; cancellation on last close must be an explicit, documented policy so persistent goals are not accidentally destroyed.

**Cancellation and publication.** Successful completion stops the goal's execution authority. Its private changes can await a separate decision by a reviewer who holds commit authority for that goal (`review_handle` above). The storage service binds publication to the reviewed diff and its base version. Cancellation or expiry can still discard a pending transaction. The authority service orders cancellation against new grants, dispatches and publication. If cancellation wins, it rejects new work and publication. If publication wins, the committed version remains visible. Record the outcome, drain or cancel local work and retain reservations for dispatched external requests until their outcomes are reconciled.

### 6.3 Lifecycle

```mermaid
flowchart LR
    subgraph Live["Live goal"]
        Created --> Ready
        Ready --> Running
    end
    Running -->|work succeeds| Completed
    Running -->|unrecoverable failure| Failed
    Live -->|cancel or expire| Cancelled
```

**Figure 6.3.** Proposed goal execution states. Within a running goal, one agent can wait for a model, event or approval while another runs. An agent may be suspended or checkpointed at a safe point. A completed goal can still have a private transaction awaiting review (Section 12).

Agents may live for months without continuously consuming CPU. Use asynchronous event queues and bounded mailboxes instead of polling. Define deadlines, failure propagation, orphan cleanup and safe cancellation points.

## 7. System call and service interface

Keep the kernel ABI small. Many agent operations are better implemented as typed IPC requests to trusted user-space services than as distinct syscalls.

| Interface | Purpose | Suggested placement |
|---|---|---|
| `open_at`, `read`, `write`, `seek`, `close`, `inspect` | Resource access | Kernel or mediated filesystem service |
| `cap_derive`, `cap_transfer`, `cap_revoke` | Capability management | Kernel |
| `map`, `unmap` | Virtual memory | Kernel |
| `spawn`, `exit`, `wait`, `getpid` | Process lifecycle | Kernel |
| `message_send`, `message_recv` | Typed IPC | Kernel |
| `event_subscribe`, `event_wait` | Event-driven execution | Kernel + services |
| `agent_create`, `agent_spawn`, `agent_exit` | Agent identity and lifecycle | Runtime backed by kernel primitives |
| `agent_suspend`, `agent_resume`, `agent_status`, `agent_budget` | Agent control and inspection | Kernel + runtime |
| `goal_create`, `goal_attach`, `goal_start`, `goal_wait`, `goal_cancel`, `goal_commit` | Goal lifecycle | Runtime backed by protected goal objects |
| `model_submit`, `model_wait` | Asynchronous inference | Trusted inference broker |
| `approval_request` | Human authorization | Trusted approval service |
| `snapshot`, `restore`, `checkpoint` | Versioned state and recovery | Storage/runtime services |
| `audit_read` | Authorized provenance inspection | Audit service |
| `pipe`, `dup`, `dup2` (or explicit handle mapping) | Streams and child I/O | Kernel |
| `reflex_install`, `reflex_attach`, `reflex_disable`, `reflex_inspect` | Bounded reactive policy lifecycle | User-space service first, optional verified kernel backend |
| Tool discovery, MCP invocation, definition reload | Application protocols and configuration | User-space services over authenticated IPC |

The table describes the proposed service interfaces. At the Section 21 baseline, `clv-abi` 0.0.115 defines 78 native RV64 syscall numbers, 0–77. `ecall` takes the number in `a7` and up to six arguments in `a0`–`a5`. The primary result is in `a0`, with additional registers defined per call. For example, `wait` returns the child's completion kind and any disclosed detail, and typed IPC supplies a kernel-authenticated sender identity. [Shared syscall numbers](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/crates/clv-abi/src/lib.rs) · [Native ABI and wire formats](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md)

The versioned ABI should define fixed-width wire types, error values, argument structures, alignment and user-memory copying. Specify the boot ABI separately. Use explicit layouts for shared structures and validate sizes, versions and flags. Other CPU architectures can implement the same logical operations with their own entry instructions and registers.

## 8. Goal-oriented shell

At the native `clsh>` prompt, `help` lists the implemented commands, including `goal create`, `agent run`, `goal diff`, `goal commit` and `goal audit --reads`. The shell tracks its current goal handle. [Runnable shell walkthroughs](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md)

The following transcript illustrates the **proposed `clv` management CLI** for Native and Hosted. Section 31.6 defines how it would expose backend-specific operations.

```text
clv:/$ clv goal run --policy organizer --transaction "Organize files in /home"
Goal #42 created; agent #7 started
  Scope: /home (read, private write)
  Network: denied; delete: approval required
  Budget: 10000 tokens, 100 actions, 2 child agents
[agent:7] Found 18 files; proposed 3 directories
[agent:7] Private transaction ready for review

clv:/$ clv agent list
ID   STATE             GOAL
7    WAITING_APPROVAL  42
clv:/$ clv goal diff 42
clv:/$ clv goal audit 42
clv:/$ clv goal commit 42
```

Other proposed commands include `clv goal inspect 42`, `clv goal cancel 42`, `clv goal rollback 42`, `clv agent suspend 7`, `clv agent resume 7`, `clv agent inspect 7`, `clv agent replay 7`, `clv agent rewind 7 --checkpoint 8`, `clv reflex list`, `clv reflex inspect 18` and `clv mcp inspect github`. Conventional tools remain usable without an agent. File history and snapshot commands can be added when storage supports them.

## 9. Resource accounting and economic budgets

The operating system should extend traditional resource accounting to the economics of autonomous work. Goals and their descendants share hierarchical budgets. A child receives a reserved subset of its parent's budget, not a fresh independent allowance that can be used to bypass limits.

```yaml
budget:
  memory: 64MiB
  cpu_time: 30s
  filesystem_quota: 32MiB
  tokens: 100000
  inference_requests: 50
  tool_calls: 100
  max_cost_usd_micros: 500000
  child_agents: 4
  deadline: 10min
```

The Native HTTPS service charges request-tagged transmit and receive frames to the goal. Core 0.11.176 reserves 2,080 tokens before admitting the fixed model exchange and settles with the counts in a verified reply. An exchange that sent frames and ended without a verified reply retains its reservation. The shell reports the live and most recently closed balances. [Native model token balance](https://github.com/clavenar/core/blob/991f524dbb7db4a5b181a9571ec9fbcf62992365/docs/native-syscall-abi.md#native-model-token-balance)

Core 0.11.179 checks the owner's model token ceiling before sending frames or writing a pending checkpoint. Core 0.11.180 applies the ceiling to managed Native goals and records the settled charge. The Core 0.11.181 paired check verifies settlement with a ceiling of 2,080 tokens and refusal with a ceiling of 2,079 tokens on RV64 and AMD64. [Managed Native model budget](https://github.com/clavenar/core/blob/149da77ad17581d551b0d32cbb0b8b570f9ec2fd/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Core 0.11.194–0.11.196 add owner ceilings for Hosted model tokens, MCP calls and inference requests. Token and MCP reservations use the lower of the owner ceiling and pinned definition allowance. The request allowance counts one model dispatch regardless of its token use. A pending or unknown outcome holds the request and a cancellation before dispatch releases it. Hosted ledger schema 21 records the three ceilings in goal status, checkpoints and audits. Signed builds verified migrations from schema 18 through 21 and rollback from pinned backups. [Hosted goal limits](https://github.com/clavenar/core/blob/9411ba551a667c16b5c67b4c04dc2ed604421357/README.md#run-a-supervised-hosted-goal)

All monetary examples use integer millionths of a US dollar. Before dispatch, the trusted inference broker reserves a bound covering billable input, maximum output and applicable fees. A goal requiring a hard cost ceiling can use only providers and request types with an enforceable upper bound. The broker reconciles confirmed usage once and keeps the reservation for an unknown outcome. It holds provider credentials and controls access to the endpoint.

Core 0.11.286 implements a fixed simulated charge for a pinned Hosted mock provider. The owner sets the ceiling in millionths of a US dollar. Each request holds the fixed charge before dispatch. A confirmed completion or failure settles it once, an unknown result keeps it held, and cancellation before dispatch releases it. Schema 37 retains the approved price and the ceiling in the goal record and checkpoint. [Hosted provider budgets](https://github.com/clavenar/core/blob/7eb3680cc236df8965bcd3fa93efcc5f9fdaebcb/README.md#set-hosted-provider-budgets)

On exhaustion, stop issuing new work, suspend or cancel the agent according to policy, notify its supervisor, preserve its checkpoint if authorized and release unused reservations. Cancellation may not eliminate the cost of an already submitted request.

### 9.1 Accounting and comparison with Linux

Distinguish instantaneous limits (resident memory, outstanding requests) from cumulative consumables (CPU time, charged tokens, spending, tool invocations). Reserve delegated or in-flight consumables atomically and settle them once; reclaimed capacity is not a refund of consumed work. Charge trusted-service work to the originating goal where measurable. Linux cgroups provide the compute portion; the potential Clavenar advantage is unified goal-linked accounting across all mediated endpoints (Sections 18, 31 and 34).

## 10. Agent-aware scheduling and coordination

Keep the CPU scheduler independent of model reasoning. A trusted user-space scheduler can prioritize higher-level work using OS-enforced resource accounting and events.

| Policy | Purpose |
|---|---|
| Goal priority | Prioritize important authorized goals |
| Deadline-aware | Prioritize time-sensitive work |
| Dependency-aware | Run agents blocking other agents |
| Budget-aware | Stop or defer work that exceeds available quotas |
| Model-aware | Batch compatible inference requests and allocate context capacity |
| Cost-aware | Select an authorized model appropriate to cost and task |
| Energy-aware | Preserve battery power and respect thermal or energy constraints |
| Risk-aware | Pause operations requiring approval without holding unnecessary compute resources |

When one agent waits for inference, another can use CPU time, interact with a sensor or process files. Blocked agents should not continuously poll or occupy inference slots they do not need.

### 10.1 Native multi-agent supervision

```mermaid
flowchart TB
    accTitle: Delegating a diagnostic goal
    accDescr: A human assigns a diagnostic goal to a supervisor with 10,000 tokens. The supervisor delegates 3,000 to log inspection, 4,000 to diagnosis and 3,000 to restricted repair.
    Operator["Human operator"] --> Goal["Diagnose system failure"]
    Goal --> Supervisor["Supervisor agent<br/>10,000 tokens"]
    Supervisor --> Log["Log agent<br/>3,000 tokens<br/>Read-only log access"]
    Supervisor --> Diagnostic["Diagnostic agent<br/>4,000 tokens<br/>System observation"]
    Supervisor --> Repair["Repair agent<br/>3,000 tokens<br/>Restricted repair capability"]
```

**Figure 10.1.** The three child budgets add up to the supervisor’s 10,000 tokens. Each child receives authority for its own task.

Implement bounded mailboxes, authenticated sender identity, typed messages, agent discovery restricted by authority, supervision trees, cancellation propagation and child cleanup. An agent cannot delegate authority or budget that it does not possess. Shared budgets must be reserved atomically to prevent oversubscription by concurrent children.

The design borrows from actor systems and Erlang-style supervision, combined with OS-level memory protection and resource mediation.

### 10.2 Goal completion versus CPU utilization

Potential optimization targets are deadline attainment, goal completion rate, cost per successful goal, joules per goal and fairness among goal owners. These are higher-level scheduling objectives, not reasons to put an LLM into the CPU scheduler or interrupt handler. A goal's importance must come from authorized policy, not a model claiming urgency.

## 11. Inference architecture

Model inference does not belong in privileged kernel code. Define a provider-independent inference service with bounded requests, asynchronous responses, model capabilities and trusted usage reporting.

Core 0.11.171 adds one approved model plan over Native HTTPS. The goal grants one exchange to a configured peer and model. The user-space service checks that Ollama reports local-only mode and submits a fixed planning prompt. The reply contains the search or skip decision and the reported token usage. Signed RV64 and AMD64 builds reached a local Ollama instance through an approved TLS endpoint. Both returned search with 55 prompt tokens and 10 generated tokens. [Native model plan walkthrough](https://github.com/clavenar/core/blob/622689e23e4302f619bbae84b635861e00dc11f6/docs/qemu-walkthroughs.md#ask-for-a-native-model-plan)

Core 0.11.172 saves the Native model decision and reported usage in a Phase 14 checkpoint. The record pins the peer, model and fixed inference request. Signed RV64 and AMD64 builds each sent one decision request to local Ollama and recovered the other architecture's decision on a read-only cold boot. The QEMU cases verify that an interrupted request stays pending and that a replacement requires the current terminal generation. [Native checkpoint ABI](https://github.com/clavenar/core/blob/cc5a9878e03cf71b21df2f3592663a5361b7a539/docs/native-syscall-abi.md#native-mcp-checkpoint) · [Native network cases](https://github.com/clavenar/core/blob/cc5a9878e03cf71b21df2f3592663a5361b7a539/tests/native_network_cases.txt)

Core 0.11.173 carries a model checkpoint through the managed backup and restore path. The producer binds the approved decision and token counts to the Native result audit. The offline inspection checks the same receipt and peer policy. Signed builds recovered decisions and typed reply-limit failures in both RV64 and AMD64 directions after revoking the original producers. [Managed checkpoint walkthrough](https://github.com/clavenar/core/blob/5479d750d3faa9bb7de969d5896d01a829902482/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Core 0.11.174 retains the initial Native checkpoint when a producer lease expires after durable launch and the operator requested retention. In each signed cross-architecture check, Ollama received one decision request and its response was held past the lease. The read-only restore reported an unknown outcome and issued zero requests. [Inspect an expired producer's checkpoint](https://github.com/clavenar/core/blob/33883980569cb07e1540c61720657573daf30255/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Core 0.11.175 adds model checkpoint recovery to paired release qualification. The verifier binds the approved action, measured counts, retained journal and read-only recovery to the signed Native builds. Core 0.11.177 retains the measured counts when the reply allowance withholds the decision. Signed RV64 and AMD64 builds recovered the limited receipt in both directions. [Paired model checkpoint qualification](https://github.com/clavenar/core/blob/4353d7cbc3a7cf5b4a0ac798871e231f95bc1feb/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call) · [Native checkpoint ABI](https://github.com/clavenar/core/blob/76ada1b5709046eed95292a45411b3aae96fb20b/docs/native-syscall-abi.md#native-mcp-checkpoint)

Core 0.11.178 omits the verified body's length and digest from the model audit when the reply allowance cannot carry the decision. Status, frame charges and measured token usage remain available to the owner. [Model token accounting and audit](https://github.com/clavenar/core/blob/116ff038c7bc8cb4b99b06733bd1ee27f045d388/docs/native-syscall-abi.md#native-model-token-balance)

Core 0.11.182 stores the owner’s token ceiling in the pending and terminal model records. Signed builds recover it from read-only backups in both Native directions. Each expired producer sends one decision request. Cold inspection preserves the unknown outcome and sends zero requests. [Native model checkpoint encoding](https://github.com/clavenar/core/blob/86f3e8597f5ef3b36b1144c9e5d648ddbd4edfd5/docs/native-syscall-abi.md#native-mcp-checkpoint)

| Deployment | Role |
|---|---|
| Deterministic mock | First provider for scripted goals and repeatable policy checks at v0.3 |
| External inference service | First real provider, through the trusted host broker at native v0.4 |
| Small local model on RISC-V | Later experiment with offline operation, privacy and resource constraints |
| Dedicated accelerator | Long-term hardware/software co-design research |

### 11.1 QEMU inference bridge

The RV64 guest can request a deterministic plan or a decision from local Ollama through a dedicated VirtIO console port. The Python broker on the QEMU host reserves a per-session allowance in SQLite before dispatch, records the outcome and returns a bounded reply. The kernel checks the requesting agent’s pinned definition and goal authority. The interactive shell uses the UART. A reusable `modeld` and additional providers are part of the design. [Model-backed plan](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-a-model-backed-plan) · [Bridge transport](#323-minimal-virtual-hardware-and-bridge)

### 11.2 Safe execution of model outputs

A response is untrusted data, never executable authority. Parse a strict structured schema, validate all arguments and sizes, bind the request to the authenticated agent/goal, then resolve handles and enforce rights before invoking an operation. Reject arbitrary host commands and unrestricted tool proxies. Keep provider credentials outside agent address spaces.

Core 0.11.183 applies a verified Native model decision in the pinned `find-greeting@9` plan. A search decision uses the goal’s file and tool grants to run the local `text.search@1` operation. Skip and invalid replies leave the file unread. The provider receives only the fixed prompt. The signed RV64 and AMD64 builds verified the search path against local Ollama. [Native model-guided search](https://github.com/clavenar/core/blob/4b936121dfa57a659d22901bb894986a6a2b3edb/docs/qemu-walkthroughs.md#search-a-granted-file-with-a-native-model-decision)

Core 0.11.184 runs the pinned plan in the existing managed `native-search` goal. The receipt binds the approved decision and settled token counts to the Native result audit and the scoped local search. Signed releases verified search with local Ollama and skip with a controlled response. [Managed Native model search](https://github.com/clavenar/core/blob/b099ca27a16715f9286bdc39737ad0c41b087740/docs/qemu-walkthroughs.md#search-a-granted-file-with-a-native-model-decision)

Core 0.11.185 lets the owner apply a recovered search decision in a fresh offline goal. Core 0.11.186 verifies the selected file against an approved snapshot and includes the file and local result digests in the receipt. Signed RV64 and AMD64 builds verified matching and empty results in both directions. [Apply a recovered model decision](https://github.com/clavenar/core/blob/2bb320e81ab6555d2c9ec9f09ee586c492b0b10c/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Core 0.11.187 adds that offline search to signed paired qualification. Core 0.11.188 adds it to the Ubuntu deployment workflow with a controlled local model fixture. The verifier checks the approved tree, selected file, saved decision and settled usage in both Native directions. [Paired model verification](https://github.com/clavenar/core/blob/e31c4e59ce6bcc4972c3b4e3c5c7e6e742d240ab/tests/verify_native_tap.py)

Core 0.11.189 lets a matching search stage a rename in the private tree for independent review. Core 0.11.190 verifies the saved decision, committed file and reviewed batch when backing up and restoring the publication. Core 0.11.191 exports the reviewed bytes with the original publisher, backup and approval identities in the Native receipt. A signed Hosted worker sealed those bytes and retained their provenance through backup and restart in both Native directions. [Review and hand off a model publication](https://github.com/clavenar/core/blob/6c74e53dc194c6d0cbc21c04bc136f51d6c0c5ef/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Core 0.11.199 uses the saved search as a precondition for one reviewed replacement of an approved file. The scoped search closes before the replacement goal starts. The owner specifies the replacement text and a separate reviewer checks the exact batch. Signed RV64 and AMD64 builds verified that a match advances to review and that an empty result ends the lease before staging. [Reviewed replacement](https://github.com/clavenar/core/blob/edc1651a87746b4d2758d23556eb0a9ff0c22ebd/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

## 12. Transactional autonomy and versioned filesystem

A distinguishing user-facing feature is the ability to inspect and undo an agent's changes. Build on the hierarchical RamFS and eventually a persistent copy-on-write filesystem.

```mermaid
flowchart TD
    Base["Immutable base version"] --> Private["Private changes"]
    Private --> Review["Freeze diff and verify contract"]
    Review -->|current authority and approval| Publish["Atomically publish against expected base"]
    Review -->|reject, cancel or expire| Discard["Discard private changes"]
    Publish -->|base matches| Committed["New committed version"]
    Publish -->|base changed| Conflict["Conflict: require a fresh review"]
```

**Figure 12.** Transactional execution flow for goal-scoped private state and publication or discard.

An agent normally writes to a private transaction on an immutable base. Discard releases those changes. At commit the storage service checks the base version, frozen diff, required postconditions, live authority and applicable approval. It serializes this decision with cancellation and a single visible version switch. Each lookup sees a complete root. A reader that needs a consistent view across several lookups pins a version. A base conflict requires a new diff and review. A backend must satisfy the requested visibility and durability guarantees independently. The v0.4 RamFS target provides atomic publication within a boot. The v0.6 persistence gate adds recovery of the committed version after a crash. Section 12.2 covers external effects.

### 12.1 File versions and snapshots

```mermaid
flowchart LR
    accTitle: Three versions of notes.txt
    accDescr: The file contains Hello in version 1, Hello world in version 2 and Hello from Clavenar in version 3.
    V1["v1<br/>Hello"] --> V2["v2<br/>Hello world"] --> V3["v3<br/>Hello from Clavenar"]
```

**Figure 12.1.** Successive contents of `notes.txt`.

The Native journal retains up to two committed generations. Core 0.11.202 can recover the earlier generation from a digest-pinned backup into a new owner review. Core 0.11.203 derives the file and directory diff from the two verified journal slots, with byte counts and digests for files that changed. The paired recovery check verifies the diff and reads the approved earlier copy on the other Native architecture. [Recover an earlier committed tree](https://github.com/clavenar/core/blob/2e97e84625a9ad42a025ccc6a5dd7d034b6034f3/docs/qemu-walkthroughs.md#recover-an-earlier-committed-tree)

A managed goal can also recover one historical file as a new reviewed commit against the current tree. The owner pins the approved base and selects the earlier generation. The guest stages the retained bytes, and a separate reviewer approves the exact batch. Core 0.11.206 supports binary files up to 256 bytes, including empty files. Core 0.11.207 can recreate a deleted file in a retained directory. The receipt binds the path, file digest and earlier slot to the approved base. Signed RV64 and AMD64 builds exercised both Native directions. [Restore one reviewed file](https://github.com/clavenar/core/blob/18ced5bad61ecd548796d34d966c218f18a43beb/docs/qemu-walkthroughs.md#restore-one-file-as-a-reviewed-update)

Core 0.11.215 can stage a two-file rollback from the earlier retained generation. The guest binds both changes to one review, then commits them together against the current tree. The paired checks verify both directions between RV64 and AMD64. When the last sector write is interrupted, the other architecture recovers the deletion generation with both files still absent. A full successor observed after a failed flush can enter a fresh owner review through the existing backup restore path. The paired verifier binds that archive to the failed lease, the exact reviewed bytes and cold recovery under the other architecture. [Reviewed rollback and recovery](https://github.com/clavenar/core/blob/bb5abc41a12101963839cda004d9d74a048d0b6e/ROADMAP.md#native-and-virtual)

Proposed operations: `history`, `snapshot`, `restore`, `diff`, `commit` and `rollback`. Use bounded version retention and charge snapshot storage to goals. A simple RamFS prototype can copy the full filesystem for a small number of transactions; page/block-level copy-on-write is a later optimization. A persistent implementation needs journaling or equivalent crash-consistent commit semantics, reference counts, garbage collection and recovery tests.

### 12.2 Irreversible actions

Filesystem rollback does not undo sent messages, leaked data, purchases or physical actions. Such effects should be explicitly classified and authorized, potentially through a prepare/approve/execute protocol. Use idempotency keys where endpoints support them; after a crash, uncertain external effects may require reconciliation rather than automatic retries.

Linux already supports overlay filesystems, snapshots and copy-on-write storage. The potential Clavenar OS advantage is making private state, diff review, commit authority and rollback part of the normal goal lifecycle rather than optional application conventions.

## 13. Observability, audit and time-travel debugging

Record the authenticated caller, target resource, operation, policy decision, outcome, sequence number and timestamp or logical clock. Include the goal for goal-owned work and the agent identity when one exists. A conventional child process is attributable to its goal without being assigned an agent identity. Reject an operation requiring a goal if the caller lacks a protected goal binding. Include approved changes to authority and budget.

Potential replay data includes:

- Model requests and responses, or approved redacted representations.
- System calls and their results.
- External observations and event ordering.
- Inter-agent messages and scheduling decisions relevant to replay.
- Capability grants, derivations and revocations.
- Filesystem version identifiers, diffs and transaction outcomes.
- Human approval decisions and budget consumption.

Example event sequence:

```text
00:00.000  Goal #42, agent #7 created; budget assigned
00:00.015  Directory scanned; 18 files found
00:01.240  Model proposal received
00:01.250  Checkpoint #8 created
00:01.310  Private file update authorized
00:01.350  Delete denied: missing authority
00:01.400  Agent suspended pending human approval
```

Audit logs should be append-only to ordinary agents, access-controlled, bounded, durable where required and optionally hash-chained or exported to an independent verifier. Distinguish the early volatile guest event log from the durable host operations/accounting journal. Require durable reservation and dispatch records before real external side effects in the bridge; do not label a volatile guest audit trail as crash-proof. Hash chains alone do not protect against truncation or a compromised trusted writer. Avoid logging secrets unnecessarily; define retention, encryption and redaction policies.

### 13.1 Replay and inspection

Replay can substitute recorded model responses and external inputs for live requests. Accurate deterministic replay requires recording or controlling all relevant sources of nondeterminism, including timing, random numbers, interrupts and concurrency. Replaying a run must not resend real external actions by default. Logical agent checkpoints are easier to implement than complete process or system snapshots.

Core 0.11.192 replays the saved search against the exact published file in an approved tree. The Native guest checks the recorded decision and tree on read-only disks under the offline egress policy. The operator pins the file and tree digests, and the launcher checks the bundle's peer trust anchor before boot. [Replay a reviewed model decision](https://github.com/clavenar/core/blob/eba02c9a4f297aa6140037439271cf11f549b19b/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Core 0.11.193 adds the reviewed rename, offline replay and Hosted measurement to paired qualification. The signed local builds exercised both Native directions. Each Native producer made one decision request to local Ollama. The verifier checked the reviewed backup and Hosted input against the same approved file. [Paired publication verification](https://github.com/clavenar/core/blob/c32451ef517733617e7f15abfda51adbb9743a0a/tests/verify_native_tap.py)

Core 0.11.198 binds the reviewed rename to the measured Native architecture, release manifest and search worker. The backup, restored tree and Hosted file export carry that publication record. The paired verifier checks the release and worker digests against the observed run. [Reviewed publication recovery](https://github.com/clavenar/core/blob/5a7dfe96a4e51aed1311b7309d83d6e3f7033648/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

Ubuntu qualification verified the published file and its Hosted measurement in both directions. The controlled model fixture received one status check and one decision request per Native producer. Each consumer recovered the approved file and replayed the search offline. The signed deployment also verified the three Hosted owner ceilings, migration from ledger schema 18 to 21 and rollback from the approved pre-upgrade backup. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47481368970)

The Core 0.11.215 Ubuntu run verified restoration of the exact 256-byte nested file and undo of a creation in both Native directions. The signed Hosted package ran a KVM WASI workload with the measured launcher. The same qualification verified eleven Virtual restores, 254 Native network cases and migration from Hosted ledger schema 21 to 22 with backup-based rollback. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47489036706)

The Core 0.11.221 Ubuntu run verified both directions of interrupted two-file rollback and recovery of a complete unconfirmed generation through a fresh approval. The same signed run checked the Native Confidential goal policy on RV64 TCG, AMD64 TCG and AMD64 KVM. Its Hosted packages retained ledger schema 22 and rolled back in place. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47493029142/attempts/1)

### 13.2 Agent-native virtual filesystem

```text
/
|-- agents/
|   |-- 1/
|   |   |-- goal
|   |   |-- status
|   |   |-- budget
|   |   |-- capabilities
|   |   |-- context/
|   |   |-- memory/
|   |   |-- inbox/
|   |   |-- checkpoints/
|   |   `-- audit/
|   `-- 2/
|-- goals/
|   |-- pending/
|   |-- active/
|   `-- completed/
|-- models/
|   |-- local/
|   `-- remote/
|-- tools/
|   |-- filesystem/
|   |-- network/
|   `-- sensors/
|-- events/
|-- approvals/
|-- snapshots/
|-- sys/
|   |-- kernel/       version, uptime, syscalls
|   |-- cpu/          architecture, harts
|   |-- memory/       total, free, pages
|   |-- processes/    status, memory, capabilities, threads
|   |-- devices/
|   `-- snapshots/
|-- dev/
|-- bin/
|-- etc/
|-- tmp/
`-- home/
```

These are conceptual virtual interfaces backed by kernel objects or runtime services, not ordinary files that an agent may edit to grant itself permission. Sensitive context, register contents, audit records and resource information require explicit inspection rights. The design combines Plan 9-inspired resource interfaces with agent-oriented lifecycle management.

## 14. Persistence, recovery and self-maintenance

Treat agent identity and logical state separately from a currently running process. Persist goals, policy references, budgets, event subscriptions, checkpoints, context and pending operation identifiers. On reboot, verify restored authority against current policy, reconcile unfinished operations and resume only authorized work.

Use isolated, restartable services and supervisor trees. Example system agents:

| Agent | Responsibility |
|---|---|
| Memory agent | Diagnose memory pressure and suggest mitigation |
| Storage agent | Observe capacity, integrity and recovery status |
| Security agent | Investigate suspicious audit events |
| Network agent | Diagnose connectivity |
| Energy agent | Propose power and scheduling adjustments |
| Recovery agent | Restart authorized failed services |
| Update agent | Evaluate and stage approved updates |

A maintenance agent may diagnose a fault, propose a change, stage it, validate the result and request a commit. Deterministic watchdogs, safety controllers, interrupt handlers and resource enforcement remain independent of agents. Avoid giving maintenance agents unrestricted privilege escalation or the ability to modify their own security policy.

## 15. Information-flow control and data sovereignty

Resource access alone does not prevent an authorized reader from transmitting sensitive information to an authorized external endpoint. Add explicit information-flow policies and mediate inference requests as data egress.

```rust
enum SecurityLabel {
    Public,
    Internal,
    Confidential,
    Secret,
}
```

Example policy (configurable, not universal):

| Label | Permitted processing |
|---|---|
| Public | Authorized local or cloud inference |
| Internal | Approved inference providers |
| Confidential | Local inference only |
| Secret | No external transmission; tightly controlled local processing |

The native prototype supports `goal create --egress guest-only`. The owner selects the policy at creation. The kernel checks it before consuming a native HTTPS grant or dispatching a host-brokered model or tool request. A host-backed checkpoint launch fails before writing its pending record. Local searches use their file and tool grants, and a local search checkpoint carries the policy through recovery. The policy assumes a trusted goal-owning shell. [Guest-only walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#use-a-guest-only-goal)

The kernel records the operation, authenticated caller and reason for denied HTTPS, broker, host-backed checkpoint and UART requests. The goal owner uses `goal audit --egress` to read up to four recent denials and the number of overwritten entries. A native HTTPS or broker submission identifies the calling agent's original child launch. A host-backed checkpoint denial identifies the boot shell. A denied UART write identifies the calling goal member by its launch handle before the kernel reads the write buffer. [Egress audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#egress-denial-audit)

The same policy denies direct UART writes from live goal members. Automatic serial exit and fault logs omit exit status and trap registers. Plain `wait` reports the completion kind and leaves a protected exit code or fault cause queued. The trusted shell uses `wait --show-protected` to collect the detail once, including after goal close. Goal status, agent status and observer snapshots withhold numeric failure details. An agent can collect its helper's full completion inside the goal. [Serial output walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restrict-direct-serial-output) · [Status ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#status-and-reply-accounting)

The kernel records the guest-only policy on the launch, so a reply stays protected after the child exits or its goal closes. Plain `recv` reports a protected reply and leaves it queued. The boot shell uses `recv --show-protected` to display it. Reads of saved checkpoint replies apply the recorded policy after reboot. With no open goal, `agent status` reports the saved local or host checkpoint state, journal write availability and the egress policy when stored. The shell can use `goal cancel --checkpoint` for a recovered paused local checkpoint before opening a goal. Cancellation is acknowledged after the journal flush. An error during the write or flush reports unconfirmed cancellation. The next boot validates the journal slots before accepting the recovered state. A damaged terminal slot blocks recovery even when the earlier paused record is intact. A helper can send a reply to its parent inside the goal. [Protected reply walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#create-a-guest-only-ramfs-file) · [Checkpoint walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#resume-a-local-search-checkpoint) · [Cancel a recovered local checkpoint](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#cancel-a-recovered-local-checkpoint) · [Inspect a local checkpoint](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-a-local-checkpoint)

An agent can use raw or MCP stdio with its helper inside a guest-only goal. The kernel denies shell-owned tool streams before helper admission and reply reservation. The delegation audit records `guest-only-stream` for a policy denial. The kernel checks the launch's retained policy before copying stdout to the shell, including after goal close. [Pipe rules](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#pipes-and-completion-events)

The boot shell creates a volatile protected file with `write --guest-only`. It echoes the command and path and accepts the file text and backspace edits silently. RamFS sets the policy on the file at creation. A write with a mismatched policy fails before truncation, and a retained handle keeps its file's policy after unlink. Rename grants, preservation descriptors and publication require ordinary writable sources. [Create a guest-only file](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#create-a-guest-only-ramfs-file)

RamFS grants guest-only files and the read-only boot fixture `/guest-only.txt` to guest-only, Confidential and Secret goals. The kernel checks live goal membership and the file's label before copying bytes to a workload, including reads from files opened through directory handles. The default shell read reports a protected file before copying data or advancing the cursor. The boot shell uses `cat --show-protected` to inspect the file. The check uses the file bound to the handle, including after unlink and pathname reuse. A local MCP search uses its file and tool grants and read budget. A recovered writable file already named `/guest-only.txt` retains its ordinary access policy while it occupies that path. [Protected RamFS walkthrough](https://github.com/clavenar/core/blob/c08e2a7e07899c5a293d7fb8038ac31ebdc948d0/docs/qemu-walkthroughs.md#read-a-protected-ramfs-input)

The kernel denies rename grants, staging and commit for guest-only goals. It also rejects creation requests that combine guest-only with durable renames. For denied staging attempts, the audit identifies the shell or agent and omits the requested basename. A denied commit leaves the shared RamFS tree and journal intact. [Guest-only rename walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#block-guest-only-rename-publication)

Core 0.11.221 and ABI 0.0.257 implement the first label, Confidential. The owner chooses it at goal creation, before admitting sensitive input. The guest applies its protected file, reply and completion rules to the goal and its children. The local checkpoint stores the classification and recovery verifies it before restoring the goal. The Native roster checks a changed terminal classification and verifies broker denial before dispatch. [Confidential goal walkthrough](https://github.com/clavenar/core/blob/259e64bb78f866368a813d5a793487fe688648f4/docs/qemu-walkthroughs.md#classify-a-native-goal-as-confidential)

Managed Native local searches and WASI commands confirm the Confidential label before granting input. Local checkpoint inspection, resume and cancellation require a pinned destination that supports the saved policy. Hosted Linux requires a pinned Wasm sandbox, denies provider operations and publication, and preserves the classification with ledger schema 23. Both systems require explicit collection of protected results by the owner or supervisor. [Native managed goals](https://github.com/clavenar/core/blob/4ae8605020fcded2814f1196e14bc5af0b34494a/docs/qemu-walkthroughs.md#classify-a-native-goal-as-confidential) · [Hosted Confidential goals](https://github.com/clavenar/core/blob/817cea847621d87e758c9aa2e42d8256338f9224/README.md#classify-a-hosted-wasm-goal-as-confidential)

Core 0.11.227 and ABI 0.0.258 add the Confidential label to volatile RamFS files. On Core 0.11.228, the managed launcher can label per-run WASI stdin and preopened files in an approved boot archive. Confidential files require a Confidential or Secret goal for grants, directory lookup and reads. The boot shell retains explicit display authority. The paired verifier reconstructs each labeled classifier archive from the signed bundle's worker, module and input and checks its measured boot digest. [Native file ABI](https://github.com/clavenar/core/blob/c08e2a7e07899c5a293d7fb8038ac31ebdc948d0/docs/native-syscall-abi.md#ramfs)

Core 0.11.231 admits Confidential WASI workloads in Hosted QEMU KVM and Firecracker Goal Machines. The daemon verifies the protected result received on a private anonymous pipe. The closed audit preserves the input, boot, import and result digests. Ledger schema 24 preserves the machine receipt. Core 0.11.232 compares these two profiles with Hosted Linux and the three Native profiles in paired qualification. [Hosted Goal Machine profile](https://github.com/clavenar/core/blob/cc3adc0dd48a7a93ec0606f5b695c42725bbd3ec/README.md#classify-a-hosted-wasm-goal-as-confidential) · [Paired qualification](https://github.com/clavenar/core/blob/237783d73b88659bc525a5b25aabf33f1d471e04/ROADMAP.md#v08-hardening)

The Core 0.11.237 Ubuntu qualification and offline review matched the Confidential classifier result across all six profiles and confirmed protected completion. The same run verified eleven Virtual restores and the Hosted schema 22-to-25 migration and rollback. [Ubuntu paired qualification](https://github.com/clavenar/core/actions/runs/47503166785)

Core 0.11.233 and ABI 0.0.259 add Secret Native goals and files. Secret goals keep local input and output in guest memory and deny all checkpoint launches before journal writes. Core 0.11.234 supports the Secret label in a volatile Hosted Linux Wasm sandbox. Core 0.11.235 adds managed Secret search and WASI execution, with classified boot input staged in a sealed Linux memory file. [Native Secret goals](https://github.com/clavenar/core/blob/c08e2a7e07899c5a293d7fb8038ac31ebdc948d0/docs/qemu-walkthroughs.md#keep-a-native-secret-goal-in-ram) · [Hosted Secret goals](https://github.com/clavenar/core/blob/b4a5b5aa8c150469f5a4f7ccee7978f508c2bc59/README.md#keep-a-hosted-secret-goal-in-memory)

Core 0.11.250 gives the owner a volatile log of the last 32 monitored denials and cumulative totals for a Hosted Secret goal. The daemon keeps the log through goal close and clears it on restart. Core 0.11.251 records Native Secret lifecycle and resource details while the supervisor checks protected digests in memory. Core 0.11.252 sends the derived archive digest over the private supervisor socket. The Core 0.11.253 Ubuntu qualification and offline review checked matching and mismatched result approvals on RV64 TCG, AMD64 TCG, AMD64 KVM and Firecracker. The signed report includes both lifecycle outcomes. [Hosted Secret events](https://github.com/clavenar/core/blob/ed886c65669a57e3f3ba68820330227ca339909a/README.md#keep-a-hosted-secret-goal-in-memory) · [Ubuntu paired qualification](https://github.com/clavenar/core/actions/runs/47512023326)

Core 0.11.236 admits Internal goals in Hosted Linux with a pinned inference definition. Ledger schema 25 preserves the label and measured model receipts. The daemon denies MCP effects and publication, and requires explicit collection of protected results. [Hosted Internal goals](https://github.com/clavenar/core/blob/f652044b06939f434e40aa30cb2f1694ccfbe56a/README.md#restrict-a-hosted-goal-to-approved-inference)

Core 0.11.238 and ABI 0.0.260 add Internal Native goals and RamFS files. The kernel admits the one-use model plan under an explicit grant and pinned HTTPS peer. Output protection applies to console, IPC replies and result audits. Core 0.11.239 preserves the label in local search and approved model checkpoints. RV64 TCG, AMD64 TCG and AMD64 KVM recovered saved model receipts through the protected collection path without another provider request. [Native Internal goals](https://github.com/clavenar/core/blob/6369959f3ba4c6c1685a8c14c06268fdb57e0635/docs/qemu-walkthroughs.md#restrict-a-native-goal-to-approved-inference)

Core 0.11.241 carries Internal classification through managed Native checkpoint inspection, resume, cancellation and reconciliation. Core 0.11.242 seals approved WASI stdin and file archive entries with the Internal RamFS label before execution. The measured result remains protected in the machine receipt. [Managed Native Internal goals](https://github.com/clavenar/core/blob/5169fc68a7a18920cdd4bf841e5d5c728116b114/docs/qemu-walkthroughs.md#restrict-a-native-goal-to-approved-inference)

Core 0.11.243 protects Hosted Internal model decisions in standard receipts and closed audits. Ledger schema 26 adds a salted commitment to the exact model operations in new Internal checkpoints. The private ledger holds the salt through backup and restore, and the owner can explicitly inspect earlier protected manifests. Core 0.11.246 checks that policy through signed Hosted recovery qualification. [Hosted Internal recovery](https://github.com/clavenar/core/blob/1d98cde04dc94aff7ca548b654dfa9413955f376/README.md#restrict-a-hosted-goal-to-approved-inference)

The Core 0.11.246 Ubuntu run verified restoration of the same Internal checkpoint commitment after one approved inference call. Offline review checked six signed archives, 256 Native network cases, eleven Virtual restores and the Hosted schema 25-to-26 migration and rollback. [Ubuntu paired qualification](https://github.com/clavenar/core/actions/runs/47507342498)

Core 0.11.247 carries Internal WASI input and protected results through Hosted QEMU KVM and Firecracker Goal Machines. The Core 0.11.253 Ubuntu qualification matched the result and import digests on those machines, Hosted Linux, RV64 TCG, AMD64 TCG and AMD64 KVM. The verifier reconstructs each classified boot archive, checks the shared QEMU executable measurement for both AMD64 accelerators and checks Hosted inference accounting against a pinned fixture. Offline review also verified eleven Virtual restores and the Hosted schema 26-to-28 migration and rollback. [Ubuntu paired qualification](https://github.com/clavenar/core/actions/runs/47512023326)

Decline a workload if a required channel cannot enforce its label. Finer tracking and explicit declassification need separate evidence under the threat model.

## 16. Human approval and prompt-injection containment

Agents may misinterpret a goal or be manipulated by malicious instructions embedded in files, webpages, messages or model outputs. The system should remain safe even when a model proposes an unauthorized operation.

```mermaid
flowchart TD
    Input["Untrusted content or model proposal"] --> Request["Typed request from an authenticated caller"]
    Request --> Check{"Within live authority, contract and budget?"}
    Check -->|no| Deny["Deny and record outcome"]
    Check -->|yes| Required{"Approval required?"}
    Required -->|no| Final{"Live checks and reservation succeed?"}
    Required -->|yes| Review["Trusted UI presents exact operation"]
    Review -->|approved| Final
    Review -->|declined or expired| Deny
    Final -->|no| Deny
    Final -->|yes| Dispatch["Submit authorized operation and record outcome"]
```

**Figure 16.** Validation and authorization flow for untrusted model-proposed operations.

Approval satisfies an additional condition on an already authorized operation. Bind it to the caller and goal, the canonical operation and arguments, target and relevant versions, and an expiry. The trusted dispatcher checks current rights and consumes the approval once for that operation. A changed target, diff or base requires fresh review. An authorized operator can grant additional rights through a separate, audited delegation. Protect the trusted approval UI from agent spoofing.

Core 0.11.249 records a five-minute deadline when the Hosted owner approves an exact publication review. The deadline survives a daemon restart within the same Linux boot. After expiry or a host reboot, a new commit requires approval again. Recovery can still reconcile a recorded intent against the already installed file. A signed schema 27 backup migrated to schema 28 with its published file and audit intact. [Hosted archive approval](https://github.com/clavenar/core/blob/fc71cad4401343130ddeb149f8737a0e59f741d6/README.md#review-the-changes-in-a-hosted-file-archive)

### 16.1 Example policy for a file organizer

| Operation | Policy |
|---|---|
| Read files in assigned directory | Allow |
| Modify files inside private transaction | Allow |
| Delete files | Require approval |
| Network access | Deny |
| Raw device access | Deny |
| Spawn child agents | Deny unless explicitly granted |
| Publish filesystem changes | Require commit authority |

This design limits the consequences of prompt injection; it does not eliminate prompt injection or guarantee a model's decisions are correct. An agent can still misuse its legitimately granted authority. Policy design, narrow capabilities, staged effects and independent validation remain important.

## 17. Why RISC-V and Rust?

The current RV64 platform is QEMU `virt` with OpenSBI. Bringing up a physical RISC-V board requires a compatible firmware handoff, memory map, interrupt and timer support, and drivers for its devices. [Platform targets](../engineering/repository-layout.md#10-abi-protocols-and-platform-targets)

| RISC-V property | Potential benefit |
|---|---|
| Open instruction set | Architectural experiments and hardware/software co-design |
| RV64 privilege levels | Separate untrusted user programs from supervisor enforcement |
| Sv39 virtual memory | Hardware-enforced address-space isolation on compatible processors |
| Physical Memory Protection (PMP) | Firmware/machine-mode physical access restrictions where supported |
| Vector extensions | Potential acceleration of suitable inference workloads on supporting hardware |
| Custom extensions | Research into specialized security and agent operations |
| FPGA implementations | Prototype hardware extensions |
| Embedded ecosystem | Autonomous edge and sensor devices |

Rust offers memory-safe abstractions, explicit ownership, `no_std` support and strong type systems for handles and protocol messages. Unsafe operations remain necessary for traps, MMIO, paging, DMA and context switching; isolate and audit them. Rust alone does not provide process isolation, secure capabilities or protection from logical policy mistakes.

### 17.1 Long-term hardware research

- Hardware-tagged or hardware-assisted capabilities.
- Precise per-agent resource and energy accounting.
- Protected memory regions and hardware-backed identities.
- Hardware-assisted snapshots and event queues.
- Dedicated inference acceleration and memory bandwidth management.
- FPGA-based experiments and custom ISA extensions.

These are research directions, not properties of ordinary RISC-V processors. Linux can also run on RISC-V and exploit many of the same hardware features; the differentiator is the combined system design.

## 18. Potential advantages over Linux

Clavenar OS is not intended to replace Linux for general-purpose computing. Linux is mature, flexible and capable of supporting agent-oriented security through existing mechanisms and carefully designed services. Clavenar OS proposes a specialized environment whose abstractions make these mechanisms consistent and mandatory for agent workloads.

| Potential advantage | Why it matters | Linux equivalent or alternative | Clavenar OS design opportunity |
|---|---|---|---|
| Prompt-injection containment | Limits damage from manipulated agents | Landlock, seccomp, LSMs, sandboxing, VMs | Default-deny capabilities and mandatory action mediation |
| Goal-scoped authority | Avoids permanent excessive permissions | Scoped credentials, brokers, sandbox policies | Goal-linked rights, expiry and cancellation |
| Economic accounting | Prevents uncontrolled inference spending | Application quotas, cgroups for compute | Unified hierarchical budgets for compute, tokens, cost and actions |
| Transactional autonomy | Protects original state during autonomous work | OverlayFS, Btrfs, other snapshot systems | Private transaction attached to a goal's lifecycle |
| Time-travel debugging | Makes nondeterministic failures easier to study | Tracing, recording, checkpoint tools | Goal-linked events, inference replay and resource versions |
| Smaller trusted computing base | May simplify verification and security reviews | Minimal Linux systems, hardened configurations, microVMs | Small clean-slate kernel and explicitly trusted services |
| Multi-agent supervision | Restricts delegation and prevents orphan work | IPC, process trees, service managers, runtimes | Agent identities, scoped delegation, cancellation propagation |
| Agent-aware scheduling | Coordinates inference, CPU and waiting states | User-space schedulers and inference servers | Unified events and goal-based accounting |
| Persistent agents | Resume long-running work after failures | CRIU, databases, durable workflow runtimes | Standard logical checkpoint and recovery protocol |
| Autonomous maintenance | Enables adaptive system diagnostics | Monitoring, service managers, repair scripts | Restricted agents with auditable, staged repair operations |
| Data sovereignty | Restricts transmission of sensitive context | LSMs, network policies, DLP, application brokers | Goal-linked data labels and mediated inference egress |
| Hardware co-design | Enables architecture-specific experiments | Linux on custom hardware | Minimal, focused platform for experimenting across the stack |
| Embedded resource efficiency | May reduce memory and boot overhead | Embedded Linux, RTOSs, unikernels | Specialized software footprint and device-specific agent runtime |
| Unified approval mechanism | Makes sensitive actions reviewable | Application-specific approval workflows | Standard operation-bound approval service |
| Versioned syscall ABI | Makes the user/kernel contract explicit | Linux syscall ABI and typed user-space wrappers | Fixed-width wire types and checked Rust wrappers for native handles |
| Goal descriptors | Makes authorized work a named, manageable resource | Process groups, cgroups, jobs, workflow runtimes | Unified lifetime for authority, budgets, agents, transactions and audit |

### 18.1 Where Linux is stronger

Linux has major advantages in hardware compatibility, networking, storage performance, mature drivers, application availability, GPU and accelerator support, production stability, debugging infrastructure, established security engineering and AI framework compatibility. A young OS is unlikely to outperform it generally. Even specialized latency, boot, memory and energy advantages are hypotheses requiring fair measurements.

A Linux runtime could reproduce most of the proposed semantics using namespaces, cgroups, seccomp, Landlock, capability-oriented brokers, storage snapshots and durable workflow services. The meaningful comparison is not an unsecured Linux process versus a hardened Clavenar OS agent. It is Clavenar OS versus a well-engineered, hardened Linux implementation providing equivalent guarantees.

## 19. Application domains

| Domain | Example workload | Key requirement |
|---|---|---|
| Autonomous robotics | High-level navigation, planning and coordination | Deterministic motion controllers and independent safety interlocks |
| Industrial edge devices | Sensor analysis, diagnostics and maintenance proposals | Strict device capabilities and bounded actions |
| IoT gateways | Local monitoring and event-driven autonomous tasks | Memory, network and energy limits |
| Remote devices | Agents persist through intermittent connectivity | Logical checkpoints and safe recovery |
| Self-managing computers | Diagnose faults, inspect logs and restart services | Transactional repair and auditable decisions |
| Distributed autonomous systems | Coordinate tasks among RISC-V nodes | Authenticated IPC, scoped delegation, failure handling |
| AI appliances | Dedicated agent execution environment | Data sovereignty and standardized resource budgets |
| Research and education | Study agent reliability, OS design and security | Reproducible experiments and inspectable abstractions |

Distributed resources could eventually be exposed through a Plan 9-inspired virtual filesystem. Remote capability transfer would need authenticated peers, bounded delegation, revocation semantics, network failure handling and explicit trust boundaries.

## 20. Research context and novelty

The individual concepts are not unprecedented. Relevant areas include capability systems, formally verified microkernels, actor systems, transactional storage, deterministic replay, checkpoint/restart, durable workflows and LLM agent runtimes.

| Existing system or concept | Relevant lesson |
|---|---|
| Linux | Mature general-purpose kernel and security mechanisms; primary comparison baseline |
| Redox OS | Rust-oriented microkernel and resource interfaces |
| seL4 | Capability-based access control and formal verification |
| Plan 9 | Composable filesystem namespaces and distributed resource interfaces |
| Fuchsia/Zircon | Handle-based access and isolated components |
| TempleOS | Example of a distinctive integrated OS philosophy, not a security model |
| Erlang/OTP and actor systems | Supervision, message passing and fault recovery |
| AIOS | Agent-oriented inference and resource scheduling above a host OS |
| Agent libOS | Yingqi Zhang describes a runtime with explicit authority, process-local agent state and checkpointing. [Agent libOS, arXiv v3](https://arxiv.org/abs/2606.03895v3) |
| AgenticOS | Zhen Zhao and colleagues propose deriving mediated execution environments from structured intent declarations. [AgenticOS, arXiv v1](https://arxiv.org/abs/2606.21129v1) |
| Linux eBPF | Verified restricted programs attached to system events; comparison baseline for reflexes |
| WASI / WebAssembly | Portable modules with explicit host interfaces |
| MCP | Standard tool and context interoperability |
| CRIU | Linux process checkpoint and restore |

The proposed distinction is a bare-metal Rust system (RISC-V first) designed from the hardware privilege boundary upward around goal-scoped authority, bounded autonomy, transactional changes and accountable execution. A claim of being the first such OS would require a dedicated literature and prior-art review. The project name also needs an availability and trademark check before public branding.

### 20.1 Background references for further investigation

These primary sources describe the mechanisms used for comparison.

- [RISC-V Supervisor ISA, version 1.13](https://docs.riscv.org/reference/isa/v20260120/priv/supervisor.html)
- [OpenSBI](https://github.com/riscv-software-src/opensbi)
- [Linux cgroups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux Landlock](https://docs.kernel.org/userspace-api/landlock.html)
- [Linux seccomp](https://docs.kernel.org/userspace-api/seccomp_filter.html)
- [Linux OverlayFS](https://docs.kernel.org/filesystems/overlayfs.html)
- [CRIU checkpoint/restore project](https://github.com/checkpoint-restore/criu)
- [seL4](https://sel4.systems/)
- [Redox OS](https://www.redox-os.org/)
- [Fuchsia](https://fuchsia.dev/)
- [Plan 9](https://9p.io/plan9/)
- [Erlang/OTP supervision](https://www.erlang.org/doc/system/sup_princ.html)
- [AIOS paper by Kai Mei and colleagues](https://arxiv.org/abs/2403.16971v5) and [project repository](https://github.com/agiresearch/AIOS)
- [OASIS Virtual I/O Device specification, version 1.2](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)

## 21. RV64 prototype and verification baseline

Section 21.1 preserves the file-search walkthrough at Core `13db707`, kernel 0.3.46 and `clv-abi` 0.0.115. For the verified 0.4.0 build at `d0c13ac`, use the RV64 boot bundle. Both boot with OpenSBI on a single QEMU `virt` hart. Section 23 tracks later evidence against the cumulative release gates. [Historical source](https://github.com/clavenar/core/tree/13db70786135d99bcbeb4fdf75f25555115189dd) · [0.4.0 boot bundle](https://github.com/clavenar/core/blob/d0c13ac57d1f7898f6683ac5162f9eeadaa215bd/README.md#build-a-distributable-rv64-elf) · [Evidence by phase](#verification-by-phase)

The ELF loader verifies that the complete RV64 entry instruction is present and reserves all segment frames together. Sv39 setup validates each user stack range and reserves its frames and private page tables together. [User stack guard](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-user-stack-guard)

At the 0.3.46 baseline the kernel image, boot frame pool, 160 KiB supervisor stack and 4 KiB guard page fit within one aligned 2 MiB region. Boot activates Sv39 using the initial `hello` task's root before constructing the scheduler. The scheduler initializes the task table in place in supervisor memory. The shared supervisor page table leaves the guard page immediately below the stack unmapped. A QEMU fixture verifies that the fatal trap reports a load page fault at the guard address before scheduler initialization. QEMU verifies the unoptimized build at `clsh>` with the NIC disabled, including a saved delegation audit. With VirtIO-net attached, it exercises Ethernet, ARP, ICMP, UDP and TCP. [Boot layout](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#boot-and-shell) · [Guard check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-the-supervisor-stack-guard)

Current RV64 images can occupy up to four adjacent 2 MiB regions. Each region uses 4 KiB leaf mappings for the kernel sections and preserves the unmapped supervisor stack guard. The instrumented network service restart fixture crosses the former size limit and boots. [Current RV64 mappings](https://github.com/clavenar/core/blob/2466ebe99b7a77fa813123e626dcd332cd8c6808/docs/qemu-walkthroughs.md#verify-the-supervisor-stack-guard)

Each user stack sits one unmapped 4 KiB page above the last mapped image page. The kernel derives the initial stack pointer from that stack mapping. A nonempty syscall buffer must fit in one user mapping with the required read or write permission. External programs can use private writable data for syscall output. QEMU checks that a guard-page syscall buffer is rejected and that a direct read faults the two-page child at the guard address. The shell collects the fault and reads RamFS. [User guard check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-user-stack-guard) · [External ELF buffers](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#launch-an-independently-compiled-elf)

QEMU checks supervisor memory isolation on a writable marker initialized after paging. Separate user children fault on a load and store at the marker address. The marker retains its value after each fault. The shell collects both faults, runs an ordinary child and reads RamFS in the same boot. [Supervisor memory check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-supervisor-memory-isolation)

For Phase 7, the owner can set a shared CPU allowance with `goal create --cpu-ms N`. The RV64 scheduler charges user-mode execution across ordinary children, the agent and helpers. It shortens a member's next timer slice based on the remaining allowance and gives a positive CPU slice at least 64 ticks of lead on QEMU virt to cover SBI timer setup and return to user mode. An earlier goal or service deadline can shorten the slice. At goal exhaustion the kernel cancels all live members before syscall dispatch. Cancellation releases grants and discards staged changes. The owner reads the used, maximum and remaining milliseconds in `goal budget` and the reason in `goal status`. QEMU verifies that blocked and suspended tasks spend no CPU time, and that a helper can exhaust the shared allowance without a syscall. [Limit goal CPU time](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#limit-goal-cpu-time)

The optional `--helper-cpu-ms N` allowance accumulates across all delegated launches. Helper execution charges both counters. At helper exhaustion the kernel cancels live helpers, returns their unused reply reservations and audits later delegation refusals. The parent can collect `helper-cpu-budget` in the helper's typed wait result. QEMU verifies one collection by the shell after close and one by an agent that made its own delegation. The agent and ordinary children can continue using the goal balance. If both limits are exhausted together, the goal-wide cancellation takes precedence. QEMU verifies the 1 ms cutoff and whole-goal precedence at instruction clock shifts 0 and 3. It also checks an audited refusal with space for another launch and the resumed agent's successful file read. [Limit CPU time for delegated helpers](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#limit-cpu-time-for-delegated-helpers)

Core 0.11.271 counts private writable stack and data pages for live Native goal members and reports the delegated helper subset. Core 0.11.272 lets the owner set a shared ceiling with `goal create --writable-pages N`. The kernel checks the requested pages before admitting a child or issuing startup grants. Finished members release their allowance for later work. Core 0.11.273 retains the ceiling across local search checkpoint recovery and checks the receiving task's footprint before advancing the journal. Both restore directions pass on RV64 and AMD64. [Native writable pages](https://github.com/clavenar/core/blob/e57211caad02f0bab61d270239ff45ad4768e9ea/docs/native-syscall-abi.md#live-writable-pages)

Core 0.11.278 adds `--helper-writable-pages N` to cap the live helper group. Delegated launches must fit both ceilings. The shell reports the helper ceiling after the goal closes. Core 0.11.279 saves both ceilings in a local search checkpoint and restores them while forwarding the saved reply. Signed RV64 and AMD64 builds checked both restore directions and a digest-pinned external worker. [Native helper memory and recovery](https://github.com/clavenar/core/blob/70323457ff71b5c49f7c47cd228af1834ea5495f/docs/qemu-walkthroughs.md#inspect-live-goal-memory)

Core 0.11.275 checks the receiving program against the whole-goal ceiling before asking for the original brokered MCP receipt. Core 0.11.276 binds that ceiling to pending and terminal Native HTTPS records. Core 0.11.277 carries it through managed offline backup and inspection for MCP calls, resource reads and model decisions. [Brokered MCP checkpoint](https://github.com/clavenar/core/blob/a610a194c7590a81249bd5e1bdd4e05ad6883a9c/docs/native-syscall-abi.md#host-mcp-search-checkpoint) · [Managed Native HTTPS recovery](https://github.com/clavenar/core/blob/d18d42d600d01af8fe88169ac346739ce3013348/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

The live and saved budget views show used, limit and remaining bytes for the whole goal and its helpers. A helper read charges both allowances. QEMU runs an 18-byte helper read, a denied helper read and an 18-byte agent read. The final balances show 36 of 54 bytes used for the goal and 18 of 18 used for helpers. [Inspect RamFS read balances](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-ramfs-read-balances)

Before launching the pinned local search, the kernel checks that both read allowances have room for its 18-byte input. QEMU verifies that a 17-byte helper limit leaves the goal ready with zero charges and reservations and an identical journal. An 18-byte helper limit allows pause and recovery from the same image. [Check the checkpoint read allowance](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#check-the-checkpoint-read-allowance)

The local search checkpoint saves both read limits, read and reply spending, and both CPU limits and counters. Recovery restores them before forwarding the saved reply and attributes the recorded read bytes to `grep`. QEMU verifies 18 bytes used and 2 remaining from a 20-byte helper allowance before and after reboot and after close. The two earlier formats recover with an unlimited helper read allowance. A saved finite limit below the recorded bytes blocks recovery. QEMU also checks CPU exhaustion before a pause. Host checkpoint admission requires unlimited CPU allowances. [Compare budgets after checkpoint recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#compare-cpu-balances-after-checkpoint-recovery)

The RV64 timer considers the goal wall deadline along with the CPU slice and service deadlines. A newly created deadline can bring forward the armed interrupt. QEMU stops a spinning child at a 1 ms wall deadline before the child records a full millisecond of CPU time, reports deadline cancellation and runs a fresh goal in the same boot. [Preempt a busy child at the goal deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#preempt-a-busy-child-at-the-goal-deadline)

The shell can wait on its own suspended child while the goal deadline is pending. When no user task can run, the hart waits on the RV64 timer. Goal expiry wakes the shell and the same wait collects the deadline cancellation. QEMU verifies that the child spends zero CPU time and that the shell can run a new goal in the same boot. [Wait for a suspended child at the goal deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wait-for-a-suspended-child-at-the-goal-deadline)

The same deadline can wake the shell while it waits for the next completion event. An earlier queued completion is delivered first. The `event` command consumes the cancellation notification. A separate `wait` collects the child's cancellation reason. QEMU verifies both collections and zero CPU charges for the suspended child. [Wait for a child event at the goal deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wait-for-a-child-event-at-the-goal-deadline)

The parked RV64 timer considers the earliest pending goal, watch, network or service deadline. Recovery schedules regular polls for NIC and RNG reset acknowledgement and stable NIC configuration. With no NIC, a one-second timed wait in QEMU uses one timer interrupt while parked. A separate case collects an earlier denial-watch timeout before the goal expires. [Wake at the earliest idle deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wake-at-the-earliest-idle-deadline)

RV64 reads `/cpus/timebase-frequency` from the firmware's devicetree, with a 10 MHz fallback for a missing, invalid or ambiguous value. QEMU verifies deadline and CPU budget timing with a 12,345,678 Hz timebase. [RV64 build and boot](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#build-and-run-the-rv64-kernel)

When the shell blocks on an empty UART queue, the kernel enables the receive interrupt. The single-hart QEMU `virt` PLIC routes it to supervisor mode. The handler masks the UART interrupt and completes the PLIC claim, then the shell retries its saved read to consume the byte. The hart masks its timer interrupt when UART input is its only wake source. QEMU observes zero timer re-arms and zero user-mode syscalls during a quiet 100 ms prompt with the NIC disabled. Pasted CRLF commands work and protected input stays hidden until explicit display. A second check records the external interrupt while a busy goal child runs. [UART input checks](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wait-for-uart-input-at-the-shell)

A pending VirtIO-net receive or transmit can park the hart when `netd` is the last runnable task. The PLIC routes the attached MMIO transport's interrupt and wakes the service when a queue is ready. A pending transmit adds a 500 ms watchdog to the timer deadline selection. QEMU verifies two Ethernet replies while the shell waits for goal expiry and zero timer re-arms and user-mode syscalls on the silent link between probes. [Ethernet QEMU fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exchange-an-ethernet-frame-over-virtio-net)

Agents use the blocking mode of syscall 77, operation 4, to wait for native HTTPS and MCP results. A service completion, exchange timeout or service failure wakes the requesting launch. A cancelled launch loses its request. The shell can wait for the child’s reply, exit status or event while both the child and `netd` are asleep. [HTTPS result ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#goal-authorized-https)

Live model plans and host MCP calls use the blocking mode of syscall 76, operation 1. The VirtIO-console receive interrupt lets the kernel assemble a complete reply for the submitting launch. The timer wakes the agent at the request deadline if the broker stays silent. An earlier goal deadline cancels the launch. QEMU holds a mock reply for 100 ms with a 20 ms goal CPU budget, measures zero user-mode syscalls and unchanged CPU time, then verifies a successful search and one settled broker request. [Host-bridge ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#host-bridge-requests) · [Blocking host-bridge wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-blocking-host-bridge-wait)

After the local search helper exits, VirtIO block interrupts advance the pause record write and flush while the agent waits with its reply reservation. The shell can run other commands and `netd` can answer Ethernet. A confirmed flush suspends the agent and wakes the shell if it was waiting on that child. Resume and cancellation wait for the pause to settle and then use the next journal generation. The 500 ms storage timeout ends the agent with exit code 2 and preserves the earlier checkpoint in the running guest. [Local checkpoint pause disk wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-local-checkpoint-pause-disk-wait)

The shell sleeps during a host checkpoint launch while VirtIO block interrupts advance the pending record write and flush. The kernel keeps the child suspended and retains its reply reservation. A confirmed flush allows the kernel to dispatch the host search. QEMU answers an Ethernet echo during the held write and recovers the original receipt after reboot. A 500 ms storage timeout or a flush error releases the reservation and produces zero broker requests. [Host checkpoint launch wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-host-checkpoint-launch-disk-wait)

`agent resume` uses the blocking mode of syscall 41 when a host search has a pending checkpoint. The shell sleeps until the broker returns a receipt or the ten-second lookup deadline expires. An unknown outcome leaves the saved checkpoint pending. A later resume uses the original operation ID. QEMU verifies zero user-mode syscalls over 100 ms in the original boot and after reboot. Delivering the recorded receipt completes the search with one tool call charged. [Host checkpoint ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#host-mcp-search-checkpoint) · [Checkpoint receipt wait and retry](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-blocking-checkpoint-receipt-wait)

QEMU stops the test broker and guest after the MCP fixture records the call, while the tool reply is still held. After reboot, two receipt lookups report an unknown outcome and the broker retains one reserved call. A separate stop after the receipt commits lets recovery return the saved reply once. A later read-only boot can display that completed checkpoint. Both cases verify the recovered operation ID and observe one original tool call. [Host checkpoint recovery after an abrupt stop](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-host-checkpoint-recovery-after-an-abrupt-stop)

The broker records each new request's service selector and checks it on receipt reuse and offline replay. Legacy replay still checks ownership and accounting. Checkpoint lookup validates the saved one-call receipt. QEMU verifies that an inconsistent receipt leaves the guest pending and a repaired fixture can recover the same call. [Host checkpoint recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-host-checkpoint-recovery-after-an-abrupt-stop) · [Offline replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-combined-goal-offline)

Local and host checkpoint resumes use the same VirtIO block interrupt and deadline path as a durable rename commit. The kernel holds the prepared completion while the shell sleeps, then publishes the saved reply and charges it once after the flush. QEMU answers an Ethernet echo during the completion write and recovers the saved reply after reboot. The recovered host case records one tool call and one receipt lookup. If the 500 ms storage deadline expires, the running guest keeps the earlier checkpoint state and reports an unknown storage outcome. [Checkpoint resume disk wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-checkpoint-resume-disk-wait)

The shell sleeps while VirtIO block interrupts advance a live or recovered checkpoint cancellation. After a confirmed flush, the kernel stops any live members and releases any guest receipt lookup. QEMU answers Ethernet during the write and recovers the cancellation after reboot. The recovered host case retains the original broker reservation. A 500 ms storage timeout reports an unconfirmed cancellation for either mode of call 37 and preserves the prior checkpoint in the running guest. [Checkpoint cancellation disk wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-checkpoint-cancellation-disk-wait)

Boot requires a valid predecessor for a terminal checkpoint and compares the saved policy, definition and accounting across the transition. It resets the block transport if the transition fails validation. QEMU checks that the shell and Ethernet remain usable with the rejected journal attached. [Checkpoint recovery tests](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#cancel-a-recovered-local-checkpoint)

When the RNG queue has a pending seed buffer, the parked RV64 hart waits for the completion interrupt or the 500 ms seed deadline. QEMU verifies zero timer interrupts and zero user-mode syscalls over 100 ms with the seed withheld. Releasing the seed starts the replacement from a fresh startup frame and restores Ethernet. If the transport seed is still missing at the deadline and no other wake source remains, networking stays offline and the hart returns to idle. [Network service restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-netd-after-a-fault)

The shell sleeps while VirtIO block interrupts advance an admitted durable rename commit. The prepared batch stays pinned until its two-second storage deadline or a terminal result. A confirmed flush lets the shell publish all names together. A timed-out append preserves the original public names and reports an unknown storage outcome. QEMU answers an Ethernet echo while the second write is held and recovers both renamed files after a successful flush. [Durable commit wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-durable-commit-wait)

After an abrupt stop between two sector writes, the guest recovers the prior generation and both original names. Retrying commits the next generation. A torn slot can fall back to its valid peer. If both slots pass their checksums, boot requires consecutive generations in their assigned slots. [Interrupted durable rename](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-durable-rename-interrupted-between-sectors)

A second QEMU case holds the flush after both writes complete, then stops the process. Both sectors remain available in the backing image. A read-only boot recovers both new names and the new generation together. [Interrupted durable renames](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-abrupt-stops-during-a-durable-rename)

Boot can retain a rename journal and an agent checkpoint disk on separate VirtIO queues. It scans past unformatted transports and defers the scratch diagnostics until it finds no durable journal header. A checkpoint disk write error leaves the rename disk writable. The QEMU host broker can attach both images during live MCP and recovery. Recovery checks the receipt's service selector when available and retains compatibility with earlier journals. [VirtIO block discovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#probe-a-virtio-block-device) · [Use both journals](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#use-both-durable-journals-in-one-boot) · [Host checkpoint recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#recover-a-host-mcp-search-checkpoint)

Boot rejects duplicate images of one journal type while keeping a unique image of the other type. A `CLVRNM03` snapshot image keeps the committed versions of up to four root files across rename goals. A successful batch writes three sectors and flushes before publication. QEMU rejects the third write, recovers the earlier generation and verifies a subsequent retry. An unlinked saved file retains its name against an unrelated durable rename. [VirtIO block discovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#probe-a-virtio-block-device) · [Durable snapshots](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-four-files-across-rename-goals)

A `CLVRNM04` tree journal restores saved files and their ancestors. QEMU verifies independent paths with the same basename, rejects an unusable newer directory record, and recovers after a failed fourth sector write. The shell reports the generation and checksum of the last validated record. [Tree journal](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-a-reviewed-workspace-rename)

A VirtIO media read error in one rename slot permits recovery from a valid alternate slot. That journal stays read-only. Checkpoint recovery still requires both slots to be readable. [Degraded rename recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-four-files-across-rename-goals)

When a valid rename slot backs recovery, boot reports the starting sector of a readable invalid slot it skipped. The shell can read the validated rename and checkpoint generations and write availability through `goal status --durable` and `agent status`. Unconfirmed saves identify the VirtIO write, flush or timeout failure. Writable journals have separate runtime interrupt sources after polled boot recovery. [Rename journal status](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-four-files-across-rename-goals) · [Checkpoint status](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-a-local-checkpoint)

The kernel captures the cause when a ready or running goal is cancelled. Each live member it stops carries the same cause in its wait result. The shell can collect its child results once after goal close. The finish monitor freezes the cause with the terminal state, deadline and settled reply budget. QEMU verifies that CPU exhaustion retains its cause after a later deadline passes and that the owner can collect each cancellation report once after close. [Collect a goal cancellation reason](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#collect-a-goal-cancellation-reason)

| Area | What runs in the 0.3.46 baseline | Scope and reproduction |
|---|---|---|
| Isolation and scheduling | Five embedded user ELFs (`hello`, the shell, `echo`, `grep` and `netd`) supply seven task slots. An eighth can load a separate ELF from QEMU’s boot payload. Each slot has its own Sv39 root and private stack. Three slots share the executable pages of `echo`. | The external slot restores private writable data at each launch. The quickstart starts `hello` and the shell. The network service launches after a modern VirtIO NIC initializes. HTTPS admission requires its readiness acknowledgement within 500 ms of launch. With an attached NIC, a user-mode fault, nonzero exit, transmit completion timeout, device reset request or a missed startup, HTTPS claim or cleanup deadline can consume the one `netd` restart attempt per boot. Recovery uses an acknowledged NIC reset, a fresh task context and new entropy. While the shell runs, the timer checks NIC reset acknowledgement, reads a stable MAC configuration and collects fresh entropy. [Boot, stacks and image limits](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#boot-and-shell) · [Network service restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-netd-after-a-fault) |
| Files, IPC and authority | The boot shell owns raw UART input and starts with a RamFS working directory. It can grant file or confined directory handles. Typed messages and bounded stdin/stdout pipes connect native tasks. | RamFS has four writable files of up to 256 bytes each, four directories besides root and four handles per task. A goal can further restrict reads to a directory. The QEMU input fixture verifies that standalone and guest-only children are denied UART reads with input queued. The shell receives each marker intact. The default image verifies the stdin and stdout pipes with `ask --stdio echo`. [Console calls](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#console-and-timer-calls) · [RamFS](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#ramfs) · [Bounded streams](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#send-data-through-stdin-and-stdout) |
| Goals and publication | One open goal admits one agent and up to three member launches over its lifetime. A separate supervisor can review up to two staged renames. A read-only monitor can report the outcome. The shell owns the final commit. Guest-only policy denies staging and publication. | Each rename stays in the source file’s directory. Review binds the staged batch and base revision. A failed preservation check or a stale review blocks publication. QEMU compares the writable rename journal byte for byte after rejecting publication attempts by a guest-only goal and by an ordinary durable goal with a protected source. It verifies recovery of an ordinary reviewed rename using that image. [Worker, supervisor and monitor](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#observe-a-reviewed-publication) · [Guest-only rename walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#block-guest-only-rename-publication) |
| Planning and tools | `find-greeting@2` invokes `text.search@1` over native messages. Revision 4 uses local MCP over stdio. Revision 8 can combine Ollama, local MCP and an approved host MCP call in one goal. | The latter uses an allowlisted loopback fixture and a per-session SQLite journal for model usage and host tool calls. The guest can run this scenario with `-nic none`. [Local MCP](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#invoke-a-registered-file-tool-over-mcp) · [Combined run](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-ollama-and-both-mcp-searches-in-one-goal) |
| Persistence and recovery | A reviewed commit can persist one or two files. The tree journal retains up to four saved files and their ancestor directories across goals. The shell can inspect, resume or cancel a saved search checkpoint. | Separate VirtIO block devices hold the rename and checkpoint journals. QEMU recovers both in one boot. Host MCP recovery also needs the original broker journal. A request with an unknown outcome keeps its reservation after guest checkpoint cancellation. [Durable files](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-four-files-across-rename-goals) · [Both journals in one boot](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#use-both-durable-journals-in-one-boot) · [Host checkpoint](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#recover-a-host-mcp-search-checkpoint) |
| Native networking | `netd` handles Ethernet, ARP, IPv4, ICMP, UDP and TCP. With `tls-probe`, separate grants admit HTTPS GET, MCP initialization, tool discovery or one call to the peer's approved tool. | The build profile supplies an IPv4 route, resolver and up to eight HTTPS peers with separate trust anchors. Each goal selects one peer and can cap its cumulative transmit and receive bytes separately. The QEMU fixture calls all eight peers and checks frame accounting against traffic on the link. The TAP run verifies a direct call through Linux routing. [Peer selection walkthrough](https://github.com/clavenar/core/blob/5a975dbbdb59681bec9ca862981930f9e9a211a0/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal) · [Linux route walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#call-mcp-across-a-linux-route) |
| Guest-only inputs and egress | The policy blocks native HTTPS, host-broker dispatch and direct serial writes from members. Raw and MCP tool streams stay between the agent and its helper. RamFS checks protected files at grant and read time. | QEMU verifies silent text entry, rewrites that preserve the file policy, and explicit shell reads of the built-in and writable protected files. The retained-handle regression checks that a denied read preserves the cursor and destination after pathname reuse. QEMU verifies that ordinary grants, root directory reads and direct file streams are denied for both built-in and writable protected files. The root directory grant still admits a read of `/hello.txt`. The grant revocation regression verifies that revocation invalidates a suspended agent's issued descriptor and that a fresh guest-only grant can read the same file. A local MCP search reads an operator-created file within its goal budget. The tool stream regression verifies that denied shell-owned raw and MCP launches preserve reply accounting. The resumed agent starts its own MCP helper and returns the expected match. Protected writable files disappear on reboot. QEMU verifies that plain waits, status calls and observers withhold guest-only exit and fault details. An explicit wait collects the retained detail after goal close. Displaying a protected reply also requires opt-in after goal close and checkpoint recovery. QEMU matches each egress audit to the caller. The TLS fixture verifies zero frames and a full transmit allowance for all four denied native HTTPS operations. The host tests verify zero broker requests and compare the checkpoint image byte for byte after a blocked checkpoint launch. [Guest-only walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#use-a-guest-only-goal) · [Protected RamFS walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#read-a-protected-ramfs-input) · [Create a guest-only file](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#create-a-guest-only-ramfs-file) · [Serial output walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restrict-direct-serial-output) |

### 21.1 Reproduce the baseline

From the Core repository root at `13db707`, build the default kernel and start QEMU with `-nic none`. Look for `Clavenar kernel booted (v0.3.46)`, five `User ELF loaded entry=` lines, `Sv39 paging enabled` and the `clsh>` prompt. Enter the following commands at that prompt on a fresh boot. [Build and run](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#build-and-run-the-rv64-kernel)

```text
goal create --children 2 --allow-tool text.search@1 --read-bytes 18 --reply-bytes 36
goal grant-file --delegate-to grep --argument Hello /hello.txt
agent run hello --mock find-greeting@2
wait hello
recv hello
agent status
goal audit
goal audit --reads
goal budget
goal close
```

`wait hello` prints `hello exited 0x0000000000000000` and `recv hello` prints `Hello from RamFS`. Check for `definition=find-greeting@2 sha256=` in the status and `caller=agent` and `tool=text.search@1` in the delegation audit. The helper reads 18 bytes. Sending the result to the agent and forwarding it to the shell spends 36 reply bytes. The final outputs report `read_bytes=18` and `available=0 reserved=0 spent=36`.

Press `Ctrl+a`, then `x`, to exit QEMU. At the Linux prompt in the same Core checkout, run the shell, Ethernet and HTTPS checks. The HTTPS fixture uses OpenSSL 3 and Python with TLS 1.3 support.

```sh
python3 -B -m unittest discover -s tests -v
python3 -B platforms/qemu-riscv64-virt/network_fixture.py
python3 -B platforms/qemu-riscv64-virt/network_fixture.py tls
```

The shell suite boots fresh guests for isolation, CPU and wall deadlines, audit replay and checkpoint recovery. Its guest-only cases check the denied operation at its destination. A refused UART read leaves the shell's input queued, a refused rename leaves the journal intact and a refused host call leaves the broker request count at zero. [QEMU shell checks](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#test-the-guest-only-shell-in-qemu)

The Ethernet fixture boots with VirtIO-net on a private link. It checks packet replies while the shell waits for a deadline and measures a quiet 100 ms interval between probes. The expected counts are zero timer re-arms and zero user-mode syscalls. [Ethernet fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exchange-an-ethernet-frame-over-virtio-net)

The TLS fixture withholds a DNS answer and samples 100 ms of guest execution. Expect zero user-mode syscalls, the same goal CPU balance before and after, and a successful GET when the fixture releases the answer. [HTTPS walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)

On a successful main run, the RV64 workflow attaches a boot bundle with the ELF, checksums, source metadata and QEMU command. Its packaged-image check relaunches an independently compiled ELF, then runs Cargo examples for typed file and directory requests and reviewed publication. The examples query the running ABI before processing their grants. [RV64 boot bundle](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#build-a-distributable-rv64-elf) · [Independent ELF walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#launch-an-independently-compiled-elf)

### 21.2 Sv39 and isolation

Sv39 uses three page-table levels with 512 eight-byte entries per table. Bits 63–39 of a virtual address must equal bit 38. The base page size is 4 KiB, with 2 MiB and 1 GiB superpages available. The supervisor selects the translation mode and root with `satp` and synchronizes address translation with `sfence.vma`. The prototype uses 4 KiB leaves and changes the active root on a task switch. [RISC-V Supervisor ISA](https://docs.riscv.org/reference/isa/v20260120/priv/supervisor.html) · [Address-space implementation](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/native/kernel/src/memory/sv39.rs)

### 21.3 Historical baseline of 25 November 2026

Core revision `43e2b2c` builds kernel 0.0.1 for one RV64 hart on QEMU `virt` with OpenSBI. The package version identifies this prototype. Native v0.1 and v0.2 in Section 23 are release gates with additional evidence requirements. [Core source at the reviewed revision](https://github.com/clavenar/core/tree/43e2b2c20b4c271a2e90589607936dd14b6da5e8)

| Area | Implemented at this revision | Boundary |
|---|---|---|
| Boot and memory | A fixed pool of 21 frames supplies boot mappings and loaded images. Each task has an Sv39 root, read/execute user code and a private 4 KiB read/write, non-executable stack. Kernel and UART mappings are supervisor-only. | Syscalls copy nonempty buffers only within the current task’s stack. General user mappings and dynamic process allocation are future work. [Memory code](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/memory/sv39.rs) · [User copying](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/memory/usercopy.rs) |
| Programs and scheduling | The build produces three separate static ELF64 images and embeds them in the kernel. The loader accepts one read/execute segment up to 8 KiB per program. Timer interrupts schedule runnable tasks round-robin. | The three task slots are fixed. `hello` and the shell start at boot. The shell can launch `hello` and `echo` by selector and collect each child’s completion. [Entry and boot programs](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/main.rs) · [ELF loader](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/memory/user_image.rs) · [Scheduler](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/scheduler.rs) |
| Files and authority | Volatile RamFS has two read-only boot files, four writable file slots of 256 bytes each and four directory slots in addition to root. Each task has four handle slots with independent cursors. | Ordinary tasks start at `/`. A directory-scoped child uses read-only `open_at` relative to its grant. The parent can close its handle while the child continues using its own. [RamFS](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/fs/ramfs.rs) · [Task handles](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/native/kernel/src/fs/ramfs/handles.rs) |
| IPC and shell | The `clv>` shell can send a launch request, receive a reply and wait for a particular child. Each request or reply holds up to 64 bytes and carries a kernel-assigned sender ID. | This protocol connects the shell with its children. General channels, pipes, events and agent identities belong to later milestones. [Boot ABI](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/crates/clv-abi/src/lib.rs) · [Shell commands](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/userspace/shell/main.rs) |

#### Reproduce kernel 0.0.1

Use the build and QEMU commands for the pinned revision. At boot, look for `Clavenar kernel booted (v0.0.1)`, a loaded entry for each of the three programs, `Sv39 paging enabled` and the `clv>` prompt. In a fresh boot, enter the following commands at that prompt. [Build and run instructions](https://github.com/clavenar/core/blob/43e2b2c20b4c271a2e90589607936dd14b6da5e8/README.md)

```text
mkdir /notes
write /notes/report scoped-ok
askat hello /notes report
wait hello
askat hello /notes ../hello.txt
wait hello
ask echo ping
wait echo
exit
```

The first `askat` prints `scoped-ok` and `hello` exits with status 0. The second prints `cannot read requested file` and `hello` exits with status 1 even though `/hello.txt` exists. `echo` replies `ping` and exits with status 0. After `exit`, the kernel prints `all tasks exited`. A clean build with Rust 1.100.0, QEMU 10.0.13 and OpenSBI 1.6 produced these results on 25 November 2026. Section 26.3 describes the broader security evidence required for later releases.

## 22. Repository structure

| Repository | Responsibility |
|---|---|
| `clavenar/core` | RV64 kernel and linker in `native/`, shared syscall definitions in `crates/clv-abi/`, and wrappers, shell, worker programs and `netd` in `userspace/`. The QEMU host broker lives in `platforms/qemu-riscv64-virt/`. |
| `clavenar/specifications` | Canonical architecture, engineering layout and future normative security and protocol documents. |
| `clavenar/website` | Project site and documentation navigation. |

The engineering layout defines the target paths for Hosted, Virtual, shared services and schemas. Shared services have one implementation with backend adapters. Core owns executable schemas and tests as they are added. Specifications owns their normative semantics and references the applicable Core revision. [Repository layout](../engineering/repository-layout.md)

## 23. Development roadmap

This is the master delivery roadmap for Clavenar OS, not just for the agent runtime or MCP. Deliver a bootable native RV64 kernel from the beginning, test it continuously in QEMU, and publish incremental OS releases as the relevant exit criteria are met. Conventional kernel foundations and independent userland precede the first secure autonomous workloads. The Linux-hosted runtime is complementary and must not block the native OS release sequence.

### 23.1 Native implementation phases

Each release requires all of its exit criteria and those of earlier releases.

| Phase | Deliverable | Exit criterion |
|---|---|---|
| 0 | Bring up the kernel, RamFS and shell | Reproduce a QEMU boot and exercise filesystem and shell commands. Section 21 records the current smoke check. |
| 1 | Physical frame allocator and boot hardening; HAL boundaries | Reserved memory protected; architecture-neutral unit tests |
| 2 | Sv39, trap frames and safe user copying | User-mode access to supervisor memory reliably faults |
| 3 | Timers, scheduler, ELF loader and independent userland | Multiple isolated programs run and exit |
| 4 | Capability tables and `open_at` | Rights attenuation and directory confinement tested |
| 5 | Typed IPC, pipes, events and explicit child handles | Bounded messages, blocking/wakeup and authenticated identity |
| 6 | Goal and agent identities/lifecycles | Create, suspend, inspect, cancel and clean up |
| 7 | Hierarchical budgets and supervision | No budget oversubscription; child authority cannot expand |
| 8 | Mock inference, tool registry, pinned definitions, initial goal contracts and action audit. Begin AMD64 bring-up in parallel. | A scripted goal runs within authorized scope and limits. Its resource handler rejects an out-of-contract effect and records the decision. |
| 9 | Private RamFS transactions, independent checks and approval service | Commit binds the validated change set, base version and approval. A changed base or failed mandatory postcondition prevents publication. Discard preserves the base. |
| 10 | Local MCP stdio and host inference/MCP bridge | Real model and mediated remote tools without guest networking |
| 11 | Extended audit, provenance and controlled replay | Recorded run inspectable and replayable without real effects |
| 12 | Bounded user-space reflex engine. Evaluate selected kernel helpers separately. | Demonstrate bounded work, revocation and event-storm control. Privileged execution has additional gates in Section 28.3. |
| 13 | VirtIO block and durable transactions | Committed state survives reboot; crash recovery tested |
| 14 | Durable agent checkpoints and restartable services | Recovery without duplicate external actions |
| 15 | VirtIO-net, smoltcp, HTTP/TLS and native remote MCP | A goal invokes an authorized remote tool over guest DNS and HTTPS. Raw NIC access stays confined to the trusted network service. |
| 16 | Information-flow controls and stronger assurance | Restricted egress and adversarial tests |
| 17 | Expanded AMD64 deployment and platform assurance | Same logical ABI and policy conformance tests across supported architectures |
| 18 | Wasm/WASI, selected hardware and local inference | Portable tool and agent execution; measured device overhead |
| 19 | Distributed agents and hardware acceleration experiments | Evaluated research prototypes |

#### Verification by phase

Kernel 0.3.70 loads two boot-provided programs from one `newc` archive. The bundle verifier checks both ELF pins and runs the monitor in a third address space. The organizer uses the same pinned definition and resource checks as the embedded program. The reviewer can read original bytes at the captured base, approve the frozen batch digest or record a rejection. A stalled external reviewer is cancelled at two seconds or the earlier goal deadline. [Independent reviewer walkthrough](https://github.com/clavenar/core/blob/42b458ceb412e447a080a90ef1a10a5713a17a4e/docs/qemu-walkthroughs.md#require-an-independent-reviewer) · [RV64 bundle verifier](https://github.com/clavenar/core/blob/42b458ceb412e447a080a90ef1a10a5713a17a4e/tests/verify_rv64_bundle.py)

The reviewed organizer exercises private rename publication, local MCP and host mediation from phases 9–10 in one goal. The same review path accepts a two-file batch with a rename and a content replacement. An agent can stage both exact grants in one call. QEMU verifies that an out-of-scope second file or duplicate destination leaves no partial proposal. A separate size-limited grant checks the captured base revision before copying the agent's proposal. Its staging audit records the launch, byte count and outcome without the contents. Publication audit rows retain the original stager and reviewer after goal close. [MVP evidence](#241-demonstration-scenario) · [Atomic pair staging](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#give-one-agent-both-file-grants) · [Replacement staging audit](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#replacement-staging-audit)

Phases 11–14 have bounded examples of offline replay, a read-denial watch, durable publication, checkpoint recovery and network service restart. [Offline replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-combined-goal-offline)

Core 0.10.356 records an unconfirmed managed publication's generation, checksum and reviewed batch before asking the guest for more journal status. A guest that answers can identify the append or flush timeout. Expired and interrupted leases retain the recorded attempt, with the artifact unavailable for export. [Managed publication status](https://github.com/clavenar/core/blob/ba85e53c/docs/qemu-walkthroughs.md#run-a-disposable-goal-from-a-release)

An agent can stage deletion and a second granted effect together. A failed stage leaves the private batch empty. A reviewer can inspect the original file, and the deletion staging audit retains the caller and accepted base after goal close. The digest-bearing tree journal can recover an empty saved tree after the final deletion. Format `CLVRNM06` restores the committed RamFS revision, which becomes the next transaction's base. [Staged deletion](https://github.com/clavenar/core/blob/191598b7cb3504404bcae0b5608b140244253563/docs/qemu-walkthroughs.md#stage-a-reviewed-file-deletion) · [Revision recovery](https://github.com/clavenar/core/blob/191598b7cb3504404bcae0b5608b140244253563/docs/qemu-walkthroughs.md#recover-the-committed-ramfs-revision)

Format `CLVRNM07` also retains saved ancestor directories after deleting the final file. The RV64 bundle supplies a blank journal and a boot archive with read-only assets. The release verifier commits a file creation and deletion, attaches the journal read-only on the next boot and runs the portable worker alongside the recovered tree. [Packaged recovery check](https://github.com/clavenar/core/blob/9808603601e28311b21cb9f7ab6871d1eb78aaaf/tests/verify_rv64_bundle.py)

The bundle verifier resumes both a local search and a brokered MCP search under the saved external program identity. The kernel checks the original slot and ELF digest before using the pending record. A different boot image preserves the checkpoint. A brokered resume retrieves the original settled receipt, and QEMU checks that recovery makes zero new tool calls. [Local checkpoint](https://github.com/clavenar/core/blob/191598b7cb3504404bcae0b5608b140244253563/docs/qemu-walkthroughs.md#resume-a-local-search-checkpoint) · [Host MCP checkpoint](https://github.com/clavenar/core/blob/191598b7cb3504404bcae0b5608b140244253563/docs/qemu-walkthroughs.md#recover-a-host-mcp-search-checkpoint)

The `netd` fixture stops the service with a user-mode fault or nonzero exit after the peer receives an HTTPS request. The shell stays usable while startup acknowledgement is held, and an HTTPS goal reports unavailable with zero transmitted frames. A fresh request succeeds after acknowledgement. Two missed 500 ms startup deadlines leave networking offline. A ready service that stalls before claiming a request restarts after the fixture’s default five-second exchange timeout. The fixture first expires and cancels queued requests to verify that both preserve the restart allowance. The timed-out exchange has zero transmit charges and a fresh authorized request succeeds after recovery.

Other boots withhold a queued frame's completion or simulate `DEVICE_NEEDS_RESET`. Both conditions are exercised through the timer and the frame syscall. In each case, the original goal keeps its frame charges and a fresh authorized goal completes an HTTPS request after restart. The hang case delivers a timeout to the goal and closes it while `netd` still owes cleanup. After the 250 ms cleanup deadline, recovery restarts the service and a fresh authorized request succeeds. A second hang under an earlier goal deadline cancels the goal and leaves networking offline. A later fault or repeat reset request also leaves networking offline. A clean exit leaves the shell usable with networking offline. The fixture delays observation of NIC reset acknowledgement and withholds restart entropy in separate boots. The shell reads RamFS while each wait is pending. Fresh authorized requests succeed after recovery. Separate timeout boots verify that missing reset acknowledgement or transport entropy leaves networking offline with the shell usable. [Network service restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-netd-after-a-fault)

Phase 15 supports read-only MCP invocation over guest DNS, TCP and TLS. Core 0.11.151 expands the approved peer table from four to eight entries and preserves the original selectors. QEMU verifies calls to all eight peers in one boot, finite frame allowances and offline recovery of an eighth-peer checkpoint. Through Core 0.11.154 each peer can pin one tool and its string argument. RV64 TCG, AMD64 TCG and AMD64 KVM verify discovery and invocation on both MCP revisions. [Native networking](#342-native-networking-at-v07) · [Peer selection walkthrough](https://github.com/clavenar/core/blob/ea82d8a8232ea9d000f599b9ae48f32c2ddb53ee/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal)

The native TLS verifier supports a P-256 HTTPS leaf with up to two intermediates below the configured trust anchor. Each peer can additionally pin one leaf fingerprint or two during rotation. MCP initialization can supply an optional session ID of up to 128 visible ASCII bytes, which the guest sends with subsequent requests to that peer. [HTTPS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp) · [Native MCP fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#initialize-mcp-over-native-https) · [Network profile](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#configure-a-native-network-profile)

The kernel build parses each configured trust anchor as a DER X.509 certificate. Native MCP verifies a unique pinned search descriptor across up to three catalog pages, with one goal deadline and shared frame budgets. The HTTP parser accepts fixed-length and chunked responses with up to 1 KiB of decoded body data. A terminating MCP POST response may carry JSON or a bounded server-sent stream with one reply and optional notifications. [Network profile](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#configure-a-native-network-profile) · [Native MCP fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#call-the-mcp-search-tool-over-native-https)

HTTP accepts up to two informational responses under the shared 1 KiB header limit. The final response supplies the framing and MCP metadata. [HTTPS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)

TLS advertises HTTP/1.1. An authenticated HTTP 404 on a stateful MCP request reports expiration. Initialization or discovery can renew the session once under the original deadline and frame budgets. Expiration during invocation ends the operation after one call attempt. A successful search can deliver a single UTF-8 line of up to 64 bytes. [HTTPS negotiation](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp) · [Native MCP fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#call-the-mcp-search-tool-over-native-https)

Each build-approved HTTPS peer can specify its MCP path and protocol revision. The default 2025-11-25 revision exchanges initialization messages. A peer pinned to 2026-07-28 receives version, identity and capabilities with each request, with no protocol session. The client matches the pinned tool across catalog pages, checks completed results and mirrors `pattern` into a declared `Mcp-Param-*` header when the name passes validation. QEMU exercises both revisions in one boot. [Network profile](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#configure-a-native-network-profile) · [Mixed-version MCP fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exercise-mcp-2026-07-28)

The TLS input buffer accommodates a full TLS 1.3 record and the HTTP body stays bounded at 1 KiB. The boot shell may enter a bearer token for one ready, egress-enabled goal with an MCP grant. `netd` receives the token on the next authorized MCP claim and presents it after verifying the peer. A configured requirement can reject a tokenless goal before network traffic. An authenticated 401 challenge produces the same terminal status. The service rejects a tool result that contains the exact token. [Native TLS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp) · [Authenticated native MCP](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#authorize-one-native-mcp-exchange)

MCP admission binds any one-use token to the queued exchange. `netd` clears the credentialed TLS record buffers when the exchange ends, and the kernel clears the network service's private stack when it stops. An authenticated HTTP 429 ends the operation with a rate-limit status. [HTTPS and frame budgets](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp) · [Network service restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-netd-after-a-fault)

A server can include a copy of the configured trust anchor after its intermediates. HTTP redirect responses end the operation with a destination-policy denial. The configured peer and path define the operation's authority. [HTTPS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)

Each peer can set its own HTTPS GET path and MCP search pattern. The default paths are `/probe` for GET and `/mcp` for Streamable HTTP. The peer can set a shorter exchange timeout and pin one UTF-8 probe line of up to 64 bytes. The earlier goal deadline takes precedence. The agent returns the verified text through its reply budget. A peer can bound discovery to one, two or three pages. Native MCP reports tool failures and matching JSON-RPC errors. When the peer asks for more input, the current read-only invocation ends with that outcome. [Network profile](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#configure-a-native-network-profile) · [Peer selection and grants](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal)

The boot shell reads up to four HTTPS outcomes with `goal audit --https`. Each row identifies the admitted request, child, operation and peer. It records the terminal status or child cancellation reason, the Ethernet bytes charged to that request and monotonic elapsed time. The most recently closed goal retains the rows for the current boot. [HTTPS audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#https-exchange-audit)

The extended HTTPS audit records the verified result length, SHA-256 and whether the caller collected the terminal status. Local admission denials retain the authenticated launch and exact counts by operation. A bounded watch can revoke the source grant and stop a dependent organizer exchange. Offline replay uses the saved counts. [Native audit ABI](https://github.com/clavenar/core/blob/34f3dd8115e4fb16056834df253ffcc2b35dc6f6/docs/native-syscall-abi.md#https-exchange-audit)

An authenticated HTTP 403 ends the exchange with a peer refusal status. The HTTP client requests identity encoding and validates the declared response coding. `netd` clears its temporary HTTP response and result buffers after credentialed MCP. [HTTPS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)

The four-peer QEMU fixture runs the configured HTTPS probe with both durable journals attached. It commits a rename and pauses a local checkpoint, restarts the same image, recovers both records, resumes the checkpoint and runs the HTTPS probe again. [Four-peer QEMU fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal)

Native MCP recovery covers one authorized tool call or pinned resource read. Before execution, a VirtIO block journal confirms a pending record bound to the peer policy and any pinned external ELF. A verified result and its Ethernet byte totals are flushed before collection. Verified tool and JSON-RPC errors and results above the reply allowance have typed terminal statuses. If QEMU stops after the peer receives the request, the next boot reports an unknown outcome without sending a second request. Cancellation retains the original peer identity. Recovering a result requires the matching peer policy. External results also require the saved ELF in the same slot. [Native MCP checkpoint ABI](https://github.com/clavenar/core/blob/1667aa0c3a666e296e016c0c169784332ad1879d/docs/native-syscall-abi.md#native-mcp-checkpoint)

Signed Core 0.11.166 Native bundles recovered successful UTF-8 resource replies, exceeded reply allowances and verified JSON-RPC errors from read-only backups in both directions. Each producing guest made one resource request. The inspecting guest used the original peer policy and issued no request. [Resource checkpoint walkthrough](https://github.com/clavenar/core/blob/1667aa0c3a666e296e016c0c169784332ad1879d/docs/qemu-walkthroughs.md#read-an-approved-mcp-resource-over-native-https)

Phase 16 reserves raw serial input for the boot shell and applies the guest-only policy to native HTTPS, brokered services, direct serial output and RamFS rename publication. The kernel audits denied HTTPS, broker and host-backed checkpoint requests, and direct UART writes. The shell accepts text silently when creating volatile protected files and requires an explicit display flag to print them. RamFS checks their policy at grant and read time. Guest-only tool streams stay within the goal. Protected replies require explicit display, including after goal closure or recovery. Numeric completion details require explicit collection and remain protected after goal close. The serial-output and breakpoint regressions cover protected status and both observer reports, including deferred collection after close.

The QEMU regression suite exercises protected input, display and result collection against the default image and checks publication denials for guest-only goals and protected files with a writable journal attached. The host-plan and host-tool tests check the live broker journal after guest-only and ordinary launches. The TLS fixture checks all four native operations under the guest-only policy before an ordinary GET in the same boot. The local checkpoint tests verify recovery of the guest-only policy and accounting, and durable cancellation of a paused local checkpoint both before and after reboot. The host checkpoint test checks the disk and broker journal after repeated denials and exercises the four-entry egress audit.

RamFS filters protected names before a lookup allocates a handle or a directory scan delivers an entry. The boot shell can opt in to a protected listing. A goal can grant a read-only directory under its read scope and revoke all derived handles. Entries copied to a goal member and file contents share the goal's read budget. QEMU checks protected name visibility, descendant revocation, and the first directory entry denied by the budget. [RAM filesystem ABI](https://github.com/clavenar/core/blob/e0ffd4788823dcfbf94a4375bdd4d554c333887a/docs/native-syscall-abi.md)

The offline policy denies native HTTPS, broker calls and external checkpoints before dispatch. It preserves local checkpoint recovery and independently reviewed publication. Managed local goals record the policy confirmed by the guest. Publication and classifier goals confirm `offline`. Protected search confirms `guest-only` at launch and again after resume. Hosted retains its offline policy through schema 15 checkpoint and audit recovery. [Native offline goals](https://github.com/clavenar/core/blob/2466ebe99b7a77fa813123e626dcd332cd8c6808/docs/qemu-walkthroughs.md#keep-a-reviewed-goal-offline) · [Hosted offline goals](https://github.com/clavenar/core/blob/2466ebe99b7a77fa813123e626dcd332cd8c6808/README.md#keep-a-hosted-goal-offline)

Phase 17 runs the native policy and network rosters on RV64 TCG, AMD64 TCG and AMD64 KVM. The Core 0.10.353 Ubuntu qualification passed 154 policy cases and 222 network cases on each profile. Its signed report records four native upgrade directions from 0.10.350, two original same-ABI SDK probe runs, eight Virtual snapshot restores and read-only recovery after separate checkpoint and publication flush timeouts on ext4. Native policy receipts bind the source revision, ABI source digest, case roster and base kernel. The two AMD64 profiles share a base kernel. Network receipts record host assertions, measured fixture kernels and the network case roster digest from the release packages. [Ubuntu CI run](https://github.com/clavenar/core/actions/runs/47240118861) · [Native policy conformance](https://github.com/clavenar/core/blob/9519e17f93de859bee728af6522d32b63cf17d76/docs/native-syscall-abi.md#native-policy-conformance)

The 54 network receipts for Core 0.10.105 cover all 222 cases on RV64 TCG, AMD64 TCG and AMD64 KVM. [Network fixture receipts](https://github.com/clavenar/core/blob/f2a1d3855e8c1db5b238a651f45444a5ef8deeae/docs/qemu-walkthroughs.md#verify-native-network-fixture-receipts)

Core 0.11.153 extends the paired network roster to 230 required cases. It includes the expanded peer scopes, exact tool selection on both MCP revisions, response limits and eighth-peer checkpoint recovery. Offline review selects the roster by the digest in the signed releases. [Expanded network qualification](https://github.com/clavenar/core/blob/f6b8b5249b0ce4f4c175e222e29f18b3733dd923/docs/qemu-walkthroughs.md#verify-native-network-fixture-receipts)

Core 0.11.160 raises the required network roster to 234 cases. Each reference QEMU profile checks resource admission and decoded reply limits on both MCP revisions. Offline review still verifies the previous 222- and 230-case rosters using the archive measurements. [Resource qualification roster](https://github.com/clavenar/core/blob/ad0177ff34c51812d822de5073f1ae1e59b18d04/tests/native_network_cases.txt)

The Core 0.11.162 Ubuntu qualification passed the Native matrix and both directions of named tool backup recovery. The signed report also confirms the exact 18-byte resource on all three network profiles, eleven Virtual restores and a Hosted schema 18 upgrade and rollback. Offline verification checked the original six signed archives, including the predecessor releases. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47452239611)

The Core 0.11.164 Ubuntu qualification extends the matrix to 235 network cases. It includes a controlled initial checkpoint flush timeout, zero network dispatch and an unknown outcome on cold recovery. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47453686420)

Core 0.11.167 qualifies 240 network cases on Ubuntu. They include resource checkpoint recovery on both MCP revisions, generation-checked replacement and a pinned external worker's RPC error. Offline paired verification checked both resource journal backups against the approved reply and measured peer policy. [Resource recovery roster](https://github.com/clavenar/core/blob/427890520edb7acb2b086a6b1613092d03b18b0d/tests/native_network_cases.txt) · [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47457308191)

Core 0.11.170 qualifies 244 network cases on Ubuntu. The paired Native tool check verifies the configured string and boolean arguments against an MCP SDK endpoint. Offline verification checks six signed archives, eleven Virtual recovery profiles and the Hosted ledger upgrade and rollback. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47459954776)

Core 0.11.179 passes the Ubuntu paired qualification against the approved 0.11.170 release. Independent verification checks 252 required network cases, all twelve goal creation layouts, six signed archives and eleven Virtual recovery profiles. The same report covers approved Native MCP tool and resource backup recovery, Hosted ledger recovery and the emulated Unleashed SD and GEM paths. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47469358860)

Core 0.11.188 passes the Ubuntu paired qualification against 0.11.179 with 254 required network cases and all ABI versions from 0.0.238 through 0.0.255. Independent verification checks both Native model checkpoint recoveries and the read-only searches of separately approved snapshots. The local fixture received one decision request from each Native architecture. [Ubuntu paired model recovery](https://github.com/clavenar/core/actions/runs/47475422147/attempts/2)

Core 0.10.105 preserves RV64 single- and double-precision floating-point state through syscalls and preemption. QEMU verifies a switch between two tasks, clearing the registers on relaunch and boot with integer extensions. Core 0.10.106 and ABI 0.0.210 publish the enabled RV64 F and D and AMD64 SSE2 capabilities through the native probe. Core 0.10.107 also passes the full 153-case policy roster on RV64 TCG, AMD64 TCG and AMD64 KVM. [Native CPU feature query](https://github.com/clavenar/core/blob/f002d18045b99bca339becf1756f150618ebaf0e/docs/native-syscall-abi.md#rv64-floating-point-state) · [Native policy verifier](https://github.com/clavenar/core/blob/8a325212346bfceec70e7c2fc32b6646e226ec15/tests/verify_native_policy.py)

An independently compiled native program can query call 0 for the running kernel's ABI version. The goal creation query on the same call reports accepted wire layouts, recognized egress policy selectors and the maximum request size. The native upgrade check verifies discovery on the candidate kernel and handles the legacy response on older packages. [Native ABI probes](https://github.com/clavenar/core/blob/9519e17f93de859bee728af6522d32b63cf17d76/docs/native-syscall-abi.md#console-and-timer-calls)

Phase 18 has a shared user-space Wasm interpreter with bounded integer, single-precision and double-precision operations on RV64, AMD64 and Hosted. It validates function bodies before execution, limits call depth and fuel, and gives each run fresh globals and linear memory. File-backed modules use a SHA-256 pin. WASI Preview 1 commands accept up to four explicit arguments and an empty environment. An approved read-only preopen exposes sealed files with independent cursors. Core 0.10.340 moves opened descriptors between occupied slots and preserves their rights, flags and positions. Captured stdout supports write, sync and datasync. Captured bytes and the command result share the reply budget and protected display policy. The paired release checks that fuel exhaustion leaves the reply allowance unspent. [WASI command profile](https://github.com/clavenar/core/blob/2f89072d/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf) · [Native Wasm audit](https://github.com/clavenar/core/blob/2f89072d/docs/native-syscall-abi.md#webassembly-launch-audit)

Core 0.10.345 and ABI 0.0.230 let Native programs query the packaged worker's import inventory. The signed 0.10.346 packages measured all 46 recognized WASI Preview 1 import names on RV64 TCG, AMD64 TCG, AMD64 KVM and Hosted Linux. The inventory describes which imports the parser can bind. Explicit grants and the bounded WASI profile govern each call's effects. Paired qualification and offline review can require particular import names from the measured inventories. [Native import query](https://github.com/clavenar/core/blob/dad0c5c0/docs/native-syscall-abi.md#console-and-timer-calls) · [Deployment verifier](https://github.com/clavenar/core/blob/2cdd4a0d/README.md#verify-one-deployment-revision)

Core 0.10.357 and ABI 0.0.231 allow 20 imports within 32 functions and 16 declared types per module. The same compiled 20-import command ran under RV64 U-Boot, AMD64 USB UEFI, Hosted Linux and Hosted KVM with the same typed result. Core 0.10.358 can validate a pinned command in the Hosted sandbox and report the import names it declares. [Measured module limits](https://github.com/clavenar/core/blob/08f06c64/docs/native-syscall-abi.md#console-and-timer-calls) · [Hosted command inspection](https://github.com/clavenar/core/blob/27e368d3/README.md#verify-the-hosted-wasm-worker)

The Core 0.10.360 Ubuntu qualification checked the exact packaged Hosted worker and its import receipts for both shipped scoring commands. Each declared `fd_read`, `fd_write` and `proc_exit`. Offline review verified all six signed release archives, ABI versions 0.0.216 through 0.0.231, eight Virtual snapshot restores and both journal retirement checks on ext4. [Ubuntu CI run](https://github.com/clavenar/core/actions/runs/47247177823)

Native and Hosted workers can require the SHA-256 of a command's sorted JSON import list before invoking its entry point. The list preserves repeated declarations. Core 0.10.366 retains the native comparison outcome in the goal audit after close. Core 0.10.367 confirmed the digest on direct QEMU, U-Boot and both AMD64 UEFI media paths. Core 0.10.368 checks that native audit in Hosted KVM before accepting the reply. A mismatched digest leaves the result unavailable for export. [Native import audit](https://github.com/clavenar/core/blob/1810fb74/docs/native-syscall-abi.md#webassembly-launch-audit) · [Hosted KVM profiles](https://github.com/clavenar/core/blob/22b87670/README.md#verify-the-hosted-kvm-goal-machine)

The Core 0.10.371 Ubuntu qualification exercised runtime import approval for both scoring commands. Offline review checked eighteen ABI revisions through 0.0.233, the exact release and predecessor archives, eight VM snapshots and both journal timeout recoveries on ext4. [Ubuntu CI run](https://github.com/clavenar/core/actions/runs/47254674693)

From Core 0.10.384, the Native Goal Machine can use a separate offline goal to inspect a pinned WASI module before execution. Hosted KVM verifies the inspection and execution audits. Core 0.10.391 checked the inspection audit before resuming execution or collecting a queued reply on all eight local Virtual profiles. Core 0.10.392 verified the same requirement across eight locally executed trials in two signed shards. [Paired WASI qualification](https://github.com/clavenar/core/blob/aa0002d0/README.md#verify-one-deployment-revision) · [Required inspection in signed trials](https://github.com/clavenar/core/blob/8455b5da/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

The Core 0.10.394 Ubuntu qualification required separate import inspections for both scoring commands and confirmed the inspection audits on all eight Virtual restores. Offline review checked the exact 0.10.394 and 0.10.371 archives, nineteen requested ABI versions through 0.0.234, and both journal timeout recovery paths on ext4. [Ubuntu CI run](https://github.com/clavenar/core/actions/runs/47264366417)

The Core 0.11.12 Ubuntu qualification ran the quantized SIMD classifier with 256-bit RVV on the direct and U-Boot RV64 profiles. Offline review verified the exact signed releases, eight Virtual restores and matching CPU measurements before and after each RV64 restore. A fresh launch can inherit the approved vector width from the signed report. [RVV qualification](https://github.com/clavenar/core/actions/runs/47307087229)

Core 0.11.19 supports the 236 fixed-width WebAssembly SIMD instructions within the interpreter's existing memory and fuel limits. The quantized dot product and the floating-point model can use SSE2 on AMD64 and RVV at 128 or 256 bits on RV64. The standard floating-point SIMD command uses the same ordered reduction as the packaged model. Signed local runs matched the reference scores on Native and Hosted. [Portable scoring models](https://github.com/clavenar/core/blob/e6fca606/docs/qemu-walkthroughs.md#run-a-quantized-linear-model)

The emulated HiFive Unleashed boots the signed RV64 image from SD through SPL, the OpenSBI and U-Boot FIT, and Extlinux. The kernel checks both GPTs and can expose a sealed card input to a portable command. The Core 0.11.47 Ubuntu qualification measured QEMU's single-threaded TCG setting for the five-hart guest. Offline verification checked all six signed release archives, eight Virtual restores and a fresh SD launch that returned the qualified classifier result. [HiFive Unleashed SD launch](https://github.com/clavenar/core/blob/5a5151bf/README.md#assemble-a-hifive-unleashed-sd-image) · [Ubuntu qualification](https://github.com/clavenar/core/actions/runs/47335119692)

Core 0.11.58 supports reviewed RamFS publications on writable SD journals. Managed launches check the private image against the signed media, retain the committed tree for owner approval and can use it to seed a successor from the same bundle. A read-only handoff measures the private GPT layout and checks the recovered journal through the durable status command. Local QEMU checks recovered the last confirmed generation after an interrupted slot write and inspected an approved SD publication through AMD64 VirtIO under KVM. Physical board validation remains open. [SD persistence](https://github.com/clavenar/core/blob/5a5151bf/ROADMAP.md#persistence-release-qualification)

Core 0.11.65 extends native networking to the emulated Unleashed's Cadence GEM controller. The trusted network service uses the same frame interface as on VirtIO. A signed SD image can enable GEM and authorize the managed QEMU boot inputs for TLS. Local checks used an isolated Linux TAP link, authenticated the HTTPS peer and completed MCP tool discovery and invocation. The guest consumes the one-use entropy and clock record before accepting the authenticated connection. [GEM and SD launch](https://github.com/clavenar/core/blob/bc64d758/README.md#assemble-a-hifive-unleashed-sd-image)

The Core 0.11.66 Ubuntu paired release verified a committed SD publication and a cold read-only recovery. It also checked authenticated native MCP over GEM on Linux TAP. Offline review matched the exact SD journal, the two publication and recovery records, and the measured network receipt alongside the six signed release archives and eight Virtual snapshots. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47349922399)

Core 0.11.71 can package an approved WASI command with a read-only `newc` archive containing up to four files. The archive has a separate approval from the module and uses the existing 4 KiB input allowance. The command can enumerate the directory and open independent file descriptors. Signed local packages returned identical bytes on Hosted Linux, both native targets, Hosted KVM and the Unleashed SD boot path. Virtual recovery in Core 0.11.72 confirmed the same archive measurements and typed reply after restoring a suspended command or collecting an already queued result. [WASI file archives and Virtual recovery](https://github.com/clavenar/core/blob/33eeb6cb/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

The Core 0.11.112 Ubuntu qualification verified ABI versions 0.0.236 through 0.0.238 and eleven Virtual recovery profiles. Each recovered the approved WASI file command's typed reply and import inspection. AMD64 QEMU microVM and Firecracker retained the approved read-only journal. The paired run also verified Hosted Firecracker execution and cold checkpoint handoffs between Firecracker and QEMU KVM. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47391906262)

Core 0.11.119 exposes nested paths in sealed WASI archives through scoped read-only directories. The integer inference sample accepts separate model and feature paths. Core 0.11.122 stores signed 8-bit hidden weights in a 316-byte model file and widens them inside the shared interpreter. Local signed packages returned the same scores for two input vectors with both weight encodings across the Native and Hosted runtimes. [Run a quantized model](https://github.com/clavenar/core/blob/c2874936/docs/qemu-walkthroughs.md#run-a-quantized-linear-model)

The Core 0.11.123 Ubuntu qualification recovered the packaged compact classifier on eleven Virtual profiles. Offline review verified both sets of signed release archives, the restored classifier result and imported functions, and the separate WASI file command on Firecracker and the emulated SD boot. [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47405194297)

Core 0.11.129 and ABI 0.0.241 admit 16 KiB file-backed modules and 8 KiB of sealed input. The interpreter borrows passive data from the admitted module and charges fuel when the program copies bytes into live memory. Signed local runs read the same lookup entry beyond offset 16,000 across RV64, AMD64, Hosted Linux and Firecracker. [Portable module approval](https://github.com/clavenar/core/blob/2f89072d/README.md#build-a-distributable-rv64-elf) · [Native Wasm limits](https://github.com/clavenar/core/blob/2f89072d/docs/native-syscall-abi.md#console-and-timer-calls)

The Core 0.11.142 Ubuntu qualification ran the compact classifier on five selected rows from a sealed feature file. Direct and firmware boots, Hosted Linux, Hosted Goal Machines and Firecracker produced the same 64-byte reply. Offline review checked that reply on eleven Virtual restores and confirmed 128 successive goals on each of RV64 TCG, AMD64 TCG and AMD64 KVM. The signed report includes emulated Unleashed SD publication, cold recovery and native MCP over GEM. [Paired Ubuntu deployment](https://github.com/clavenar/core/actions/runs/47428415014/attempts/2)

The packaged classifier demonstrates local inference in QEMU and Linux. QEMU block statistics capture device work for reviewed publications and protected checkpoints. The sample compact commit writes 2 KiB and the extended commit writes 4 KiB. Read-only replay preserves the journal bytes. The paired verifier can also hold a checkpoint flush past the guest deadline, check the last confirmed state while the guest remains live, then release the flush and match the attempted receipt on a read-only reboot. Physical device overhead remains unmeasured. [Virtual device measurements](https://github.com/clavenar/core/blob/2bac515f/README.md#verify-one-deployment-revision) · [Hosted Wasm verification](https://github.com/clavenar/core/blob/64a288d3/README.md#verify-the-hosted-wasm-worker)

Core 0.10.22 adds Wasm 64-bit integer intermediates and sealed stdin seeking, positioned reads and file status. The same fixtures pass on RV64, AMD64 and Hosted. File status reports the sealed type and byte count, with zero timestamps and filesystem identifiers. [WASI descriptor contract](https://github.com/clavenar/core/blob/bd0a8021f68c152111af961e445dffbc3adee140/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

Through Core 0.10.18 the RV64 kernel reads its RAM bounds, reservations, console, PLIC context, VirtIO MMIO and clock from the firmware device tree. It translates one level of bus addresses and limits fixed device and timer defaults to QEMU `virt`. QEMU fixtures check alternative descriptions. [RV64 boot requirements](https://github.com/clavenar/core/blob/d51fa796548d84bcbc6f4e7d903ef73a0ceb0d1d/README.md#build-and-run-the-rv64-kernel)

Core 0.10.34 runs the same sealed classifier bundle on the reference QEMU `virt` machine and the emulated SiFive HiFive Unleashed. The SiFive guest boots on supervisor hart 1 with its firmware-selected UART and PLIC context. Offline trials record board identity and guest and host CPU usage. Both emulated platforms return the same score and an independent reviewer can check each trial against its saved machine record. Physical board qualification remains open. [RV64 board trials](https://github.com/clavenar/core/blob/8071a09bb18156ef0dd4fa2ed004428ab4d45202/docs/qemu-walkthroughs.md#compare-standalone-rank-trials-across-native-machines)

Core 0.10.41 translates RV64 MMIO windows across nested firmware buses and skips disabled subtrees. Core 0.10.54 verifies the Extlinux boot volume contents, pins the U-Boot ELF and runs an offline classifier from the media. QEMU exercises both direct ELF boot and U-Boot handoff with the portable initramfs. Physical board qualification is pending. [RV64 firmware and U-Boot walkthrough](https://github.com/clavenar/core/blob/170f3b6706f231eccdde44c918893b57b8aa35e7/README.md#boot-the-rv64-u-boot-volume)

Core 0.10.48 raises the portable module limit with ABI 0.0.207. The signed RV64, AMD64 and Hosted deployment checks compare the portable results and exercise native checkpoint and tree recovery. Core 0.10.45 generates Hosted profiles for pinned WASI commands with an explicit argument vector and optional sealed input. [Paired deployment verifier](https://github.com/clavenar/core/blob/2c12309d6620cea327a3e84882e956ce98320a6b/tests/verify_deployment_release.py) · [Hosted Wasm command profiles](https://github.com/clavenar/core/blob/8cb8761946d7e42c9e500951d5db5d1a95b367a0/README.md#run-the-packaged-wasm-classifier)

Core 0.10.65 can launch a caller-pinned WASI command with sealed stdin from a stock signed bundle. The launcher checks the released worker ELF and assembles a private initramfs for one offline lease. The machine record measures the initramfs and accounts for the command and input reads. Core 0.10.66 also exports the verified status and stdout as bytes. Core 0.10.67 uses the same reply format in a Hosted KVM profile for a packaged command. The delegated Hosted test recovers that goal's result and audit after the daemon restarts. [Native command bundles and leases](https://github.com/clavenar/core/blob/f7b5a8cfb54aec226f14864ee74e917222b9e667/README.md#build-a-distributable-rv64-elf) · [Hosted Goal Machine profiles](https://github.com/clavenar/core/blob/c2554e26b15757759a1abf397446a37d6050c6d9/README.md#run-a-packaged-amd64-goal-machine)

Core 0.10.76 compares the same caller-pinned WASI command in RV64 TCG, AMD64 KVM, Hosted Linux and Hosted KVM. Independently rebuilt signed releases run the command with the approved module, arguments and optional sealed input. The verifier compares the exact 32-bit status and stdout. Core 0.10.79 and ABI 0.0.208 raise sealed stdin to 256 bytes. Qualification reads the last four bytes of that input with `fd_pread` in all four environments. [Four-environment deployment verifier](https://github.com/clavenar/core/blob/d8c29813af1b9b87fe32e9e7dfe43fe883e968ce/tests/verify_deployment_release.py) · [Sealed Hosted input](https://github.com/clavenar/core/blob/ffe203cc366ed7415484f4e2f2e5dbab197de78f/README.md#run-the-packaged-wasm-classifier)

Core 0.10.80 preserves exact UTF-8 argument bytes across these environments, including quotes and a trailing newline. Core 0.10.81 lets a Wasm command inspect, copy and clear nullable function references in its private table. All four environments confirm the result of dispatch through a copied reference. [Exact arguments in native guests](https://github.com/clavenar/core/blob/92f9574eafcf06732e9baec250a8616f946fdaf3/README.md#build-a-distributable-rv64-elf) · [Wasm table walkthrough](https://github.com/clavenar/core/blob/f5b9c60dc1d5ef6c971bfce2d4f330f278f4e6ca/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

Core 0.10.88 and ABI 0.0.209 raise the file-backed module limit to 2 KiB. Signed release checks run the same module at that limit, exercise native journal recovery and reject larger files before launch. Core 0.10.90 supports four logical memory pages with 1 KiB of materialized storage. All four environments run a Rust-compiled command that places its stack beyond the first page. Core 0.10.92 also runs the same mixed-width typed loop in those environments. [Portable module and memory limits](https://github.com/clavenar/core/blob/3ef9af5333ed98cb53b64e6369a25946c360067d/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

Core 0.10.96 runs a 64-term quantized linear model over sealed WASI stdin. The command consumes the same approved weights and features in native RV64, native AMD64, Hosted Linux and Hosted KVM, with identical status and score bytes. Core 0.10.99 also verifies the packaged command through RV64 U-Boot and AMD64 UEFI boot. The boot receipts retain the media and firmware measurements. [Quantized model walkthrough](https://github.com/clavenar/core/blob/0b230aa41d5c0eabe491508213def48fbba63dd5/docs/qemu-walkthroughs.md#run-a-quantized-linear-model) · [Firmware command qualification](https://github.com/clavenar/core/blob/83d3d2f2c0de8ca86fede43c34a82ea8dbed6ea0/tests/verify_deployment_release.py)

Core 0.10.113 runs a single-precision linear model through the direct and firmware boot paths and both Hosted modes. Core 0.10.114 raises the sealed input limit to 512 bytes. Core 0.10.115 preserves the 1,024-unit fuel default and admits explicit allowances up to 2,047 on compatible bundles. Core 0.10.116 runs a 64-term floating-point model with the extended allowance. The same command also accepts 32 terms within the default allowance. The packaged SDK probe in Core 0.10.117 queries the module, input and fuel limits from the running kernel. [Linear model walkthrough](https://github.com/clavenar/core/blob/38c7e9d228b1507037d2722b1f871fdb261bf690/docs/qemu-walkthroughs.md#run-a-quantized-linear-model) · [Native Wasm limits](https://github.com/clavenar/core/blob/fe333bfb66518f400438da2df87dec4cf3adf01d/docs/native-syscall-abi.md#console-and-timer-calls)

Through Core 0.10.122, the interpreter adds double-precision arithmetic, integer conversions, rounding, square roots and conversion between floating-point widths. A supported CPU is required for hardware arithmetic. Integer-based rounding and conversion also pass on RV64 with the D extension disabled. The paired verifier checks exact reply bytes from compiled WASI commands on RV64, AMD64 and both Hosted modes. [Portable numeric profile](https://github.com/clavenar/core/blob/67372756938cccaff758bfcedeb212f6eb3e9c19/README.md#build-a-distributable-rv64-elf)

For the Phase 12 read-denial reflex, `echo` uses the configured denial threshold as its sample limit, up to 16. QEMU drives 32 out-of-scope reads at threshold 16 and verifies zero bytes delivered, one alert for the first denial, 31 suppressed events and four retained audit rows with 28 overwritten. Disarming below threshold leaves read enforcement and audit recording active. A fresh watch in the same boot reports only its own denials. If the watch is below threshold when the last goal member stops, the kernel cancels the watch. The shell can collect its status and reuse the slot. QEMU also verifies that the final read can meet the threshold and that the sent alert can be collected once after goal close. [Read-denial watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-a-read-scope-denial)

The same bounded monitor can watch RamFS read-budget denials. It counts reads rejected by the goal or helper allowance and reports the first matching child, request size and limiting allowance. QEMU exercises two goal-budget denials at threshold two with zero bytes delivered, a helper denial after a successful read, and selection between the two triggers. [Read-budget watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-a-read-budget-denial)

The goal owner can attach one file-grant revocation to a budget watch. `echo` waits for authenticated denials and sends the first denial with its authorized action at threshold. The kernel validates both, consumes the grant and revokes file access in the same trap that queues the alert. QEMU resumes the agent before collecting that alert and verifies zero bytes delivered. The alert-only and disarm cases verify the full 18-byte read. The kernel retains the four most recent applied actions per open goal. The audit identifies the monitor and first denial, counts closed descriptors and reports whether the action discarded a staged rename. The owner can read the same row before and after collecting the alert. [File revocation reflex](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#revoke-file-access-on-a-read-budget-denial)

A budget watch armed with `--revoke-file --dry-run` predicts revocation. When the kernel accepts the alert, it counts the issued descriptors the action would close and checks whether it would discard a staged rename. The owner collects that saved result with the alert. QEMU verifies that the preview includes a suspended agent's descriptor, the agent reads all 18 bytes and the reflex audit stays empty. The replacement monitor retains dry-run mode. [Revocation dry run](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#preview-file-revocation-for-a-read-budget-denial)

QEMU faults the read-budget monitor before and after the alert send. A fault before the send leaves the file grant usable and the reflex audit empty. After an accepted send, the shell can collect the alert and trap cause once, and the audit retains the one applied action. Both cases allow a fresh monitor after collection. [Monitor fault check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#collect-a-reflex-alert-after-a-monitor-fault)

The owner may opt into one monitor replacement on collection of a fault before the alert send. The kernel retains the first denial, the count and the original rule for the same goal. The replacement samples the retained count and can apply the action once. Disarm, cancellation, expiry and goal closure clear a pending retry. QEMU checks recovery, exhaustion on a second fault and collection of the original alert after a post-send fault. [Read watch restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-a-faulted-read-denial-watch)

The watch request is a fixed-size rule carrying the event selector, threshold and authorized action. The kernel counts matching denials and `echo` evaluates the rule from its authenticated sample. A replacement receives the same rule. QEMU exercises one goal-budget denial and one helper-budget denial in the same goal. Each specific selector reports its matching child and the audit records both decisions. [Budget selector](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#select-a-read-budget-limit-for-a-watch)

The owner can use `goal observe --status` to read the current rule, matching denial count and state. QEMU checks progress to the threshold and inspects an accepted alert after goal close. Status queries leave a queued alert or a pending retry available for collection. [Watch status walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-a-read-denial-watch)

A read-denial watch can expire independently of its goal. The deadline starts at arm and applies to any pending retry and its replacement. The kernel retires the watch's authority at expiry and preserves alerts accepted before the deadline. QEMU verifies that a late helper denial leaves the reflex audit empty and the agent reads all 18 bytes. An expired retry retains its original fault report. [Watch timeout walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#expire-a-read-denial-watch)

The shell replays read-budget and read-scope rules against exact denial totals from the open goal's audit snapshot. It reports the first retained match when available. QEMU checks both allowance types, the combined budget rule and scope denials in a mixed audit. The scope and goal-budget bursts each report 32 matches at threshold five after 28 rows roll over. The helper rule reports zero in the goal-budget burst. A goal without a read scope has zero scope matches, including after budget audit rollover. [Read-budget replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-read-budget-rule) · [Read-scope replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-read-scope-rule)

The bounded denial watch also accepts a reply-budget trigger. It counts rejected charges from validated IPC sends and stdout writes and sends one notification for the first matching denial. QEMU verifies that a successful 10-byte reply leaves the watch count at zero. Two refusals then yield one alert with `suppressed=1` and a goal balance of `spent=10`. The shell collects it after goal close. The tests also check a rejected stdout charge and one replacement after a pre-send fault. [Reply-budget watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-a-reply-budget-denial)

Reply-budget replay uses the denial total from the open goal's audit snapshot for IPC replies and stdout writes. QEMU records one accepted 10-byte reply and two refusals. Replay identifies the first retained denial, reports `would-trigger` at threshold two and `below-threshold` at three, and leaves the queued live alert available for collection. The rollover fixture reports five matches, `would-trigger` at threshold five and `below-threshold` at six. The mixed rollover run counts five denials with a successful reply among the overwritten rows. A fresh goal starts at zero. [Reply-budget replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-reply-budget-rule)

The guest-only egress watch counts the policy decisions in the egress audit. The first matching operation and authenticated caller stay in the alert, including shell attribution for a denied checkpoint launch. QEMU verifies one alert across a denied host checkpoint launch and an agent's denied host-tool request, with zero broker requests and a byte-for-byte identical checkpoint image. The UART and native HTTPS fixtures match the watch alerts to their respective audit entries. [Egress denial watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-an-egress-denial)

Unfiltered egress replay evaluates a threshold against the open goal's total denials from the audit snapshot. QEMU records seven denials and overwrites three rows. It verifies `would-trigger` at threshold seven, `below-threshold` at eight and the first retained operation and caller. A separate run collects one queued live alert after replay. [Egress denial replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-an-egress-denial-rule)

An egress rule can select one operation. QEMU verifies that a denied host checkpoint leaves a host-tool watch pending at zero and the denied host-tool call produces an alert identifying the agent. The kernel keeps a total per operation for the open goal and returns the selected total in the same audit snapshot as the retained rows. After three rows roll over, QEMU verifies `below-threshold` for the single host-tool denial at threshold two and `would-trigger` for six blocked checkpoint launches at threshold six. A fresh goal starts at zero. [Egress watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-an-egress-denial) · [Egress replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-an-egress-denial-rule)

After a successful `goal close`, the boot shell can use `--last-closed` to replay denial rules for the most recently closed goal. `goal audit --last-closed` shows saved delegation decisions by default and accepts the same view flags as `goal audit` for the open goal. The snapshot preserves retained rows, overwritten counts and exact denial totals. QEMU checks 32 matches and 28 overwritten rows before and after closing a read-budget goal. It also checks replay while another goal is open, a busy close that leaves the snapshot available and replacement after the next successful close. QEMU reads the same applied revocation row before close, after close and while a fresh goal is open. The saved reflex audit is empty after dry-run and alert-only watches. [Replay after closing](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-denials-after-closing-a-goal) · [File revocation](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#revoke-file-access-on-a-read-budget-denial)

`goal budget --last-closed` prints the original handle and the final reply and HTTPS traffic balances and both CPU and RamFS read balances from the same snapshot. QEMU compares the saved balances with the final open view, checks that a busy close preserves the previous snapshot and verifies replacement on a later successful close. The TLS fixture also matches the saved transmit balance to the bytes captured on the link. [Inspect the budget of a closed goal](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-the-budget-of-a-closed-goal)

A five-attempt delegation case checks the same four rows and one overwritten decision in the open and saved audits. The retained rows include an accepted helper, file and budget denials, and the original agent launch on an agent-requested denial. [Inspect delegations](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-delegation-and-reply-decisions) · [Identify the caller](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#identify-who-requested-a-delegation)

A pending rename discarded by close adds one publication row per staged change. QEMU checks the saved reviewer from a successful commit, separate outcomes for close and expiry, and preservation of the source file after either discard. The saved staging audit retains the authenticated caller and keeps the requested name hidden for guest-only denials. [Trace a rename](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#trace-a-rename-commit-to-its-reviewer) · [Discard at close](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-a-rename-discarded-at-close)

At kernel 0.4.174 the same portable model bytes run inside both native guests. A small perceptron scores two token counts, under a fixed instruction allowance and an explicit four-byte reply grant. Receipts record measured guest CPU time and module reads. Private inference withholds the score and its fingerprint. The paired-release gate transfers reviewed file trees and protected built-in search checkpoints between the two native architectures. Independent native programs retain their original executable identity on recovery. Physical device overhead and larger local models remain unmeasured. [Native inference](https://github.com/clavenar/core/blob/f77207a3cdc1da2eb3425be7854571997e078876/docs/qemu-walkthroughs.md#run-inference-entirely-inside-a-native-guest) · [Paired release verification](https://github.com/clavenar/core/blob/f77207a3cdc1da2eb3425be7854571997e078876/tests/verify_native_pair.py)

At kernel 0.4.199 an owner can retain a protected local search checkpoint in a private host directory. Another standalone VM can inspect a measured copy read-only. Resuming or cancelling takes one durable claim before boot. Successful recovery confirms generation two and removes the consumer's private working disk. The producer's disk holds protected guest bytes and stays within the host operator's trust boundary. Revoking the retained checkpoint removes it. Physical-board qualification and larger-model evaluation remain open. [Managed checkpoint walkthrough](https://github.com/clavenar/core/blob/5dcc9a4deaa4ce4633e67acb15fe023e2efdb963/docs/qemu-walkthroughs.md#hand-a-paused-search-to-another-native-machine)

Kernel and launcher 0.6.25 extend the Virtual V0.6 storage gate. The owner can retain a full committed RamFS tree, inspect its paths and byte hashes, and approve its exact image digest. A standalone VM on either architecture can recover that digest read-only or publish a reviewed successor in a private copy. The supervisor checks unrelated contents and the prior journal generation before retaining the successor. A verified backup can be restored after revocation of the producer and enters a fresh owner review. The paired release check runs both transfer directions. [Tree recovery](https://github.com/clavenar/core/blob/00b487687d7729907abd2ea84a982448721c535e/docs/qemu-walkthroughs.md#back-up-and-recover-an-approved-native-tree) · [Paired release verification](https://github.com/clavenar/core/blob/00b487687d7729907abd2ea84a982448721c535e/tests/verify_native_pair.py)

The extended RamFS journal retains eight files in the same four-directory model. An owner can upgrade an approved legacy tree, create a reviewed successor, or make a fresh copy that carries only the current generation. Each new image receives a distinct owner decision and transfer digest. Both native emulators recover these results in either direction. [Extended journal and history review](https://github.com/clavenar/core/blob/430e02cb87409ccdd87c223c7b34a44425a82816/docs/qemu-walkthroughs.md#use-the-eight-file-native-journal)

The native service allows up to three supervised recoveries per boot. After the first recovery, each new attempt requires a two-second ready interval. The packaged TAP check exercises a bounded call to the measured peer and verifies the recovered checkpoint on an offline guest. Interrupted attempts stay unconfirmed. [Restart budget](https://github.com/clavenar/core/blob/5d618ad7d8e75037e0596d004c826bc9529d445e/docs/qemu-walkthroughs.md#verify-the-native-network-restart-budget) · [Native MCP and offline recovery](https://github.com/clavenar/core/blob/5d618ad7d8e75037e0596d004c826bc9529d445e/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

A native checkpoint can retain an authenticated tool failure or a reply-allowance failure with its peer policy and traffic. Backups bind the original terminal record and journal bytes. An offline inspector can recover this evidence after revocation of the producer while disconnected from the peer. The same acceptance measures one tool invocation per producing VM. [Native MCP checkpoint backup and inspection](https://github.com/clavenar/core/blob/20cbf3b9a4f61876fca369916a7eb20e0cbb1aa6/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call)

### 23.2 Native OS release milestones

These are proposed software release gates. Each release carries forward earlier required phases and their regression checks. Native v0.1 can ship with conventional userland. Native v0.5 requires bounded reflexes in user space. Adding a privileged reflex engine requires verifier and helper safety evidence, bounded aggregate event cost and a measured reason to move that work into the kernel. Virtual milestones have their own gates.

| Release | Phases introduced | Milestone | Required deliverable and release gate |
|---|---|---|---|
| Internal prototype | 0 | Bootable kernel | Reproducible RV64/QEMU build and boot, UART, hierarchical RamFS, syscall and shell smoke tests. Not safe for untrusted programs. |
| v0.1 | 1–3 | Clavenar OS — Foundation | Bootable RV64 OS with physical memory allocation, Sv39, safe user copying, timer scheduling, ELF loading, isolated processes, filesystem and shell. Demonstrate independently compiled user programs running and exiting. |
| v0.2 | 4–5 | Clavenar OS — Secure Core | Per-process capability tables, confined file access, typed IPC, pipes, bounded queues and events. Demonstrate denied unauthorized access, rights attenuation and authenticated IPC. |
| v0.3 | 6–8 | Clavenar OS — Agent Core | Demonstrate a goal with ordinary child processes, scoped effects, cancellation, hierarchical budgets, supervision, pinned agent definitions, a tool registry, deterministic mock inference and attributed audit records. Begin AMD64 boot and HAL work in parallel. |
| v0.4 | 9–10 | Clavenar OS — Agentic MVP | Pass Section 24 with a restricted host inference bridge, local and remote MCP, private RamFS transactions, independent contract checks and operation-bound approvals. The host journals real external requests and spending. Durable guest recovery belongs to v0.6. |
| v0.5 | 11–12 | Clavenar OS — Reflex | Extended audit and controlled replay, plus a bounded user-space reflex that responds without inference. Demonstrate revocation and event-storm controls. A kernel backend is conditional on the additional evidence above. AMD64/KVM Goal Machines target the independent Virtual V0.5 gate. |
| v0.6 | 13–14 | Clavenar OS — Persistence | VirtIO block storage, durable transactions, logical agent checkpoints, restartable services and tested crash recovery. Do not blindly repeat external side effects after recovery. |
| v0.7 | 15 | Clavenar OS — Standalone | Native VirtIO-net, IP/TCP, DNS, HTTP/TLS and authorized remote MCP without a QEMU host protocol bridge. Real model inference may still use an external provider. This is standalone networking on supported platforms, not a claim of local LLM inference or broad physical hardware support. |
| v0.8–v0.x | 16–19, prioritized as justified | Hardening and expansion | Stronger information-flow controls, assurance across RV64 and AMD64, portable Wasm/WASI tools, selected real hardware and other research work. Scope and order depend on evidence and demand. |
| v1.0 | After production release criteria are met | Clavenar OS — Production | Documented and stable supported ABI, defined platform matrix, security review, reproducible release artifacts, reliability and recovery tests, operational documentation and a vulnerability response process. Production readiness is evidence-based; completion of every optional hardware experiment is not required. |

**Delivery priorities:** v0.1 is the first conventional OS release; v0.3 is the first agent-native core; v0.4 is the first major public agentic demonstration; v0.5 demonstrates the distinctive Agentic Reflex Architecture and is the target window for the first KVM-accelerated Goal Machine; v0.7 adds the option of native networking without a host protocol bridge. Virtual deployments may intentionally remain no-NIC indefinitely. Later releases extend assurance, compatibility and deployment support.

Each release should include a tagged source revision, a documented build/run procedure, a bootable image or ELF for the supported QEMU target, automated acceptance-test results, an ABI compatibility statement, release notes and known limitations. A hosted runtime release is not a substitute for these native artifacts. Early versions are research prototypes, not production security products.

Phase 19 compares bounded trials across independent VMs. The 0.9.399 file plan pins the input archive, module, release, kernel and initrd. Two shards run the same input twice on RV64 TCG, AMD64 TCG and AMD64 KVM. The coordinator compares all six results in an offline merge. The merged report summarizes guest CPU, lease duration and cgroup usage. A fresh approval of the same archive can resume confirmed trials with their original receipts. [Approved file experiment](https://github.com/clavenar/core/blob/9519e17f93de859bee728af6522d32b63cf17d76/docs/qemu-walkthroughs.md#measure-an-approved-file-across-native-machines)

Core 0.11.42 ran the same packaged classifier through the full HiFive Unleashed SD chain and through VirtIO U-Boot. Two executor identities on one Linux host confirmed four matching scores in signed shards. Each SD trial also attested to four Ethernet DMA loopback frames totaling 2,213 bytes. Offline review matched the guest observations of 598 and 599 microseconds to the retained machine records. [Signed WASI experiments](https://github.com/clavenar/core/blob/bcbc8967/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

Core 0.11.73 binds the format of a preopened WASI archive to the signed experiment plan. Local runs across two executor identities covered prepackaged commands, independently supplied archives and result agreement. Merge and offline review checked the exact archive measurement and input format in each retained execution receipt. [Signed WASI archive experiments](https://github.com/clavenar/core/blob/94e3456c/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

Core 0.11.113 lets a signed plan pin the compressed native release and publisher from a paired deployment report. Core 0.11.114 also lets it pin a distinct Linux boot for each executor. The Debian development host and its Ubuntu test VM ran the same signed Core 0.11.66 AMD64 archive under KVM. Offline review matched both sealed WASI replies, the common archive digest and the distinct boot and QEMU measurements. [Transfer and verify measured shards](https://github.com/clavenar/core/blob/9c425e96/docs/qemu-walkthroughs.md#transfer-measured-shard-results)

Core 0.11.121 ran RV64 TCG and AMD64 KVM on separate GitHub-hosted Ubuntu runners using the original signed Core 0.11.112 archives. Each runner generated its own signing key. An offline review reconstructed the same merged report from both packages and matched the measured boots, releases, import inspections and exact typed reply. [Distributed native verification](https://github.com/clavenar/core/actions/runs/47402036369)

Core 0.11.131 adds signed plans that assign consecutive classifier windows and pin each reply digest. Core 0.11.134 also accepts a plan that assigns each window to multiple distinct executors. The offline merge compares their verified reply bytes and reconstructs the scores in row order. [Distributed classifier windows](https://github.com/clavenar/core/blob/f14ec831/docs/qemu-walkthroughs.md#transfer-measured-shard-results)

The distributed verification ran all three windows on separate RV64 TCG and AMD64 KVM runners using the original signed Core 0.11.132 archives. The reviewer verified six signed trials and matched their reconstructed 148-byte result against an independent calculation over twelve rows. [Distributed feature agreement](https://github.com/clavenar/core/actions/runs/47424875992)

Core 0.10.7 supports version 5 plans that assign trials to named executors and require signed packages containing each report and its exact machine records. The coordinator verifies the plan's Ed25519 pins and reconstructs the results against its own approval of the input archive. Core 0.10.299 allows each executor to pin its QEMU executable. Core 0.10.300 also allows executor-specific firmware pins. Debian and an Ubuntu VM ran the same packaged WASI command using the same optical and USB release image under AMD64 KVM. Offline review reconstructed the eight trials from signed shards and matched the reply while retaining timing ranges by emulator and firmware. [Transfer and verify measured shards](https://github.com/clavenar/core/blob/a1a0a08e/docs/qemu-walkthroughs.md#transfer-measured-shard-results)

Core 0.10.31 verifies independently rebuilt native and Hosted packages against approved Ed25519 publisher keys and records them with the common revision and ABI. The signed deployment exercises the portable workload, Hosted installation and KVM execution, and cross-architecture journal recovery. A version 3 Hosted KVM profile binds the native publisher to the execution policy and checks the publisher in the machine record before accepting its output. [Paired signed deployment](https://github.com/clavenar/core/blob/9d4f0fbd7f941f545e4660a445e93721314425dc/README.md#verify-one-deployment-revision)

Core 0.10.103 packages an independently rebuilt ABI probe linked against each native release's SDK. The deployment verifier boots the measured probe on the matching kernel and checks its ABI version and advertised goal creation layouts. Signed bundles passed the probe on RV64 TCG, AMD64 TCG and AMD64 KVM. [Packaged ABI acceptance](https://github.com/clavenar/core/blob/b0e27ad61a46a0fb6f063d4fa2216e7ce6e136cb/tests/verify_deployment_release.py)

Core 0.10.104 runs the previous release's exact SDK probe during an upgrade within the same architecture and ABI. Core 0.10.108 ships one reproducible source SDK with both native bundles. Rebuilding the packaged probe from the extracted SDK reproduces its exact bytes. An example built offline from the SDK reads the same approved file under a native capability on both architectures. [SDK and upgrade checks](https://github.com/clavenar/core/blob/510072447cf30c4fcfdcc367f672fed8d2fd3fa1/README.md#build-a-distributable-rv64-elf)

Core 0.10.138 publishes its earlier supported ABI versions in the signed native and Hosted manifests. The measured native probes confirmed support for 0.0.215 and 0.0.216 on the 0.0.217 kernel. The exact file reader from the 0.0.216 SDK retained its 18-byte read and reply charges after both same-architecture upgrades. [Native ABI compatibility query](https://github.com/clavenar/core/blob/38578e743bf62eaee76469d4a7d488ab686ed331/docs/native-syscall-abi.md#console-and-timer-calls)

Core 0.10.144 runs 4 KiB portable modules and publishes ABI 0.0.218 with support for 0.0.215 through 0.0.217. The previous release's SDK reader, stager and reviewer run on both native targets after the upgrade. By Core 0.10.148 the interpreter accepts up to 512 decoded instructions and 2 MiB of logical memory backed by up to 2 KiB of live chunks. Commands exercised the last logical memory page and branch targets beyond instruction 255 on both native targets and both Hosted modes. [Portable interpreter limits](https://github.com/clavenar/core/blob/7a41935e5bd4b76ce6620267ac827ffd553017fe/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

Core 0.10.154 exposes the Wasm instruction and memory limits through the existing native probe syscall. The upgrade retains the 0.0.218 SDK reader and publication programs with ABI 0.0.219. Core 0.10.155 records the limits reported by the running kernel on RV64 TCG, AMD64 TCG and AMD64 KVM. [Native Wasm limits query](https://github.com/clavenar/core/blob/cf041ac9e3875579cbc5204405b6cf8d589a0f39/docs/native-syscall-abi.md#console-and-timer-calls)

Core 0.10.182 accepts 1 KiB of sealed WASI stdin. Core 0.10.185 raises the live Wasm working set to 4 KiB within the existing 2 MiB logical address space. Native and Hosted execute the same command with 128 live chunks. Native checks confirm that a write requiring a 129th chunk traps. [Portable interpreter limits](https://github.com/clavenar/core/blob/b003dafee45d646257e59034e39f16ac04ec485d/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

The 0.10.175 verifier ran four earlier SDKs on the 0.10.161 release. The original 0.0.215 reader requires an exact ABI version and exits before reading. The 0.0.216–0.0.218 readers each use 18 read bytes and 18 reply bytes on all three QEMU profiles. The 0.0.217 and 0.0.218 publication programs pass on those profiles. Offline review independently checks the signed results and downloaded release and SDK archives. [Retained native SDK qualification](https://github.com/clavenar/core/blob/01513e5fb1ae00c43557a36e0fff7cf327d663c5/ROADMAP.md#core-010161-paired-qualification)

Core 0.10.56 can pin the QEMU executable in each distributed trial. A coordinator signs the exact plan before worker admission. Each worker verifies and copies its approved emulator. The signed shard packages retain the confirmed digest. The local exercise covered six trials across RV64 TCG, AMD64 TCG and AMD64 KVM. [Signed deployment trials](https://github.com/clavenar/core/blob/a7a7e145816c6800e978c84df40325eaf72b47ed/tests/verify_amd64_media.py)

Core 0.10.77 allows the signed plan to specify a WASI command and approve its exact result. Core 0.10.78 also supports separately supplied pinned modules and stdin. The worker checks the derived boot archive before launch and signs the result and resource measurements. Six trials across two executor identities on one Linux host exercise RV64 TCG, AMD64 TCG and AMD64 KVM. The coordinator reconstructs the approved report offline. [Signed WASI trial plans](https://github.com/clavenar/core/blob/2717395485654e637cb27fe5329ea859dc5f4641/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

Core 0.10.85 lets a downstream worker reconstruct sealed stdin from an approved signed producer plan and its merged report before it boots. Core 0.10.86 can establish an unknown result by matching each signed status and stdout. Local acceptance runs six trials across two executor identities and rejects a divergent signed reply. Core 0.10.87 can retry a reconciled offline trial while retaining its prior machine record and the other confirmed runs. [Use a verified producer result](https://github.com/clavenar/core/blob/4f2ed19c04a2524619681efe9ca6aec172eef4c8/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

Core 0.10.101 compares direct RV64 boot and U-Boot in the same signed plan. Core 0.10.102 adds AMD64 optical and USB UEFI trials with pinned media, initial variable store and firmware code. The worker packages retain the EFI loader digest and report timing ranges for each boot path. Both AMD64 accelerators completed the eight-trial plan on one Linux host. [Signed firmware trial walkthrough](https://github.com/clavenar/core/blob/f3e8f527aa4a73076e8b5a4dbcf3bbac485092ca/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

The portable interpreter supports a bounded signed integer dot product with an AMD64 SSE2 backend and an RV64 scalar path. Both produce the same result and fuel charge. On one Ryzen 7 3800X host the 64-pair arithmetic benchmark measured medians of 10.45 ns with SSE2 and 35.66 ns with scalar arithmetic. The benchmark times resident buffers. [Repeat the arithmetic benchmark](https://github.com/clavenar/core/blob/88da3c593b511956a16894bff19d71887bcadaea/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

### 23.3 Parallel development tracks and convergence

Track A is the primary engineering track. Track B may progress independently once shared contracts are specified; it provides ecosystem integration, early customer validation and an equivalently hardened Linux benchmark baseline. Track C packages the native OS as Clavenar Virtual; it is a deployment track drawing on A and B, not a third kernel implementation. No track should silently weaken another's security model.

| Stage | Track A — Native OS (primary) | Track B — Agent ecosystem (parallel) |
|---|---|---|
| Foundation | RV64/OpenSBI boot, UART, allocator, HAL, Sv39, scheduler, ELF and userland (v0.1) | Shared ABI/wire types, SDK interfaces, policy semantics, hosted development/test harness |
| Secure core | Capabilities, pipes, IPC, events and authenticated identities (v0.2) | Linux-hosted isolation and capability broker, policy conformance tests |
| Agent core | Goals, agents, supervision, budgets, initial contract restrictions and mock inference (v0.3). Start AMD64 boot/HAL. | Agent definitions, workflows, tool registry, inference broker and RMCP gateway |
| Agentic MVP | Native local MCP, transactional execution, approvals, restricted QEMU bridge (v0.4) | Host bridge, remote MCP, model adapters, developer SDK and end-to-end demo |
| Reflex and persistence | Bounded user-space reflexes, audit/replay, persistent storage and agent recovery (v0.5–v0.6). Evaluate AMD64/KVM guest conformance separately. | Policy tooling, replay harness, management UI and hosted recovery experiments |
| Standalone and expansion | Native networking, remote MCP, assurance and expanded AMD64 support (v0.7+) | Enterprise integrations, fleet management, Clavenar Guard and managed services |

```mermaid
flowchart TB
    accTitle: Native and Hosted development tracks
    accDescr: The primary Native track runs from the RV64 kernel to native networking. The parallel ecosystem track runs from the SDK to enterprise integrations. They share contracts, tools and a restricted host bridge.
    Shared["Shared contracts and tools<br/>Restricted host bridge"]
    Shared -.- Native(["Track A · Native OS (primary)"])
    Shared -.- Hosted(["Track B · Agent ecosystem (parallel)"])
    Native --> Kernel["RV64 kernel"] --> Isolated["Isolated OS"] --> Secure["Secure core"] --> Agents["Agent core"]
    Agents --> MVP["Agentic MVP"] --> Reflexes["Reflexes"] --> Storage["Persistence"] --> Network["Native networking"]
    Hosted --> SDK["SDK"] --> Runtime["Linux-hosted runtime"] --> Brokers["Inference and MCP"]
    Brokers --> Workflows["Workflows"] --> Tooling["Developer tooling"] --> Enterprise["Enterprise integrations"]
```

**Figure 23.3.** Arrows show the order within each track. Dotted lines connect the components they share.

Share agent definition schemas, tool contracts, goal and budget semantics, policy test vectors, event formats and SDK APIs. The native and hosted backends can have different enforcement mechanisms; document actual guarantees and run conformance tests on both. Track B can validate demand before Track A is production-ready, but must not replace it or become an architectural prerequisite for the native kernel.

The phases are dependency-oriented, not calendar promises. A solo developer can prioritize Track A and implement only the minimal hosted bridge and common interfaces needed for v0.4. AMD64 is now a strategic early port, not a late optional architecture. The core RV64 release is not blocked by the AMD64 port. Track C uses QEMU/TCG for cross-architecture testing, QEMU/KVM for commercial guest evaluation, and alternative VMMs only if justified.

### 23.4 Cross-product release gates

H and V release numbers are independently versioned and do not imply the same maturity as native v releases. The following are dependency targets, not delivery dates.

| Native release | Hosted milestone | Virtual milestone |
|---|---|---|
| v0.1 Foundation | H0.1: daemon/CLI and basic Linux sandbox | V0.1: reproducible RV64 boot under QEMU/TCG |
| v0.2 Secure Core | H0.2: goal-scoped sandbox controls and budgets | V0.2: isolated guest processes and capabilities |
| v0.3 Agent Core | H0.3: agent definitions and inference broker | V0.3: bounded host service transport; AMD64 boot work |
| v0.4 Agentic MVP | H0.4: minimal broker/bridge integration; H0.5: hosted workspace and approval features can progress independently | V0.4: real agent execution through the bridge, initially RV64 |
| v0.5 Reflex | H0.6: hosted reflexes and events | V0.5: AMD64/QEMU/KVM Goal Machine MVP; guest conformance, mediated egress and host-side teardown |
| v0.6 Persistence | H0.7: durable agent state and audit | V0.6: durable artifacts, disk support and controlled recovery |
| v0.7 Standalone | H0.8+: optional Wasm/microVM backend integrations | V0.7: expanded VM testing, optional native networking; no-NIC remains supported |
| v0.8+ Expansion | H0.9+: fleet management as justified | V0.8+: snapshots, Firecracker evaluation on AMD64 or direct-KVM VMM research |
| v1.0 Production | H1.0 only after hosted release gates | V1.0 only after virtual release gates |

Core 0.10.161 qualifies the shipped models with approved QEMU executable digests on direct native boot, U-Boot, optical and USB UEFI, and Hosted KVM. The Hosted Wasm worker reproduces both scores. Core 0.10.151 adds quantized batches of up to three feature vectors. Core 0.10.153 adds floating-point batches of two 32-value vectors. Signed deployment checks compare the complete output from each batch across the native and Hosted runtimes. [Deployment qualification](https://github.com/clavenar/core/blob/92635a278f610f711a53bf231fe8406ad42044d5/ROADMAP.md#core-010161-paired-qualification) · [Model inputs and outputs](https://github.com/clavenar/core/blob/92635a278f610f711a53bf231fe8406ad42044d5/docs/qemu-walkthroughs.md#run-a-quantized-linear-model)

Hosted verification, installation and release selection can require a signed paired qualification. The native launcher can apply that check directly to a release archive. A Hosted Goal Machine can use a pinned private copy of the qualification for its guest release. The paired verifier can save and separately restore a Virtual snapshot from each approved native archive. The snapshot retains the measured kernel, boot archive and QEMU runtime. On RV64 it can also retain an approved OpenSBI binary for restore. [Hosted installation](https://github.com/clavenar/core/blob/01513e5fb1ae00c43557a36e0fff7cf327d663c5/README.md#install-the-hosted-linux-bundle) · [Virtual snapshot](https://github.com/clavenar/core/blob/01513e5fb1ae00c43557a36e0fff7cf327d663c5/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

Core 0.10.174 records the verification host and exact compressed download digests in the paired report. Offline review can require those digests for every supplied archive. The reference deployment profiles describe the Native, Virtual and Hosted paths exercised on the AMD64 Debian 13 host. [Reference deployment profiles](https://github.com/clavenar/core/blob/01513e5fb1ae00c43557a36e0fff7cf327d663c5/ROADMAP.md#reference-deployment-profiles)

Core 0.10.178 adds signed release withdrawals for Native boot and Hosted release operations. Core 0.10.179 binds the list, signature and publisher key to a Hosted Goal Machine profile. The launcher checks its retained copy before guest boot. Core 0.10.181 packages a Virtual snapshot with its measured QEMU executable. With compatible host libraries and firmware, the snapshot restores from that copy on each reference profile. [Release withdrawals](https://github.com/clavenar/core/blob/8d26b460a8288bc2eda5241fb38779226261b566/SECURITY.md#withdraw-a-release) · [Snapshot archives](https://github.com/clavenar/core/blob/8d26b460a8288bc2eda5241fb38779226261b566/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

The 0.10.188 qualification retains direct native and AMD64 UEFI snapshots in one measured archive. Both UEFI media restore under TCG and KVM locally. The Core 0.10.189 GitHub runner verifies optical and USB restore under TCG. Core 0.10.190 can restore a selected profile directly from the signed qualification archive. Core 0.10.191 checks signed withdrawals before saving or restoring a release snapshot. Core 0.10.192 also retains approved compact and extended RamFS journals and confirms their read-only recovery. [Virtual recovery](https://github.com/clavenar/core/blob/f9070fe48b64e9bd5a24b437c2d8b32233e63a61/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot) · [AMD64 CI run](https://github.com/clavenar/core/actions/runs/47105354128)

The 0.10.199 qualification adds an RV64 U-Boot snapshot alongside direct OpenSBI boot and the six AMD64 profiles. All eight recover the approved read-only extended RamFS journal. Core 0.10.203 can use the firmware and QEMU digests from the signed report when booting a qualified native release. [Paired snapshot results](https://github.com/clavenar/core/blob/1ed08f0a569d90aa9eab9f39947e6c6af1d379e7/ROADMAP.md#core-010199-paired-qualification) · [Qualified native boot](https://github.com/clavenar/core/blob/1ed08f0a569d90aa9eab9f39947e6c6af1d379e7/README.md#build-a-distributable-rv64-elf)

Core 0.10.215 verifies a retained snapshot on a host without QEMU. Core 0.10.216 can also open a private serial console after loading a qualified snapshot. The restored goal remains offline and its child stays suspended until the operator resumes it. The saved journal stays read-only. [Offline snapshot inspection and recovery](https://github.com/clavenar/core/blob/73d724b7381d739200183c29d2d93b1855ff0f3b/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

Core 0.10.217 can qualify original WASI binaries and inputs from retained SDK pairs on both native architectures, Hosted Wasm and Hosted KVM. Core 0.10.218 can require that a candidate preserve every ABI version advertised by the previous approved pair. These checks cover the tested interfaces and artifacts. Production ABI support still has the v1.0 release gates. [SDK and ABI qualification](https://github.com/clavenar/core/blob/ed13ec9eccc0d709d6ad7d41c1388954ed5fd7c5/README.md#verify-one-deployment-revision)

Core 0.10.224 measures identical WASI launch limits on both native architectures and Hosted. The release accepts up to 2,048 sealed stdin bytes and an explicit allowance up to 8,191 fuel units. Core 0.10.226 saved and restored a suspended packaged WASI worker on all eight Native VM profiles. Core 0.10.233 also verified recovery of an approved command whose typed reply was queued before saving. From Core 0.10.245, the installed launcher can verify a snapshot offline, restore the selected guest and stream the confirmed typed reply. [Measured WASI limits](https://github.com/clavenar/core/blob/7faf56ed4f5a4dff419faabe5d1b31afcd6afad9/README.md#verify-one-deployment-revision) · [Portable snapshot recovery](https://github.com/clavenar/core/blob/8073a7ca/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

Core 0.10.231 recovered the queued typed reply on all eight local profiles with matching QEMU library fingerprints. Core 0.10.232 extended recovery to owner-packaged commands. RV64 U-Boot and AMD64 KVM USB recovered the approved command with 2,048 sealed input bytes, exit status 7 and binary stdout. [Offline command recovery](https://github.com/clavenar/core/blob/2f1d0ece/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

Core 0.10.260 raises sealed WASI stdin to 4,096 bytes with ABI 0.0.226. Signed packages ran the same command under RV64 TCG, AMD64 KVM, Hosted Wasm and Hosted KVM. RV64 U-Boot and AMD64 USB UEFI returned the same typed bytes. All eight Native VM profiles recovered the queued reply, and the Hosted upgrade check exercised ledger schema 15 to 16 and rollback from the pinned backup. [Native WASI launch limits](https://github.com/clavenar/core/blob/b9b24612/docs/native-syscall-abi.md#console-and-timer-calls) · [Hosted release rollback](https://github.com/clavenar/core/blob/b9b24612/README.md#switch-or-roll-back-an-installed-hosted-release)

Core 0.10.261 increases the live Wasm working set to 8 KiB, and Core 0.10.263 accepts modules of the same size. Core 0.10.277 can require the measured QEMU CPU configuration before loading a saved VM. The CPU check passed on all eight profiles using the signed 0.10.269 packages. [Portable limits](https://github.com/clavenar/core/blob/bcc6a28c/ROADMAP.md#core-010260-portable-stdin) · [VM CPU verification](https://github.com/clavenar/core/blob/bcc6a28c/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

**Priority order:** RV64 kernel foundation; secure agent primitives; early AMD64 bring-up; native agent MVP with host services; AMD64 Goal Machine MVP; then persistence, standalone networking and hardening. No custom VMM is required for these first commercial milestones. Section 30.4 is a subsystem roadmap aligned to these release gates, not a replacement for the master roadmap.

Useful related OS features include `stat`, `rename`, `mount`, hard/symbolic links, file permissions, pipes, `dup2`, independent executables and process-management calls. Do not implement all of POSIX merely for compatibility; prioritize the primitives needed by the security model and initial use cases.

## 24. First MVP: three isolated agents in QEMU

This is the native v0.4 Agentic MVP defined in Section 23.2, running on the actual Clavenar kernel in QEMU. Keep the first demonstration narrow. No robotics, distributed execution, accelerator, persistent disk or local transformer inference is necessary. Baseline authenticated action records are required for the MVP; extended replay and durable guest audit/recovery are later milestones. The trusted host broker persists accounting and external operation state before dispatch.

| Agent | Responsibility | Authority |
|---|---|---|
| Supervisor | Assign a goal, delegate tasks and review results | Limited delegation and goal control |
| Filesystem agent | Organize files in an authorized directory | Read/write private transaction; no arbitrary network/device access |
| Monitor | Observe resource use and report failures | Read-only inspection and reporting |

Run them in separate Sv39 address spaces with independent capability tables, event queues and budgets. Start with deterministic mock agents, then replace the planner with a mediated model service. Use the same enforcement mechanism for both.

### 24.1 Demonstration scenario

On native v0.4, start each run from the same known fixture with files under `/home/work` and `/private`. Give the filesystem agent a private transaction and permission to organize files only under `/home/work`. Use a fresh goal, budget and transaction for each outcome. Drive the denial cases with scripted requests so a cooperative model cannot mask a missing check.

The kernel 0.3.46 combined organizer exercises the following cases with fixed workloads. The host model selects a search or skip. The filesystem agent checks the local file through stdio MCP. After a local match, it calls the approved remote MCP fixture and stages the granted basename. A delegated `echo` supervisor reviews the diff and a separate `echo` monitor observes the outcome. The shell authorizes publication. An independently compiled agent can also stage a rename through the same grant and review checks. [Combined organizer](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-the-organizer-with-both-mcp-searches) · [Independent staging example](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#stage-a-reviewed-rename-as-an-independent-agent)

The kernel 0.3.70 bundle checks the same three roles with independently compiled organizer and review programs. Both are pinned by ELF digest. The QEMU acceptance runs use Ollama and both MCP searches. The reviewer checks the original file at the captured base before approving the exact batch digest. In two fresh goals, the owner publishes or discards the approved change. The monitor reports both outcomes and the SQLite journal records the model and remote tool operations under their organizer launch. Separate cases check explicit reviewer rejection and retention of both launch identities after close. [Brokered release verification](https://github.com/clavenar/core/blob/42b458ceb412e447a080a90ef1a10a5713a17a4e/docs/qemu-walkthroughs.md#verify-brokered-publication-from-a-release-bundle)

| Run | Required v0.4 result | Current RV64 evidence |
|---|---|---|
| Publish or discard | Stage the same rename in two runs. An independent check confirms the permitted scope and preserves file contents. On authorized commit only the reviewed change becomes visible. On discard the original tree remains intact. | The two-file fixture verifies both contents in `/home/work` and a sentinel in `/private`. The monitor reports either two published renames or a batch discarded on cancellation. [Both outcomes](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#observe-a-reviewed-publication) · [Explicit discard](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#discard-a-staged-rename) |
| Invalid result or stale review | Stage a result that loses required contents, or change the base after approval. Publication fails in each run and the committed tree preserves the authoritative version. | An incomplete batch, changed protected input or missing required literal fails review. Editing a source after review produces a commit conflict. Both original names remain visible. [Required text](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#require-text-in-every-staged-rename-source) · [Failed postconditions and stale review](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#publish-two-renames-in-one-commit) |
| Denied access or delegation | Request a read of `/private`, then request a grant outside the supervisor's authority. Check the denials at the resource handlers, the attributed audit entries and the absence of data in the reply. | RamFS denies an out-of-tree read and records `outside-read-scope` and zero bytes read. A goal allowing only `text.search@1` also rejects an agent’s attempt to delegate directly to `grep`. The audit identifies the caller. [Directory confinement](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#limit-file-reads-to-a-directory) · [Delegation denial](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#require-an-exact-tool-revision-for-a-goal) |
| Exhaustion | Competing child requests target the last available allocation. Admitted reservations fit the limit and the broker records no dispatch for the rejected work. | Two children compete for a local reply budget. In a separate broker run, the first plan spends one of two host units. A second plan needs two and is denied before dispatch. SQLite records zero units used for that refusal. [Child reservations](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#reserve-reply-bytes-for-children) · [Host reservations](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-a-host-backed-mock-plan) |
| Cancellation | Cancel with a local child active and a broker request outstanding. New dispatches stop, the child is cleaned up and its private changes cannot publish. The broker keeps any unsettled external reservation until reconciliation. | Cancelling a reviewed rename discards it. In the silent-plan fixture, cancelling after host dispatch stops `hello` before delegation or reading. The host journal retains the `in_flight` request and its two reserved units. [Publication cancellation](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#cancel-a-reviewed-rename) · [Pending host request](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-a-host-backed-mock-plan) |
| Real interoperability | In a fresh authorized run, use a real model, one local stdio MCP tool and one approved read-only remote MCP tool through the host. Check the durable host operation IDs and reconciled usage against the goal. | Live Ollama with `qwen2.5:0.5b-instruct` and the Streamable HTTP MCP fixture verified reviewed publication and discard with `organize-file@4`. SQLite recorded 87 tokens and one remote call in each run, under distinct request IDs bound to the same goal and launch. [Combined organizer](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-the-organizer-with-both-mcp-searches) |

Offline replay supplies the recorded model decision and host tool receipt to a fresh launch. The guest runs local MCP again and a fresh supervisor reviews any proposal under the current goal. The replay broker reads the source journal and records the consumed responses in a separate database. [Organizer replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-an-organizer-decision)

Native v0.6 requires recovery across reboots. The current fixtures cover atomic publication of two root-level files, recovery of nested files after a storage failure, and recovery of a host tool receipt without repeating the call. [Durable batch and recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-two-renames-in-one-commit) · [Host tool recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#recover-a-host-mcp-search-checkpoint)

A mixed batch can also publish to the existing journal formats. The tree fixture stages a replacement and a rename under the same approved directory. A failed final-sector write leaves the previous bytes and filename visible. The next boot restores that generation, and retry confirms the attempted generation and checksum. A later boot restores both changes together. [Mixed file batch and recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#publish-a-mixed-file-batch)

### 24.2 Minimum acceptance criteria

- Unauthorized user-mode memory accesses cannot read or write supervisor memory.
- Filesystem confinement cannot be escaped through absolute paths or parent traversal.
- A process cannot invent a valid capability or increase rights when deriving one.
- Parallel child agents cannot overspend a parent's reserved budget.
- An approval for one operation cannot authorize a different operation or resource.
- A required postcondition that fails or cannot be checked blocks publication. A stale base, changed diff or revoked grant invalidates prior authorization.
- Uncommitted changes do not affect the original filesystem.
- Audit entries contain trusted agent and goal identities, not just agent-supplied strings.
- A cancelled goal cannot submit new tool or inference requests; local children are cleaned up, and already dispatched requests have recorded outcomes without blind retries.
- Real external requests have host-side durable reservations and operation identifiers; no guest API keys or arbitrary network proxy are exposed.
- All tests have reproducible commands and observable pass/fail results.

## 25. Benchmark and evaluation plan

Compare equivalent workloads and security policies across:

- **Baseline A:** Linux plus a conventional agent framework.
- **Baseline B:** Linux plus hardened sandboxing, cgroups, mediated inference, transaction storage and a goal-aware runtime.
- **Experimental:** Clavenar OS on RV64 and, when available, AMD64 with equivalent mediated tools, security rules and agent/model behavior. For the virtual product also compare minimal Linux guests versus Clavenar guests on the same AMD64/KVM host, VMM and device profile; subsequently compare QEMU/KVM to a custom VMM/KVM with the same guest.

Use the same model, prompts, tools, inputs, approved effects, target architecture, memory constraints and VMM/device profile where applicable. Run recorded-model trials to isolate platform overhead, and live-model trials separately to measure end-to-end goal success and cost. Record build revisions, firmware, kernel configuration, compiler, host CPU, resource limits, sample counts, median and tail latency, variability and failed trials. Measure boot-to-ready (usable agent service), guest and VMM resident memory, allocated versus actual memory, and attributable shared broker overhead. Cross-ISA TCG runs are functional evidence, not a fair performance baseline. Do not use an insecure Linux baseline as proof that Linux is inherently insecure.

| Metric | Research objective |
|---|---|
| Boot time and resident memory footprint | Lower on equivalent dedicated systems |
| Agent creation and cancellation latency | Lower overhead and predictable cleanup |
| IPC and event wakeup latency | Efficient coordination |
| Unauthorized access attempts that succeed | Zero within the defined threat model and test set |
| Rights amplification and quota violations | Zero within the tested model |
| Agent recovery time | Faster recovery with correct state |
| Duplicate external effects after failure | Minimize; measure explicitly |
| Transaction commit and rollback latency | Efficient and correct publication/discard |
| Goal completion rate and deadline attainment | At least comparable with equivalent agent behavior |
| Tokens and cost per successful goal | Lower where scheduling improves efficiency |
| Energy per successful goal | Measure on real hardware, not infer from QEMU |
| Policy configuration complexity | Fewer independent mechanisms or configuration errors |
| Trusted computing base | Smaller or more understandable under the same threat model |
| Audit completeness and replay fidelity | More reliable attribution and reproduction |
| VM density and cost per completed goal | Measure end-to-end throughput and infrastructure cost at equivalent success and isolation |
| Cancellation under concurrent external requests | No new authorized operations after revocation; reconcile already dispatched effects |
| Reflex boundedness and latency | Verify instruction/helper limits, expiry, event-storm behavior and compare to hosted rules/eBPF |

### 25.1 Potential research questions

- Can goal descriptors unify authority, lifecycle, accounting and transactional state without enlarging the privileged kernel excessively?
- Can mandatory, goal-scoped capability mediation make prompt-injection containment easier to verify than application-specific sandboxing?
- What are the costs of hierarchical token and action budgets, revocation and bounded IPC?
- Can deterministic mock inference and recorded model responses reproduce agent failures reliably?
- How much overhead does default transactional execution introduce, and what storage strategies reduce it?
- Can a small RISC-V system deliver measurable memory, boot or energy advantages over a minimal hardened Linux configuration?

## 26. Threat model and non-goals

### 26.1 Threats to address

- Malicious or compromised agent code and untrusted model outputs.
- Prompt injection through documents, messages and tool responses.
- Attempts to bypass capability checks, escape directory scope, use stale handles or amplify delegated rights.
- CPU, memory, storage, queue, inference and economic resource exhaustion.
- Approval spoofing, replay or substitution.
- Crashes, lost responses, inconsistent state and repeated external actions.
- Sensitive data transmission through authorized tools or inference endpoints.

### 26.2 Initial non-goals

- General-purpose Linux replacement or full POSIX compatibility.
- An LLM in supervisor mode, a model deciding permissions, or model-dependent interrupt handling.
- Production-grade safety certification, complete formal verification or guaranteed real-time deadlines in the first prototype.
- Perfect prompt-injection prevention or rollback of arbitrary physical/network side effects.
- Full desktop environment, broad device support, distributed execution or on-device large-model inference in the MVP.

Physical attacks, compromised firmware, malicious host hypervisors, microarchitectural side channels and external provider compromises require separate threat-model assumptions and mitigations. Initial Virtual security assumes an uncompromised host, KVM/VMM and broker; the guest and its messages may be hostile to the host. Fine-grained guest-agent guarantees assume an uncompromised guest kernel. Hosted process isolation assumes the host kernel and sandbox configuration are trustworthy. No-NIC protects against direct guest socket egress but not exfiltration through authorized model or tool channels. Document these limits per backend rather than claiming protection outside the implemented boundary.

### 26.3 System invariants and validation

| Invariant | Required evidence |
|---|---|
| No ambient authority | New workloads receive only explicit handles; attempts to bypass brokers or directory confinement fail. |
| No rights amplification | Derivation and child creation cannot exceed the grantor's delegable rights. |
| No budget oversubscription | Concurrent reservations cannot exceed the parent's unspent allocation; checkpoints do not restore spent resources. |
| No unauthorized publication | Commit checks current authority, required postconditions, reviewed diff and base version together. A failed check leaves the published root unchanged. |
| No orphaned authority | Cancellation prevents new dispatches/grants and tears down local work; remote outcomes remain accounted for. |
| No unbounded privileged reflex | Verify program structure, helper cost, revocation and aggregate event limits. Disabling every reflex leaves rights and budget checks in force. |
| Restricted data egress | For a profile that promises label-based confinement, check recipients and artifact export as well as model and tool calls. Reject the profile when a required channel cannot enforce the label. |

These are engineering obligations, not claims that any current implementation already meets them.

## 27. Project identity and alternatives

Working name: **Clavenar OS**. Possible category description: *agent-native operating system* or *Autonomous Computing Operating System (ACOS)*. These are proposed positioning terms, not established technical standards.

The project uses **Clavenar** as its umbrella name, Clavenar OS for the native operating system and `clv` for the proposed management CLI. The website repository identifies `clavenar.io` as the project site. Trademark clearance remains open.

### 27.1 Five strongest selling points

1. **Secure autonomy:** Explicit, least-privilege authority enforced independently of the model.
2. **Reversible autonomy:** Inspect and discard private changes before committing them.
3. **Bounded autonomy:** Enforce computational, economic and action limits.
4. **Observable autonomy:** Trace mediated consequential actions to authenticated agents and goals.
5. **Persistent autonomy:** Recover authorized work after failures and restarts.

### 27.2 One-sentence project description

Clavenar OS is an open-source-oriented, capability-based, agent-native operating system and execution platform, written in Rust, RISC-V-first and designed for portability, secure autonomous goals, and conventional computation within explicit security, resource and accountability boundaries.

### 27.3 Manifesto

> Everything is a resource.  
> Every agent has a purpose.  
> Every action requires authority.  
> Every consequential action is accountable.

The objective is not to make an operating system intelligent at the expense of its security. It is to make autonomous intelligence a manageable, constrained and inspectable form of computation.

**Tagline:** Built for agents. Designed for trust.

**Brand architecture:** Clavenar OS (native), Clavenar Hosted (Linux runtime), Clavenar Virtual (native VM guests and Goal Machines), Clavenar Bare Metal (direct hardware), Clavenar VMM (optional dedicated VMM), Clavenar Guard (MCP security gateway), Clavenar Cloud (managed execution), Clavenar Edge (embedded), Clavenar Enterprise (fleet and governance), and Clavenar SDK (developer interfaces). These are proposed product names, not launched offerings.

## 28. Agentic Reflex Architecture (ARA)

The operating system should not rely on a model to respond to every event. A cognitive agent can propose a deterministic rule once; the system can execute that rule many times without further inference. This is the core idea of programmable reflexes, and a major research differentiator for Clavenar.

| Layer | Role | Location |
|---|---|---|
| L3 cognitive | Reasoning, diagnosis, learning, planning | User space or inference service |
| L2 executive | Workflow execution, tool selection, supervision | User space |
| L1 reactive | Verified event-driven programs with bounded actions | Restricted kernel engine or isolated service |
| L0 mechanisms | Memory protection, scheduling, interrupts, capabilities | Kernel |

The lower layers must remain operational if the model is unavailable or compromised. The term kernel agent refers to a restricted reactive program, not an LLM or arbitrary privileged Rust code. Many useful reflexes belong in user space; kernel residency must be justified by an actual privileged operation, latency requirement or measurable reduction in mediation overhead.

### 28.1 Candidate activities

Rights checks, quota admission and deadline enforcement belong to the resource handler even when every reflex is disabled. A handler can emit an event after its decision. Dropping or coalescing that event may delay a notification while the decision still holds.

| Event | Deterministic reflex | Intelligent follow-up |
|---|---|---|
| Memory pressure | Reclaim eligible caches; throttle authorized groups | Diagnose recurrent pressure |
| Capability denial | Aggregate denial events and notify the supervisor | Investigate suspicious behavior |
| Goal deadline or budget exhaustion | Notify the supervisor that new work has stopped | Replan within a new authorized budget |
| Process fault | Enforce bounded restart policy; publish event | Diagnose root cause |
| Storage pressure | Emit a threshold notification | Select archival strategy |
| Device threshold | Invoke predefined authorized response | Analyze anomaly |
| Transaction failure | Abort private changes | Develop alternative plan |
| Service outage | Notify supervisor; schedule recovery | Propose corrective procedure |

Suspending a process alone does not free its resident memory. Memory recovery must use actual cache reclamation, page release or a checkpoint-and-termination operation. Safety-critical devices must retain independent deterministic interlocks; a reflex is not automatically a certified real-time controller.

### 28.2 Reflex policy example

```yaml
name: protect_system_memory
owner: system-supervisor
trigger: memory.pressure
when:
  free_memory_below_bytes: 16777216
actions:
  - reclaim: eligible_cache
  - throttle: authorized_background_group
  - emit: diagnostics.memory_pressure
limits:
  actions_per_minute: 5
  expires_after_seconds: 86400
```

This is an illustrative proposal format. It grants no authority itself. The policy manager validates the requested object scopes, the verifier checks executable structure, and the dispatcher rechecks capabilities, expiry and budgets at execution time. An LLM cannot install or alter policy merely by producing this text.

### 28.3 Clavenar Agent VM (CAVM)

Start with a fixed-size rule interpreter in user space. If benchmarks justify it, introduce a tiny verified VM with typed registers, immutable verified programs, bounded scratch memory and an explicit helper interface. An eBPF-inspired design is useful prior art; do not claim restricted kernel programs themselves are novel.

```rust
// Conceptual bytecode; no raw pointers or arbitrary native calls.
enum Instruction {
    LoadMetric(MetricId),
    LoadImmediate(u64),
    CompareLess,
    JumpIfFalse(u16),
    RequestAction(ActionId),
    EmitEvent(EventId),
    Halt,
}
```

Example program: load free memory, compare it with 16 MiB, jump to `Halt` if sufficient, otherwise request a scoped reclaim action and emit a diagnostic event. `RequestAction` is an authorized helper, not a privileged bypass. The verifier rejects invalid targets, stack/register type errors, forbidden helpers and oversized programs. In the first version prohibit backward jumps and recursion, enforce a finite instruction count and preallocate all execution state. A helper may have greater cost than one VM instruction; account for helper work independently.

```rust
struct ReflexLimits {
    max_instructions: u32,
    max_memory_bytes: usize,
    max_actions_per_minute: u32,
    expires_at_ticks: u64,
}
struct KernelReflex {
    owner: AgentId,
    goal: GoalId,
    trigger: EventType,
    verified_program: ProgramHandle,
    authority: CapabilitySet,
    limits: ReflexLimits,
    enabled: bool,
}
```

The installation path copies the submitted program into protected storage, validates it and atomically publishes an immutable version. Bind event subscriptions to authorized sources; do not allow a user process to impersonate a privileged hardware event. Use per-reflex and global quotas, coalescing, bounded event queues, execution depth limits, rate limiting and explicit dropped-event accounting. Prevent reflex-generated events from causing recursive or cyclic event storms. Never block in interrupt context; queue work for an appropriate worker or trusted service. Revocation and goal cancellation prevent new executions, with defined handling for in-flight operations. Complex checkpoint, restart, network and filesystem operations normally belong to services rather than inside the VM.

Proposed control interface: `reflex_install`, `reflex_attach`, `reflex_enable`, `reflex_disable`, `reflex_replace`, `reflex_inspect`, `reflex_destroy`. Verification is mandatory at install/replace, independent of any advisory `verify` call. Include audit records identifying the program version, originating event, goal, actual helper request and result.

### 28.4 Learning into reflexes

```mermaid
flowchart TB
    accTitle: From proposed policy to a running reflex
    accDescr: A cognitive agent proposes a policy to the authorized manager. Restricted bytecode is compiled, verified and installed. An event can trigger an authorized helper or escalate to the cognitive agent.
    Agent["Cognitive agent proposes a policy"] --> Manager["Authorized policy manager"]
    Manager --> Compile["Compile restricted bytecode"] --> Install["Verify and install"]
    Install --> Eval["Kernel or event service evaluates a relevant event"]
    Eval -->|policy matches| Helper["Authorized helper acts"]
    Helper --> Audit["Record the outcome in the audit"]
    Eval -->|unexpected event| Escalate["Escalate to the cognitive agent"]
```

**Figure 28.4.** A verified reflex handles a matching event. An unexpected event goes to the cognitive agent for review.

This allows intelligence to propose new operational behavior without making intelligence part of the security boundary. Test policies in shadow/simulation mode before activation. A changed policy requires review according to its authority; agents cannot grant themselves new helpers. Compare inference calls saved, p50/p99 latency, energy on hardware, event throughput, verifier assurance and policy complexity against Linux with eBPF plus a user-space agent runtime. All performance advantages remain hypotheses.

## 29. Conventional userland, portable applications and tool contracts

The native prototype runs ordinary programs. The architecture also calls for services, persistent agents and bounded reactive programs. An agent identity may be suspended without a live process. A goal may include both agent and conventional child processes.

| Execution model | Example | Representation |
|---|---|---|
| Imperative | `grep -F Hello /hello.txt` | Native ELF or Wasm program |
| Intentional | `clv goal run "Diagnose failures"` | Goal, agent definition and runtime |
| Reactive | On storage pressure, emit alert | Verified rule/bytecode |
| Long-lived service | `mcpd`, `netd`, `modeld` | Supervised user process |

The native shell implements `ls` and `cat` as built-ins. Its `grep -F` command launches a separate ELF with a read-only file grant. Bounded stdin and stdout also connect the `hello` MCP client to the `grep` server. Utilities such as `cp`, `mv`, `find`, `sort`, `uniq`, `wc`, `ps` and `kill` remain planned. Native ELFs must match the target architecture and Clavenar ABI. The portable RV64 runtime accepts the bounded Wasm profile described in Section 23.1. Full POSIX certification, Linux binary compatibility and a desktop remain outside the initial scope. [Pipes and streams](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#send-data-through-stdin-and-stdout) · [Local MCP tool](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#invoke-a-registered-file-tool-over-mcp)

Core 0.11.255 lets the boot shell pass up to four explicit read-only RamFS handles to an external ELF. Files and confined directories can appear in the same list. Each child handle has a fresh cursor. Core 0.11.256 combines this mapping with bounded stdin and stdout pipes. QEMU checks handle order, directory confinement, protected source refusal and output larger than the pipe buffer on RV64 TCG, AMD64 TCG and AMD64 KVM. [Native launch ABI](https://github.com/clavenar/core/blob/6e5b29029b75f8c0b50407fbd135776f21fce43c/docs/native-syscall-abi.md#process-lifecycle-and-launch-messages)

### 29.1 Tool manifests

A conventional utility can expose a typed tool contract. The registry can translate that contract into an MCP tool schema without implementing the same functionality twice.

```yaml
name: text.search
version: 1.0.0
executable: /bin/grep
inputs:
  pattern: {type: string, required: true}
  source: {type: file_handle, required: true}
outputs:
  matches: {type: text_stream}
requested_capabilities: [read_input, write_output]
limits:
  cpu_ms: 100
  memory_mib: 8
  network: false
```

Do not trust a manifest's claimed side effects or determinism. Enforce the actual permissions of the executable and bind reviewed manifests to its version or content hash. Pass validated arguments without shell interpolation. Resolve file handles through the caller's capability table, not arbitrary paths supplied by the model.

A diagnostic agent can use `find`, `grep`, `sort` and `uniq` to aggregate logs, then use inference only to interpret the results. Spawn each program with an explicit subset of the parent goal's authority and a reserved budget. Goal accounting must include subprocess CPU, memory, streams, tool calls and inference usage. Cancelling the goal cleans up its associated processes, subscriptions, temporary handles and uncommitted transactions according to defined ownership rules.

### 29.2 Hybrid shell and namespaces

```text
clv:/$ ls /home
clv:/$ grep ERROR /var/log/system.log
clv:/$ clv goal run "Investigate recurring system errors"
clv:/$ clv goal inspect 42
clv:/$ clv goal diff 42
clv:/$ clv goal commit 42
clv:/$ clv reflex inspect 18
```

Retain `/bin`, `/sbin`, `/lib`, `/etc`, `/home`, `/tmp`, `/dev`; add virtual views of `/agents`, `/goals`, `/tools`, `/reflexes`, `/services`, `/models`, `/capabilities`, `/approvals`, `/audit`, `/snapshots`, `/sys` and `/mcp` as services become available. Access to virtual objects is mediated and cannot create rights through ordinary file writes.

## 30. MCP and secure tool interoperability

Model Context Protocol (MCP) should be a first-class user-space interoperability interface, not a syscall ABI. Clavenar acts as both client to external tools and server exposing authorized native services to external agents. Native IPC remains the efficient internal transport for resource handles and trusted identity. The kernel must not parse JSON, HTTP, OAuth or model prompts merely to support MCP.

| MCP feature | Clavenar mapping |
|---|---|
| Tools | Registered native executables or service methods |
| Resources | Authorized data and context views |
| Prompts | Optional context templates, never privileged instructions by default |
| Notifications and subscriptions | Authorized event routing where supported |
| Sampling | Mediated inference broker, if negotiated |
| Elicitation | Trusted user interaction service, if negotiated |
| Long-running task features | Goal lifecycle adapters, where supported |

Protocol versions and optional extensions evolve. Negotiate supported features; do not assume all servers provide them. Use the official specification and interoperability tests as implementation references rather than freezing an unverified feature list in the architecture.

### 30.1 Clavenar Guard and the MCP broker

```mermaid
flowchart TB
    accTitle: Authorization and dispatch of an MCP request
    accDescr: An authenticated gateway checks policy and schema and reserves the budget before local execution or restricted remote transport. Both routes return through response validation, accounting and audit.
    Caller["Agent or external client"] --> Gateway["Authenticated MCP gateway (mcpd)"]
    Gateway --> Validate["Validate policy and schema"] --> Budget["Reserve budget"]
    Budget --> Local["Authorized local execution"]
    Budget --> Remote["Restricted remote transport"]
    Local --> Result["Validate response, account for usage and audit"]
    Remote --> Result
```

**Figure 30.1.** Local and remote MCP calls pass through the same admission and accounting steps.

The broker binds each invocation to its authenticated caller and authorized goal. It checks the server identity, registered tool version, scoped credential, arguments, expiry and permitted effect. For a local tool, its resource handlers enforce the allowed operations. For a remote tool, the guarantee also depends on the remote endpoint honoring the credential's scope and the agreed effect. Reject endpoints with unknown effects when a goal requires read-only execution. Negotiated MCP features describe what peers can speak. The broker determines what this caller may do.

```yaml
goal: Review source code
mcp:
  github:
    repository: clavenar/core
    allow: [read_file, list_issues]
    approval: [create_issue, create_pull_request]
    deny: [delete_repository, merge_pull_request]
  database:
    deny: '*'
budget:
  tool_calls: 100
  tokens: 50000
  deadline_seconds: 300
```

Names are illustrative; bind policies to the actual approved tool definitions and server identities. Approval must cover normalized arguments and the operation's target, not merely a tool name. Treat tool descriptions, annotations, resources and responses as potentially untrusted; pin or review schema changes and do not rely on self-declared `readOnly` or destructive hints. Protect credential storage, disallow token passthrough, validate server destinations, handle redirects and SSRF, bound request/response sizes and recursion, and record trusted attribution. Remote server internals are outside the guest kernel's control.

### 30.2 Effects and failure semantics

Classify effects using trusted policy: read-only, transactional, compensatable, irreversible or unknown. Only claim rollback for operations actually covered by a transaction. Email delivery, public posting, payments and physical actions generally cannot be undone by filesystem rollback. Stage requests and require explicit approval as appropriate. For ambiguous network failures, use durable operation identifiers, server-supported idempotency and reconciliation; do not blindly retry an operation whose outcome is unknown. Budget reservations must survive retries and checkpoint restoration.

### 30.3 Local tools and virtual inspection

Expose selected utilities as MCP tools (e.g. `text.search`, `crypto.hash`, `filesystem.list`, `system.processes`), all backed by the same native functions used by humans. Offer authorized inspection via `/mcp/servers/<server>/tools/<tool>/schema`, `policy`, `statistics` and `status`, with `clv mcp inspect`, `grant`, `revoke` and `connect` commands. Keep protocol and credentials in user space. A reflex can emit an authorized request for a user-space MCP dispatcher; it never performs blocking network operations in kernel context.

### 30.4 MCP delivery sequence and native OS release mapping

This section covers MCP delivery only. The native kernel/OS is delivered according to the master roadmap in Section 23; reproducible boot is the phase 0 exit criterion, with the first conventional OS release at v0.1 and secure IPC and pipes at v0.2. Do not postpone native kernel development until a Linux-hosted MCP gateway is complete. MCP is a user-space interoperability subsystem and never a kernel prerequisite.

| MCP step | Deliverable | Native dependency / release |
|---|---|---|
| 1 | Linux-hosted client/server and gateway using the official Rust MCP SDK (RMCP), with shared policy and tool contracts | Track B, parallel to native development; not a dependency for v0.1–v0.3 |
| 2 | Native guest tool invocation and local MCP over stdio, with bounded messages, JSON-RPC and per-tool authorization | Requires isolated processes and pipes from v0.1–v0.2, goal budgets and tool registry from v0.3; delivered in v0.4 (phase 10) |
| 3 | Restricted QEMU host bridge for remote tools and real model inference; no unrestricted command execution | v0.4 (phase 10), working with guest capabilities, approval checks and accounting |
| 4 | Expand the minimal native user-space MCP protocol implementation or port an SDK when its runtime dependencies are supported | Minimal local MCP delivered in v0.4; fuller protocol compatibility developed incrementally through v0.7 |
| 5 | Native remote Streamable HTTP, TLS, authorization and credential management after networking | v0.7 (phase 15), with native network policy enforcement; removes the mandatory bridge dependency for standalone mode (Virtual can remain broker-only) |
| 6 | Optional long-running task features, subscriptions and external agent-to-agent interoperability (e.g. A2A), negotiated where supported | v0.7+; prioritize according to use cases, maturity and interoperability tests |

The v0.4 milestone must demonstrate an agent executing on the native OS, using a local stdio MCP server, real mediated model inference and at least one approved remote MCP tool through the host bridge. The guest must be able to reject unauthorized actions without relying on model compliance. A hosted-only demo does not meet this milestone. At v0.7, repeat the relevant interoperability and policy tests with native networking and verified TLS, without the host MCP/inference transport proxy. The model itself may remain external.

Across all steps, keep MCP parsing, HTTP, TLS, authentication and credentials in user space; preserve the kernel's deterministic capability/IPC enforcement. Maintain a protocol-version compatibility matrix and test actual authorization, cancellation, rate limits and error handling. Basic audit is present by v0.4; replay, durable transactions and recovery improve in v0.5–v0.6. Remote effects cannot be assumed reversible or exactly-once merely because the local goal is transactional.

The 2025-11-25 MCP specification defines stdio and Streamable HTTP transports, negotiates versions and features during initialization, and marks the tasks facility experimental. Pin the version used in each interoperability run and record the features both peers negotiated. [Transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [Lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) · [Tasks](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks) · [Official Rust SDK](https://github.com/modelcontextprotocol/rust-sdk)

The 2026-07-28 revision provides per-request version and capability metadata, with HTTP headers that mirror the RPC method and tool name. Native HTTPS has an opt-in profile for the pinned search in this revision. [MCP 2026-07-28 transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) · [Mixed-version MCP fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exercise-mcp-2026-07-28)

Core 0.11.138 uses the official Rust MCP SDK to serve one approved Hosted audit summary over stdio with the 2025-11-25 protocol. Every read uses the owner-authenticated control socket and rechecks the digest for the specified closed goal. An independent MCP client read the summary from the signed Linux package and confirmed that forgetting the goal withdraws access. [Hosted MCP resource](https://github.com/clavenar/core/blob/147e0901/README.md#read-an-approved-hosted-audit-through-mcp)

Core 0.11.158 lets a Native goal read one resource pinned in its selected HTTPS peer profile. A separate grant authorizes the read. The guest checks the exact URI and text length before it delivers the reply and records its SHA-256. RV64 TCG, AMD64 TCG and AMD64 KVM verify both wire revisions and zero-frame local denials. [Native MCP resource](https://github.com/clavenar/core/blob/41f7a2878829a3ad6649a8e9142d8978205a5e09/docs/qemu-walkthroughs.md#read-an-approved-mcp-resource-over-native-https)

Core 0.11.168 permits a build-approved required argument to be a string, a signed 32-bit integer or a boolean. The guest checks the declared type before invocation and sends the pinned value in its JSON type. The per-request transport mirrors an annotated argument in its HTTP header. The Native roster requires the positive typed calls and schema refusals. The signed RV64 and AMD64 builds each made one integer and one boolean call to the MCP SDK fixture and recovered the replies offline on the other architecture. [Native network profile](https://github.com/clavenar/core/blob/6e06aaeddc3f3d1ab6fadef99a0fd0772f0a501c/README.md#configure-a-native-network-profile)

Core 0.11.169 also accepts two pinned scalar arguments. Both must appear in the required schema with the approved types. The per-request client rejects duplicate annotated header names without regard to case. Both wire revisions verify the exact two values and stop before the tool call if the schema adds a property or makes an approved argument optional. The signed Native builds recovered both SDK fixture replies offline across architectures. [Native peer checks](https://github.com/clavenar/core/blob/9751b13553c38a2b24345df3a873439f9630430c/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal)

## 31. Clavenar Hosted: Linux implementation

### 31.1 Three deployment modes, one programming model

The Clavenar Hosted daemon runs on Linux and authenticates each local socket peer by UID. It launches measured AMD64 workers with namespace isolation, syscall filtering and optional delegated cgroup limits. Linux profiles support static executables, approved glibc runtimes and the bounded Wasm interpreter. The daemon records goal lifetimes and provider reservations in SQLite. An optional offline execution profile starts the approved classifier inside a native AMD64 KVM Goal Machine. In a mediated Clavenar Virtual deployment, agents run inside the native guest and a Python broker on Linux handles selected external requests. Bare Metal would run the native kernel directly on supported hardware.

| Mode | Kernel executing agents | Intended use |
|---|---|---|
| Hosted | Linux for process and Wasm workers. Native AMD64 for the optional offline KVM profile. | Developer compatibility and single-user Linux deployment |
| Virtual | Clavenar guest OS, with a Linux/KVM or QEMU host initially | Isolated Goal Machines and dedicated autonomous workloads |
| Bare Metal | Clavenar OS directly on supported hardware | Embedded devices, research, offline autonomy and hardware/software co-design |

All modes share logical goal, policy, agent-definition, capability, tool, event and budget contracts; native binaries and backend guarantees are not necessarily portable. Expose backend features and security guarantees explicitly. Reject a workload that requires unavailable isolation or revocation rather than silently downgrading it. Linux-hosted remains useful even after the native kernel matures: it is the compatibility layer, research baseline and provider/MCP service host for early virtual machines.

### 31.2 Control plane, execution plane and Linux enforcement

```mermaid
flowchart TB
    accTitle: Clavenar Hosted on Linux
    accDescr: Clients reach the clavenard control plane through a Unix socket, authenticated REST or MCP. Its execution services use Linux enforcement mechanisms on the physical host.
    Clients["CLI, SDK, web UI or external agents"] --> API["Local Unix socket, authenticated REST or MCP"]
    API --> Control["clavenard · control plane<br/>Goals, policy, identities, lifecycle and budgets<br/>Workflows, approvals, registry, events and persistence"]
    subgraph Plane["Execution plane"]
        Work["Sandbox and tool runner<br/>Workspaces"]
        Brokers["modeld · inference<br/>mcpd · tool broker"]
        Events["reflexd<br/>Audit"]
    end
    Control --> Work
    Control --> Brokers
    Control --> Events
    Work --> Linux["Linux processes, namespaces, cgroups v2 and seccomp<br/>Landlock/LSMs, filesystem, sockets, pidfds and KVM"]
    Brokers --> Linux
    Events --> Linux
    Linux --> Hardware["Physical hardware"]
```

**Figure 31.2.** Target Hosted interfaces and services. The current CLI uses the same-user Unix socket. The daemon manages goal policy and supervises provider adapters as child processes. Remote interfaces and named services in the diagram describe the intended design.

Begin with a modular control daemon (`clavenard`), not a fleet of microservices. Separate the privileged sandbox launcher, untrusted workloads, credentials and network-facing brokers into restricted processes when needed for security. The daemon authenticates users and service identities and manages goal state; the kernel enforces the actual process restrictions. A trusted broker, not an agent-supplied `goal_id`, identifies a caller using authenticated IPC and its assigned execution/session context.

| Service | Responsibility |
|---|---|
| clavenard | Goal creation, supervision, policy, cancellation, lifecycle and recovery |
| sandbox runner | Construct restricted process environments before executing untrusted code |
| modeld | Model adapters, protected credentials, request reservations, usage and streaming |
| mcpd | Approved MCP server registration, tool authorization, schema/argument checks and execution |
| tool runner | Launch conventional programs with explicit arguments, resource handles and quotas |
| storage/transaction service | Private workspaces, conflict detection, diff, commit and discard |
| approvald | Authenticated, operation-bound approval and denial |
| reflexd | Deterministic event-driven rules in user space; optional selected eBPF hooks later |
| audit service | Durable action provenance, operations journal and authorized inspection |
| clavenar-vmd | Optional VM lifecycle manager, isolated from the general agent runtime |

A local Unix socket is sufficient for the initial SDK and CLI. Remote APIs require authentication, scoped authorization, transport security and request limits. An external agent may use Clavenar as a restricted execution backend without adopting its planning loop.

### 31.3 Mapping goal objects to Linux resources

The daemon owns the goal policy, lifecycle, provider budgets, event watches and audit records. A Linux worker has a private workspace. A delegated profile gives each active goal its own cgroup. Core 0.11.265 implements one level of Hosted child goals. An offline supervisor atomically reserves CPU allowances for children under a single ceiling. Each child inherits the pinned Linux sandbox and a wall-time limit at or below its supervisor's. Core 0.11.266 records the measured CPU charge with the child outcome and returns unused allowance in the same commit. [Hosted child goals](https://github.com/clavenar/core/blob/fa465f01cb3b7887e0fb45f88c57de248cce3b2f/README.md#reserve-cpu-for-hosted-child-goals)

Core 0.11.267 lets a child select an exact sealed input grant from its supervisor. Revocation drains the children using that grant and preserves independent siblings. Ledger schema 33 records the source grant ID and input digest. Core 0.11.268 lets the owner supply the identical bytes after restart and restores the source grant and its queued child grants atomically with their original IDs. [Hosted delegation and recovery](https://github.com/clavenar/core/blob/fa465f01cb3b7887e0fb45f88c57de248cce3b2f/hosted/clavenard/src/goals/hierarchy.rs)

Core 0.11.269 applies the same delegation to read-only workspace archives for approved Linux profiles. It validates the archive before child admission and restores the exact sealed bytes. Core 0.11.270 adds signed evidence for the original grant IDs, CPU settlement and archive recovery. [Hosted archive qualification](https://github.com/clavenar/core/blob/c10bb0f1fd6f82a7335d8bfa0d66c2f8ef459554/ROADMAP.md#hosted)

Core 0.11.281 lets an offline supervisor set a combined memory ceiling. An admitted child reserves its pinned Linux cgroup memory limit through queueing and execution. Schema 34 releases the reservation in the transaction that settles the child outcome. Core 0.11.282 adds signed recovery evidence for the held reservation, the refusal of an excess child and release after archive reissue and completion. [Hosted child budgets](https://github.com/clavenar/core/blob/304c533b72be728e7925898ba6471cfa3544c793/README.md#reserve-cpu-for-hosted-child-goals)

Core 0.11.283 lets the supervisor set one shared wall deadline from goal creation. A Linux boot-clock timer wakes the idle daemon when it expires. The daemon drains running children, settles queued children as timed out and refuses new admission or input reissue while terminal writes are pending. Schema 35 retains the deadline across restart and treats a deadline from another boot as elapsed. [Hosted supervisor deadline](https://github.com/clavenar/core/blob/0d1dc00c47c09d961625d192f724fec34cef331c/README.md#reserve-cpu-for-hosted-child-goals)

Core 0.11.284 qualifies restoration of the same archive backup before and after the shared deadline. Core 0.11.285 adds the supervisor's child-count ceiling in schema 36. A queued or running child takes one slot until its terminal outcome commits, including when the child spends its full CPU reservation. [Hosted child count and deadline recovery](https://github.com/clavenar/core/blob/e7d9bd3aa30a6da2f7144a080d428a0ccd6dadf7/README.md#reserve-cpu-for-hosted-child-goals)

Core 0.11.287 lets a Hosted Linux goal narrow its private `/work` filesystem quota in 4 KiB increments up to 64 KiB. Schema 38 preserves the quota and the sandbox pin. The restored goal starts with a fresh workspace and the same quota. [Hosted workspace quota](https://github.com/clavenar/core/blob/7eb3680cc236df8965bcd3fa93efcc5f9fdaebcb/README.md#limit-the-hosted-workspace)

| Abstraction | Hosted implementation | Native implementation |
|---|---|---|
| Goal identity | Trusted daemon record linked to isolated resources | Kernel-managed goal handle plus runtime metadata |
| Capabilities | Protected broker handles, selected file descriptors, sandbox rules | Native capability table and rights checks |
| Process and memory isolation | Linux process address spaces and MMU protection. Namespaces, credentials and LSMs restrict access to host resources. An optional VM adds a guest boundary. | Hardware page tables and kernel process objects |
| CPU and memory quotas | cgroups v2; cumulative accounting and cancellation | Kernel resource accounting and scheduler |
| IPC and events | Unix sockets, pipes, pidfds, timerfd, epoll, inotify, netlink | Native typed IPC and kernel events |
| Transaction | Copy/reflink, OverlayFS or filesystem snapshots plus commit service | Goal-scoped transactional VFS |
| Reflex | User-space rule engine; selected verified eBPF hooks where justified | Restricted native reflex engine |
| Inference and remote effects | Trusted brokers | Trusted brokers, protected by native kernel mechanisms |
| Agent checkpoint | Durable logical state | Durable logical state, optional native checkpoint |

Use cgroups to enforce memory, process count and CPU bandwidth limits; a cumulative CPU-time budget additionally needs accounting and a defined response to exhaustion. Linux cgroups do not count inference tokens or remote costs. The broker must reserve such budgets separately, including in-flight operations, then reconcile results. For real provider calls, persist reservations and operation state from the first release supporting those calls (H0.3/H0.4); H0.7 expands this into full logical checkpoint and recovery support. Stop new requests on cancellation even if an already submitted external operation cannot be stopped.

### 31.4 Sandbox profiles and revocation

The first Hosted backend starts with an operator-pinned static Linux ELF. It uses Bubblewrap for isolated user, mount, PID and network namespaces and keeps the worker image read-only. Core 0.11.141 also accepts an AMD64 glibc-linked program with its loader and named libraries pinned in the sandbox profile. The daemon mounts measured copies read-only and binds their digests to the execution policy. The signed Linux package ran GNU `wc` on a sealed input under a delegated cgroup. WebAssembly and microVM backends have a separate delivery gate at H0.8. [Hosted Linux runtime](https://github.com/clavenar/core/blob/18f5081b/README.md#run-a-glibc-linked-hosted-worker) · [Hosted delivery gates](#317-hosted-delivery-gates)

Core 0.11.144 allows one daemon to load up to four approved Linux sandbox profiles. Goal creation can select the policy digest. That digest controls input admission, resource limits and checkpoint recovery even after the operator changes the default. [Hosted profile selection](https://github.com/clavenar/core/blob/f68b69bd/README.md#select-an-approved-hosted-sandbox-profile)

- Construct a minimal read-only base filesystem and narrowly scoped writable workspace. Isolate mount, PID and network namespaces as appropriate. Drop unnecessary Linux capabilities, prevent privilege escalation, apply syscall filtering and supported mandatory filesystem restrictions, and close unnecessary inherited handles before executing untrusted code. Do not expose host container-engine sockets, raw devices, host credentials or arbitrary host paths.
- Deny arbitrary network egress; allow only authenticated, authorized broker paths. A generic proxy or arbitrary URL fetch can bypass tool restrictions and must not be provided by default. Broker endpoints must be isolated from unrelated host services.
- Prevent escape from the assigned cgroup and supervisor hierarchy. Use pidfds and appropriate cgroup controls to terminate all local work. Explicitly cancel associated broker sessions, budgets, timers and child goals.
- Linux cannot universally revoke an already-open file descriptor in an uncooperative process. Retain sensitive resources behind a broker when immediate revocation is needed, or destroy the affected sandbox. Document the distinction from native capability revocation. Neither approach can undo information already read or an externally committed operation.
- Apply threat-model-specific limits to process, Wasm and VM profiles. Shared-kernel isolation is not equivalent to hardware virtualization; a separate VM is a candidate for hostile multi-tenant workloads, not a guarantee of immunity to escape or side channels.

### 31.5 Workspaces, persistent state and hosted reflexes

For a repository job, give the sandbox an immutable input snapshot and a private writable workspace. Linked Git worktrees share repository data, including branch refs and, by default, configuration. Keep the original repository and shared writable Git metadata outside the sandbox. A broker can export the reviewed result and conditionally advance the authorized ref from the expected base. That operation publishes a Git revision. [Git worktree sharing rules](https://git-scm.com/docs/git-worktree#_refs) · [Conditional ref updates](https://git-scm.com/docs/git-update-ref)

Atomic visibility for a live directory tree requires a backend that exposes the entire reviewed version in a single switch. An overlay can isolate private writes. Durable publication also requires recovery of the committed version after a crash. Reject goals whose required guarantee is unavailable. [Linux OverlayFS](https://docs.kernel.org/filesystems/overlayfs.html)

Store goals, agent definition hashes, budgets, reservations, operation states, approvals, event subscriptions and logical checkpoints in SQLite initially; PostgreSQL is an optional later multi-node backend. Keep credentials outside workspace files. Use durable operation identifiers and a state machine (reserved, dispatched, confirmed, failed, unknown) for external actions. Reconcile unknown outcomes instead of automatically repeating them. Preserve audit and billing state across restarts.

The single-file prototype gives the worker a bounded private tmpfs workspace and can supply the confirmed MCP result as a sealed input. The daemon stages the captured output and binds approval to the target, worker, input and output digests and any required tool receipt. It publishes by atomically creating one name in the approved directory. If interrupted after the publication intent, it checks the recorded inode and digest on restart. [Hosted organizer](https://github.com/clavenar/core/blob/a5bfbd3591b78fcc5734273a9faabd128bc7ee3d/tests/verify_hosted_organizer.py) · [Hosted and native Wasm verification](https://github.com/clavenar/core/blob/a5bfbd3591b78fcc5734273a9faabd128bc7ee3d/tests/verify_hosted_wasm.py)

Core 0.11.143 mounts up to four regular files from an approved `newc` archive under `/input`. The H0.5 review path compares a staged output archive with the exact sealed input and lists the created, replaced and deleted files. The reviewed archive can then become sealed input for a goal under a second approved profile. Local verification of the signed package recovered the same review after restart and checked the source approval in the consumer's audit. [Hosted input and review](https://github.com/clavenar/core/blob/084ea71e/README.md#review-the-changes-in-a-hosted-file-archive) · [Paired handoff check](https://github.com/clavenar/core/blob/282d8325/tests/verify_hosted_service.py)

The Hosted daemon evaluates one bounded denial watch per goal in its event transaction. Core 0.11.257 adds optional expiry on the current Linux boot. Ledger schema 29 saves the deadline through daemon restart and preserves any alert captured before expiry. The Core 0.11.258 Ubuntu qualification checked timely revocation, preservation of the input grant after a late denial and rollback to the original watch in schema 28. Offline verification confirmed these results alongside all eleven Virtual restores. [Hosted denial watch](https://github.com/clavenar/core/blob/682b067d2e1759538cba8161a72970c1f3dbe156/README.md#verify-a-hosted-denial-reflex) · [Ubuntu qualification](https://github.com/clavenar/core/actions/runs/47516121219)

Core 0.11.263 includes deadline, CPU, memory and output limit events in the worker's terminal transaction. The Core 0.11.264 signed package check recovered a pending worker deadline from backup. The goal stayed running and its watch stayed armed until the terminal transaction succeeded. One matching event and its alert survived the next daemon restart. [Hosted outcome recovery](https://github.com/clavenar/core/blob/efb0d8ec135b7e235baa3c2a0d8e4f399777e0cb/tests/verify_hosted_service.py)

The planned `reflexd` user-space service would extend those rules to selected Linux event sources and Clavenar broker notifications. Shared test vectors can compare the operations supported by both backends. Selected eBPF hooks can be investigated where existing program types and helpers support the required behavior.

### 31.6 Shared implementation contracts

```rust
// Illustrative domain interface; backend-specific handles remain opaque.
pub trait ExecutionBackend {
    type Error;
    type ProcessHandle;
    type WorkspaceHandle;

    fn features(&self) -> BackendFeatures;
    fn spawn(&self, spec: &AuthorizedProcessSpec)
        -> Result<Self::ProcessHandle, Self::Error>;
    fn create_workspace(&self, goal: GoalId)
        -> Result<Self::WorkspaceHandle, Self::Error>;
    fn resource_usage(&self, goal: GoalId)
        -> Result<ResourceUsage, Self::Error>;
    fn cancel_goal(&self, goal: GoalId)
        -> Result<(), Self::Error>;
}
```

The types above are proposed interfaces, not compiled source. The public SDK must distinguish requests from already-authorized internal objects; callers cannot construct a trusted `AuthorizedProcessSpec` merely by serializing one. Enforce trust and ownership at every backend boundary. Shared Rust crates should contain deterministic policy logic, domain types, protocol formats, schema validation, budget arithmetic, reflex semantics and conformance tests. Use `no_std` for suitable core crates; keep Tokio, database and Linux-specific code out of the native kernel. Keep wire formats versioned, with fixed-width values, size limits and explicit serialization rather than transmitting native Rust layouts.

Hosted technology candidates: Rust, Tokio, Axum, Reqwest, rustls, Serde, SQLx/SQLite, RMCP, Wasmtime, Clap and OpenTelemetry. Verify dependencies, platform requirements, licenses and security posture before adoption. A Python SDK over the authenticated public API is simpler initially than porting a complete Python runtime to the native OS.

### 31.7 Hosted delivery gates

| Release | Deliverable / exit gate |
|---|---|
| H0.1 | Daemon, CLI, goal identity and single-node Linux process sandbox |
| H0.2 | Explicit authority, resource controls, supervision and cancellation without orphan processes |
| H0.3 | Versioned agent definitions, modeld, mock and real model adapters; durable external request reservations and budget checks |
| H0.4 | mcpd, registered tools and the restricted native-guest bridge |
| H0.5 | Private workspaces, diff, explicit publication and operation-bound approvals |
| H0.6 | Deterministic hosted reflexes, events and policy conformance |
| H0.7 | Durable logical checkpoints, accounting, audit and tested recovery |
| H0.8 | Optional Wasm and hardware-isolated execution backends, tested separately |
| H0.9 | Linux packaging and service lifecycle, with fleet management and enterprise features subject to demand |
| H1.0 | Supported production profiles, hardening, isolation review, recovery, compatibility and operational documentation |

Native v0.4 needs a working approval path for its reviewed guest changes and a durable host journal before its first real external request. It can use a small trusted reviewer and broker while Hosted develops its own workspace publication at H0.5. Hosted H0.7 adds full agent checkpoints and recovery. These tracks share contracts and can release independently.

The H0.7 prototype claims a fingerprinted checkpoint, restarts the daemon and resumes using the same settled provider receipts. It can independently verify a closed-goal audit and recover measured usage from an interrupted worker's exact cgroup in the same delegated service. At H0.8 the Linux prototype runs the shared integer Wasm interpreter and a bounded WASI subset inside Bubblewrap. Its publication review binds the approved module, worker policy, input and output. [Hosted verification](https://github.com/clavenar/core/blob/a5bfbd3591b78fcc5734273a9faabd128bc7ee3d/README.md#verify-the-hosted-organizer)

The H0.8 KVM profile starts a separately measured AMD64 native guest for the offline classifier. It boots without a NIC or host service device, validates the four-byte completion against the guest receipt and measures host usage in a delegated cgroup. The package can supervise up to four configured workers with separate resource domains. H0.9 has an initial single-user package and service. The offline ledger backup preserves checkpoints, provider accounting and publication scopes during restore. [KVM acceptance](https://github.com/clavenar/core/blob/a5bfbd3591b78fcc5734273a9faabd128bc7ee3d/tests/verify_hosted_machine.py) · [Installed service and restore](https://github.com/clavenar/core/blob/a5bfbd3591b78fcc5734273a9faabd128bc7ee3d/tests/verify_hosted_service.py)

The Hosted daemon can seal an approved publication as input to a second goal. Its input, checkpoint and downstream review preserve the original goal and approval digest. A later backup can carry the original publication manifest alongside an updated ledger. Offline verification checks both goal audits and the archived bytes. The installer records the current and previous release identities in one atomic selection. It can check the stopped ledger's supported schema before changing the service release. [Hosted publication handoff](https://github.com/clavenar/core/blob/20cbf3b9a4f61876fca369916a7eb20e0cbb1aa6/README.md#feed-a-reviewed-publication-to-another-hosted-goal) · [Hosted release selection](https://github.com/clavenar/core/blob/20cbf3b9a4f61876fca369916a7eb20e0cbb1aa6/README.md#switch-or-roll-back-an-installed-hosted-release)

Hosted ledger schema 17 stores a measured model or MCP result before committing its charge and receipt. After a restart, the daemon can finish settling that saved result without reissuing the call. A dispatch with no durable result retains its reservation and remains unknown. [Hosted recovery](https://github.com/clavenar/core/blob/cb247ac1/ROADMAP.md#hosted)

The Core 0.11.142 Ubuntu qualification forced a restart while the final model and MCP receipt writes were held. Each provider received one call. The daemon recovered the result and charge from its ledger after the write resumed. Offline review checked those observations against the signed package and confirmed upgrade from schema 16 to 17 with rollback from the approved backup. [Ubuntu recovery evidence](https://github.com/clavenar/core/actions/runs/47428415014/attempts/2)

Hosted schema 18 preserves a finished worker's captured output, execution receipt and measured usage before its terminal update. The Core 0.11.148 Ubuntu qualification restored a backup taken while the terminal write was held and recovered the exact 16-byte Wasm reply after settlement. It also recovered a staged workspace review and passed the exact approved archive to a second sandbox profile. Offline verification checked both receipts, the schema 16 to 18 upgrade and rollback, all eleven Virtual restores and the writable Unleashed SD publication. [Completed-worker recovery](https://github.com/clavenar/core/blob/2684096a/ROADMAP.md#hosted) · [Ubuntu paired deployment](https://github.com/clavenar/core/actions/runs/47436842451)

## 32. Clavenar Virtual and Goal Machines

### 32.1 Native OS as a specialized guest

Clavenar Virtual is a way to deliver our own kernel without asking users to replace their host OS. Each VM runs Clavenar's native kernel, userland, capability system and agent runtime. The Linux host schedules the virtual CPUs and enforces the outer VM resource limits; the guest schedules its own processes and agents. A host-side control plane and service brokers manage the goal's outer authority and lifecycle.

```mermaid
flowchart TB
    accTitle: Goal Machine management and compute isolation
    accDescr: The SDK and clavenard use the Goal Machine Manager. Each of three example VMs runs its own Clavenar guest kernel, agents and tools with a separate restricted VMM worker on the host.
    Client["clavenard / SDK"] --> Manager["Goal Machine Manager"]
    Manager --> A["Goal VM A<br/>Agents and tools<br/>Clavenar guest kernel"]
    Manager --> B["Goal VM B<br/>Agents and tools<br/>Clavenar guest kernel"]
    Manager --> C["Goal VM C<br/>Agents and tools<br/>Clavenar guest kernel"]
    A --> WA["Restricted VMM worker A"]
    B --> WB["Restricted VMM worker B"]
    C --> WC["Restricted VMM worker C"]
    WA --> Backend["QEMU/TCG or a Linux/KVM backend"]
    WB --> Backend
    WC --> Backend
    Backend --> HW["Host hardware"]
```

**Figure 32.1a.** Each Goal Machine has a guest kernel and a dedicated VMM worker.

```mermaid
flowchart LR
    accTitle: Mediated services for each Goal Machine
    accDescr: Each VM has an authenticated service channel to host brokers for inference, MCP, approval, artifacts and audit.
    VM["Each Goal VM"] --> Channel["Authenticated<br/>service channel"]
    Channel --> Brokers["Host service brokers<br/>Inference · MCP · approval<br/>Artifacts · audit"]
```

**Figure 32.1b.** Each VM reaches its authorized services through an authenticated channel to the host brokers.

The system can eventually operate in three VM isolation modes: one VM for cooperating agents in a trust domain; one VM per independent agent; or one VM per goal with multiple agents and conventional tools inside it. The last is the recommended first commercial product hypothesis: a disposable **Goal Machine**. Guest-level protection limits what processes inside a machine can do; outer virtualization isolates separate machines. A machine may outlive an individual process or inference request, but its authority is tied to a bounded goal lease. A Goal Machine initially executes Clavenar-native tools and mediated services, not arbitrary Linux ELF binaries, full Python environments or existing Linux compilers. Use a Linux sandbox/microVM backend where a workload requires these dependencies; disclose which guest kernel is executing it.

### 32.2 QEMU TCG versus KVM

QEMU TCG translates RV64 guest instructions on an AMD64 development host. It is an excellent debugging and CI platform but is not the expected high-density deployment mechanism on AMD64. QEMU can also use KVM to run matching-architecture guests with hardware-assisted virtualization. Most ordinary guest instructions then execute directly on the physical CPU, with VM exits and device handling managed by the VMM and KVM.

| Host | Guest | Initial approach |
|---|---|---|
| AMD64 | RV64 | QEMU TCG emulation |
| AMD64 | AMD64 | QEMU/KVM with accessible hardware virtualization |
| RV64 | RV64 | QEMU/TCG or KVM where hardware, kernel and platform support it |

AMD64 means x86-64, including compatible Intel processors. KVM availability depends on the host kernel, processor, permissions and cloud/nested virtualization policy. An AMD64 port is necessary for efficient native guest execution on AMD64 but does not by itself make Clavenar compatible with every VMM or boot protocol.

Core 0.11.84 can save and restore offline goals on QEMU's AMD64 `microvm` machine. The managed path boots a measured PVH ELF and initrd with a pinned qboot ROM and uses the serial console and RamFS. Local TCG and KVM checks recovered suspended execution and queued WASI replies. Core 0.11.85 compared PC and microVM leases in eight runs with two executor identities on one Linux host. The signed reports preserve the selected emulator, firmware and resource measurements for each boot. [microVM launch](https://github.com/clavenar/core/blob/9034b2f7/README.md#run-an-offline-amd64-microvm) · [Virtual recovery](https://github.com/clavenar/core/blob/e983ffb8/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot) · [Signed measurements](https://github.com/clavenar/core/blob/06e1f272/docs/qemu-walkthroughs.md#compare-a-packaged-wasi-command-in-signed-shards)

Core 0.11.98 ran packaged integer, floating-point, SIMD and preopened-file WASI workloads with a pinned Firecracker executable on AMD64/KVM. The same signed AMD64 release published an owner-approved RamFS journal through modern VirtIO MMIO. Fresh Firecracker and QEMU PC guests recovered the approved bytes through read-only disks. [Firecracker launch and publication](https://github.com/clavenar/core/blob/2aa935cc/README.md#run-an-offline-amd64-microvm)

Core 0.11.104 retains Firecracker device state, guest memory, boot files and an optional approved read-only journal in a private snapshot package. Local verification of eleven QEMU and Firecracker profiles checked the restored preopened-file WASI reply and its import inspection against the signed release. Core 0.11.106 adds a fresh Firecracker restore to the Ubuntu release workflow and retains its typed reply. The Firecracker snapshot profile targets restoration on the same host. [Snapshot collection and replay](https://github.com/clavenar/core/blob/64ae5342/README.md#verify-one-deployment-revision)

Core 0.11.108 lets an installed Hosted daemon launch a measured offline Firecracker Goal Machine. Core 0.11.109 adds its packaged WASI runs to paired qualification. Core 0.11.111 verifies cold checkpoint handoffs across Firecracker and QEMU KVM. The signed result binds the source checkpoint, read-only inspection, terminal disposition and single recovery claim. [Hosted Goal Machine profiles](https://github.com/clavenar/core/blob/3a10addd/README.md#verify-the-hosted-kvm-goal-machine) · [Paired WASI and checkpoint verification](https://github.com/clavenar/core/blob/b3a37276/README.md#verify-one-deployment-revision)

### 32.3 Minimal virtual hardware and bridge

| Device / facility | Purpose |
|---|---|
| Virtual CPU, RAM, interrupt controller and timer | Boot, paging, scheduling, deadlines |
| UART/console | Boot diagnostics, interactive development |
| VirtIO-console/serial or vsock | Dedicated host service transport; choose based on supported platform |
| VirtIO-block | Persistent or scratch storage when required |
| VirtIO-rng | Trusted entropy input on supported platforms |
| VirtIO-net | Optional native networking, not required for Goal Machines |
| VirtIO-fs, balloon, vTPM | Later, only if security/operational needs justify them |

The RV64 broker runs the guest with `-nic none`. After building the kernel, run this command at the Linux prompt in the Core repository.

```sh
python3 platforms/qemu-riscv64-virt/host_bridge.py --budget-units 2
```

The broker starts QEMU, creates a private Unix socket and connects it to port 0 of a modern VirtIO console. After a successful guest–host handshake, the UART prints `host bridge ready` and then the `clsh>` prompt. This command exercises the mock planner. Broker options select local Ollama or the approved host MCP fixture. The host reserves each request against its own session budget and records the outcome in SQLite. [Bridge and boot handshake](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#probe-the-qemu-host-bridge) · [Budget and journal walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#run-a-host-backed-mock-plan)

The production Goal Machine design binds the channel to a short-lived authenticated machine lease. The host must enforce aggregate limits independently of guest-supplied identifiers and authorize each external operation. Future approval, artifact and credential services require their own scoped operations. A guest with no NIC can still send data through its permitted services.

The AMD64 PC can use QEMU's direct PVH loader or start through OVMF with the boot ISO. The firmware path uses GRUB Multiboot2 to load the same kernel and portable archive. Core verification boots the ISO as both optical media and USB mass storage, runs the pinned classifier, and reboots with the same VirtIO journal mounted read-only. [AMD64 firmware boot](https://github.com/clavenar/core/blob/4169c41423cbe12f22db50f301167ec6411e46a9/README.md#boot-the-amd64-uefi-image)

### 32.4 Goal Machine contract and lifecycle

```yaml
goal:
  objective: Review a repository and propose fixes
  agent_definition: developer@1.0.0
machine:
  architecture: amd64
  isolation: vm
  memory_mib: 128
  vcpus: 1
  deadline_seconds: 600
  network: none
capabilities:
  repository: read_only
  workspace: private_write
  inference: approved_model
  mcp: [approved_repository_read]
budget:
  tokens: 50000
  tool_calls: 100
  max_cost_usd_micros: 2000000
  child_agents: 2
transaction:
  commit_requires_approval: true
```

Illustrative values are not measured resource requirements. Goal Machines should be image-versioned, resource-bounded and individually identifiable.

1. Authenticate the requester and resolve a signed/versioned guest image and agent definition. Validate the goal's requested policy against actual authority and backend features.
2. Reserve host resources and inference/action budgets; establish a scoped machine lease, private input snapshot/workspace, per-VM channels and audit identity.
3. Start a restricted VMM process and boot the guest. Establish the service session and deliver only the authorized goal configuration, not unrestricted host credentials.
4. Run native guest processes, agents and tools. The guest enforces fine-grained capabilities and quotas; the host brokers independently enforce aggregate machine authority and costs. Monitor both planes.
5. Return artifacts, a transaction diff and attributable audit records via mediated channels. Treat guest-provided files and metadata as untrusted; validate paths, links, sizes and formats on the host.
6. The trusted host storage service owns publication. A reviewer with a separate live commit grant can review a retained diff after guest execution ends. Goal cancellation or expiry invalidates pending publication as specified in Section 6.2.
7. On completion, cancellation or deadline, revoke the machine lease, refuse new external operations, terminate the VMM and remove temporary data according to retention policy. Preserve accounting and authorized audit records, reconcile pending external operations and release host allocations.

A VM is not an autonomous transaction covering the entire external world. VM destruction cannot undo external API effects or cancel an already accepted remote operation unconditionally. Host lifecycle and budgets must remain authoritative across guest snapshots, restarts and replays.

### 32.5 VM manager and snapshots

`clavenar-vmd` manages versioned VM images, per-VM worker processes, resources, boot, console, service sessions and cleanup. For QEMU use a private QMP management channel and a narrowly scoped launcher. Never expose QMP to agents or give them generic VMM control. Apply cgroups and sandboxing to workers, minimize virtual hardware and prevent arbitrary host paths/devices from being selected by guest requests. A VMM crash should not grant additional authority or lose the host's billing and external-effect state.

```sh
clv vm create --arch riscv64 --memory 128MiB
clv vm start vm-42
clv vm console vm-42
clv vm inspect vm-42
clv vm destroy vm-42
# Preferred end-user API: manager chooses the VM backend.
clv goal run --isolation vm review-project.yaml
```

Commands are proposed CLI contracts. Distinguish logical agent checkpoints, filesystem snapshots and full VM checkpoints (RAM, vCPU and supported device state). Full VM restore requires compatible VMM/guest/platform state, quiescence of devices and defined behavior for outstanding host requests. Before resuming, re-establish authorization, reconcile in-flight effects, revoke obsolete session handles and restore only the remaining budget from a trusted host account. Never restore host spending limits from a guest snapshot. Migration and warm pools are later optimizations; wipe prior guest data, session identity and mutable resources before reusing a machine.

Core 0.10.23 verifies a full-machine QEMU snapshot for a single-vCPU guest with offline egress, no NIC, no host service transport and no block device. The verifier terminates the source guest, restores the same suspended child and RamFS contents, then resumes the child under its original egress policy. RV64 TCG, AMD64 TCG and AMD64 KVM pass on one Linux host. Core 0.10.25 can retain the kernel, VM state and measured QEMU runtime in a private directory. Independent restore checks their hashes against an approved manifest digest and compares the new runtime before loading the snapshot. [Retained offline snapshot](https://github.com/clavenar/core/blob/b704928295f91549f2514afe7dd454680531e47a/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot) [Offline snapshot experiment](https://github.com/clavenar/core/blob/a70d86fcdbf21c790e1a678110980489051b43f5/docs/qemu-walkthroughs.md#verify-an-offline-vm-snapshot)

Core 0.11.274 carries the whole-goal writable-page ceiling through the Virtual V0.6 logical checkpoint handoff. Core 0.11.280 also carries the shared helper ceiling. The launcher binds the selected ceilings to the retained pause and checks the resumed guest's budget before confirming completion. Read-only inspection leaves the claim available. The receiving guest must support the saved ceilings before taking the claim. Paired Confidential recovery includes both ceilings in the pause, inspection and terminal receipts. [Capped checkpoint handoff](https://github.com/clavenar/core/blob/8850018e9ca1eafcf1077f41afccb1d295c3ef64/docs/qemu-walkthroughs.md#keep-the-original-writable-page-ceiling)

### 32.6 Virtual delivery gates

| Release | Deliverable / exit gate |
|---|---|
| V0.1 | RV64 QEMU boot and reproducible image/build |
| V0.2 | Guest memory/process isolation and capability tests |
| V0.3 | Bounded, authenticated service transport; begin AMD64 bring-up |
| V0.4 | Real native guest agents using host inference/MCP, no NIC needed; durable host-side request and spending records |
| V0.5 | AMD64/QEMU/KVM Goal Machine MVP; launch, cancel, artifact review and no-bypass tests |
| V0.6 | Persistent/scratch block storage, durable artifact publication and recovery |
| V0.7 | Wider VM integration and optional native networking; no-NIC profile remains available (not a dependency of Goal Machines) |
| V0.8+ | Policy conformance and pinned cross-platform release evidence. VM checkpoint experiments, pools and alternate VMMs as justified |
| V1.0 | Supported hardened production deployment with independent review, tested isolation, resource control, recovery, documented platform matrix and operational procedures |

These revised virtual milestones supersede earlier suggestions to postpone AMD64 until late expansion. Native release v0.5 and Virtual V0.5 are intended convergence targets, not a requirement to delay RV64 releases if AMD64 slips.

## 33. AMD64 and a QEMU-independent Clavenar VMM

### 33.1 Strategic architecture priority

| Target | Role |
|---|---|
| RV64 | Reference design, QEMU development, research and future embedded hardware |
| AMD64 | Early second port, commercial Goal Machines on commodity servers, KVM and alternative VMMs |
| WebAssembly | Architecture-independent application format through a restricted runtime, not a CPU port |

Separate architecture-specific boot, interrupt entry, paging, context switching, syscall conventions, CPU-local state, timers and SMP support from common kernel logic. Keep portable capabilities, goals, budgets, IPC semantics, reflex bytecode and filesystem logic in shared code. Define architecture-neutral syscall numbers and fixed-width public types; actual register conventions differ. Hardware abstraction contracts must specify lifetime, alignment, memory ordering, interrupt/preemption and unsafe requirements. Avoid assuming RISC-V's memory ordering or trap behavior applies on another architecture.

| Facility | RV64 | AMD64 |
|---|---|---|
| Privilege | S/U mode | Ring 0 / ring 3 |
| Paging | Sv39 (initial) | Four-level long-mode paging (initial) |
| Syscalls | ecall / sret | syscall and appropriate sysret/iretq return |
| Trap setup | stvec, supervisor CSRs | GDT, TSS, IDT, syscall MSRs, exception stacks |
| Timers/interrupts | SBI/architectural timer, PLIC or AIA | APIC timer/interrupts and supported virtual clock |
| Boot | OpenSBI/QEMU virt | Compatible bootloader/firmware or direct VMM boot contract |
| Rust target | riscv64gc-unknown-none-elf | x86_64-unknown-none |

The QEMU PC boots the native kernel through PVH. It uses COM1, the 8259 PIC,
a calibrated TSC and CMOS clock. On kernel 0.4.99 the local APIC supplies one-shot
scheduler interrupts, with a PIT fallback. Idle guests arm their earliest outstanding
deadline and wake for device interrupts. Ring-three tasks have private page tables,
guarded stacks and separate x87/SSE state. VirtIO PCI and RV64 MMIO share
the queue and device drivers for entropy, block, console and networking.
Both machines enforce the same goal, filesystem and syscall contracts.

Kernel 0.4.55 packages the AMD64 kernel, pinned worker and WASI fixtures from
independent builds. The KVM verifier recovered a checkpoint and a reviewed
RamFS publication. Its no-NIC broker scenario used Ollama `qwen2.5:0.5b`
and a local MCP endpoint to exercise both publication and discard. Guest DNS
and certificate validation use a separate VirtIO-net profile. The managed bundle verifier now exercises a separate host wall-clock lease,
restricted QEMU worker, measured boot, guest publication, digest-bound owner
review and export. Revocation kills the broker and guest. An in-flight
external call retains its reservation. A delegated Linux cgroup enforces aggregate CPU bandwidth, memory and thread limits for the broker and guest. The owner also reconciles that group after supervisor loss. One digest-approved file can seed a fresh VM on either architecture. Its output requires a new owner decision and supports revocation or a review deadline. Independent isolation review remains open. [Machine resource enforcement](https://github.com/clavenar/core/blob/043af3d9f66df113425f1c66fa13435440383807/platforms/qemu-riscv64-virt/machine_resources.py) · [Artifact lifecycle](https://github.com/clavenar/core/blob/043af3d9f66df113425f1c66fa13435440383807/platforms/qemu-riscv64-virt/machine_artifact.py) [Managed native deployment](https://github.com/clavenar/core/blob/4d604d68146d9198f4aa264f11723724a1e84be2/docs/qemu-walkthroughs.md#run-a-disposable-goal-from-a-release) · [Native bundle verifier](https://github.com/clavenar/core/blob/ca782aeff5352403645f7f08fae2848b969804eb/tests/verify_native_bundle.py) · [AMD64 checks](https://github.com/clavenar/core/blob/ca782aeff5352403645f7f08fae2848b969804eb/tests/test_amd64.py)

### 33.2 Can we remove QEMU?

Yes, on a suitable Linux/KVM host running a compatible guest architecture. KVM is the Linux kernel's hardware virtualization facility, exposed via `/dev/kvm`. It does not, by itself, provide the complete userspace machine model, boot loader, device backends or lifecycle manager needed by a guest. QEMU is one VMM; Firecracker and Cloud Hypervisor are other examples of VMMs that can use KVM without QEMU. Our own Rust process could do so as well.

```mermaid
flowchart TB
    accTitle: Proposed direct-KVM backend on AMD64
    accDescr: The Clavenar guest runs under a Rust userspace VMM that handles boot, devices and the vCPU loop. The VMM uses Linux /dev/kvm and AMD64 hardware virtualization.
    Guest["Clavenar OS guest"] --> VMM["Clavenar VMM in Rust userspace<br/>vCPU execution loop, boot and devices"]
    VMM --> KVM["/dev/kvm · Linux kernel"]
    KVM --> Hardware["AMD64 hardware virtualization<br/>Intel VT-x or AMD-V"]
```

**Figure 33.2.** The optional Clavenar VMM supplies the userspace machine model. Linux KVM provides hardware-assisted virtualization.

The term **Clavenar VMM** denotes this optional native-host VMM, not the agent runtime, VM manager or a replacement for KVM. Removing QEMU does not remove Linux from the virtualization host; nor does it give us cross-architecture emulation. Continue using QEMU TCG for RV64 on AMD64 hosts. Keep QEMU/KVM as the first commercial virtualization backend so that custom VMM work does not delay Goal Machines.

### 33.3 Minimal VMM responsibilities and direct boot

Use the Rust `kvm-ioctls`, `kvm-bindings`, `vm-memory`, `vmm-sys-util`, `virtio-queue`, `event-manager` and other appropriate rust-vmm building blocks. An existing kernel loader may be useful if it supports the chosen executable and boot contract; do not assume a generic Linux loader understands a custom Clavenar image.

The initial direct-KVM experiment can be one vCPU with fixed RAM, a simple debug console and no network. The VMM opens `/dev/kvm`, checks API version and required capabilities, creates a VM and allocates/registers host memory as guest physical memory. It loads a validated kernel image into guest RAM, initializes architectural state and creates a vCPU. On AMD64, define a versioned direct-boot ABI: image layout/entry, memory map and reserved ranges, page-table assumptions, stack, CPUID features, register arguments, interrupt/timer configuration and boot information. Validate ELF segment bounds and overlap; do not confuse guest virtual and physical addresses. A firmware-free boot is feasible because we control both kernel and VMM, but must be implemented and tested explicitly.

The VMM configures KVM's supported interrupt-controller/timer facilities, executes vCPUs using `KVM_RUN` and handles exits that need userspace action. It supports required I/O port reads/writes, MMIO, shutdown and errors; add interrupts, entropy, storage and a service transport incrementally. A `HLT` exit is not inherently guest shutdown: a running OS may idle pending interrupts. Treat explicit shutdown, halt/wakeup, interrupted host execution and fatal errors separately. Multi-vCPU execution, device concurrency, dirty-page tracking and snapshots are later tasks.

```rust
// Schematic only: boot memory, registers, devices and error handling omitted.
use kvm_ioctls::{Kvm, VcpuExit};

let kvm = Kvm::new()?;
let vm = kvm.create_vm()?;
// Allocate/register guest memory; load image; configure platform and interrupt state.
let mut vcpu = vm.create_vcpu(0)?;
// Configure CPUID, special registers, general registers and boot state.
loop {
    match vcpu.run()? {
        VcpuExit::IoOut(port, data) => devices.io_write(port, data)?,
        VcpuExit::IoIn(port, data) => devices.io_read(port, data)?,
        VcpuExit::MmioWrite(addr, data) => devices.mmio_write(addr, data)?,
        VcpuExit::MmioRead(addr, data) => devices.mmio_read(addr, data)?,
        VcpuExit::Hlt => wait_for_interrupt_or_stop()?,
        VcpuExit::Shutdown => break,
        other => handle_supported_exit_or_fail(other)?,
    }
}
```

This is a design sketch, not a runnable VMM. The minimal virtual platform should use standardized VirtIO devices when practical. Omit unneeded VGA, USB, audio, firmware and legacy PC components rather than recreating QEMU. Multiplex inference, MCP and artifact services over a single well-defined communication channel; no custom CPU instruction or separate inference device is required. Define platform-specific device discovery and a boot ABI independently of the common Clavenar syscall ABI.

### 33.4 Backend selection and security

| VMM backend | Role |
|---|---|
| QEMU/TCG | Cross-architecture kernel development and CI |
| QEMU/KVM | First accelerated AMD64 Goal Machine backend |
| QEMU `microvm` | Measured AMD64 offline profile on TCG and KVM, with a retained qboot ROM for recovery |
| Firecracker | Measured offline AMD64/KVM Goal Machines, same-host VM snapshots and cold checkpoint handoff |
| Clavenar VMM/KVM | Optional purpose-built VMM after evaluation |
| Other KVM VMMs | Evaluate only for demonstrated deployment needs |

A VMM backend interface should expose features for image boot, create/start/stop, resource limits, service channel, optional snapshots and destroy. Unsupported mandatory features cause rejection. Firecracker is not automatically able to boot any custom ELF or disk image: implement its required boot protocol, virtual hardware and guest drivers first. Reuse an established VMM unless the dedicated VMM has a clear measured advantage.

Treat all guest RAM, MMIO, I/O, virtqueue descriptors and service messages as hostile inputs. Validate bounds, sizes, arithmetic, descriptor chains, resource ownership and state transitions; prevent unbounded queue processing and resource exhaustion. Avoid raw pointers into mutable guest-controlled structures without a validated access model. Isolate each VMM worker with minimal host privileges, restricted host file descriptors, appropriate sandboxing and cgroups; avoid embedding provider credentials into the VMM. The trusted host gateway validates the complete operation independently of the guest kernel and prevents generic host access. A VMM compromise remains a serious boundary failure; KVM, host Linux, device code and brokers all belong in the threat model. Fuzz device and protocol parsers, test adversarial guests and seek independent security review before production use.

### 33.5 Implementation and evidence gates

1. RV64/QEMU reference kernel and portable HAL.
2. AMD64 boot, paging, trap entry, timers and isolated user processes (begin v0.3).
3. AMD64 native goal/tool conformance on QEMU/KVM, bridge and Goal Machine lifecycle (target V0.5).
4. Benchmark against a minimal equivalent Linux guest and assess customer needs.
5. Evaluate Firecracker or other existing VMM compatibility.
6. Prototype direct KVM boot using a small Rust VMM, single vCPU, console and explicit guest boot ABI (optional V0.8+ work).
7. Add only necessary devices and host service transport; demonstrate equivalent isolation and lifecycle behavior.
8. Compare QEMU/KVM and Clavenar VMM/KVM on identical guest images, hardware, device profiles and workload. Measure boot-to-ready time, per-VM resident memory (including VMM), CPU and I/O overhead, tail latency, concurrency, failure recovery and security/maintenance burden.
9. Invest in hardening, snapshots and deployment only if the measured improvements justify maintaining another privileged component.

Both KVM backends use hardware-assisted CPU execution; removing QEMU does not inherently make guest CPU instructions faster. Potential gains are smaller VMM footprint, fewer device interfaces, direct boot and tighter lifecycle integration. QEMU's maturity, tooling and portability are significant advantages. A new VMM is a research/optimization option, not a promised performance or security improvement.

Reference starting points (verify current API versions and platform requirements during implementation):

- [Linux KVM API](https://docs.kernel.org/virt/kvm/api.html)
- [QEMU system documentation](https://www.qemu.org/docs/master/system/index.html)
- [rust-vmm ecosystem](https://github.com/rust-vmm/rust-vmm)
- [rust-vmm KVM bindings and VM creation API](https://docs.rs/kvm-ioctls/latest/kvm_ioctls/struct.Kvm.html#method.create_vm)
- [Firecracker](https://github.com/firecracker-microvm/firecracker)
- [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor)

## 34. Shared inference service and networking strategy

### 34.1 Inference is a managed service, not a kernel HTTP client

External LLM providers generally expose HTTPS APIs. MCP's local stdio transport does not require networking; remote MCP and cloud inference do require networking somewhere, but that does not have to be in the guest. Preserve one provider-independent `modeld` contract across deployment modes.

```mermaid
flowchart LR
    accTitle: Inference routes by deployment mode
    accDescr: Hosted modeld can use a provider or local engine. A mediated guest calls host modeld over an authenticated channel. Standalone remote inference uses the native network stack. Native and Hosted can also use a local model engine.
    Virtual["Virtual (mediated)<br/>Guest modeld"] -->|authenticated<br/>service channel| Host["Host modeld"]
    Host --> Provider["Provider HTTPS API"]
    Native["Native standalone<br/>Native modeld"] --> Stack["Native HTTP/TLS<br/>and TCP/IP"] --> Provider
    Hosted["Hosted remote inference<br/>Linux modeld"] --> Provider
    Local["Local inference<br/>Native or hosted modeld"] --> Engine["Local model engine"]
```

**Figure 34.1.** A mediated guest sends inference requests through the host broker. A standalone guest can contact the provider using its own network stack.

| Mode | Networking required for inference |
|---|---|
| Hosted | Linux supplies networking for remote providers. |
| Virtual, mediated | The host supplies TCP/IP. The guest uses the service channel. |
| Native standalone | The guest needs TCP/IP for a remote HTTPS provider. |
| Local inference | A local engine can run offline. |

Implement a deterministic mock first. Next, implement real provider adapters in the hosted broker. Reuse those adapters for virtual guest requests rather than maintaining separate provider-specific guest protocols. Port or adapt the service to native user space once the networking and runtime dependencies exist. A commercial no-NIC Goal Machine can retain the mediated transport even after the standalone release. The model API, credential provider and actual inference engine remain replaceable.

```rust
// Conceptual asynchronous service contract (poll is nonblocking).
pub trait InferenceProvider {
    fn submit(&mut self, request: AuthorizedInferenceRequest)
        -> Result<RequestId, InferenceError>;
    fn poll(&mut self, id: RequestId)
        -> Result<InferenceStatus, InferenceError>;
    fn cancel(&mut self, id: RequestId)
        -> Result<CancelStatus, InferenceError>;
}
```

Use an opaque model handle and authorized request context, not a provider URL or API key supplied by the agent. Define message, tool-call, streaming chunk, usage and error formats, bounded buffering, backpressure and timeout semantics. The guest-host channel may multiplex model, MCP, artifact, approval and audit services with length-delimited versioned frames and request IDs. Authenticate requests to the machine lease, derive goal authority from trusted state, reserve maximum permitted usage before dispatch, reconcile observed usage, handle cancellations and unknown outcomes, and ensure retries cannot replenish a budget. If the provider cannot bound the charge, the broker rejects requests subject to a hard cost ceiling (Section 9). API credentials remain in trusted brokers, never in an agent definition or guest image. Model and tool output is untrusted content.

### 34.2 Native networking at v0.7

On the private QEMU link, the user-space `netd` uses smoltcp and the kernel’s VirtIO-net driver to answer ARP and IPv4 pings and to echo UDP and TCP. The `http-probe` build also issues a plain `GET /probe`. [Ethernet and IP](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exchange-an-ethernet-frame-over-virtio-net) · [HTTP](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-http-response-over-native-tcp)

With `tls-probe`, the kernel admits a live agent’s request after `netd` acknowledges startup. Each grant admits one operation. The build profile supplies the guest address and prefix, resolver, optional gateway and up to eight HTTPS peers. Each peer has a hostname, pinned IPv4 address, port and DER trust anchor. `goal create --https-peer PEER` selects primary (the default), secondary, tertiary, quaternary or `peer5` through `peer8`. `goal status --https` reports the selection, unused grants and configured timeout. [Network profile](https://github.com/clavenar/core/blob/5a975dbbdb59681bec9ca862981930f9e9a211a0/README.md#configure-a-native-network-profile)

The kernel binds the request ID to the launch and peer. The exchange deadline is the earlier of the goal deadline and the peer timeout measured from admission (1–5000 ms, default 5000). A request still queued when the peer timeout expires triggers service recovery. Earlier goal expiry or cancellation removes queued work and preserves the restart allowance. For claimed work, `netd` has 250 ms after expiry or caller cancellation to acknowledge socket cleanup. Missing that deadline triggers recovery.

Before sending HTTP, `netd` checks the DNS answer against the pinned IPv4 address and verifies the peer’s hostname and certificate chain. The default fixture uses `probe.clavenar.test:8443` at `192.0.2.3`, VirtIO RNG for entropy and the guest RTC for certificate dates. [Authority and frame I/O](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#goal-authorized-https) · [Network profile](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#configure-a-native-network-profile)

The goal owner can set shared allowances with `--https-tx-bytes N` and `--https-rx-bytes N`. Queue acceptance charges a sent frame. A successful copy to the service charges a received frame. Both use the full Ethernet length and stop scoped frame I/O when the next frame exceeds the remaining balance. `goal budget` shows live balances. `goal budget --last-closed` shows the last closed goal’s final balances. An omitted allowance is unlimited and still counts traffic. Guest-only denial happens before request admission. [HTTPS frame ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#goal-authorized-https)

The QEMU fixture compares these charges with frames on the link, verifies that a 192-byte allowance stops the next frame after DNS and the TCP SYN, and verifies that a 128-byte receive allowance admits the DNS reply but drops the following TCP SYN-ACK. A fresh goal connects afterward. Separate runs reject the primary address and CA when the goal selects the secondary. [Peer selection walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal)

The `tls` fixture launches HTTPS GET, MCP initialization, tool discovery and tool invocation under separate guest-only goals with valid grants and a finite transmit allowance. For each denial the fixture matches the child in the audit and checks that the reply requires explicit display. The link carries zero frames and the full 32,768-byte allowance remains available. An ordinary GET completes on the same link. [TLS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)

For a peer using MCP 2025-11-25, the initialization grant covers the initialize request and its notification. Discovery adds `tools/list` and validates one descriptor with one or two required scalar arguments. The profile pins the tool name and each argument's name, type and value. Defaults are `text.search`, `pattern` and the string `Hello`. An invocation grant covers those steps and one `tools/call`. The decoded result must fit the peer's configured ceiling of 1–64 bytes, and queuing it spends its length from the goal reply allowance. A GET can use an exact expected body or a bounded plain-text reply. [Network profile](https://github.com/clavenar/core/blob/9751b13553c38a2b24345df3a873439f9630430c/README.md#configure-a-native-network-profile)

For a peer using MCP 2026-07-28, the initialization grant checks `server/discover`. Discovery and invocation use per-request metadata and the same pinned search schema. A required bearer token is bound to the selected peer, goal and one authorized exchange. [Mixed-version MCP fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exercise-mcp-2026-07-28) · [Authenticated native MCP](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#authorize-one-native-mcp-exchange)

The Linux route walkthrough attaches QEMU's VirtIO NIC to TAP and uses Linux forwarding between two isolated subnets. The guest resolves the peer through dnsmasq and sends the four MCP POSTs directly to Uvicorn over TLS. The walkthrough captures the approved call, a DNS pin mismatch, a leaf from an untrusted CA and transmit-budget exhaustion. The guest's transmit counts match the captured guest Ethernet bytes. [Linux route walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#call-mcp-across-a-linux-route)

| Layer | Remaining standalone scope |
|---|---|
| Device and IP configuration | Validate static address, resolver and route configuration on additional deployed networks. Physical NIC drivers require board-specific support and DMA isolation. |
| HTTPS | Extend the approved request shapes and define response limits for each new operation. |
| Services | Extend the supported subset of approved tool schemas and the bounded inference contracts as needed. Keep credentials in trusted user-space services. |
| Policy and accounting | Admit additional operations through scoped grants. Check each new connection and redirect against destination policy. Extend traffic accounting to additional approved services. |

In the standalone design, agents request network operations through `modeld` and `mcpd`. Conventional applications can request scoped network authority. Confidentiality policies also require trusted data provenance and explicit declassification at egress. [smoltcp project](https://github.com/smoltcp-rs/smoltcp)

## 35. Agent definitions, instruction hierarchy and portable packages

In the proposed Native architecture the kernel binds local execution contexts and handles to authenticated identities and goals. The runtime pins the agent definition hash and interprets its instructions. Hosted and Native can use the same definition when the backend supports its dependencies and required guarantees. The runtime verifies package identity and requests authority from the trusted authorizer.

```mermaid
flowchart LR
    accTitle: Definition and runtime directories for the diagnostics agent
    accDescr: The reviewed package under /etc contains the manifest, instructions and supporting files. Writable agent state, memory, checkpoints, history, metrics and audit live under /var/lib.
    Definition["/etc/clavenar/agents/diagnostics/"] --- Files["agent.toml · INSTRUCTIONS.md<br/>PERSONALITY.md · CONSTRAINTS.md"]
    Definition --- Dirs["skills/ · workflows/ · policies/<br/>tools/ · reflexes/ · tests/"]
    Runtime["/var/lib/clavenar/agents/diagnostics/"] --- Data["state/ · memory/ · checkpoints/<br/>history/ · metrics/ · audit/"]
```

**Figure 35.** The diagnostics agent has a reviewed definition under `/etc/clavenar/agents/diagnostics/` and writable runtime data under `/var/lib/clavenar/agents/diagnostics/`. The definition includes these example files.

| Package directory | Files |
|---|---|
| `skills/` | `log-analysis.md`, `memory-diagnostics.md` |
| `workflows/` | `diagnose.yaml` |
| `policies/` | `capabilities.toml`, `network.toml`, `approvals.toml` |
| `tools/` | `native.toml`, `mcp.toml` |
| `reflexes/` | `failure-monitor.yaml` |
| `tests/` | `scenarios.yaml` |

Separate immutable reviewed instructions and manifests from writable memories and runtime state. Retain provenance, package versions, skill hashes and the policy version used by each goal. Agent memory, remote tool output, MCP resources and external documents are untrusted context rather than higher-priority instructions.

```toml
# Proposed manifest syntax, not a published standard.
[agent]
name = "diagnostics"
version = "1.0.0"
persistent = true

[instructions]
system = "INSTRUCTIONS.md"
personality = "PERSONALITY.md"
constraints = "CONSTRAINTS.md"

[model]
provider = "approved-default"
max_context_tokens = 32768

[budget]
cpu_time_ms = 30000
memory_mib = 64
tokens_per_goal = 50000
tool_calls_per_goal = 100
max_child_agents = 2
max_cost_usd_micros = 1_000_000

[events]
subscribe = ["service.failure", "memory.pressure"]

[security]
default_policy = "deny"
transactional = true
allow_self_modification = false
```

All numbers are illustrative requested limits and must be validated against the actual grant. The instructions might specify evidence collection, deterministic tool preference, root-cause investigation, escalation and verification procedures. Load task-relevant skills selectively; skills cannot confer additional authority. Structured workflows can coordinate deterministic tool steps, model analysis, operation-specific approval, authorized action and verification. Inheritance/templates reuse instructions and settings but must not amplify capabilities. A supervisor can authorize definition updates; running goals pin their definition version by default, while policy revocations take effect immediately.

| Layer | Function / enforcement |
|---|---|
| Kernel invariants | Non-overridable memory protection and resource authority |
| Organization policy | Enforced by trusted policy brokers and kernel restrictions |
| Agent definition | Reviewed role, instructions, skills and requested settings |
| Supervisor and current goal | Authorized task and additional constraints |
| Environmental context and memory | Untrusted observations, never independent authority |

Use Markdown/TOML and a structured workflow format initially. Later, a signed `.clv` agent package could include instructions, workflows, native or Wasm components, schemas, reflex definitions and tests. A package registry could support provenance, version pinning and review of permission requests before installation. An optional Agent Definition Language (ADL) may compile into prompt text, typed policy requests, workflow definitions, budgets and verified reflex bytecode. Do not implement a custom language until common semantics and security tests are stable.

Test definitions against deterministic scenarios and recorded model responses; evaluate proposed reflexes before approval. Store version hashes and decisions for auditing, but do not claim access to hidden model reasoning. Logical checkpoints should retain compatible state and authority references, not bypass revocation or restore consumed budgets.

## 36. Commercial positioning and validation

### 36.1 Product strategy

Clavenar is infrastructure for autonomous intelligence, not a general-purpose Linux replacement. The most promising near-term commercial hypothesis is secure goal-scoped execution, initially on Linux and then using native Clavenar Goal Machines on existing AMD64 servers. Native OS development remains the primary engineering objective; the hosted implementation reduces adoption friction and contributes shared components and a strong comparison baseline.

| Product | Proposed value |
|---|---|
| Clavenar OS/Core | Open kernel, agent model, SDK and reference implementation |
| Clavenar Hosted | Existing Linux application compatibility, goal-scoped sandboxing and agent services |
| Clavenar Virtual | Native guest OS, disposable Goal Machines and mediated host access |
| Clavenar Guard | MCP and tool authorization, inference/data policies and audit gateway |
| Clavenar Cloud / Enterprise | Managed or private execution, fleet management, identity, compliance tooling and support |
| Clavenar Edge / Bare Metal | Dedicated autonomous devices, industrial integration and hardware partnerships |

Prefer a permissive open-source core, provisionally Apache 2.0 for its explicit patent grant and commercial interoperability, subject to dependency/license review. Keep essential enforcement, protocols and SDKs inspectable; do not reserve fundamental security for paid editions. Commercial differentiation can come from management, operations, support, integrations, validated releases, private deployment and managed execution. Consider MPL 2.0 if reciprocity for modified covered files becomes important. Establish contribution governance, a vulnerability disclosure process, dependency policy and trademark clearance. These are recommendations, not an assertion that the code has already been licensed or the brand cleared.

Target design partners with constrained agent execution needs: repository review, private enterprise automation, data processing, incident diagnostics or industrial monitoring. Start with read-only repository analysis and staged report/file generation using native utilities and approved external services; full coding workloads requiring a conventional Linux toolchain can use Hosted until a compatible native toolchain exists. Dedicated bare-metal hardware and robotics are later opportunities; safety-critical physical control requires independent deterministic safety mechanisms and relevant assurance. Interview prospective customers, determine the inadequacies of their existing Linux-based tools, and prioritize a narrowly defined paid pilot. Prices and demand need validation; no revenue forecast is assumed.

### 36.2 Concrete proof of value

The value proposition is not exclusive features inaccessible to Linux. It is the integration of goal descriptors, capability revocation, bounded delegation, transactional publication, accountable tool/inference usage and verified reflexes into one execution contract, potentially with lower overhead or simpler security assurance. Hosted should use existing mature Linux primitives instead of reproducing them. Native should prove whether a smaller specialized guest kernel produces measurable incremental value.

Use the common evaluation protocol in Section 25 for all claims, including comparisons against a hardened Linux agent runtime and a minimal Linux/KVM guest. Section 26.3 supplies the security invariants. The commercial pilot should demonstrate a bounded goal, at least one useful approved tool, a denied prohibited action, staged results, cancellation and auditable costs. For customer discovery, measure time to deploy and maintain policy, actual completion rate and the cost of obtaining equivalent security guarantees. Establish a measurable advantage before investing in a custom VMM, broader hardware support or production multi-tenancy.

Compare QEMU/KVM, alternative VMMs and any custom Clavenar VMM only after equivalent guest functionality exists (Section 33.5). Record remaining trust assumptions and failures; do not extrapolate theoretical RAM-based VM density into production capacity. The business case for a custom VMM must exceed its ongoing maintenance and security assurance costs.

**Strategic conclusion:** RISC-V establishes the reference architecture and enables hardware research; AMD64 enables commercial hardware-accelerated native guest deployments; Hosted opens the existing Linux ecosystem; Virtual delivers the actual Clavenar kernel without OS migration; Bare Metal enables standalone and embedded use. Goal Machines are the proposed product unifying native OS innovation and practical adoption. A dedicated VMM is a later conditional investment, not another prerequisite on the critical path.

## Appendix A — Glossary

| Term | Meaning in Clavenar |
|---|---|
| ABI | Application Binary Interface: machine-level calling, layout and syscall conventions. The common logical API can map to different architecture-specific ABIs. |
| Agent | Persistent autonomous identity that may execute through one or more processes over its lifetime. |
| Goal descriptor | Protected handle to a goal's authorized scope, lifecycle, resource budget, delegated work and transaction references. |
| Goal contract (GCEA) | Authorized, versioned constraints on a goal's effects, limits and required checks. Resource handlers enforce them at dispatch and publication. |
| Capability | Kernel-managed or trusted-broker-managed handle granting specified rights to a resource; not an MCP feature flag. |
| HAL | Hardware abstraction layer separating generic kernel mechanisms from CPU and platform details. |
| Sv39 | RV64 three-level virtual memory scheme used for the reference kernel's address-space isolation. |
| SBI / OpenSBI | Supervisor Binary Interface and an open-source implementation, typically in RISC-V machine-mode firmware. |
| MCP | Model Context Protocol; user-space interoperability for tools, resources and context. It does not replace authorization. |
| modeld | Trusted inference broker providing provider routing, credentials, requests and usage accounting. |
| Reflex / CAVM | Verified, bounded event-triggered policy; Clavenar Agent VM is the proposed restricted interpreter. |
| TCG / KVM | QEMU's dynamic translation engine / Linux's hardware virtualization interface. |
| VMM | Virtual machine monitor; manages a guest's memory, CPUs, virtual devices and lifecycle. QEMU is one example. |
| Goal Machine | An isolated VM running the native Clavenar OS for a bounded goal, using host-mediated services where appropriate. |
| TCB | Trusted computing base: all components whose correct operation is needed for a specific security guarantee. |
| Checkpoint / snapshot | Saved execution or storage state; does not rewind external services or already incurred spending. |
| WASI | WebAssembly System Interface: portable host interfaces for Wasm components. |

## Appendix B — Implementation decision checklist

Before expanding beyond the current release gate, record the supported platform/profile, ABI or protocol version, threat assumptions, actual enforcement points, expected failure behavior, reproducible tests and observed results. Keep a dated architecture decision record for significant changes. In particular:

- **Native v0.1:** prioritize boot reliability, complete trap handling, page allocation, address-space isolation, safe user copying and independently compiled programs.
- **Native v0.2–v0.4:** freeze the minimal goal/capability semantics and define authorization, cancellation, budget and publication conformance tests before attaching real models or external tools.
- **Virtual V0.5:** require AMD64/KVM guest conformance, a restricted host service channel, machine lease revocation, artifact handling and reproducible teardown. Do not require native guest TCP/IP or a custom VMM.
- **Native v0.5:** migrate only justified reflex actions to the kernel after verifier, helper and event-rate tests; keep ordinary policies in user space.
- **Production:** declare a supported security profile, verify all mandatory guarantees across the relevant trust boundary, obtain independent review and maintain a vulnerability response and release process.

Broader hardware support, larger local models and additional VMM work depend on demonstrated need and measured results. The authoritative release sequence remains Section 23.
