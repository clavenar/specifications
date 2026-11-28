# Clavenar Specifications

This repository publishes the Clavenar architecture and engineering layout.

- [Architecture and vision, draft 0.56](architecture/architecture-and-vision.md) defines the goals, security model and release criteria.
- [Verified RV64 baseline](architecture/architecture-and-vision.md#21-rv64-prototype-and-verification-baseline) and [MVP scenario status](architecture/architecture-and-vision.md#241-demonstration-scenario) give reproducible QEMU examples for kernel 0.1.41, including reviewed publication, local checkpoint status, recovery and reuse, native MCP over a Linux route, shell-only UART input, silent guest-only RamFS entry and explicit display, confined tool streams and explicit collection of protected replies and completion details, and a bounded audit of UART, HTTPS, broker and host checkpoint denials.
- The QEMU suite checks shell-only UART input, guest-only shell behavior, protected exit and fault reports, denied reads and grant revocation for protected files, retained-handle protection after pathname reuse, shell-owned tool stream denial, publication denials for restricted goals and protected files, rename recovery, host-plan and host-tool denial, and guest-only checkpoint recovery and cancellation before and after reboot. Checkpoint status checks cover paused, completed and cancelled records. The cancellation cases include write and flush errors and a damaged terminal record. The reuse cases verify protected reply accounting after reboot and recovery of the earlier cancellation after a rejected write. It also checks that a denied host checkpoint launch writes no pending record and creates no broker request. Repeated denials exercise the egress audit retention limit and overwrite count. The recovered host cancellation case drops one MCP reply and verifies durable guest cancellation and one outstanding broker reservation. [QEMU shell checks](https://github.com/clavenar/core/blob/2cfbf5c40a5dbcf5b06caf492a4b40871986ab6c/README.md#test-the-guest-only-shell-in-qemu)
- The native TLS fixture verifies zero frames for each guest-only HTTPS operation and completes an ordinary GET on the same link. [TLS fixture](https://github.com/clavenar/core/blob/2cfbf5c40a5dbcf5b06caf492a4b40871986ab6c/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)
- [Repository layout, revision 0.46](engineering/repository-layout.md) locates the current native implementation and maps the planned components.
- [Changelog](CHANGELOG.md) records document revisions.

The `security/`, `standards/` and `adr/` directories are reserved for
standalone security specifications, protocol standards and decision records.
Architecture flow diagrams use Mermaid. The virtual filesystem namespace uses a text tree.
The document publishing toolchain and license are pending. [Archived source drafts](archive/imported-drafts/)
