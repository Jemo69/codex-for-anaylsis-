# Codex Computer Use & Operating System Portability

This document describes how **Computer Use** (agentic interaction with a host operating system) works in this project. It details the execution flow, process and filesystem APIs, sandboxing primitives, and how to port this subsystem to another operating system.

---

## 1. System Architecture Overview

In this project, "Computer Use" is the agent's ability to execute code, run commands, and read or write files directly on the user's local or remote machine. To do this safely and robustly, the architecture is split into three main tiers:

```
┌─────────────────────────────────┐
│           Codex TUI /           │
│      App-Server Client          │
└────────────────┬────────────────┘
                 │
                 │ JSON-RPC over WebSockets/Stdio
                 ▼
┌─────────────────────────────────┐
│        Codex App-Server         │
│   (Orchestrator & Permission)   │
└────────────────┬────────────────┘
                 │
                 │ Encrypted Noise-Relay or Local WS
                 ▼
┌─────────────────────────────────┐
│       Codex Exec-Server         │
│    (Subprocess & Filesystem)    │
└────────────────┬────────────────┘
                 │
                 │ Platform Sandbox Wrapper
                 ▼
┌─────────────────────────────────┐
│        Sandboxed Process        │
│   (e.g., Landlock / Seatbelt /  │
│    Windows Restricted Token)    │
└─────────────────────────────────┘
```

1. **Client / TUI**: The user-facing interface that displays progress, gets approvals, and streams outputs.
2. **App-Server**: The central orchestration daemon. It manages session state, evaluates user consent/approvals, and validates security requirements (such as whether a command or path complies with the designated permission profile).
3. **Exec-Server**: A lightweight, transport-neutral JSON-RPC server (`codex-exec-server`) that directly interfaces with the host operating system's process management and filesystem APIs. It is responsible for spawning sandboxed subprocesses and reading/writing files.

---

## 2. How Computer Use Works (API & Execution Flow)

The interaction between the client/orchestrator and the executor uses a structured **JSON-RPC 2.0 protocol**.

### A. Handshake Lifecycle
Every session follows a strict initialization sequence:
1. Client sends `initialize` request with client configuration.
2. Server validates and replies with `initialize` response.
3. Client sends `initialized` notification.
4. Client is now authorized to call process or filesystem RPCs.

### B. Subprocess Management
The executor manages subprocesses through the following methods:

- **`process/start`**: Spawns a managed process.
  - Parameters specify the command argument vector `argv`, working directory `cwd` (as a `file://` URI), environment variables, and interactive TTY options (using `codex-utils-pty`).
  - Reusing a `processId` is strictly rejected to prevent collision.
- **`process/read`**: Polls and reads buffered stdout, stderr, or PTY terminal streams.
- **`process/write`**: Writes Base64-encoded raw bytes directly to the process's standard input stream (`stdin`).
- **`process/terminate`**: Terminates a running process.
- **Async Streams**: Output is streamed back via `process/output` notifications, followed by `process/exited` and `process/closed` once resources are freed.

### C. Filesystem Management
Filesystem methods enforce the use of `file:` URIs (e.g., `file:///absolute/path`) and reject raw absolute path strings to ensure platform-agnostic specification:
- `fs/readFile` and `fs/writeFile` for direct block and file manipulation.
- `fs/createDirectory`, `fs/getMetadata`, `fs/canonicalize`, `fs/readDirectory`, `fs/remove`, and `fs/copy`.

---

## 3. Writing Files & Sandbox Enforcement

File-writing is the most sensitive primitive of computer use. Let's trace how writing a file is performed and sandboxed:

### A. The File Write Flow
When a file-writing request is initiated:
1. The agent requests a file write through the `fs/writeFile` RPC.
2. The orchestrator checks the active **Permission Profile** (e.g., `WorkspaceWrite`, `ReadOnly`, `Disabled`, or custom profiles).
3. If sandboxing is enabled, the operation does not run directly within the executor process. Instead, it is offloaded to a **hidden helper process** launched with specific sandbox constraints.
4. The helper receives the write request via stdin/stdout, performs the operation under the sandbox, and returns the result.

### B. Protocol Example: Writing a File
```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "fs/writeFile",
  "params": {
    "uri": "file:///home/user/project/src/main.rs",
    "content": "Zm4gbWFpbigpIHsKICAgIHByaW50bG4hKCJoZWxsbyIpOwp9Cg==",
    "sandbox": {
      "type": "WorkspaceWrite",
      "writable_roots": ["file:///home/user/project"]
    }
  }
}
```

---

## 4. Current Operating System Support

The project implements native sandboxing and process isolation across three major operating systems:

| Operating System | Sandboxing Technology | Process Isolation Mechanism | Network Isolation |
| :--- | :--- | :--- | :--- |
| **Linux** | Bubblewrap (`bwrap`) or Landlock | Seccomp filters, namespaces (mount, IPC, PID, UTS, network) | Network namespace isolation |
| **macOS** | Seatbelt (`sandbox-exec`) | SBPL (Sandbox Profile Language) policy enforcement | Seatbelt network rule restrictions |
| **Windows** | Windows Restricted Tokens | Restricted SIDs, Job Objects, ACL modifications, private desktops | WFP (Windows Filtering Platform) |

---

## 5. Portability and Porting to Another Operating System

Porting this computer use architecture to a new operating system (such as FreeBSD, Android, or a custom microkernel) requires implementing three main integration layers:

### A. The Target OS Integration Layer

#### 1. Path Normalization and URI Translation
- Create or extend path-handling modules to parse and serialize target OS paths to/from standard `file://` URIs.
- Implement canonicalization support (resolving symlinks and handling case-sensitivity nuances).

#### 2. Process Spawning and PTY Support
- Implement the process spawning backend.
- Integrate or write a wrapper for the target system's PTY/terminal subsystems (e.g., mapping UNIX pseudoterminals `posix_openpt` / `grantpt` or system-specific equivalents).

#### 3. Sandbox Implementation (The Core Security Primitive)
You must define a new `SandboxType` variant (e.g., `SandboxType::FreeBsdCapsicum` or `SandboxType::UnixChroot`) and implement a translation policy:
- **Filesystem Constraints**: Bind-mount only authorized directories (similar to Bubblewrap) or restrict lookup paths (similar to macOS Seatbelt or Windows ACLs).
- **Network Constraints**: Restrict socket creation or filter network traffic to allowed domains.
- **Process Constraints**: Prevent the child process from debugging or tracing other processes (e.g., disabling `ptrace` or matching capabilities).

---

### B. Porting Recipe (Step-by-Step)

To port the computer use subsystem to a new target operating system `TargetOS`:

#### Step 1: Define Sandbox Type & Features
In `codex-rs/sandboxing/src/manager.rs`, define your platform sandbox:
```rust
pub enum SandboxType {
    None,
    MacosSeatbelt,
    LinuxSeccomp,
    WindowsRestrictedToken,
    TargetOSCapabilities, // Add target OS sandbox type
}
```

#### Step 2: Implement Platform Transform
In `codex-rs/sandboxing/src/`, create `target_os.rs` to prepare sandboxed execution parameters. For example:
- Construct the sandbox configuration (e.g., standard input, output, capability rules).
- Translate the active `PermissionProfile` (like `WorkspaceWrite`) into target OS system calls or shell wrapper commands.

#### Step 3: Implement Process Spawning
In `codex-rs/exec-server/`, adapt process spawning logic. Ensure that standard input/output pipes are bound correctly so that `process/read` and `process/write` work out of the box.

#### Step 4: Cross-Platform Integration Testing (Remote Environments)
The codebase includes a powerful remote-testing skill (`$remote-tests`). This allows the developer to test client features on a host machine while the execution runs on a target operating system:
- Use **Docker** to simulate a remote environment.
- Use **Wine** to run and verify Windows cross-compilation on Linux hosts.
- Add your new target OS to the environment bootstrap scripts (`scripts/test-remote-env.sh`) to allow developer validation.
- Implement the test exclusion macros (e.g., `skip_if_target_os!`) to selectively skip tests that rely on features unsupported by your new operating system.
