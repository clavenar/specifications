# Clavenar — Repository Layout

**Document revision:** 0.223\
**Date:** 5 December 2026\
**Organization:** `clavenar`  
**Primary repository:** `clavenar/core`  
**Website:** `clavenar.io`  
**Related document:** [Clavenar — Architecture and Vision](../architecture/architecture-and-vision.md)

Section 2.1 maps the Native, Hosted and Virtual code at Core 0.11.288 and `clv-abi` 0.0.268. The detailed RV64 tree records kernel 0.4.0, and the build walkthrough preserves the 0.3.46 commands at Core revision `13db707`. The target trees describe planned components. [Current Core tree](#21-current-core-tree) · [Historical build and boot](#131-build-and-boot-the-rv64-prototype)

> One execution model, multiple deployment environments, a shared security contract.

## 1. Repository strategy

Clavenar has three deployment modes. Native is the Rust kernel and userland shared by Bare Metal and Virtual.

- **Bare Metal** runs the native kernel directly on a physical board. Current HiFive Unleashed boot and storage qualification uses the emulated board in QEMU. [Reference deployment profiles](https://github.com/clavenar/core/blob/main/ROADMAP.md#reference-deployment-profiles)
- **Hosted** runs a Linux daemon that owns goal records and supervises approved Linux or Wasm workers and the optional measured AMD64/KVM Goal Machine.
- **Virtual** runs the native kernel as a VM guest. RV64 boots on QEMU `virt` and AMD64 boots on the QEMU PC with TCG or KVM. The launcher can lease a disposable guest on either target and retain an artifact for the owner's review before export. [Managed goal lifecycle](https://github.com/clavenar/core/blob/20cbf3b9a4f61876fca369916a7eb20e0cbb1aa6/platforms/qemu-riscv64-virt/machine_lease.py)

Use a public engineering monorepo, `clavenar/core`, for the shared implementation. Keep the public specifications and website separate; split other repositories only when independent ownership, release cadence, distribution or access control warrants it.

Native OS development is the primary engineering objective. The QEMU host broker handles model inference and brokered MCP calls for guests that enable host services. The guest supports MCP over local stdio and can discover and invoke an approved tool over native HTTPS on the simulated QEMU link or through a Linux route with TAP. A build profile can approve up to eight peers, each with a pinned tool name and bounded reply. The goal owner selects a peer and can bound the bytes sent and received across all HTTPS grants on the goal.

### 1.1 GitHub organization

| Repository | Intended visibility | Stage | Responsibility |
|---|---|---|---|
| `clavenar/core` | Public | In use | Native kernel and userland, QEMU tooling, Hosted daemon and engineering tests. |
| `clavenar/specifications` | Public | In use | Canonical architecture and engineering layout, with space for normative security and protocol documents and ADRs. |
| `clavenar/website` | Public | Scaffold | Project site content, assets and documentation navigation. |
| `clavenar/registry` | Public | When packages stabilize | Agent, skill, workflow and tool package catalog; manifests, examples and distribution metadata |
| `clavenar/examples` | Public | When examples need separate maintenance | Tutorials, SDK integrations and deployment examples; initially keep them in Core |
| `clavenar/sdk-python` | Public | Independent SDK release | Python client SDK and language-specific packaging |
| `clavenar/sdk-typescript` | Public | Independent SDK release | TypeScript client SDK and language-specific packaging |
| `clavenar/research` | Public | As experiments justify it | Research papers, isolated prototypes and published benchmark studies |
| `clavenar/enterprise` | Private | When commercial extensions exist | Enterprise management, integrations, fleet governance and commercial reporting |
| `clavenar/cloud` | Private | When managed infrastructure exists | Hosted control plane, tenant management, managed Goal Machine orchestration and billing |
| `clavenar/infrastructure` | Private | When operational deployments exist | Infrastructure-as-code, release and production operations; secret references, never plaintext credentials |

The first three repositories form the bootstrap. The remaining names are proposals. Keep reference agents and the first language bindings in Core until independent ownership or distribution justifies a split.

## 2. Main repository: `clavenar/core`

### 2.1 Current Core tree

These entry points cover both native targets and the Linux, Wasm, QEMU KVM and Firecracker Hosted profiles. The Core 0.11.280 Ubuntu qualification checked eleven Virtual restores, 169 Native policy cases and 256 Native network cases. Offline verification checked fourteen goal creation layouts, the Hosted schema 33 switch and rollback, and both writable-page ceilings in the Virtual handoff. [Core 0.11.288 source](https://github.com/clavenar/core/tree/7eb3680cc236df8965bcd3fa93efcc5f9fdaebcb) · [Ubuntu qualification](https://github.com/clavenar/core/actions/runs/47533328821)

| Concern | Entry points |
| --- | --- |
| Native CPU support | `native/kernel/src/arch/riscv64/` and `native/kernel/src/arch/amd64/` own boot and traps. `native/kernel/src/scheduler/deadline.rs` selects deadlines for both. |
| RV64 firmware description | `native/kernel/portable/src/fdt.rs` validates RAM and device properties. `native/kernel/src/arch/riscv64/devicetree.rs` binds the boot hart’s console, PLIC, RTC and VirtIO transports to their firmware mappings. |
| Devices and recovery | `native/kernel/src/drivers/virtio/` selects MMIO or PCI. `native/kernel/src/boot_storage.rs` restores journals and `native/kernel/src/network.rs` supervises `netd` recovery. |
| Native file classification | `native/kernel/src/boot_files.rs` parses labeled boot files. `fs/ramfs.rs` stores the label on each file and filters directory names. `fs/ramfs/handles.rs` checks grants and `scheduler/goal/reads.rs` checks the live goal policy before copying data. The managed launcher pins the input in `boot_bundle.py` and verifies the workload receipt in `machine_goal.py`. |
| HiFive Unleashed devices | `native/kernel/src/drivers/spi_sd.rs` reads and writes card sectors. The portable `gpt.rs` and `fat16.rs` validate boot partitions and input. `boot_storage.rs` restores SD trees. `drivers/virtio/block/sd_target.rs` adapts the SD partition to the shared journal writer. `drivers/gem.rs` and `drivers/gem/dma.rs` handle PHY discovery, diagnostics and Ethernet frames. `drivers/ethernet.rs` dispatches the trusted network service's requests to GEM or VirtIO. |
| SD journal handoff | `platforms/qemu-riscv64-virt/unleashed_sd.py` builds and verifies the signed image, derives a private read-only layout and checks changes to a writable copy. `machine_lease.py` admits the seed and retains the verified journal for owner review. |
| Virtual Goal Machines | `platforms/qemu-riscv64-virt/host_bridge.py` launches either target. `qemu_native.py` selects the RV64 boards or AMD64 PC and microVM settings. `firecracker_native.py` starts offline AMD64/KVM guests with a pinned executable and VirtIO MMIO drives. `boot_bundle.py` verifies release metadata against the checksum manifest. `machine_lease.py`, `machine_resources.py` and `machine_record.py` handle leases, Linux cgroup limits and owner-side recovery. `uefi_media.py` verifies the kernel, archive and loaders inside the AMD64 ISO. |
| Release archives and approvals | `xtask/release_archive.py` packs and stages releases. `platforms/qemu-riscv64-virt/bundle_archive.py` handles bounded extraction for the Native launcher and both packagers. `release_qualification.py` authenticates paired reports. `release_withdrawals.py` verifies signed exclusions by release manifest digest. |
| Offline VM snapshots | `platforms/qemu-riscv64-virt/machine_snapshot.py` saves and restores suspended goals or queued WASI replies. QEMU uses QMP file migration. Firecracker uses a private Unix socket for device state and memory snapshots. The archive binds approved boot files, a read-only journal when supplied, WASI inspection and the measured VMM. QEMU packages can also retain the executable and firmware, including the qboot ROM. `host_bridge.py snapshot` exposes the operator command. `tests/verify_deployment_release.py` retains and reviews the results. |
| Native review and recovery | Under `platforms/qemu-riscv64-virt/`, `machine_goal.py` checks recovered model decisions and can require a match before a reviewed rename or replacement. `machine_artifact.py` handles tree and file approval and retains the measured release and search worker in the rename publication record. `machine_tree_backup.py` preserves that provenance for restore and owner review. `host_bridge.py` can replay the archived search against the approved file. `machine_checkpoint.py` validates checkpoint receipts and claims. [Managed recovery](https://github.com/clavenar/core/blob/edc1651a87746b4d2758d23556eb0a9ff0c22ebd/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call) |
| Native ABI | `crates/clv-abi/src/goal.rs` defines the goal wire layouts. `crates/clv-abi/src/lib.rs` defines the ABI compatibility and CPU feature queries. `crates/clv-abi/src/wasm.rs` defines the limits queries for modules, streams, fuel, decoded instructions and memory. `crates/clv-abi/compatible-versions.txt` supplies the earlier ABI versions to the kernel and release packagers. `native/kernel/portable/tests/abi_contract.rs` checks released call numbers and wire fields. `tests/fixtures/abi_probe.rs` builds the probe shipped with the native release. |
| Native SDK | `xtask/native_sdk.py` packages `userspace/libclv`, the shared crates, examples and linker scripts. Both native bundles carry the same source archive. The native upgrade check runs the exact earlier SDK probe when the ABI is unchanged and exercises the earlier reader, stager and reviewer on compatible releases. |
| Native syscall boundary | `native/kernel/src/syscall/mod.rs` dispatches syscalls for both architectures. Under `syscall/`, `goal_query.rs` translates status, budget and audit views to result registers or user buffers. `network.rs` handles network syscalls. |
| Native launch handles | `scheduler.rs` sets the child's startup arguments. `fs/ramfs/handles.rs` validates and maps the requested files and directories. `scheduler/pipe.rs` resolves the child and parent endpoints and wakes the waiting peer. |
| Native writable-page limits | `native/kernel/src/scheduler/goal.rs` counts live pages and checks both the whole-goal and helper ceilings on delegation. `scheduler/goal/checkpoint.rs` retains both across local search recovery. `machine_checkpoint.py` binds them to the Virtual recovery claim and terminal receipt. |
| Goal egress | `native/kernel/src/scheduler/goal.rs` holds the native policy and handles broker requests. Its `goal/` modules check HTTPS and checkpoint admission. `platforms/qemu-riscv64-virt/machine_goal.py` records the policy confirmed by the guest. `hosted/clavenard/src/goals/effects.rs` checks Hosted provider admission. |
| Native HTTPS over TAP | `native_tap.py` opens the owner-configured device. `machine_goal.py` checks the configured model token ceiling and the settled charge. `machine_checkpoint_backup.py` archives and restores terminal MCP and model receipts and retained pending journals for offline inspection under the measured peer policy. [Managed Native checkpoint walkthrough](https://github.com/clavenar/core/blob/149da77ad17581d551b0d32cbb0b8b570f9ec2fd/docs/qemu-walkthroughs.md#run-and-recover-a-managed-native-mcp-call) |
| Portable workloads | `crates/clv-wasm/` validates and runs Wasm. `wasi.rs` implements sealed streams and command imports. Its `wasi/preopen.rs` exposes scoped read-only directories and files. `native/kernel/portable/src/cpio.rs` decodes the archive for Native and Hosted. `float.rs` and `simd/` implement scalar and packed arithmetic. `math.rs` implements bounded dot-product imports. `userspace/portable/linear_score.rs` evaluates models from sealed stdin or named files, with the two-layer integer model in `quantized_network.rs`. |
| Offline WASI commands | `boot_bundle.py` verifies the native worker and release limits and assembles a per-lease initramfs for externally approved modules. `machine_goal.py` drives import inspection and checks execution against the guest audit. `hosted/clavenard/src/machine.rs` verifies both receipts before accepting a Hosted KVM result when inspection is required. |
| Native tree history and recovery | Under `platforms/qemu-riscv64-virt/`, `machine_artifact.py` verifies journal slots, computes the change inventory and identifies an observed generation after an unconfirmed commit. `machine_tree_backup.py` restores a pinned archive, an earlier committed slot or a verified successor from the failed lease for owner approval. `machine_goal.py` derives exact changes from historical file bytes for a reviewed one-file or two-file update. [Reviewed pair rollback](https://github.com/clavenar/core/blob/bb5abc41a12101963839cda004d9d74a048d0b6e/docs/qemu-walkthroughs.md#roll-back-a-reviewed-pair) |
| Native Confidential goals | `crates/clv-abi/src/goal.rs` defines the goal creation policy and `userspace/shell/goal/options.rs` parses the classification. `native/kernel/src/scheduler/goal.rs` applies guest-only restrictions. `native/kernel/src/scheduler/goal/checkpoint.rs` encodes and verifies the local checkpoint classification. [Native Confidential profile](https://github.com/clavenar/core/blob/259e64bb78f866368a813d5a793487fe688648f4/docs/native-syscall-abi.md#goal-creation) |
| Packaging and acceptance | `xtask/native_release.py` builds both bundles. `tests/verify_native_bundle.py` boots and verifies each, and `tests/verify_native_pair.py` exchanges state between them. The packagers and `boot_bundle.py` use `ssh_signatures.py` to authenticate the native and Hosted checksum manifests. |
| RV64 firmware boot | `xtask/rv64_image.py` builds the flat boot image and FAT volume. `platforms/qemu-riscv64-virt/uboot_media.py` checks the Extlinux entry and payloads. `unleashed_sd.py` assembles and verifies the full SD image, including an optional approved tree journal. The Goal Machine records the firmware digests and verifies the guest's boot measurements. |
| Distributed trials | `xtask/rank_experiment.py` checks coordinator approval, assigns workers and verifies signed shards before merging their replies. Plans can pin each executor's Linux boot, signed native archive, VMM and firmware. Classifier plans assign feature windows and can require agreement between replicas. `.github/workflows/rank-deployment.yml` exercises two independently provisioned runners with `tests/verify_rank_deployment.py`. |
| AMD64 firmware boot | `xtask/amd64_media.py` builds the UEFI image, `native/kernel/portable/src/multiboot2.rs` validates the handoff, and `tests/verify_amd64_media.py` measures embedded boot files and exercises optical and USB recovery. |
| Hosted control plane | `hosted/clavenard/src/local.rs` owns the Unix socket. `goals.rs` owns goal records and routes operations under `goals/`. `goals/hierarchy.rs` checks CPU and memory reservations, child slots and shared deadlines, and delegates sealed input to offline children. `signals.rs` waits for the boot-clock deadline. `goals/worker.rs` drains workers and settles their outcomes, usage and limit events with `store.rs`. `mcp.rs` serves a digest-approved audit summary for one closed goal over stdio. |
| Hosted denial watches | `hosted/clavenard/src/reflex.rs` records each watch and its expiry in the event transaction. `boot_deadline.rs` supplies the clock for watches and publication approvals. `goals/reflex_api.rs` checks the deadline before revoking the bound input grant. |
| Hosted execution and recovery | Under `hosted/clavenard/src/`, `backend.rs` resolves approved policy digests and `linux_elf.rs` checks the worker and its interpreter. `sandbox.rs` configures Bubblewrap, the private `/work` quota and read-only mounts for approved runtime and input files. `process.rs` supervises Linux, KVM launcher and provider child processes. `bin/clavenar-wasm-worker.rs` embeds the shared interpreter. `cgroup.rs`, `checkpoint.rs` and `audit.rs` measure worker resources, track logical checkpoints and verify exported audits. [Hosted profile selection](https://github.com/clavenar/core/blob/f68b69bd/README.md#select-an-approved-hosted-sandbox-profile) |
| Hosted packaging and recovery | `xtask/hosted_release.py` builds, verifies and selects the Linux release. `hosted/systemd/` holds the user service. Under `hosted/clavenard/src/`, `machine.rs` validates KVM worker receipts, `machine/launcher.rs` snapshots measured launcher modules and `backup.rs` verifies offline ledger and publication snapshots. |
| Deployment acceptance and experiments | `tests/verify_deployment_release.py` compares pinned packages, portable output and archive recovery. `tests/verify_native_pair.py` qualifies journal handoff across architectures and releases. `tests/verify_native_network.py` binds host observations to the case roster digest and measured kernel images. `tests/verify_native_device_io.py` measures QEMU block activity during the shared publication and checkpoint scenarios. `xtask/rank_experiment.py` runs board-specific and named executor trials, verifies signed shard packages and retains the evidence for offline review. |
| Hosted effects and review | `hosted/clavenard/src/goals.rs` records the owner ceilings for tokens, inference requests, fixed mock request cost and MCP calls. `goals/effects.rs` checks the pinned provider. `ledger.rs` and `tool_ledger.rs` enforce reservations and compute held and charged amounts. `store.rs` validates the retained budgets and preserves measured outcomes for recovery. `hosted/broker_effect.py` calls the loopback adapters. `publication.rs` compares approved archives, records the approval deadline and reconciles the reviewed file. `tests/verify_hosted_service.py` checks packaged recovery and archive handoff. |

#### RV64 baseline tree at 0.4.0

This build embeds five user ELFs for seven task slots. Two more slots can load external ELFs supplied by QEMU at boot. `echo` supplies the ordinary, supervisor and monitor slots. `netd` starts when a supported NIC initializes. [Core at `d0c13ac`](https://github.com/clavenar/core/tree/d0c13ac57d1f7898f6683ac5162f9eeadaa215bd)

```text
core/
├── Cargo.toml                           # Shared workspace and network service profile
├── Cargo.lock                           # Locked Rust dependencies
├── .github/workflows/riscv64.yml        # Native acceptance and boot bundle uploads
├── xtask/rv64_release.py                # Locked build and versioned boot bundle
├── README.md                            # Prerequisites, kernel build and QEMU quickstart
├── ROADMAP.md                           # Release gates and links to working examples
├── SECURITY.md                          # Private vulnerability reporting instructions
├── rust-toolchain.toml                  # Rust 1.100.1, rustfmt, RV64 and Wasm targets
├── docs/
│   ├── qemu-walkthroughs.md             # Host and guest commands with expected results
│   └── native-syscall-abi.md            # RV64 registers, syscalls and wire formats
├── tests/
│   ├── fixtures/
│   │   ├── external_probe.rs            # Independently compiled RV64 ELF fixture
│   │   ├── external_review_timeout.rs   # Busy reviewer for the deadline regression
│   │   ├── fault_hello.rs               # Test-only user-mode breakpoint workload
│   │   ├── goal_cpu_probe.rs            # CPU-time workload for busy and blocked members
│   │   ├── goal_deadline_shell.rs       # Test-only shell for short wall-deadline preemption
│   │   ├── guest_only_stream_shell.rs  # Test-only shell for tool stream ownership
│   │   ├── helper_cpu_wait_hello.rs     # Test-only agent that collects a helper cancellation
│   │   ├── read_denial_hello.rs          # Test-only reader for a read-denial burst
│   │   ├── reflex_fault_echo.rs         # Test-only monitor with breakpoints around the alert send
│   │   ├── reply_denial_echo.rs         # Test-only sender for reply audit rollover
│   │   ├── retained_handle_shell.rs     # Test-only shell for protected handle reuse
│   │   ├── supervisor_memory_probe.rs   # User-mode load and store probes
│   │   ├── uart_input_probe.rs          # Test-only console-read child
│   │   ├── uart_input_shell.rs          # Test-only shell for queued UART input
│   │   └── user_stack_guard_echo.rs     # Test-only user-stack guard access
│   ├── verify_rv64_bundle.py            # Boot and exercise the packaged ELF
│   └── test_qemu_guest_only.py          # QEMU shell regression suite
├── native/
│   ├── kernel/
│   │   ├── Cargo.toml
│   │   ├── portable/                    # Frame allocator, ELF validation and CPIO parsing
│   │   ├── build.rs                     # Compile and embed the user ELFs
│   │   ├── build/definition.rs          # Validate and pin agent definitions
│   │   ├── build/network_profile.rs     # Build-time IPv4 and HTTPS peer configuration
│   │   └── src/
│   │       ├── main.rs                  # Boot and scheduler setup
│   │       ├── programs.rs              # Embedded images and tool identities
│   │       ├── image_limits.rs          # Shared size limits for shell, echo, grep and netd
│   │       ├── arch/riscv64/            # Entry, traps, interrupt control and timer
│   │       ├── drivers/                 # UART, PLIC, RTC and VirtIO MMIO devices
│   │       │   ├── plic.rs              # UART and VirtIO interrupt routing
│   │       │   └── virtio/              # Block, console, network and RNG drivers
│   │       ├── memory/                  # Frames, Sv39, ELF loading and user copies
│   │       ├── fs/ramfs.rs              # Paths, directories and file policy
│   │       ├── fs/ramfs/                # Handles, private file changes, postconditions and the tree journal
│   │       ├── ipc.rs                   # Bounded typed messages
│   │       ├── ipc/pipe.rs              # Native streams
│   │       ├── host_bridge.rs           # Guest side of the restricted host channel
│   │       ├── scheduler.rs             # Task slots, launches, waits and events
│   │       ├── scheduler/goal.rs        # Goal membership, agent lifetimes and host dispatch
│   │       ├── scheduler/goal/          # Goal budgets, read checks, HTTPS admission, file review and recovery
│   │       └── syscall/                 # Dispatch and network-service calls
│   └── linker/riscv64.ld
├── crates/clv-abi/src/                  # Shared syscall numbers, wire types and registries
├── crates/clv-wasm/src/                 # User-space Wasm validation, evaluation and WASI commands
├── platforms/qemu-riscv64-virt/
│   ├── host_bridge.py                   # QEMU launcher and SQLite request journal
│   ├── bridge_protocol.py               # Guest–host wire messages
│   ├── host_json.py                     # Strict JSON decoding for host responses
│   ├── ollama_backend.py                # Loopback model calls and fixed workflow prompts
│   ├── mcp_backend.py                   # Loopback MCP tool calls
│   ├── replay_backend.py                # Replay of recorded decisions and tool receipts
│   ├── qemu_artifacts.py                # Independent ELF and Wasm builds, newc boot archives
│   ├── network_fixture.py               # QEMU link, DNS and TLS walkthrough peers
│   └── mcp_fixture.py                   # Loopback MCP search server
└── userspace/
    ├── user.ld                          # Embedded user ELF layout
    ├── external.ld                      # External ELF with optional private writable data
    ├── libclv/                          # RV64 syscall wrappers
    │   └── examples/                    # Independently compiled grant, staging and review examples
    ├── shell/                           # clsh commands, help and audit display
    ├── hello/                           # Worker and local MCP client
    │   └── definitions/                 # Pinned greeting and file organizer workflows
    ├── echo/                            # Ordinary child, supervisor and monitor
    ├── grep/                            # Native search tool and stdio MCP server
    └── netd/                            # smoltcp network service
        ├── profile.rs                   # Compiled IPv4 settings and HTTPS peer table
        ├── qemu-profile.rs              # Default QEMU network profile
        ├── http_probe.rs                # Plain HTTP client
        ├── http_response.rs             # Shared bounded HTTP response parsing
        ├── tls_probe.rs                 # DNS, TLS and goal-authorized HTTPS transport
        ├── tls_probe/mcp.rs             # Native MCP initialization, discovery and invocation
        ├── tls_probe/model.rs           # Approved model plans over native HTTPS
        └── tls_probe/sse.rs             # Bounded server-sent event decoding
```

`native/kernel/portable/src/cpio.rs` checks the boot archive before its selected ELF entries are used. `native/kernel/src/main.rs` measures each validated external ELF and `programs.rs` gives each one its own task and image slot. `fs/ramfs.rs` holds the read-only assets under `/initrd`. `scheduler/goal.rs` checks the ELF pins at goal creation. `scheduler.rs` checks the allowed worker image before admitting an agent, and `scheduler/definition.rs` binds the permitted organizer revision. `scheduler/goal/rename.rs` limits original-file reads and verdicts to the active reviewer. The `stage_rename` and `review_publication` SDK examples exercise those checks. `userspace/libclv/mcp/client.rs` contains the shared guest stdio MCP client. [External ELF and initrd](https://github.com/clavenar/core/blob/d0c13ac57d1f7898f6683ac5162f9eeadaa215bd/docs/qemu-walkthroughs.md#launch-an-independently-compiled-elf) · [Brokered release verification](https://github.com/clavenar/core/blob/42b458ceb412e447a080a90ef1a10a5713a17a4e/docs/qemu-walkthroughs.md#verify-brokered-publication-from-a-release-bundle)

RamFS records each file's guest-only policy in `fs/ramfs.rs`. The open syscall in `syscall/mod.rs` restricts protected creation and rewriting to the boot shell. File grants consult the metadata in `fs/ramfs/handles.rs`, and `scheduler/goal/reads.rs` checks goal membership and the resolved file's policy before copying bytes. `syscall/mod.rs` reserves the read opt-in flag for the boot shell, and `userspace/shell/files.rs` sets it for `cat --show-protected`. Rename and preservation paths admit linked ordinary sources. The input loop in `userspace/shell/main.rs` uses the write argument parser in `userspace/shell/files.rs` to echo only the command and path during protected file entry. [Create a guest-only file](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#create-a-guest-only-ramfs-file)

`crates/clv-wasm` validates and executes portable modules. Its `memory.rs` bounds linear memory and `wasi.rs` implements command arguments and scoped streams. `crates/clv-abi/src/wasm.rs` encodes launch options and audit rows. `userspace/libclv/wasm.rs` reads pinned modules and stdin through a directory grant and sends typed goal replies. `scheduler/goal/audit.rs` retains verified input counts, reply collection and completion. `xtask/rv64_release.py` compiles the four fixtures in `tests/fixtures` into `portable.cpio`. `tests/verify_rv64_bundle.py` exercises them in the pinned `wasm_const` ELF during read-only journal recovery. [Portable worker walkthrough](https://github.com/clavenar/core/blob/d0c13ac57d1f7898f6683ac5162f9eeadaa215bd/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

`fs/ramfs/rename.rs` prepares reviewed deletion along with other file changes. `fs/ramfs/durable.rs` encodes the surviving tree, batch digest and committed revision. `scheduler/goal/checkpoint.rs` restores the local worker and its charges, and `scheduler/goal/checkpoint/host.rs` reconciles the broker receipt. Both checkpoint paths check the saved external program identity before resuming. [Revision recovery](https://github.com/clavenar/core/blob/191598b7cb3504404bcae0b5608b140244253563/docs/qemu-walkthroughs.md#recover-the-committed-ramfs-revision) · [Checkpoint verification](https://github.com/clavenar/core/blob/191598b7cb3504404bcae0b5608b140244253563/tests/verify_rv64_bundle.py)

`syscall/mod.rs` checks the boot-shell identity in `scheduler.rs` before reading the UART in either mode. A blocking read saves its trap frame in the scheduler and enables the UART receive interrupt. `drivers/plic.rs` routes UART interrupt 10 to the boot hart's supervisor context. `memory/sv39.rs` maps the required PLIC pages in each task's supervisor address space. `arch/riscv64/interrupt.rs` checks which local sources woke the parked hart. `arch/riscv64/trap.rs` handles UART interrupts in the idle loop and on user traps. It masks the receive interrupt, completes the claim and lets the shell retry the call.

The direct serial write guard checks live goal membership in `scheduler/goal.rs`. The trap handler in `arch/riscv64/trap.rs` uses the membership check for automatic exit and fault logs. `tests/test_qemu_guest_only.py` checks the idle prompt, pasted commands and interrupt delivery during a busy goal. The UART fixture queues input before starting each probe, checks both modes for unauthorized callers and verifies that the shell receives the original bytes. [UART input checks](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wait-for-uart-input-at-the-shell)

`arch/riscv64/trap.S` samples the time counter around user execution. `scheduler/goal.rs` charges elapsed time before syscall dispatch using the CPU counters in `scheduler/goal/budget.rs`. It stops all members at goal exhaustion or stops the helpers at exhaustion of their shared allowance. `arch/riscv64/timer.rs` uses the smallest applicable remaining allowance to shorten the selected member's next slice. It gives a positive CPU slice a minimum timer lead of 64 ticks before taking the minimum with any goal or service deadline. `scheduler/goal/delegation.rs` records a denial when the helper allowance is spent. Version 6 of call 33 adds the helper limit, and the CPU view of call 43 supplies both balances to the shell. [Goal CPU time ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#goal-cpu-time)

`scheduler/goal.rs` supplies the pending goal deadline to timer selection in `arch/riscv64/trap.rs`. `syscall/mod.rs` carries a newly created deadline back to the trap handler, and `arch/riscv64/timer.rs` brings the programmed interrupt forward when the new deadline comes first. [Preempt a busy child at the goal deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#preempt-a-busy-child-at-the-goal-deadline)

`scheduler.rs` records a blocked shell's wait on a suspended member with a pending goal deadline. If there are no runnable tasks, `arch/riscv64/trap.rs` parks the hart using `arch/riscv64/timer.rs`. Expiry cancels the launch and wakes the shell to retry its saved wait. `tests/test_qemu_guest_only.py` checks this path both from the wait syscall and after another task exits. [Wait for a suspended child at the goal deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wait-for-a-suspended-child-at-the-goal-deadline)

`scheduler.rs` shares the saved trap frame and deadline wake path between calls 16 and 32. Call 32 dequeues the oldest pending completion. With an empty queue, a suspended shell-owned member with a pending goal deadline can satisfy the wait. Expiry wakes the shell and leaves the child's separate wait result available. `tests/test_qemu_guest_only.py` covers both an empty queue and an earlier queued completion. [Wait for a child event at the goal deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wait-for-a-child-event-at-the-goal-deadline)

`arch/riscv64/trap.rs` shares deadline selection between running and parked tasks. `arch/riscv64/timer.rs` arms the next pending deadline for a parked hart and retains the polling interval during NIC recovery. `tests/test_qemu_guest_only.py` checks that the earlier denial-watch deadline wakes the shell before goal expiry. [Wake at the earliest idle deadline](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#wake-at-the-earliest-idle-deadline)

`arch/riscv64/devicetree.rs` reads the firmware timebase from a complete devicetree and rejects duplicate timebase properties. `arch/riscv64/timer.rs` uses that rate for CPU and deadline conversions. `tests/test_qemu_guest_only.py` boots a DTB with a non-default timebase to exercise both.

`syscall/network.rs` saves a pending frame operation through `scheduler.rs` after validating the device and caller. The PLIC routes the detected NIC's MMIO interrupt. `arch/riscv64/trap.rs` acknowledges the VirtIO event, completes the claim and checks both queues to wake the saved syscall. The timer checks receive deadlines and the transmit watchdog. A recoverable device fault uses the service restart path. `platforms/qemu-riscv64-virt/network_fixture.py` checks Ethernet echoes, zero timer re-arms and zero user-mode syscalls on a quiet link while the shell waits. [Ethernet QEMU fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exchange-an-ethernet-frame-over-virtio-net)

| Native HTTPS component | Responsibility |
| --- | --- |
| `native/kernel/build/network_profile.rs` | Validates the profile and stages each peer’s DER trust anchor. The profile sets the GET response policy, exchange timeout, MCP path and version, approved tool and string argument, catalog and result limits, and credential requirement. [Network profile](https://github.com/clavenar/core/blob/ea82d8a8232ea9d000f599b9ae48f32c2ddb53ee/README.md#configure-a-native-network-profile) |
| `native/kernel/src/scheduler/goal/https.rs` | Checks the grant and any required bearer token before admission. It reserves model tokens before dispatch, settles verified usage and wakes the waiting agent. [Native model token balance](https://github.com/clavenar/core/blob/991f524dbb7db4a5b181a9571ec9fbcf62992365/docs/native-syscall-abi.md#native-model-token-balance) |
| `native/kernel/src/syscall/network.rs` | Charges transmitted frames when the queue accepts them and received frames after a successful copy to `netd`. [Frame accounting](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#goal-authorized-https) |
| `native/kernel/src/scheduler/goal/checkpoint/native.rs` | Encodes the peer policy, optional ELF identity, frame bytes and typed MCP or model result. Both slots retain an explicitly configured model token ceiling. The common scheduler gates launch and result delivery on the journal flush. [Native checkpoint ABI](https://github.com/clavenar/core/blob/86f3e8597f5ef3b36b1144c9e5d648ddbd4edfd5/docs/native-syscall-abi.md#native-mcp-checkpoint) |
| `userspace/hello/main.rs` | Runs the local greeting search after a verified search decision under `find-greeting@9`. Its definition pins the tool and argument. [Native model-guided search](https://github.com/clavenar/core/blob/4b936121dfa57a659d22901bb894986a6a2b3edb/docs/qemu-walkthroughs.md#search-a-granted-file-with-a-native-model-decision) |
| `native/kernel/src/scheduler/goal/audit.rs` | Serves each exchange’s terminal outcome, byte counts and elapsed time through view 3 of call 50 for the open or most recently closed goal. [HTTPS audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#https-exchange-audit) |
| `userspace/netd/tls_probe.rs` and `http_response.rs` | The TLS client checks the hostname, certificate chain and optional leaf fingerprints before sending HTTP. It accepts up to two intermediates and an optional trailing copy of the configured trust anchor. The HTTP decoder handles informational responses, body framing, content encoding and typed peer refusals. [HTTPS fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp) |
| `userspace/netd/tls_probe/mcp.rs` and `sse.rs` | Handle handshake and per-request MCP, bounded catalog discovery, session renewal, pattern headers and a single UTF-8 search result. The stream decoder skips notifications and extracts one reply for validation. [MCP call](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#call-the-mcp-search-tool-over-native-https) · [Mixed-version fixture](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#exercise-mcp-2026-07-28) |
| `userspace/netd/tls_probe/model.rs` and `crates/clv-abi/src/model.rs` | The provider adapter connects to the selected Ollama endpoint and validates the five-byte plan and token counts. The build hashes the same request template the adapter uses at runtime. [Native model plan](https://github.com/clavenar/core/blob/cc5a9878e03cf71b21df2f3592663a5361b7a539/docs/qemu-walkthroughs.md#ask-for-a-native-model-plan) |
| `userspace/libclv/net.rs` and `userspace/shell/goal.rs` | The agent library waits for the result. The shell supplies one-use tokens and reads the selected peer, unused grants and timeout through call 35. [Authenticated MCP](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#authorize-one-native-mcp-exchange) |

The `mcp-peers` fixture calls all eight peers in one guest. It checks both MCP revisions against pinned tool and argument shapes and recovers the eighth peer's result from a cold read-only journal. It also checks the configured GET before and after recovering a durable rename and a local search checkpoint from separate disks. [Eight-peer QEMU fixture](https://github.com/clavenar/core/blob/ea82d8a8232ea9d000f599b9ae48f32c2ddb53ee/docs/qemu-walkthroughs.md#select-an-https-peer-per-goal)

`userspace/libclv/bridge.rs` waits for live host plan and MCP replies through syscall 76. `drivers/virtio/console.rs` requests receive notifications, and `arch/riscv64/trap.rs` handles the PLIC interrupt and the wait deadline. `host_bridge.rs` assembles frames, discards stale request IDs and retains the terminal result until the owner collects it. [Host-bridge ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#host-bridge-requests)

`platforms/qemu-riscv64-virt/host_bridge.py` stores the service selector with each new request and validates host checkpoint receipts. `replay_backend.py` checks the recorded model and tool selectors, then binds the tool receipt to the fresh goal and launch that consumed the model decision. [Host checkpoint recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-host-checkpoint-recovery-after-an-abrupt-stop) · [Offline replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-combined-goal-offline)

`drivers/virtio/block/journal.rs` prepares the alternate journal slot and advances each write and the flush. `arch/riscv64/trap.rs` handles the block completion IRQ and the storage deadline. `scheduler.rs` advances the journal on an IRQ or at the deadline and wakes the waiting shell when the save settles. `scheduler/goal/rename.rs` holds the approved batch and records the outcome on retry of the saved commit. File revocation and goal expiry leave a submitted batch pinned until it settles. [Durable commit wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-durable-commit-wait)

`drivers/virtio/rng.rs` enables queue completion interrupts for restart entropy. `arch/riscv64/trap.rs` acknowledges the RNG interrupt and advances the pending seed read. While a buffer is pending, the idle loop uses its deadline. The timer also checks reset acknowledgements and retries NIC configuration. `scheduler.rs` installs the replacement's startup frame. If no wake source remains after a timeout, the trap handler reports `all tasks exited` and disarms the timer. `platforms/qemu-riscv64-virt/network_fixture.py` checks both entropy outcomes after a test shell exits. [Network service restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-netd-after-a-fault)

`scheduler/goal.rs` attaches the reason when it stops live members on request, at the deadline or at CPU exhaustion. It also attaches the shared helper CPU reason when it stops delegated work. `scheduler.rs` retains the completion under the original launch handle for its parent. `crates/clv-abi/src/lib.rs` encodes that reason in the detail register of call 16. [Wait ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#process-lifecycle-and-launch-messages)

`scheduler/goal/checkpoint.rs` checks both remaining read balances from `scheduler/goal/reads.rs` before the scheduler starts the checkpointed agent. `tests/test_qemu_guest_only.py` exercises the refusal and the exact-limit recovery. [Check the checkpoint read allowance](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#check-the-checkpoint-read-allowance)

`scheduler/goal/checkpoint.rs` records both CPU limits and used nanoseconds and the helper read limit with the local paused and completed payloads. It validates the saved limit against the read count and supplies both read limits to `scheduler/goal/reads.rs` before publishing the saved reply. Earlier 93- and 125-byte payloads recover with an unlimited helper read allowance. The 93-byte payload also recovers with unlimited CPU allowances and zero recorded CPU usage. [Local checkpoint ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#local-search-checkpoint)

`scheduler/goal.rs` records the goal's cancellation cause before waking the finish monitor in `scheduler/goal/monitor.rs`. `crates/clv-abi/src/goal.rs` encodes it in the state detail word shared by call 35 and the 64-byte observation. [Finish monitor ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#background-goal-monitors)

`scheduler.rs` retains the guest-only policy on each launch for reply, pipe and completion checks. `scheduler/goal/checkpoint.rs` uses the policy stored with a completed checkpoint, and `syscall/mod.rs` checks the receive mode before copying its bytes. Call 37 dispatches cancellation of recovered paused local and pending host checkpoints to the scheduler. It flushes the terminal record before acknowledging cancellation. Call 39 reads validated local and host checkpoint metadata when the shell has no open goal. [Protected reply walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#create-a-guest-only-ramfs-file)

`userspace/libclv/agent.rs` selects the receipt wait in call 41. `scheduler/goal/checkpoint/host.rs` submits a lookup owned by the boot shell for both live and recovered checkpoints. `scheduler.rs` wakes that shell when the bridge has a complete reply or the lookup deadline expires. [Checkpoint receipt wait and retry](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-blocking-checkpoint-receipt-wait)

`scheduler/goal/checkpoint.rs` holds the local agent while the pause record from its exited helper writes and flushes. The scheduler applies the result when storage settles and wakes the original shell waiters. `scheduler/goal.rs` makes direct agent control and goal cancellation wait for the pending save. [Local checkpoint pause disk wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-local-checkpoint-pause-disk-wait)

`syscall/mod.rs` parks call 56 during a host checkpoint launch. `scheduler/goal/checkpoint.rs` retains the pending record and the admitted launch until the block interrupt path or storage deadline settles the write. `scheduler/goal/checkpoint/host.rs` collects the save in the retried call and submits the host search after a confirmed flush. [Host checkpoint launch wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-host-checkpoint-launch-disk-wait)

`tests/test_qemu_guest_only.py` gates an MCP reply or waits for the broker's committed receipt marker, then stops its broker and QEMU process group. On reboot the tests inspect the guest's receipt lookups over VirtIO console and compare the SQLite reservation or settled receipt against the original row. [Host checkpoint recovery after an abrupt stop](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-host-checkpoint-recovery-after-an-abrupt-stop)

`scheduler/goal/checkpoint.rs` retains the completed record and prepared launch state while call 41 waits for storage. The saved syscall publishes the live or recovered reply after the flush. For a host checkpoint the retained completion record includes the original broker receipt. [Checkpoint resume disk wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-checkpoint-resume-disk-wait)

`scheduler/goal/checkpoint.rs` retains the cancellation record while either mode of call 37 waits for storage. `scheduler/goal.rs` stops the live goal's members after the confirmed flush. Both call modes return the same persistence error reasons through `userspace/libclv/goal.rs`. For a host checkpoint the scheduler releases any guest receipt lookup, and the host broker's SQLite journal accounts for the original call and its outstanding reservation. [Checkpoint cancellation disk wait](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-checkpoint-cancellation-disk-wait) [Host checkpoint cancellation](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#cancel-a-recovered-host-checkpoint) · [Host checkpoint status](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-a-recovered-host-checkpoint)

`scheduler/goal/checkpoint.rs` admits a fresh local search on a writable cancelled journal. `drivers/virtio/block/journal.rs` alternates slots and supplies the previous record's metadata at boot. The scheduler checks the predecessor when it recovers a reused journal. [Local journal reuse](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#reuse-a-cancelled-local-journal)

`drivers/virtio/block/journal.rs` supplies both decoded records. `scheduler/goal/checkpoint.rs` checks the saved transition and resets the transport through `drivers/virtio/block.rs` when recovery rejects it. [Checkpoint recovery tests](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#cancel-a-recovered-local-checkpoint)

`drivers/virtio/block/journal.rs` validates slot placement and adjacent generations when both slots pass their checksums. The QEMU durable commit checks cover abrupt stops between sector writes and before the flush, plus inconsistent slot histories. [Interrupted durable renames](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-abrupt-stops-during-a-durable-rename)

`fs/ramfs/handles.rs` retains the exact bytes or the size limit and base revision of a replacement grant. `scheduler/goal.rs` verifies both grant types in launch order before issuing the pair. `scheduler/goal/rename.rs` installs a two-file proposal only after both staging checks pass and RamFS accepts them as a batch. `fs/ramfs/rename.rs` builds the final entries for review and supplies the prepared batch to the journal. The scheduler retains the batch through flush confirmation. [Two exact file grants](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#give-one-agent-both-file-grants) · [Mixed file batch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#publish-a-mixed-file-batch)

`drivers/virtio/block.rs` probes durable journals before running scratch diagnostics, with separate queues and interrupt sources for rename and checkpoint disks. The host broker's `--durable-disk` option attaches the rename image alongside a checkpoint. [VirtIO block discovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#probe-a-virtio-block-device) · [Use both journals](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#use-both-durable-journals-in-one-boot) · [Host checkpoint recovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#recover-a-host-mcp-search-checkpoint)

`fs/ramfs/durable.rs` encodes and decodes snapshot payloads and keeps the last committed version of each saved root file. `fs/ramfs/rename.rs` combines the staged entries with prior saved versions. `drivers/virtio/block/journal.rs` writes the three-sector slot and flushes it before publication. Boot refuses duplicate images of the same format role. [Durable snapshots](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-four-files-across-rename-goals) · [VirtIO block discovery](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#probe-a-virtio-block-device)

`drivers/virtio/block.rs` enables runtime interrupts for writable journals and carries the VirtIO cause of an unconfirmed save. `scheduler/goal/rename.rs` and `scheduler/goal/checkpoint.rs` expose the validated generations to the shell. [Rename journal status](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#persist-four-files-across-rename-goals) · [Checkpoint status](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-a-local-checkpoint)

`syscall/mod.rs` decodes the protected wait flag. `scheduler/goal.rs` withholds numeric failure details from status and observer snapshots. [Status ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#status-and-reply-accounting)

`scheduler/goal/delegation.rs` rejects shell-owned tool streams for guest-only goals. `scheduler/pipe.rs` checks the retained policy before copying stdout to the shell. `crates/clv-abi/src/audit.rs` defines the stream denial code. [Pipe rules](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#pipes-and-completion-events)

`scheduler/goal/audit.rs` retains and serves the bounded egress history. The console syscall records denied writes there before copying the caller's buffer. `scheduler/goal/https.rs`, `scheduler/goal.rs` and `scheduler/goal/checkpoint.rs` record guest-only denials for native HTTPS, broker submissions and host-backed checkpoint launches. `crates/clv-abi/src/audit/egress.rs` defines the records for the `goal audit --egress` view. [Egress audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#egress-denial-audit)

For guest-only rename restrictions, `scheduler/goal.rs` checks goal creation and file grants. `scheduler/goal/rename.rs` checks staging and commit, and `crates/clv-abi/src/audit/rename.rs` defines the staging denial record.

`tests/test_qemu_guest_only.py` builds and boots the default RV64 image to check guest-only shell behavior and rename restrictions with a writable VirtIO journal attached. The serial-output cases compare the UART greeting and match console-write denials to agent and ordinary goal child launches. They check protected exit details in goal status, agent status and immediate and deferred observer reports. The UART-input case builds `tests/fixtures/uart_input_shell.rs` as the shell and `tests/fixtures/uart_input_probe.rs` as `echo` under `target/qemu-uart-input-test`. The fault case builds `tests/fixtures/fault_hello.rs` as `hello` in a separate image under `target/qemu-fault-test`. The retained-handle case uses `tests/fixtures/retained_handle_shell.rs` as the boot shell under `target/qemu-retained-handle-test`. The tool stream case boots `tests/fixtures/guest_only_stream_shell.rs` as the shell under `target/qemu-guest-only-stream-test` to check shell denials and an accepted agent-owned launch. The directory-read case checks file grants, reads through a root directory handle and direct file streams for built-in and writable protected files. The grant revocation case uses the default shell with a suspended agent to verify an issued descriptor's revocation and a successful read under a fresh grant. The rename case checks both guest-only goals and protected file sources in ordinary durable goals. The host-plan and host-tool cases read the live broker’s SQLite journal to confirm that a guest-only denial produces zero requests. The local checkpoint cases use temporary VirtIO images to test reply protection and byte accounting after resume, and durable cancellation of a paused checkpoint. The live cancellation case boots the journal writable and compares the image after resume and checkpoint reply requests. The recovered case uses `goal cancel --checkpoint` after reboot and checks the read-only and open-goal rejections. The storage fault cases use `blkdebug` with temporary writeback journals to check unconfirmed cancellation and recovery from paused and terminal records. A temporary copy with a damaged terminal checksum verifies invalid-slot rejection alongside an intact cancellation control. The status checks exercise both journal attachment modes and compare checkpoint image bytes after the queries. The reuse cases check slot rotation and rejection of a missing predecessor, then verify a retry after a rejected write. The host checkpoint case compares image bytes and checks the broker request count after repeated denials. It verifies audit order, overwrite counts and isolation between goals. The recovered host cancellation case uses a loopback MCP fixture that receives one tool call and closes the connection. It compares the original SQLite reservation after cancellation and reboot. The host status case uses the same loopback fixture to record a receipt. It checks status on both attachment modes, compares journal bytes, and verifies recovery with one MCP call. [Run the QEMU shell checks](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#test-the-guest-only-shell-in-qemu)

For the read-denial watch, `scheduler/goal/reads.rs` enforces scope and byte allowances. `scheduler/goal/monitor.rs` counts matching denials and retains the first event with its reason from `crates/clv-abi/src/audit.rs`. The burst case builds `tests/fixtures/read_denial_hello.rs` as `hello` under `target/qemu-read-denial-test`. The fixture verifies that denied reads leave its buffer intact. The shell regression checks disarm, the next watch in the same boot, single alert delivery and read audit retention. On the last member's completion, `scheduler.rs` revokes a watch below threshold through `scheduler/goal/monitor.rs`. The default-image cases check that the slot can be reused after automatic cancellation and that the final read can trigger an alert which remains collectable after goal close. [Read-denial watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-a-read-scope-denial)

The read-budget cases use the default image to check the goal and helper limits. The trigger selection case pairs each watch with a denial of the other type and verifies cancellation on goal finish. [Read-budget watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-a-read-budget-denial)

For file revocation, `scheduler/goal/monitor.rs` authenticates the first denial and the armed action. Its successful reply uses the goal file revocation path in `scheduler/goal.rs`, which releases pins and retires issued handles through `fs/ramfs/handles.rs`. The QEMU shell suite verifies this action before alert collection and checks that disarming the pending watch leaves the agent able to read. [File revocation reflex](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#revoke-file-access-on-a-read-budget-denial)

The same trap adds the revocation outcome to the bounded reflex history. `fs/ramfs/handles.rs` counts closed descriptors and `scheduler/goal/audit.rs` exposes the stored rows with the reflex view of `goal_audit`. The shell suite reads the same row across collection and verifies an empty history after notification or disarm on fresh goals. [Reflex action audit](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#reflex-action-audit)

For a dry run, `scheduler/goal.rs` counts issued descriptors through `fs/ramfs/handles.rs` and checks the staged transaction through `scheduler/goal/rename.rs`. The monitor saves that prediction in its alerted state and the owner retrieves it through operation 2 of call 71. The QEMU test checks the saved count after the agent exits, its 18-byte read and the empty reflex audit. [Read-denial watch ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#read-denial-watch) · [Revocation dry run](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#preview-file-revocation-for-a-read-budget-denial)

The read-denial fault case builds `tests/fixtures/reflex_fault_echo.rs` as `echo` under `target/qemu-reflex-fault-test`. It checks both sides of the alert send, revocation accounting, collection of the accepted alert with the trap cause, and monitor slot reuse. [Monitor fault check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#collect-a-reflex-alert-after-a-monitor-fault)

For an opted-in read watch, `scheduler/goal/monitor.rs` retains the original denial data after a pre-send fault. The shell consumes the completion and requests a replacement with the faulted launch handle through call 71. QEMU checks one replacement, one eventual revocation and the four ways to revoke a pending retry. [Read watch restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-a-faulted-read-denial-watch)

`crates/clv-abi/src/goal.rs` defines the watch rule and selector matching. The scheduler retains the rule and `userspace/echo/main.rs` evaluates it on the delivered sample. The QEMU selector case checks both specific limits and the combined default against the same two audited denials. [Budget selector](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#select-a-read-budget-limit-for-a-watch)

Operation 6 of `goal_monitor` returns a snapshot of the rule, count and state to the owner of the monitor launch. `scheduler/goal/monitor.rs` reads the retained watch, and `crates/clv-abi/src/goal.rs` defines the result registers. The shell uses this snapshot for `goal observe --status`. QEMU checks status during a dry run, after goal closure with a queued alert, and while a retry is pending. [Watch status ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#read-denial-watch-status)

`scheduler/goal/monitor.rs` stores an absolute monotonic deadline on the watch and checks it before a replacement or alert acceptance. `arch/riscv64/trap.rs` checks watch expiry on trap entry and includes the pending deadline when arming the timer. The shell reports expiry through `goal observe --status` and collection. The QEMU suite checks late denials, retained alerts and pending retry expiry. [Watch timeout ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#read-denial-watch-timeout)

`userspace/shell/children.rs` shares limit and threshold parsing between replay and live watches. `scheduler/goal/reads.rs` counts directory-scope, goal-budget and helper-budget denials. Call 55 takes a read rule in `a4` and returns its total in `a3` with the retained decisions, overwrite count and bytes delivered in `a2`. The shell uses the retained rows to find the first match and uses an empty scope history for goals without `--read-under` and recovered checkpoints. [Read audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#read-audit) [Read-budget replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-read-budget-rule) · [Read-scope replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-read-scope-rule)

For the reply-budget trigger, `scheduler/goal.rs` records the charge decision and returns a denial event when the member's reservation cannot cover the bytes. `scheduler.rs` and `scheduler/pipe.rs` submit those events from IPC replies and stdout. The existing monitor slot and call 71 carry the trigger and the first matching event. The shell uses the same status, timeout, disarm and replacement path. [Reply-budget watch ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#reply-budget-denial-watch) · [QEMU check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-a-reply-budget-denial)

For reply-budget replay, `scheduler/goal/audit.rs` keeps a saturating denial total alongside the retained reply decisions. Call 51 returns that total in `a2` with the retained snapshot. The `qemu-reply-denial-test` image builds `tests/fixtures/reply_denial_echo.rs` as `echo` and verifies exact totals after refusal-only and mixed rollover. [Reply audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#reply-audit) [Reply-budget replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-a-reply-budget-rule)

For guest-only egress, `scheduler/goal/audit.rs` records one authenticated decision from the UART, HTTPS, broker or checkpoint handler and submits the same operation and caller to the watch. The egress watch uses call 71 with trigger 7. Its first event contains the goal, caller, operation code and denial reason. The shell formats the audit and alert with the same caller and operation fields. [Egress watch ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#egress-denial-watch) · [Egress denial watch](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#watch-for-an-egress-denial)

For egress replay, `scheduler/goal/audit.rs` keeps a saturating count per operation alongside the four retained rows. Call 50, view 1 accepts an operation code in `a4` and returns the selected total in `a2` with the retained rows and overwritten count. The shell uses the total for the threshold and the retained rows for the first matching operation and caller. [Egress audit ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#egress-denial-audit) [Egress denial replay](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#replay-an-egress-denial-rule)

An egress operation filter uses the trigger value 7 plus the operation's audit code. The same selector is stored in the three-byte rule and reported by watch status. The scheduler, `echo` and shell replay share the operation predicate in `clv-abi/src/goal.rs`. [Egress watch ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#egress-denial-watch)

On a successful close, `scheduler/goal.rs` saves the histories in `GoalAudit`, the RamFS read history and the final budget balances together in `ClosedGoalAudit`. The snapshot includes file changes discarded during close. The boot shell can use the original handle while a new goal is open. The next successful close replaces the snapshot. Call 50 serves delegation, egress, reflex and HTTPS histories in views 0–3. Calls 51 and 55 serve reply and read histories. Call 65 serves rename and replacement staging. Call 73 serves publication decisions, with the original stager available in the extended row. [Closed-goal audit and replay ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#replay-after-goal-close) · [Publication audit](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#publication-audit)

`scheduler/goal.rs` saves the final reply, HTTPS transmit and receive, CPU and RamFS read balances in `ClosedGoalAudit` after close cleanup. `scheduler/goal/reads.rs` charges successful copies and supplies the whole-goal total to both the budget and read audit. `crates/clv-abi/src/budget.rs` defines the scope and read view for call 43. `userspace/shell/goal.rs` uses the saved handle for `goal budget --last-closed`. `tests/test_qemu_guest_only.py` checks the saved values and replacement rules. [Inspect the budget of a closed goal](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#inspect-the-budget-of-a-closed-goal) · [RamFS read balance ABI](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md#ramfs-read-balances)

The QEMU platform contains the host broker, its backends and the host-side networking fixtures. The walkthroughs give runnable fixtures and expected output. The `tls` mode of `platforms/qemu-riscv64-virt/network_fixture.py` verifies guest-only denials for all four native HTTPS operations and then completes an ordinary GET on the same link. The `netd-restart` mode supplies separate entropy samples and exercises a user-mode fault and nonzero exit after an HTTPS GET. Separate boots withhold transmit completion or simulate `DEVICE_NEEDS_RESET` to exercise recovery from the timer and the frame syscall. A repeat reset request leaves networking offline. The startup cases hold the acknowledgement, check zero HTTPS frames and verify a fresh request after release. A separate boot misses both startup deadlines and keeps networking offline. The queued-request case verifies that expiry and cancellation preserve recovery, then checks zero transmitted bytes, timeout and a fresh request after restart. The claimed-request hang case closes the timed-out goal during the 250 ms cleanup period and completes a fresh request after restart. A second hang checks goal expiry and the spent restart allowance. The fixture checks transmit charges, a fresh authorized request, the shared restart limit and clean shutdown. The delayed reset and held-seed cases verify shell reads during recovery and cover a successful restart and a timeout for each wait. The Linux route walkthrough reuses the platform's `mcp_fixture.py` as the HTTPS service. [Linux route walkthrough](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#call-mcp-across-a-linux-route) [QEMU walkthroughs](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md) · [RV64 baseline](../architecture/architecture-and-vision.md#21-rv64-prototype-and-verification-baseline)

The `mcp-packaged` mode boots a reproducibly built TLS bundle on the routed fixture. `qemu_artifacts.py` builds the two independent example ELFs and puts them in the boot archive. The fixture verifies the three publication roles and reboots the ELF to recover the committed file and digest from a read-only journal. [Packaged native acceptance](https://github.com/clavenar/core/blob/34f3dd8115e4fb16056834df253ffcc2b35dc6f6/docs/qemu-walkthroughs.md#run-the-organizer-with-native-mcp)

### 2.2 Target Core tree

This tree assigns ownership as Core grows. Sections 3–11 give the planned paths for its subsystems.

```text
core/
├── README.md
├── LICENSE
├── NOTICE
├── CONTRIBUTING.md
├── SECURITY.md
├── GOVERNANCE.md
├── ROADMAP.md
├── CHANGELOG.md
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── rustfmt.toml
├── deny.toml
├── justfile
├── .cargo/
│   └── config.toml
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── CODEOWNERS
│
├── native/                 # Native Rust OS and architecture support
├── hosted/                 # Linux execution backend
├── virtual/                # Host-side VM lifecycle and guest integration
├── crates/                 # Shared architecture-independent Rust libraries
├── services/               # Shared user-space service implementations
├── userspace/              # Native init, libraries, shell and tools
├── agents/                 # Reference agents and executable scenarios
├── sdk/                    # Initial language bindings and SDK examples
├── cli/                    # clv management command
├── protocols/              # Machine-readable ABI and protocol schemas
├── platforms/              # Machine and board definitions
├── images/                 # Image manifests and construction recipes
├── tests/                  # Cross-component and cross-backend test harnesses
├── benchmarks/             # Reproducible comparative workloads
├── fuzz/                   # Security-sensitive parser and boundary fuzzing
├── verification/           # Formal models, proofs and invariant checks
├── examples/               # End-to-end demonstrations and tutorials
├── docs/                   # Implementation notes and build instructions
├── tools/                  # Developer, release and documentation tooling
└── xtask/                  # Rust build/test/image orchestration
```

`native/` owns the kernel, `userspace/` owns native applications, and `services/` owns reusable user-space service implementations. Do not keep separate copies of `modeld`, `mcpd` or other shared services under each deployment tree. Platform-specific integration belongs in adapters. The CLI presents a single logical API over the supported backends.

## 3. Native operating system

```text
native/
├── kernel/
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── boot.rs
│       ├── panic.rs
│       ├── arch/
│       │   ├── mod.rs
│       │   ├── riscv64/
│       │   │   ├── boot.S
│       │   │   ├── sbi.rs
│       │   │   ├── trap.rs
│       │   │   ├── context.rs
│       │   │   ├── sv39.rs
│       │   │   └── timer.rs
│       │   └── x86_64/
│       │       ├── boot.rs
│       │       ├── gdt.rs
│       │       ├── idt.rs
│       │       ├── apic.rs
│       │       ├── paging.rs
│       │       ├── context.rs
│       │       └── syscall.rs
│       ├── memory/
│       │   ├── frame.rs
│       │   ├── allocator.rs
│       │   ├── address_space.rs
│       │   ├── mapping.rs
│       │   └── usercopy.rs
│       ├── process/
│       ├── scheduler/
│       ├── interrupt/
│       ├── time/
│       ├── syscall/
│       ├── elf/
│       ├── object/
│       ├── capability/
│       ├── goal/
│       ├── agent/
│       ├── budget/
│       ├── contract/
│       ├── security/
│       ├── ipc/
│       ├── event/
│       ├── reflex/
│       ├── audit/
│       ├── fs/
│       │   ├── vfs.rs
│       │   ├── ramfs.rs
│       │   ├── inode.rs
│       │   ├── directory.rs
│       │   ├── transaction.rs
│       │   └── snapshot.rs
│       └── drivers/
│           ├── uart/
│           ├── virtio/
│           ├── block/
│           ├── network/
│           └── entropy/
├── hal/                      # CPU, paging, interrupt and timer interfaces
├── bootloader/               # Own boot adapters, when needed
└── linker/
    ├── riscv64.ld
    └── x86_64.ld
```

### 3.1 Kernel responsibilities

| Module | Responsibility |
|---|---|
| `object` | Protected object identities, references, generation numbers and lifetimes |
| `capability` | Rights checks, delegation, attenuation and revocation |
| `goal`, `agent` | Protected identities, ownership, cancellation and lifecycle primitives |
| `budget` | Local resource reservations and bounded delegation. Trusted brokers reserve and settle external spending. |
| `contract` | Enforcement of supported deterministic, machine-readable restrictions |
| `security` | Security labels and supported information-flow mechanisms |
| `reflex` (conditional) | Selected verified helpers and event dispatch if a privileged backend meets the evidence gates. Native v0.5 starts with bounded policies in user space. |
| `fs` | Resource mediation and supported transactional filesystem mechanisms |
| `audit` | Authoritative kernel events; durable storage is a user-space/storage responsibility |

The kernel remains deterministic in enforcement. Natural-language interpretation, LLM inference, agent prompt assembly, skill retrieval, JSON-RPC/MCP, HTTP and TLS belong in user space. A user-space service is still part of the trusted computing base when its compromise can violate a guarantee.

Architecture-specific code implements boot, page tables, trap entry, interrupts, timers, context switching and syscall entry/return. Scheduler policy, object management, capability semantics and goal logic should be architecture-neutral. Device transport code (e.g. VirtIO MMIO and PCI) should be separated from device-specific logic. The AMD64 port starts during native v0.3; its completion must not block the RV64 release.

## 4. Shared Rust crates

Crates represent proposed long-term boundaries, not a requirement to create dozens of packages immediately. Start with modules in a few crates; extract them when reuse, review boundaries or independent tests justify it.

```text
crates/
├── clv-types/               # IDs, units, errors and common value types
├── clv-abi/                 # Syscall numbers and shared ABI values
├── clv-object/              # Shared object model and reference semantics
├── clv-capability/          # Rights and attenuation semantics
├── clv-goal/                # Goal model and lifecycle rules
├── clv-agent/               # Agent identity and metadata types
├── clv-budget/              # Reservation and hierarchical accounting
├── clv-contract/            # Goal Contract schema and deterministic checks
├── clv-policy/              # Authorization rules and policy evaluation
├── clv-effect/              # Effects, classification and effect budgets
├── clv-label/               # Confidentiality and integrity labels
├── clv-event/               # Event types and subscription contracts
├── clv-reflex/              # Shared reflex semantics and compiler-facing API
├── clv-reflex-bytecode/     # Versioned restricted instruction format
├── clv-reflex-verifier/     # Structural safety and bounded execution checks
├── clv-transaction/         # Transaction semantics and publication contracts
├── clv-audit/               # Event schemas and provenance records
├── clv-protocol/            # Versioned IPC and host–guest wire formats
├── clv-execution/           # Common backend interfaces and feature discovery
├── clv-runtime/             # Agent runtime and lifecycle coordination
├── clv-workflow/            # Structured workflow execution
├── clv-inference/           # Provider-independent inference interfaces
├── clv-mcp/                 # MCP client/server integration interfaces
├── clv-tool/                # Tool manifests, registry and invocation model
├── clv-package/             # Agent manifests, skills and package loading
└── clv-sdk/                 # Public Rust SDK
```

### 4.1 Dependency rules

```text
Runtime, workflows and tool integrations     Native and Hosted adapters
                     |                                  |
                     +--------------+-------------------+
                                    v
                         clv-execution interfaces
                                    |
                                    v
                 Shared goals, rights, contracts and budgets
                                    |
                                    v
                             Primitive types

Native kernel -> bounded shared code, clv-abi and architecture support
```

Arrows show source dependencies. The shared runtime calls the execution interface, each backend implements it, and the deployment selects the backend. Keep the deterministic core independent of Linux, the native kernel, networking, Tokio and provider SDKs. Prefer `no_std` for kernel-usable code, with bounded resource use and explicit failure paths. Backends and brokers own their live handles and enforcement state. They can share schemas, pure algorithms and conformance vectors. [Shared implementation contracts](../architecture/architecture-and-vision.md#316-shared-implementation-contracts)

Use stable-width integer representations and explicitly specified layouts for ABI and wire data. Do not expose Rust's default ABI, references or raw kernel pointers as public interfaces. Use separate wire representations rather than assuming in-memory C layouts are appropriate for all protocols.

### 4.2 Goal Contract Enforcement Architecture (GCEA)

```text
crates/clv-contract/
├── Cargo.toml
└── src/
    ├── lib.rs
    ├── contract.rs
    ├── scope.rs
    ├── constraint.rs
    ├── invariant.rs
    ├── precondition.rs
    ├── postcondition.rs
    ├── effect.rs
    ├── limits.rs
    ├── validation.rs
    └── digest.rs

services/contractd/
├── Cargo.toml
├── src/
│   ├── compiler.rs
│   ├── validator.rs
│   ├── authorization.rs
│   ├── plan.rs
│   ├── executor.rs
│   ├── postcondition.rs
│   └── publication.rs
└── tests/
```

A planner proposes a contract in user space. A trusted authorizer binds its version and permitted effects to the caller's delegable rights. Resource handlers check live grants, limits and preconditions at dispatch. The contract service coordinates independent checks on the staged result. The storage service orders publication against cancellation and checks the frozen diff, expected base, required postconditions and applicable approval. An unsupported mandatory check blocks publication. Use a canonical encoding to identify the reviewed operation. [Goal contracts](../architecture/architecture-and-vision.md#52-intent-based-security) · [Transactional publication](../architecture/architecture-and-vision.md#12-transactional-autonomy-and-versioned-filesystem)

## 5. Clavenar Hosted

```text
hosted/
├── clavenard/
│   └── src/
│       ├── main.rs
│       ├── config.rs
│       ├── api.rs
│       ├── daemon.rs
│       ├── supervisor.rs
│       └── state.rs
├── linux-backend/
│   └── src/
│       ├── process.rs
│       ├── cgroup.rs
│       ├── namespace.rs
│       ├── seccomp.rs
│       ├── landlock.rs
│       ├── pidfd.rs
│       ├── network.rs
│       └── sandbox.rs
├── sandbox-launcher/
├── storage/
│   ├── overlay/
│   ├── workspace/
│   └── snapshot/
├── persistence/             # SQLite initially; optional other backends
├── wasm-runner/
├── reflex-runner/
├── api-server/
└── deployment/
    ├── systemd/
    ├── packages/
    └── containers/
```

`clavenard` is the control plane. The Linux backend maps logical operations onto namespaces, cgroups v2, seccomp, filesystem restrictions and authenticated broker communication. The sandbox launcher is narrowly privileged and separated from untrusted workloads. The Hosted implementation must prevent direct syscall, network and credential bypass of the SDK's policy checks. It must disclose which guarantees it can actually provide, including limitations of revoking already-open descriptors and publishing filesystem overlays atomically.

Start as a modular monolith with distinct logical service boundaries and minimal necessary isolated helper processes. Do not deploy every prospective daemon separately before there is a security, reliability or scaling reason. No custom Linux kernel module is required by this plan.

For repository jobs, `hosted/storage/` supplies a pinned input snapshot and private writable workspace. The launcher keeps the original repository and shared writable Git metadata outside the sandbox. The trusted publication service checks the reviewed revision against the expected base. [Hosted workspaces and publication guarantees](../architecture/architecture-and-vision.md#315-workspaces-persistent-state-and-hosted-reflexes)

## 6. Clavenar Virtual and Goal Machines

```text
virtual/
├── clavenar-vmd/            # Host-side VM management service
├── goal-machine/
│   └── src/
│       ├── specification.rs
│       ├── allocation.rs
│       ├── lifecycle.rs
│       ├── provisioning.rs
│       ├── cancellation.rs
│       └── teardown.rs
├── backends/
│   ├── qemu/                # Initial QEMU/TCG and QEMU/KVM backend
│   ├── firecracker/         # Candidate after guest compatibility tests
│   └── native-kvm/          # Adapter to optional Clavenar VMM
├── vmm/                     # Optional direct-KVM Rust VMM, not MVP dependency
│   └── src/
│       ├── kvm.rs
│       ├── memory.rs
│       ├── vcpu.rs
│       ├── boot.rs
│       ├── interrupts.rs
│       ├── exit.rs
│       ├── lifecycle.rs
│       └── devices/
│           ├── console.rs
│           ├── block.rs
│           ├── rng.rs
│           └── transport.rs
├── guest-bridge/            # Native user-space client / guest adapter
├── host-bridge/             # Host-side bounded service transport
├── image-manager/
├── artifact-manager/
├── checkpoint-manager/
└── machine-pool/
```

The Goal Machine manager creates goal-scoped VMs, provisions approved inputs, allocates host resources, manages leases and cancellation, and exports authorized artifacts. A `VmBackend` interface encapsulates VMM selection and exposes actual supported features. QEMU TCG is the RV64 development environment; QEMU/KVM on AMD64 is the first accelerated commercial deployment target. Firecracker and a custom VMM using `/dev/kvm` directly are optional later work, gated by compatibility, benchmarks and security review.

Guest agents execute on the **same Clavenar native kernel** as Bare Metal. Do not fork the guest kernel into another product. The bridge should use a bounded, authenticated service protocol over suitable virtual devices such as VirtIO-console or vsock. Keep the no-NIC deployment option; remote inference and MCP can use the shared host brokers without guest TCP/IP. Host authorization must derive from the VM session and independently verified policy, not an untrusted guest-supplied goal ID. Run VMM workers separately with restricted host privileges and resource limits. No arbitrary host command execution or generic network proxy is required for the initial bridge.

## 7. Shared system services

```text
services/
├── agentd/                  # Agent lifecycle and execution coordination
├── goald/                   # Goal orchestration
├── modeld/                  # Inference routing, reservations and accounting
├── mcpd/                    # MCP client/server and restricted tool gateway
├── toold/                   # Tool discovery and invocation
├── policyd/                 # Authorization and information-flow policies
├── contractd/               # Goal contracts and independent verification
├── approvald/               # Human authorization, exact-operation binding
├── credentiald/             # Protected credential-backed operations
├── budgetd/                 # External token, cost and action accounting
├── workflowd/               # Deterministic workflow orchestration
├── reflexd/                 # Reflex compilation, testing and management
├── eventd/                  # Higher-level event routing
├── auditd/                  # Audit collection and durable records
├── snapshotd/               # Transaction/snapshot management
├── checkpointd/             # Logical agent checkpointing and recovery
├── registryd/               # Agent and tool registry
├── netd/                    # Native networking service
└── identityd/               # User and service identity
```

The current native network service lives in `userspace/netd/`. The kernel admits its HTTPS requests in `native/kernel/src/scheduler/goal/https.rs` and accounts for transmitted and received frames in `native/kernel/src/syscall/network.rs`. Guest-only admission spans `scheduler/goal.rs`, `scheduler/goal/https.rs` and `scheduler/goal/checkpoint.rs`. The `services/` paths above show the intended shared-service layout. [Native network service](https://github.com/clavenar/core/tree/13db70786135d99bcbeb4fdf75f25555115189dd/userspace/netd)

`native/kernel/src/arch/riscv64/trap.rs` coordinates `netd` recovery. The VirtIO-net driver reports device reset requests and stalled transmits. A pending transmit has a 500 ms watchdog. The scheduler enforces three service deadlines.

| Deadline | Starts when | What expiry does |
| --- | --- | --- |
| Startup, 500 ms | The kernel launches the original or replacement `netd`. | Stops a service that has yet to acknowledge its interface and sockets. |
| Exchange, 1–5000 ms per peer (default 5000) | The kernel admits the request. An earlier goal deadline takes precedence. | Reaching the peer timeout with the request still queued triggers recovery. A claimed exchange enters cleanup. |
| Cleanup, 250 ms | A claimed exchange expires or its caller stops. | Stops a service that still owes cleanup. The goal retains its transmit and receive charges. |

One restart attempt per boot covers those service failures, user faults, nonzero exits, transmit timeouts and device reset requests. Earlier cancellation or goal expiry removes an unclaimed request and preserves the attempt. During recovery the timer checks reset acknowledgements, stable MAC configuration and the seed deadline. VirtIO RNG completions wake the seed read. The scheduler starts a fresh user context and the kernel re-enables the NIC interrupt. `netd` acknowledges readiness with operation 7 of `SYS_NET_FRAME`, which opens HTTPS admission. [Network service restart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#restart-netd-after-a-fault)

These are logical boundaries; deployment may consolidate implementations while isolating credentials and privileged operations. Hosted services may use mature Rust libraries and Linux networking. Native services use native syscalls/IPC and compatible libraries; do not assume Linux or Tokio-dependent binaries already run on Native. Virtual may run a guest front end and a trusted host back end of the same logical service. The shared `modeld` provider adapters and MCP gateways should not be rewritten for each environment.

## 8. Native userland, CLI and SDK

The native `clsh>` prompt belongs to `userspace/shell/`. File and child commands use `userspace/libclv/`. The `goal.rs` module and its `goal/` subdirectory handle lifecycle commands, options and audit display. The `cli/` tree below is the proposed cross-backend `clv` management CLI.

```text
userspace/
├── init/
├── libc/                    # Small compatibility library, if needed
├── libclv/                  # Native syscall wrappers and runtime support
├── shell/
├── coreutils/
│   ├── ls/
│   ├── cat/
│   ├── cp/
│   ├── mv/
│   ├── rm/
│   ├── mkdir/
│   ├── grep/
│   ├── find/
│   ├── sort/
│   ├── uniq/
│   ├── wc/
│   └── sha256sum/
├── sysutils/
│   ├── ps/
│   ├── kill/
│   ├── free/
│   ├── uptime/
│   └── mount/
├── netutils/
│   ├── ping/
│   ├── curl/
│   └── dig/
└── agentutils/              # Native goal, agent, capability, contract,
                             # reflex, audit, snapshot and MCP utilities

cli/                         # clv executable, with host/native adapters
sdk/
├── python/                  # Initial Python binding/client
└── typescript/              # Initial TypeScript client
```

The native Rust SDK lives in `userspace/libclv/` and supports RV64 and AMD64 ELF programs on Clavenar. Native user-space workers can also run bounded Wasm functions and WASI commands with explicit arguments, an empty environment and scoped stdin and stdout. The target layout places the future cross-backend Rust SDK in `crates/clv-sdk/` and other language bindings under `sdk/`. Tools can publish structured manifests for discovery by agents and selective exposure through MCP. [Portable worker walkthrough](https://github.com/clavenar/core/blob/main/docs/qemu-walkthroughs.md#evaluate-a-webassembly-function-in-an-external-elf)

## 9. Reference agents and packages

```text
agents/
├── supervisor/
├── diagnostics/
├── file-organizer/
├── code-reviewer/
├── resource-monitor/
├── security-guardian/
└── recovery/
```

Each reference agent follows a common definition layout. For example:

```text
agents/file-organizer/
├── README.md
├── agent.toml
├── INSTRUCTIONS.md
├── skills/
├── workflows/
├── contracts/
│   └── organize-documents.toml
├── policies/
│   ├── capabilities.toml
│   ├── network.toml
│   └── approvals.toml
├── tools/
├── reflexes/
└── tests/
    ├── normal-operation.yaml
    ├── malicious-document.yaml
    ├── capability-violation.yaml
    └── invalid-result.yaml
```

Instructions, skills and workflows define behavior; policies and contracts request authority, not grant it. Pin approved definition versions, authenticate package provenance and keep runtime state separate. Reference agents in Core are maintained with their conformance scenarios. The later public `registry` distributes independently versioned packages or points to approved upstream releases; avoid competing copies of the same canonical package.

## 10. ABI, protocols and platform targets

```text
protocols/
├── syscall-abi/
│   └── v1/
│       ├── syscalls.toml
│       ├── errors.toml
│       └── types.toml
├── host-guest/
│   └── v1/
├── agent-definition/
├── goal-contract/
├── capability/
├── inference/
├── tool-manifest/
├── reflex-bytecode/
├── checkpoint/
├── audit/
└── management-api/

platforms/
├── qemu-riscv64-virt/
├── qemu-x86_64-q35/
├── qemu-x86_64-microvm/
├── kvm-x86_64/
├── firecracker-x86_64/
└── hardware/
    └── riscv64/

images/
├── manifests/
├── native/
└── goal-machine/
```

The prototype defines 78 native syscall numbers in `crates/clv-abi/src/lib.rs`. Other modules in the same crate define shared goal, audit, host-bridge and network records. The kernel dispatcher and user-space wrappers use these definitions. The planned `protocols/` tree holds machine-readable schemas. Core owns the schemas and generated code. Specifications defines their semantics and pins the matching Core revision. Specify compatibility rules before declaring an interface stable. [Syscall definitions](https://github.com/clavenar/core/blob/9519e17f93de859bee728af6522d32b63cf17d76/crates/clv-abi/src/lib.rs) · [Native syscall ABI](https://github.com/clavenar/core/blob/9519e17f93de859bee728af6522d32b63cf17d76/docs/native-syscall-abi.md)

Platform definitions are separate from CPU architecture implementations. They describe firmware, memory map, device discovery, transport, boot ABI, linker settings and image construction for a particular machine. RV64/OpenSBI under QEMU `virt` is the initial reference platform. Native AMD64 support is needed for efficient KVM guest execution on compatible Intel/AMD hosts. Support Firecracker and other VMMs only after their actual boot/device contracts have been implemented and tested.

## 11. Tests, fuzzing, verification and benchmarks

```text
tests/
├── integration/
├── kernel/
├── boot/
├── syscall/
├── filesystem/
├── capabilities/
├── contracts/
├── budgets/
├── transactions/
├── ipc/
├── reflexes/
├── inference/
├── mcp/
├── hosted/
├── virtual/
├── conformance/
└── adversarial/
    ├── prompt-injection/
    ├── capability-escalation/
    ├── information-leakage/
    ├── malicious-agent/
    ├── malicious-mcp-server/
    ├── budget-bypass/
    ├── approval-replay/
    ├── transaction-race/
    ├── malicious-reflex/
    └── hostile-guest/

fuzz/
├── elf-loader/
├── syscall-decoder/
├── reflex-verifier/
├── protocol-parser/
├── mcp-parser/
├── filesystem/
└── virtio-descriptors/

verification/
├── capability-model/
├── goal-lifecycle/
├── budget-accounting/
├── transaction-model/
├── reflex-termination/
└── information-flow/

benchmarks/
├── kernel/
│   ├── syscall-latency/
│   ├── context-switch/
│   └── ipc-throughput/
├── agent/
├── security/
├── reflex/
├── transaction/
├── inference/
├── virtual/
│   ├── boot-time/
│   ├── vm-density/
│   └── memory-footprint/
├── baselines/
│   ├── linux-native/
│   ├── linux-hardened/
│   └── linux-microvm/
└── reports/
```

Unit tests normally live alongside crate/module implementations; root-level tests hold integration fixtures, shared test harnesses and external conformance scenarios. A common conformance suite verifies authority attenuation, goal cancellation, hierarchical budget accounting, protected instruction versions, operation-bound approvals, transaction conflict checks and no unauthorized publication. Include deliberately malicious native programs and hostile VM input, not only adversarial prompts. Verify contract postconditions independently of the model. Backends must reject mandatory guarantees they cannot enforce; report support and failure honestly.

For benchmark comparisons use equivalent workloads, models, security policies, architectures and resource allocations; compare minimal hardened Linux guests with Clavenar guests on matching KVM hosts and VMMs. Include host broker overhead. Cross-ISA TCG is suitable for functional tests, not fair native performance comparisons. Formal models and fuzzing are assurance tools, not a claim that the entire OS has been formally verified.

## 12. Public specifications repository

The tree below assigns locations for future normative documents and release artifacts. The specifications index lists the published architecture and layout. [Published documents](../README.md)

```text
specifications/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── architecture/
│   ├── architecture-and-vision.md
│   ├── kernel-design.md
│   ├── hosted-design.md
│   ├── virtual-design.md
│   └── goal-machines.md
├── security/
│   ├── threat-model.md
│   ├── capability-model.md
│   ├── goal-contracts.md
│   ├── information-flow.md
│   └── security-invariants.md
├── standards/
│   ├── syscall-abi.md
│   ├── agent-definition.md
│   ├── goal-contract.md
│   ├── reflex-bytecode.md
│   └── host-guest-protocol.md
├── engineering/
│   └── repository-layout.md
├── archive/
│   └── imported-drafts/     # Original source documents
├── adr/
│   ├── 0001-rust.md
│   ├── 0002-riscv-first.md
│   ├── 0003-capability-security.md
│   ├── 0004-goals-as-kernel-objects.md
│   ├── 0005-reflex-architecture.md
│   ├── 0006-mcp-in-userspace.md
│   ├── 0007-amd64-early-port.md
│   ├── 0008-goal-machines.md
│   └── 0009-goal-contracts.md
├── assets/
│   └── diagrams/
├── templates/               # Planned publishing templates
├── tools/                   # Reproducible Markdown-to-PDF build
└── releases/                # Release manifests; PDF assets or links to tags
```

An ADR (Architecture Decision Record) captures context, decision, alternatives, consequences and status. ADRs are append-only in spirit; supersede prior decisions explicitly when the architecture changes.

Edit the maintained Markdown in `architecture/` and `engineering/`. The archive retains the historical draft versions with the current CPU target scope. Git history preserves the original imports. Architecture flow diagrams are embedded in Markdown, and the virtual filesystem namespace uses a text tree. Store separate figure assets in `assets/diagrams/`. [Imported drafts](../archive/imported-drafts/)

The PDF publishing toolchain is planned. Its template should carry the intended typography, teal palette, cover, contents and running headers. A document release should identify the source commit, rendering configuration and figure dependencies so the published artifact can be reproduced. Architecture and repository layout each use their own document revision.

## 13. Build, CI and release conventions

### 13.1 Build and boot the RV64 prototype

For the supported QEMU build and package commands, start with the Core
README. Current RV64 builds reserve a 320 KiB supervisor stack in release
builds and 576 KiB in unoptimized builds. Both use a 4 KiB guard page
and can map the supervisor image across four adjacent 2 MiB regions.
[Current native quickstart](https://github.com/clavenar/core/blob/main/README.md#build-and-run-the-rv64-kernel) · [RV64 stack layout](https://github.com/clavenar/core/blob/0634cea9a6a049c84a97d5602ef00235a8dcae18/docs/qemu-walkthroughs.md#verify-the-supervisor-stack-guard)

From the Core repository root at `13db707`, build kernel 0.3.46 with Rust 1.100.1 and the `riscv64gc-unknown-none-elf` target pinned in `rust-toolchain.toml`. The command below boots the default image on QEMU `virt` with OpenSBI and the NIC disabled. [Prerequisites and quickstart](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/README.md#build-and-run-the-rv64-kernel)

```sh
cargo rustc --locked --manifest-path native/kernel/Cargo.toml \
  --target riscv64gc-unknown-none-elf --target-dir target --release \
  -- -C "link-arg=-T${PWD}/native/linker/riscv64.ld" -C link-arg=--no-relax

qemu-system-riscv64 -machine virt -smp 1 -m 128M -bios default -nographic -nic none \
  -kernel target/riscv64gc-unknown-none-elf/release/clavenar-kernel
```

At this revision the serial console prints `Clavenar kernel booted (v0.3.46)`, five loaded ELF entries and `Sv39 paging enabled`. Type `help` at the `clsh>` prompt for shell commands. Press `Ctrl+a`, then `x`, to quit QEMU.

For the unoptimized 0.3.46 build, use `--profile dev` in place of `--release` and boot `target/riscv64gc-unknown-none-elf/debug/clavenar-kernel`. At that revision the linker reserves a 160 KiB supervisor stack with a 4 KiB guard page directly below it and checks that the image, stack, guard and frame pool fit in the aligned 2 MiB region. `BootMappings` leaves the guard unmapped in the shared supervisor leaf table. `arch/riscv64/trap.rs` activates the initial task's Sv39 root before constructing the scheduler. `scheduler.rs` builds the task table in place in supervisor memory. [RV64 linker script](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/native/linker/riscv64.ld) · [Sv39 mappings](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/native/kernel/src/memory/sv39.rs) · [Boot order](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/native/kernel/src/arch/riscv64/trap.rs) · [Guard check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-the-supervisor-stack-guard)

`BootMappings::task_address_space` leaves one unmapped 4 KiB page between the loaded user image and the stack in each task's Sv39 leaf table. The mapped stack supplies the initial stack pointer. `memory/usercopy.rs` checks each nonempty syscall range against one mapping with the required permission. [User guard check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-user-stack-guard) · [Syscall buffer rules](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/native-syscall-abi.md)

`memory/user_image.rs` validates the entry instruction width and reserves the ELF frames together. `memory/sv39.rs` validates stack bounds before reserving a task's stack frames and page tables. [User stack guard](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-a-user-stack-guard)

The `qemu-supervisor-memory-test` fixture initializes a writable supervisor RAM marker after paging. Test-only launch frames give its address to the two probe children. The ordinary user fault path reports the fault at that address, and the fixture checks the original value after each fault. [Fixture source](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/native/kernel/src/arch/riscv64/trap/supervisor_memory_test.rs) · [Supervisor memory check](https://github.com/clavenar/core/blob/13db70786135d99bcbeb4fdf75f25555115189dd/docs/qemu-walkthroughs.md#verify-supervisor-memory-isolation)

### 13.2 Planned tooling and releases

The root Cargo workspace shares one lockfile across the kernel, network service and libraries. `xtask/rv64_release.py` packages default or TLS-enabled RV64 ELFs with checksums, source revision, toolchain and ABI version. TLS builds record the verified profile and trust anchor fingerprints. The RV64 workflow checks an independent rebuild, exercises the native MCP fixture and uploads tested default bundles on `main`. The `just` recipes and additional workflows below describe future work. [RV64 build and bundle](https://github.com/clavenar/core/blob/34f3dd8115e4fb16056834df253ffcc2b35dc6f6/README.md#build-a-distributable-rv64-elf) · [RV64 workflow](https://github.com/clavenar/core/blob/34f3dd8115e4fb16056834df253ffcc2b35dc6f6/.github/workflows/riscv64.yml)

```bash
just build riscv64
just run riscv64
just build x86_64
just run-kvm
just run-hosted
just run-virtual
just goal-machine
just test
just test-kernel
just test-security
just test-conformance
just fuzz
just benchmark
```

| Proposed CI workflow | Purpose |
|---|---|
| `rust.yml` | Formatting, Clippy, host unit tests and core dependency checks |
| `x86_64.yml` | AMD64 cross-build, boot and guest conformance |
| `hosted.yml` | Linux integration and sandbox tests |
| `virtual.yml` | QEMU, host bridge, KVM and VM teardown tests |
| `security.yml` | Adversarial and cross-backend policy conformance |
| `fuzz.yml` | Parser, ABI and verifier fuzzing |
| `dependencies.yml` | Dependency licenses and vulnerability checks |
| `benchmarks.yml` | Reproducible performance regression runs |
| `release.yml` | Build artifacts, checksums, signatures and release metadata |
| `docs.yml` (Specifications) | Link checks, versioned PDF generation and artifact checks |

KVM-specific CI requires a compatible Linux runner with access to `/dev/kvm` and hardware/nested virtualization. Do not assume shared CI runners support this. Keep PR workloads isolated from release signing and production credentials.

Version Native, Hosted and Virtual independently, with explicit compatibility matrices for SDK, ABI, host–guest protocol, agent package and checkpoint formats. Document and release version numbers are not interchangeable. Illustrative artifacts:

```text
clavenar-riscv64-0.5.0.elf
clavenar-x86_64-0.5.0.img
clavenar-hosted-0.4.0-linux-x86_64.tar.gz
clavenar-virtual-0.5.0-linux-x86_64.tar.gz
clavenar-architecture-and-vision-0.14.pdf
clavenar-repository-layout-0.4.md
```

The RV64 bundle uses the kernel package version in its ELF name. The other names illustrate planned artifacts. Publish a tagged source revision, build/run instructions, supported-platform/ABI declarations, acceptance-test results, known limitations, checksums and, when supported, signatures and dependency/SBOM information. Use Apache 2.0 as the proposed Core license, subject to dependency and governance review. Keep essential enforcement, core audit primitives and conformance tests in the public foundation; do not rely on commercial extensions to make the open-source kernel secure. Keep commercial infrastructure and operational secrets outside public repos.

## 14. Day-one bootstrap

For a new checkout, build the default RV64 image and run a goal with a read-only file grant. The QEMU walkthroughs then cover reviewed publication, checkpoint recovery, host-brokered model and MCP calls, and a private native network link. [Build and boot](#131-build-and-boot-the-rv64-prototype) · [Current Core tree](#21-current-core-tree)

Architecture Section 23 defines the native, Hosted and Virtual release gates. Section 24 maps the six file-organizer scenarios to current evidence. [Native release milestones](../architecture/architecture-and-vision.md#232-native-os-release-milestones) · [Cross-product release gates](../architecture/architecture-and-vision.md#234-cross-product-release-gates) · [MVP evidence](../architecture/architecture-and-vision.md#241-demonstration-scenario)

## 15. Engineering rules

1. Keep the native kernel independent of Linux and all LLM/network protocol libraries.
2. Share deterministic semantics and test vectors; enforce them separately for each backend.
3. Keep the goal as a protected resource with explicit lifetime, authority, budgets and cancellation.
4. Model instructions and manifests describe requested behavior; they do not confer privileges.
5. Use explicit effect restrictions, goal contracts, independent verification and staged publication where supported.
6. No backend silently weakens mandatory security requirements. Record unsupported capabilities and fail closed.
7. Virtual always executes the actual native kernel; Hosted does not substitute for native milestones.
8. Build the minimal RV64 foundation first. Target AMD64 for hardware-accelerated Goal Machines. Evaluate a custom VMM after measuring the QEMU/KVM deployment.
9. Maintain one authoritative source for each schema, specification and implementation; keep versions pinned across repositories.
10. Prefer small, reproducible deliverables and security tests to premature crate proliferation or a large set of empty repositories.

---

**Core principle:** Clavenar is one coherent autonomous execution platform with three deployment modes, not three unrelated projects.
