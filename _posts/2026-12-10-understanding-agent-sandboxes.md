---

title: Understanding Agent Sandboxes
date: 2026-12-10
permalink: /posts/2026/12/understanding-agent-sandboxes
tags:
  - docker
  - agents
---

> This post is a follow up of [Sandboxing your AI Agents](https://shawonashraf.github.io/blog/posts/2026/12/agent-sandbox) and discusses isolation, containers and the risks of improper isolation in detail.

Let's do a small and simple recap. An AI agent is a program that runs some programs, or code, or both based on the instructions it gets from a foundation model to answer your queries, e.g. asking for the weather. Agents, if given permission, can edit your files, install packages, run arbitrary commands and so on. If the backend model hallucinates, or, is compromised, or was trained to be malicious, it will urge the agent to execute harmful commands and pretend that nothing bad has happened. Generative models are stochastic generators. They do not have a sense of cause and consequences, at least not yet, unless there is something related to it in the training data. So with agents you have a program or a set of programs executing arbitrary code or programs or tools (i.e. shell commands such as `rm`), and you want it to do useful work without wrecking your machine or leaking your secrets.



![sandboxed vs unsandboxed agent](./assets/image-20261209150747856.png)



A sandbox fixes this by running your agents in an isolated environment and restricting the access the agent can have on your host machine. The agent can reach the files, network endpoints, and resources you explicitly allow, and nothing beyond them. The restriction is enforced by the operating system or hypervisor rather than by the agent, so it holds even when the agent runs a command it should not.

This post discusses the motivation and the working principles of sandboxes and microVMs and agent isolation in detail. 


## What can go wrong if agents are not isolated

I termed this as "happy mistakes" from an agent in the previous post. Even if you set explicit permissions, an agent process can still run harmful code or commands and damage the host in four ways.

1. It can read or write files it should not. Your `~/.ssh`, your `.env`, another project's source tree.

2. It can consume resources beyond its share. A runaway build loop that eats all your CPU and memory, or fills the disk with images.

3. It can talk to the network. It can exfiltrate data out, or pull a malicious package in, or beacon to a command-and-control server.

4. A malicious, or "seemingly eager and reward hacking" agent breach container or VM isolation it was given and reach the host directly.

    


## The usual isolation layers: users, namespaces, cgroups

So then, what kind of process isolation we have usually had? From basics of operating systems design and some advanced work in process isolation, userspaces, namespaces and cgroups (what most containers use).

### Users
The oldest isolation is the Unix user account. By default you can only write to your users `home` directory. If you share a multi user computer with others, a system admin can set specific permissions for you, with `sudo` and you will not be able to override them. You are also unable to affect other users' files since permissions are set that way. If all your programs run in the userspace, they can not affect the kernel space, meaning they can not modify anything in the system in unexpected ways. For example, the `/etc` directory on a unix system keeps important system services and configurations. A user, except the system admin wouldn't even have to touch it but your agents may try to modify it. 

### Namespaces
Namespaces in Linux give a process its own private view of the system. In principle, this is how containers are created. There is a PID namespace, so the process sees its own processes and not the host's. A mount namespace, so it gets its own filesystem tree. A network namespace, so it has its own interfaces, routing table, and port space. There are also UTS (hostname), IPC, and user namespaces etc. Namespaces the first and the third risk mentioned above, because they hide the host's files and give the process a separate network stack.

### Cgroups
Control groups, or `cgroups`, handle the second risk in the list. They limit how much CPU time, memory, disk I/O, and the number of process a group of processes can use. This stops a process from consuming all your system resources and subsequently, hangs and crashes. 

## Syscall filtering

Syscall filtering uses `seccomp-bpf` and lets you install a filter that whether a process should be allowed to interact with the system via a command or not. Docker, for example, ships a default `seccomp` profile that blocks a specific list of dangerous syscalls while allowing the rest. 

How does this filtering connect to isolation or containers? If you combine namespaces, cgroups, seccomp, and a root filesystem image together, you get a container. There is no VM involved. The container shares the host's Linux kernel. However this is linux, if you use another OS, you will still need a linux VM, because other operating systems do not come with cgroups. There used to be Windows containers once, using namespaces from the NT kernel, but there's been little to no end user level development on them. The advent of hyperscalars and the push to move towards a linux based cloud moved everyone to linux containers. Now on that topic. We have containers but the namespaces, cgroups still share a kernel, and syscall filters are still part of the host kernel. We are not out of the woods, yet. 

## The shared kernel problem

A container's isolation is enforced entirely by the host kernel. The namespaces, cgroups, and seccomp filters are all kernel features. So the kernel is the thing doing the containing, and it is shared by everything on the machine. That means the container's attack surface is effectively the entire kernel. Any malformed syscall or a command disguised as a syscall turns into an unexpected access to the root. If an agent finds such a bug, or finds a syscall the filter forgot about, it can cross from the container onto the host.

For workloads you mostly trust, this is probably fine, but an AI agent is precisely the workload you should not trust. It runs code it generated itself, code influenced by inputs it read from somewhere else. Sharing a kernel with that is a risk, specifically when most agents run in auto mode these days (e.g. claude, antigravity, opencode).

## Docker socket mounting

Docker gets a container, or runs a container via  bind-mounting `/var/run/docker.sock` into them. However, that socket is root-equivalent on the host. A process holding it can start a new privileged container that mounts the host's root filesystem, and from there it owns the machine. 



What if you run a container inside a container? Like matryoshka dolls where one container is nested inside the other. On paper it is possible but then again, you are not exempt from sharing the same kernel space.



![matryoshka_dolls](./assets/matryoshka.jpeg)

*Image: matryoshka dolls*





### The middle ground: a userspace kernel

If a shared host kernel is the primary isolation weakness of standard containers, one architectural remedy is to interpose an abstraction layer between the agent and the host operating system to intercept and service system calls directly. This is the design of gVisor.



![standard container vs gvisor](./assets/image-20261209151133075.png)





[gVisor](https://gvisor.dev/) operates as a container runtime (`runsc`) that replaces `runc`. Its core component is the Sentry, a userspace kernel written in Go. When a sandboxed process invokes a system call, the Sentry intercepts and implements it in userspace. After performing its own state management, the Sentry issues a much smaller, heavily filtered subset of system calls to the host kernel through a narrow interface. A separate process, the Gofer, mediates host-side filesystem access.

This architecture substantially reduces the host kernel attack surface. Rather than interacting with the full host kernel interface, the workload communicates exclusively with the Sentry, which is itself constrained to a small allowlist of host system calls enforced via seccomp filtering. Because most of the host kernel interface is no longer exposed, host-level kernel vulnerabilities become significantly harder to reach.

However, gVisor carries two primary limitations. First, it does not establish a hardware-enforced isolation boundary: the host kernel remains shared, and a vulnerability reachable through the Sentry's permitted syscall subset can still compromise neighboring workloads. Second, because the Sentry re-implements Linux kernel behavior in Go, compatibility gaps persist. Certain system calls and `/proc` interfaces are unimplemented or exhibit divergent behavior, causing software that depends on them to fail even when the same container image executes normally under standard runtimes. In exchange, gVisor provides stronger isolation without requiring hardware virtualization—a decisive advantage on cloud VMs and CI runners where KVM is unavailable, and a primary reason platforms such as Modal build their sandboxes on gVisor.

This establishes a clear isolation spectrum. Standard containers share the host kernel at minimal overhead. gVisor restricts the host kernel interface without hardware virtualization. At the upper end of the spectrum are architectures that provide each workload with its own dedicated kernel.



## MicroVMs

![traditional vm vs microvm](./assets/image-20261209151236617.png)



A microVM is a full virtual machine executing its own guest Linux kernel, engineered specifically for low memory overhead and rapid startup. Rather than relying on software-enforced isolation within a shared host kernel, a microVM establishes a hardware-enforced boundary. CPU virtualization extensions—exposed via KVM on Linux, Hypervisor.framework on macOS, and the Windows Hypervisor Platform on Windows—partition the guest from the host such that the guest kernel has no visibility into the underlying host system.

Compromising the host from within a microVM requires chaining two distinct exploits: first escaping or escalating privileges within the guest kernel, and subsequently exploiting a vulnerability in the hypervisor or virtual machine monitor (VMM) managing it. This establishes a two-layer isolation boundary rather than a single one.



### How a MicroVM Boots

On Linux, KVM transforms the host kernel into a hypervisor and exposes its interface via `/dev/kvm`. A userspace process—the virtual machine monitor (VMM)—opens `/dev/kvm`, instantiates a virtual machine, allocates virtual CPUs (vCPUs) and memory, and initiates guest execution. Whenever the guest executes an operation requiring host intervention, such as an I/O request or a privileged instruction, the CPU triggers a VM exit, transferring control back to the VMM. The VMM services the request and resumes guest execution.

General-purpose VMMs such as QEMU emulate extensive legacy hardware, including a BIOS, a PCI bus, and numerous device models. While this enables broad operating system compatibility, it introduces substantial boot latency and per-instance memory overhead. MicroVM VMMs eliminate nearly all of this emulation.

Firecracker, developed by AWS for Lambda and Fargate, exemplifies this architecture. Firecracker omits both a BIOS and a PCI bus, emulating only a minimal set of devices: virtio interfaces for networking and block storage, a serial console, and a single-button keyboard controller. Implemented in Rust, it runs as a single process per microVM, containing the blast radius of any VMM-level vulnerability. The guest boots a minimal Linux kernel with unnecessary drivers compiled out, transitioning directly into the target workload.

Benchmarks published by the Firecracker team quantify the impact of these reductions: a microVM boots to userspace in as little as 125 milliseconds, incurs approximately 5 MB of memory overhead per instance, and supports creation rates of roughly 150 microVMs per second on a single host.



![microvm boot process](./assets/image-20261209151500820.png)



To illustrate the scaling implications, consider a 32 GB development workstation running ten concurrent agent sandboxes. With Firecracker-class overhead, the cumulative virtualization tax is approximately 50 MB (`10 × 5 MB`), leaving nearly all memory allocation to the guest kernels and the agents themselves. By contrast, the same benchmark study measured QEMU's memory overhead at roughly 131 MB per instance—over 1.3 GB for ten sandboxes before any workload is loaded. This minimal footprint is what defines the "micro" classification: it makes allocating one virtual machine per task, rather than one per server, operationally viable.

These characteristics explain why microVMs became the standard isolation primitive for serverless computing. Platforms such as AWS Lambda and Fargate execute large volumes of short-lived, untrusted workloads on multi-tenant hardware, requiring both hardware-level isolation and sub-second startup times. Agent sandboxing presents the same architectural requirements applied to a different workload class.



### Why Docker Built a Custom VMM

A primary limitation of Firecracker is its strict dependence on Linux and KVM, with no native support for macOS or Windows.

Unlike cloud-hosted serverless functions, coding agents frequently execute locally on developer workstations across macOS, Windows, and Linux. Adopting Firecracker for local development would require layering translation mechanisms on macOS and platform-specific workarounds on Windows atop a Linux-centric design. As Docker has noted, such layered workarounds introduce fragility and operational friction—precisely the factors that incentivize developers to bypass sandboxing.

To avoid these trade-offs, Docker developed a cross-platform VMM that targets each operating system's native hypervisor interface directly from a single codebase: Hypervisor.framework on macOS, the Windows Hypervisor Platform on Windows, and KVM on Linux. On the guest side, the stack utilizes `nerdbox`, a `containerd` runtime shim, accompanied by release artifacts containing a `nerdbox` guest kernel and an EROFS root filesystem image. Community analysis of the installation suggests that the underlying VMM library is `libkrun` (which implements a VM-as-a-library architecture); however, Docker's official documentation refers only to a custom VMM without naming `libkrun`, so this attribution remains an unconfirmed inference.

For end users, the primary advantage of this design is low cold-start latency, achieved by eliminating translation layers and unnecessary hardware emulation. From a security-usability perspective, minimizing startup overhead is critical: any measurable delay between invoking an agent and beginning execution increases the likelihood that developers will disable the sandbox and run the agent directly on the host.



## Docker Sandboxes

While Docker Sandboxes executes each agent within a dedicated microVM, the virtual machine alone does not address networking, container daemon access, workspace exposure, or credential management. Rather than relying on a single boundary, the architecture composes five distinct isolation layers:



1.  **Hypervisor isolation.** Each sandbox runs inside a dedicated microVM with its own Linux kernel, rendering guest processes invisible to both the host and neighboring sandboxes. Inside the guest, the agent operates as a non-root user with `sudo` privileges. Docker's documentation explicitly designates the hypervisor boundary—rather than in-guest privilege separation—as the security perimeter; the agent is treated as fully privileged within its own VM.
2.  **Network isolation.** Each sandbox is placed on an isolated virtual network with no direct connectivity to other sandboxes or the host network. All outbound TCP traffic is routed through a host-side proxy enforcing a deny-by-default policy. Outbound UDP is disabled unless explicitly enabled, ICMP is blocked, and DNS queries are mediated by an internal resolver that also enforces policy.
3.  **Docker Engine isolation.** To eliminate the security risks associated with bind-mounting the host Docker socket, each sandbox VM runs an independent Docker Engine. Commands such as `docker build` and `docker compose up` execute exclusively against this in-VM daemon. The agent retains full containerization capabilities with no access path to the host daemon, and all nested containers are destroyed when the sandbox is removed.
4.  **Workspace isolation.** Access to host files is mediated through explicit mount policies, offered in three distinct operational modes detailed below.
5.  **Credential isolation.** Model provider API keys are never injected into the sandbox environment. Instead, the sandbox receives a placeholder value, and the host-side proxy intercepts outbound API requests to inject the authentic authentication header prior to forwarding. Consequently, a compromised sandbox cannot exfiltrate API credentials from its environment variables or memory.



### Tracing a Request Across the Isolation Boundary

The outbound API request path illustrates how network policy enforcement and credential isolation operate in tandem.

When an agent constructs a request to an external provider such as the Anthropic API, its `ANTHROPIC_API_KEY` environment variable contains only a sentinel placeholder string. As the request exits the microVM and traverses the host network path, the host proxy evaluates the target domain against the active network policy. If permitted, the proxy retrieves the corresponding secret from the host-side credential store—without exposing it to the guest—and rewrites the request header, substituting the sentinel value with the actual key. The upstream response is then routed back through the proxy to the agent, ensuring the credential never crosses into the VM.

Two architectural properties govern this mechanism. First, because policy enforcement and credential injection occur at the same interception point (the host proxy), network allowlists and secret bindings are configured jointly. Second, credential injection is strictly limited to HTTPS traffic. The proxy forwards plaintext HTTP requests without performing credential substitution and explicitly rejects plaintext OAuth token exchanges with an HTTP `403` status code. Any endpoint requiring managed credentials must therefore operate over HTTPS.



### Workspace Integration and Isolation Modes



Host project directories are exposed to the sandbox via `virtiofs`, a filesystem passthrough mechanism. By default, the workspace is mounted at the identical absolute path inside the guest as on the host. Preserving path parity ensures that compiler diagnostics, configuration files, and build artifacts reference paths that resolve identically on the host machine, simplifying post-execution review. To mitigate virtualization overhead during read-intensive operations such as `git status`, file reads are cached on the host side, reducing round-trips across the passthrough boundary.

Selecting a workspace mode constitutes the primary per-sandbox security trade-off. Docker Sandboxes supports three modes:



-   **Mountless mode.** No host directory is mounted into the VM. The agent operates strictly within the sandbox's internal filesystem (typically `/home/agent/workspace`), where state persists across stop/restart cycles and is discarded upon sandbox deletion. This mode is appropriate when an agent manages its own Git checkouts, clones repositories independently, and pushes branches for review without accessing the host working tree.
-   **Direct mount mode.** As the default for `sbx run`, this mode mounts the current host working directory read-write, allowing the agent to modify files in place with changes reflected immediately on the host. While convenient for interactive, iterative workflows, it removes the write boundary between the agent and the host project. An agent can alter not only source code, but also build scripts, Git hooks, CI pipelines, IDE configurations, and AI tool settings—several of which trigger automatic code execution during routine developer actions. Notably, Git hooks reside within `.git/` and do not appear in standard `git diff` output, necessitating explicit inspection prior to committing, pushing, or building.
-   **Clone mode (`--clone`).** This mode enforces a strict write boundary by mounting the host repository read-only at `/run/sandbox/source` and provisioning a private, writable Git clone inside the sandbox. Even with root privileges inside the VM, the agent cannot modify the host's `.git` directory, working tree, or tracked files. A `sandbox-<name>` Git remote is registered in the host repository, allowing the developer to fetch the agent's commits selectively. Two operational properties warrant attention: first, clone mode prevents unauthorized modification rather than unauthorized inspection—because the read-only mount includes untracked and `.gitignore`d files, local secrets such as `.env` files remain readable by the agent. Second, because the host and sandbox do not share a writable Git directory, concurrent Git operations cannot trigger race conditions on a shared index.



![workspace isolation modes](./assets/image-20261209151732769.png)



In practice, clone mode is the safer default when executing unfamiliar agents or running multiple agents concurrently against a single repository. Direct mount mode remains viable for single-agent, closely supervised tasks, provided all resulting changes—including repository metadata and hooks—are audited before execution or integration.



## In the end



Isolating AI agents is fundamentally a systems boundary problem: because foundation models are stochastic and may generate or execute destructive commands, containment must be enforced by the underlying operating system or hypervisor rather than by the agent itself. Across the isolation spectrum, standard containers remain constrained by a shared host kernel, while userspace kernels such as gVisor narrow the syscall attack surface at the cost of compatibility gaps and without establishing a hardware boundary. MicroVMs resolve this trade-off by combining hardware-enforced, two-layer isolation with sub-second startup times and minimal memory overhead, making per-task virtualization practical on both cloud infrastructure and local developer workstations. Yet a virtual machine alone is only one component of a complete defense. Effective agent sandboxing—as demonstrated by architectures like Docker Sandboxes—requires composing hypervisor isolation with deny-by-default network proxies, host-side credential injection, dedicated in-VM container daemons, and explicit workspace write boundaries such as clone mode. When these layers operate with minimal friction, strong isolation becomes the default rather than an obstacle developers are tempted to bypass.



