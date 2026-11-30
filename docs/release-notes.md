Wyvern 0.0.7 pins the verified Updater 0.6.17 installer and refreshes the
immutable Node/Alpine base to address musl CVE-2026-107891 and zlib
CVE-2026-85091. Rejected image findings are retained in CI evidence. Its immutable OCI
candidate, full integration qualification, signing and anonymous publication
checks must all complete on the same source revision before stable discovery.

Wyvern 0.0.5 fixes the image identity mismatch that prevented Updater from
activating 0.0.4. The CLI and admin status now report the package version, and
release qualification checks both values in the built container.

Wyvern 0.0.3 introduced a shared Adapter-based LLM gateway for Exocortex.

Google generation, JSON Schema responses, token counting, streaming and media use scoped client identities. Provider keys live in Volt and are resolved through instance-scoped Kernel grants. Mastermind and Laboratory choose function bindings in their own Settings; the root-only Updater TUI manages Adapters, credentials, grants and runtime lifecycle.

The release includes a signed immutable runtime manifest and verified Updater installer. Updates drain active requests, preserve external configuration, and recover the previous runtime after failed activation. See docs/operations.md for installation, remote HTTPS connections, migration and recovery.

Existing installations need the compatible Kernel/Volt publication contracts and updated consumer packages. Live-provider quota/model support must be checked using the operator's own configured Adapter.
