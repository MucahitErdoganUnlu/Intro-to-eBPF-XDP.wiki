>**eBPF in one sentence:**\
Run verified, sandboxed bytecode in the Linux kernel (JIT-compiled) without the need for building kernel modules.

>**XDP in one sentence:**\
Perform high-performance networking tasks before packets arrive at the kernel networking layer leveraging eBPF (eBPF examples are not limited to XDP).

## Network Basics
* **Private Address Space:**  IP address ranges (10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16) designated for use within internal networks that are not routable on the public internet and require NAT to communicate externally.
* **Public Address Space:** IP address ranges that are globally unique and routable on the public internet.
* **Subnets:** Divide an IP network into smaller, manageable subnetworks. They are identified by a subnet mask or CIDR notation.
* **Subnet mask:** An example of a subnet mask is 255.255.255.0, which is equivalent to /24 in CIDR notation. An IP is required for both to specify a subnet. Example: 192.168.1.10/24 is an example for CIDR notation. 255.255.255.0/24 together with 192.168.1.10/24 specify the same subnet.
* **NAT (Network Address Translation):** translates one IP address space into another by modifying network address information in IP packet headers, most commonly used to allow multiple devices on a private network to share a single public IP address when accessing the internet. In this case, the aforementioned address spaces are private address space and public address space.
* **Gateway:** serves as an access point to another network, routing data between different networks such as between your local subnet and the internet when the destination IP address is outside the local network.
* DNS server is at port 53, HTTP is at 80, HTTPS is at 443
* **iptables** and **nftables** are both Linux firewall management tools
	* they are the software tools that configure the Linux kernel's netfilter firewall framework. They're the command-line interfaces to the actual firewall engine built into the OS.
* **Firewall:** A network security system that monitors and controls incoming and outgoing network traffic based on predetermined security rules. It acts as a barrier between trusted internal networks and untrusted external networks (like the internet).
	* Core functions:
		* Packet filtering: Inspects packets and allows or blocks them based on rules.
		* Network address translation (NAT): Translates private IP addresses to public IP addresses for internet access.
		* Port forwarding: Redirects incoming traffic to specific internal devices.
		* Stateful inspection: Tracks the state of network connections to make more informed filtering decisions.

| Aspect                  | iptables                            | nftables            |
| ----------------------- | ----------------------------------- | ------------------- |
| **Lookup efficiency**   | Linear (slow with many rules)       | Hash-based (fast)   |
| **IP version handling** | Separate tools                      | Unified             |
| **Rule updates**        | Atomic replacement of entire tables | Incremental updates |
| **Syntax**              | Verbose, per-table specific         | Concise, consistent |
| **Maintenance**         | Legacy, maintenance mode            | Active development  |


### Lab 1: mtr: my traceroute
- `mtr` combines ping and traceroute to show packet loss and latency over time.
- It helps identify network issues and track packet paths.

An example screenshot: (you can simply `mtr google.com` to see a similar result)
![mtr example](./mtr%20example.png)
source: https://www.datapacket.com/blog/mtr-diagnose-network-issues

- The statistics shown in the example are calculated from the packets sent and received between your machine and the routers along the path to the target host.
- When a packet dies out on a router, the router generates a response to our source host. These responses are used in calculating statistics.
- The enumerated lines stand for each router (or hops)
- In your example, you can see `(waiting for reply)` instead of a router. The statistics are not calculated for these hops as well. This is because of the fact that these are special routers (also called silent hops) that they do not generate a response in case of a dead packet.

### Lab 2: tcpdump
- A packet analyzer that captures and displays network traffic for inspection
- A CLI alternative to wireshark

Steps to use:
1. First, you need to get the name of your network interface
   - You can do this by typing `ip route` (`ip r` for short ) and looking for the interface name which is the first one in color. (it could be wlo1 or wlan0 (these are for wireless interfaces) or something else)
2. Then you can use tcpdump to capture packets:
	- `sudo tcpdump -i <interface_name>` -i stands for interface

- You can compile and display the internal packet-filtering code
  - `sudo tcpdump -i <interface_name> -d` or
  - `sudo tcpdump -i <interface_name> -nnn icmp -d`
  - -d: This is the key to this command. It does not start capturing packets. Instead, it compiles the filter (in this case, icmp) and prints the compiled packet-matching code in a human-readable form. It's used for debugging and understanding how tcpdump interprets your filter.
  - The compiled bytecode is BPF (Berkeley Packet Filter) bytecode

>**How does a program interact with the kernel?**\
Through syscalls

* **A few syscall examples:** socket, connect, bind, read, write, mmap, fork, bpf. Refer for a list: https://syscalls.mebeim.net/?table=x86/64/x64/latest
* tcpdump uses **bpf syscall**

![tcpdump](./Netfilter-packet-flow.svg)
Image: tcpdump enters at alloc_skb


## Intro to eBPF: "Unlocking the Kernel, eBPF" Documentary
* Access to the documentary: https://www.youtube.com/watch?v=Wb_vD3XZYOA
* Previously, in order to run a code on kernel-level, you had to build a kernel module and compile it.
* In order to distribute this code, you would have to wait for kernel maintainers to review it and merge it into the mainline kernel. From there, it would take years for users to get to the LTS version.
* Apart from time constraints, there are security concerns as well. Kernel modules have full access to the kernel and can potentially cause system crashes or security vulnerabilities.
	* To resolve security concerns, verifier comes into play.

### Verifier: The Safety Check
* Thanks to the verifier, you can be confident that the code you're running won't crash the kernel or introduce security vulnerabilities.
* The verifier works much like an interpreter to analyze the code for safety. Only safe programs are accepted.
* The verifier's job is to guarentee:
	* No invalid memory access
	* No kernel pointer leaks
	* No unbounded loops
	* No arbitrary kernel memory corruption
	* Program terminates
	* Stack usage within limits

### eBPF JIT Compiler
* After verification, the eBPF program is compiled by the Just-In-Time (JIT) compiler into native machine code.
* This native code can then be executed directly by the CPU, providing high-speed execution for packet processing and other kernel-level tasks.
* The stage before JIT compilation is called the eBPF bytecode. It is generated by using eBPF virtual instruction set.
* The stage before the eBPF bytecode is LLVM IR. This is beneficial to have a single backend code generation (we have not covered backend code generation yet) for different architectures.
* Verification is after the eBPF bytecode generation.

### eBPF VM (Virtual Machine)
* The two versions of eBPF VM are:
	* The first one is the eBPF interpreter (bytecode execution)
	* The second one is the eBPF JIT compiler (native code execution)
* The second one is faster as it is compiled to native machine code.
* In the first one, eBPF VM is in a loop executing the bytecode.
* In the second one, eBPF VM is replaced by the native code.


### The Drama In the Kernel
* A significant part of the documentary is about the drama that takes place in adding eBPF support to the Linux kernel.
* David Miller, the Linux Kernel Network Maintainer, was initially opposed to adding eBPF to the kernel.
* They convince Brendan Gregg from Open vSwitch to support the project. But the use case for him is **system tracer**
	* Linux system tracer keeps track of which functions are called and for how long
	* This is useful for debugging and performance analysis
	* **kprobe** is used for this purpose
* Daniel developed the network part and Alexei developed the system tracer part of the eBPF.
* Big companies like Netflix, Facebook and Google showed interest because they deal with high network traffic.
* Facebook developed a free software load balancer called Katran which 
is written with eBPF and XDP.
* Google used it for security, preventing being hacked.
* Today, Android makes use of it heavily for security.
* Cilium is a project that brings eBPF to the end user.
* Patches of eBPF began to appear in the kernel in 2014.
* In 2016, the first version of eBPF that was practical to use was released in the LTS version.
* Question from the class: _Why didn't they go back to the original version of eBPF?_
	* Answer: Because of backward compatibility
* Later on, Windows developed its own version of eBPF.
* eBPF Foundation was established.
* eBPF is crucial both for on-prem and cloud environments as it provides better observability, security and networking capabilities.

## eBPF Example Structure

```C
/* map used to count packets; key is IP protocol,
value is pkt count */
struct bpf_map_def SEC("maps") rxcnt = {
.type = BPF_MAP_TYPE_PERCPU_ARRAY,
.key_size = sizeof(u32),
.value_size = sizeof(long),
.max_entries = 256,
};
```

* This code is BPF-specific structure to define a kernel map (which is about key-value stores)
* You can't use traditional pointers to access this; you must use BPF helper functions like bpf_map_lookup_elem() and bpf_map_update_elem()
* SEC("maps")  // Places this variable in the "maps" ELF section
	* Traditional C doesn't have this ELF section placement mechanism
    * The BPF loader uses these sections to identify maps, programs, and metadata
    * Programs use SEC("prog_name") to identify entry points
* eBPF programs receive an implicit ctx pointer (e.g., struct xdp_md *ctx for XDP programs)
* You don't write main(); the loader calls your SEC-marked function
```c
// code 1
.key_size = sizeof(u32),      // Fixed-size keys (required)
.value_size = sizeof(long),    // Fixed-size values (required)
.max_entries = 256,            // Bounded size (verifier requirement)
```
* No dynamic allocation: All sizes must be known at compile time (code 1)
* Type safety enforced: The verifier checks all map operations (code 1)

| Aspect               | Traditional C    | eBPF C                                    |
| -------------------- | ---------------- | ----------------------------------------- |
| **Runtime**          | User space       | Kernel space (sandboxed VM)               |
| **Memory access**    | Direct pointers  | Verified bounds-checked only              |
| **Loops**            | Allowed          | Historically restricted (now with bounds) |
| **Stack size**       | Large/unlimited  | 512 bytes max                             |
| **Helper functions** | Standard library | Limited BPF-specific helpers              |
| **Verification**     | Compiler only    | Strict kernel verifier                    |

```c
// Traditional C
int count[256] = {0};  // Simple array
count[protocol]++;     // Direct increment

// eBPF Equivalent
// Must use map helpers with error checking
long *count = bpf_map_lookup_elem(&rxcnt, &protocol);
if (count) {
    (*count)++;
    bpf_map_update_elem(&rxcnt, &protocol, count, BPF_ANY);
}
```
* BPF map types (other than BPF_MAP_TYPE_PERCPU_ARRAY): https://docs.kernel.org/bpf/maps.html
* This struct makes our code stateful.
	* rxcnt BPF map allows the eBPF program to retain and accumulate data across multiple packet processing events.

| Stateless                          | Stateful (with this map)                    |
| ---------------------------------- | ------------------------------------------- |
| Processes each packet in isolation | Remembers information from previous packets |
| Cannot correlate events over time  | Builds up statistics/counters over time     |
| No memory between executions       | Persists data across program invocations    |

```c
struct bpf_map_def SEC("maps") rxcnt = {
    .type = BPF_MAP_TYPE_PERCPU_ARRAY,
    .key_size = sizeof(u32),      // IP protocol number (TCP=6, UDP=17, etc.)
    .value_size = sizeof(long),   // packet count
    .max_entries = 256,           // supports protocols 0-255
};
```

* Packet 1 arrives (TCP) → lookup count for protocol 6 → increment → store 1
* Packet 2 arrives (TCP) → lookup count for protocol 6 → increment → store 2  
* Packet 3 arrives (UDP) → lookup count for protocol 17 → increment → store 1
* Packet 4 arrives (TCP) → lookup count for protocol 6 → increment → store 3

Without this map structure, an eBPF program could only:

    Inspect the current packet
    Make decisions based on that single packet's contents
    Drop/forward/modify immediately

With the map, it can:

    Track how many packets of each protocol have been seen
    Detect anomalies (sudden spike in ICMP traffic?)
    Implement rate limiting (count packets per source IP in another map)
    Build histograms, statistics, or behavioral profiles

### eBPF Lab

* Tutorial: https://github.com/iovisor/bcc/blob/master/docs/tutorial_bcc_python_developer.md
* ssh into your VM (find your VM's private address by running `ip addr` in the terminal)
* do the first lesson from the tutorial
	* some terminal commands use `sys_clone()` syscall such as `ls`, `hostname`, etc.
	* some does not such as `pwd`
	* Therefore, you can see "hello world!" as indicated in the lesson 1 with the former commands.
	* But with `pwd`, you cannot see "hello world!" because it does not use `sys_clone()` syscall.
* `sudo cat /proc/kallsyms` prints the kernel symbols
	* you can grep syscalls with "grep sys_"
* Complete the third lesson.
	* `static inline` is necessary because verifier does not accept standalone function


* Sources For Further Reading:
	* ethernet layer headerları, wikiden: https://en.wikipedia.org/wiki/Ethernet_frame
	* Presentation: https://github.com/tohojo/xdp-paper/blob/master/xdp-presentation.pdf
        * Seminar video on BPF: https://www.youtube.com/watch?v=QeKxnDx766I
