# Clavenar Specifications

This repository publishes the Clavenar architecture and engineering layout.

- [Architecture and vision, draft 0.42](architecture/architecture-and-vision.md) defines the goals, security model and release criteria.
- [Verified RV64 baseline](architecture/architecture-and-vision.md#21-rv64-prototype-and-verification-baseline) and [MVP scenario status](architecture/architecture-and-vision.md#241-demonstration-scenario) give reproducible QEMU examples for kernel 0.1.27, including reviewed publication, recovery, native MCP over a Linux route, shell-only UART input, silent guest-only RamFS entry and explicit display, confined tool streams and explicit collection of protected replies and completion details, and a bounded egress denial audit.
- The QEMU suite checks guest-only shell behavior, denied reads of protected files, publication denials for restricted goals and protected files, rename recovery, host-plan and host-tool denial, and protection across local checkpoint recovery. It also checks that a denied host checkpoint launch writes no pending record and creates no broker request. Repeated denials exercise the egress audit retention limit and overwrite count. [QEMU shell checks](https://github.com/clavenar/core/blob/499006a1d1352b53a948c4f8e7832d5704d4f1d6/README.md#test-the-guest-only-shell-in-qemu)
- The native TLS fixture verifies zero frames for each guest-only HTTPS operation and completes an ordinary GET on the same link. [TLS fixture](https://github.com/clavenar/core/blob/499006a1d1352b53a948c4f8e7832d5704d4f1d6/docs/qemu-walkthroughs.md#fetch-an-https-response-over-native-tcp)
- [Repository layout, revision 0.32](engineering/repository-layout.md) locates the current native implementation and maps the planned components.
- [Changelog](CHANGELOG.md) records document revisions.

The `security/`, `standards/` and `adr/` directories are reserved for
standalone security specifications, protocol standards and decision records.
Architecture flow diagrams use Mermaid. The virtual filesystem namespace uses a text tree.
The document publishing toolchain and license are pending. [Archived source drafts](archive/imported-drafts/)
