# eBPF कसं काम करतं

<p align="center">
  <img src="ebpf_logo.png" width="300" alt="eBPF Logo">
</p>

## मूळ concept

eBPF म्हणजे **extended Berkeley Packet Filter**. हे Linux kernel मध्ये तुझा custom code run करायची परवानगी देतं — kernel recompile न करता, kernel module न लिहिता. म्हणजे तू kernel च्या आत बसून networking, security, performance सगळं monitor आणि control करू शकतोस.

```
Your eBPF Program (C code)
     ↓  (compile)
  LLVM/Clang → eBPF Bytecode
     ↓  (load via syscall)
  eBPF Verifier              ← "हा code safe आहे का?" check करतो
     ↓  (JIT compile)
  Linux Kernel               ← eBPF program इथे run होतो
     ↓  (hook points)
  Network / Syscalls / Tracing / Security
```

---

## eBPF आत कसं काम करतं

eBPF **bpf() system call** वापरतो — program load करायला आणि maps access करायला.

```
तुझा program → bpf(BPF_PROG_LOAD, ...)
             → Verifier: loops नाहीत? memory safe आहे? ✓
             → JIT Compiler: bytecode → native machine code
             → Kernel hook point ला attach (kprobe/tracepoint/XDP)
             → Event आला की eBPF program run होतो
             → BPF Map मध्ये data store होतो
             → Userspace तो data वाचतो
```

eBPF program kernel crash करू शकत नाही — Verifier हे guarantee करतो.

---

## Simple example — process कोण `exec` करतोय ते बघा

```bash
# bcc tools वापरून
execsnoop-bpfcc
```

Output असं दिसेल:
```
PCOMM            PID    PPID   RET ARGS
bash             12345  11111    0 /bin/bash
ls               12346  12345    0 /bin/ls -la
curl             12347  12345    0 /usr/bin/curl https://example.com
python3          12348  12345    0 /usr/bin/python3 script.py
```

**प्रत्येक column चा अर्थ:**

| Column | म्हणजे काय |
|---|---|
| `PCOMM` | Program चं नाव |
| `PID` | Process ID |
| `PPID` | Parent Process ID (कोणी start केलं) |
| `RET` | execve() चा return value (0=success) |
| `ARGS` | Command line arguments |

---

## Real-world examples

### 1. कोणता process कुठली file उघडतोय ते बघा

```bash
opensnoop-bpfcc
```

Output:
```
PID    COMM         FD ERR PATH
1234   nginx         5   0 /etc/nginx/nginx.conf
1234   nginx         6   0 /var/log/nginx/access.log
5678   python3       3   0 /app/config.yaml
5678   python3      -1   2 /app/secret.key    ← ERR=2 म्हणजे ENOENT
9999   sshd          4   0 /etc/ssh/sshd_config
```

**उपयोग:** "कोणता process कुठली file access करतोय?" — security audit साठी.

---

### 2. Network connections real-time बघा

```bash
tcpconnect-bpfcc
```

Output:
```
PID    COMM         IP SADDR            DADDR            DPORT
1234   curl          4 192.168.1.10     142.250.67.78    443
5678   python3       4 192.168.1.10     10.0.0.5         5432
9999   wget          4 192.168.1.10     93.184.216.34    80
1111   malware?      4 192.168.1.10     45.33.32.156     4444  ← suspicious!
```

**उपयोग:** "कोणता process कुठे connect होतोय?" — malware detection साठी.

---

### 3. Slow system calls शोधा

```bash
# 10ms पेक्षा जास्त वेळ लागलेले syscalls दाखव
syscount-bpfcc --latency
```

Output:
```
SYSCALL              COUNT    TOTAL_NS    AVG_NS
read                  5423   102345678     18876   ← avg 18ms!
write                  234     1234567      5276
openat                 123      456789      3714
epoll_wait            8901    89010000     10000
```

**उपयोग:** "Program slow का आहे?" — bottleneck लगेच दिसतो.

---

### 4. CPU वर कोण किती वेळ आहे — flame graph

```bash
profile-bpfcc -F 99 -adf 30 > out.stacks
flamegraph.pl out.stacks > flame.svg
```

Output (SVG flame graph):
```
nginx (45%)
  ├── epoll_wait (20%)
  ├── SSL_read (15%)
  └── ngx_http_process_request (10%)

python3 (30%)
  ├── PyEval_EvalFrameEx (18%)
  ├── json.loads (7%)
  └── socket.recv (5%)
```

**उपयोग:** "CPU कुठे जातोय?" — performance optimization साठी.

---

### 5. Kernel function ला hook करा — live debugging

```bash
# kprobe वापरून tcp_connect ला trace करा
bpftrace -e 'kprobe:tcp_connect {
    printf("PID %d connecting...\n", pid);
}'
```

Output:
```
PID 1234 connecting...
PID 5678 connecting...
PID 9999 connecting...
```

**उपयोग:** Production मध्ये live kernel debugging — reboot न करता.

---

## eBPF Program Types

```bash
# Network — packet filter/modify
BPF_PROG_TYPE_XDP          # Network interface वर (fastest)
BPF_PROG_TYPE_SCHED_CLS    # TC (Traffic Control)
BPF_PROG_TYPE_SOCKET_FILTER # Socket level

# Tracing — observe करा
BPF_PROG_TYPE_KPROBE       # Kernel function hook
BPF_PROG_TYPE_TRACEPOINT   # Kernel tracepoints
BPF_PROG_TYPE_PERF_EVENT   # Performance events

# Security
BPF_PROG_TYPE_LSM          # Linux Security Module hooks

# सगळे एकत्र बघा
bpftool prog list
```

---

## Most useful bpftrace one-liners

```bash
# कोणते syscalls होतायत?
bpftrace -e 'tracepoint:syscalls:sys_enter_* { @[probe] = count(); }'

# File reads किती bytes?
bpftrace -e 'tracepoint:syscalls:sys_exit_read /args->ret > 0/ { @bytes = sum(args->ret); }'

# Process launch trace
bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("%s → %s\n", comm, str(args->filename)); }'

# Network latency
bpftrace -e 'kprobe:tcp_sendmsg { @start[tid] = nsecs; }
             kretprobe:tcp_sendmsg { @lat = hist(nsecs - @start[tid]); }'

# Disk I/O latency
bpftrace -e 'kprobe:blk_account_io_start { @start[arg0] = nsecs; }
             kprobe:blk_account_io_done  { @io_lat = hist(nsecs - @start[arg0]); }'
```

---

## Output वाचायचं कसं

```
14:23:01.123456  PID=1234  COMM=nginx  FUNC=tcp_sendmsg  LATENCY=523us
│                │          │            │                  │
│                │          │            │                  └── किती वेळ लागला
│                │          │            └── कुठली kernel function
│                │          └── process नाव
│                └── Process ID
└── timestamp
```

**Error असेल तर:**
```
Error: failed to attach kprobe: No such file or directory
# म्हणजे kernel function exist करत नाही (kernel version वेगळं असेल)

Error: Verifier log: back-edge from insn X to Y
# म्हणजे loop आहे — eBPF programs मध्ये infinite loops नाही चालत
```

---

## थोडक्यात

```
eBPF = Kernel च्या आत तुझा स्वतःचा observer

तू eBPF ला सांगतोस  → "या kernel function वर watch ठेव"
Verifier तपासतो     → "code safe आहे, crash नाही होणार"
JIT compile होतो    → "bytecode → fast native code"
Kernel run करतो     → "event आला, तुझा program execute"
Map मध्ये data जातो → "userspace ला statistics दे"
तू बघतोस           → real-time kernel internals
```

Production debugging साठी eBPF हे next-level tool आहे — kernel source न बघता, reboot न करता, system च्या आत काय होतोय ते live दिसतं.

---

# प्रत्येक eBPF Component काय करतो — Detail मध्ये

## eBPF Architecture म्हणजे काय?

```
Userspace                          Kernel Space
──────────────────────────        ──────────────────────────────────
                                  ┌─────────────────────────────┐
 C code (eBPF program)            │        eBPF Verifier        │
      ↓ clang -target bpf         │  • No infinite loops        │
 eBPF Bytecode (.o file)  ──────▶ │  • Memory bounds check      │
      ↓ bpf() syscall             │  • Valid pointer dereference │
 libbpf / bcc / bpftrace          └──────────────┬──────────────┘
      ↓                                           ↓
 BPF Maps (shared memory) ◀──────────  JIT Compiler (x86/ARM)
      ↑                                           ↓
 Read statistics/events           ┌───────────────────────────┐
                                  │      Hook Points          │
                                  │  kprobe / tracepoint /    │
                                  │  XDP / LSM / cgroup       │
                                  └───────────────────────────┘
```

---

## Component 1 — eBPF Verifier

### Verifier काय check करतो?

```c
// हा code Verifier REJECT करेल:
int bad_program(struct xdp_md *ctx) {
    int i;
    for(i = 0; i < 1000000; i++) {  // ← infinite loop नाही चालत
        // ...
    }
    return XDP_PASS;
}

// हा code Verifier ACCEPT करेल:
int good_program(struct xdp_md *ctx) {
    int i;
    #pragma unroll
    for(i = 0; i < 10; i++) {   // ← bounded loop (kernel 5.3+)
        // ...
    }
    return XDP_PASS;
}
```

**Verifier checks:**

| Check | म्हणजे काय |
|---|---|
| No unbounded loops | Infinite loop नाही — kernel hang होणार नाही |
| Memory bounds | Array out-of-bounds नाही |
| Null pointer check | Pointer use करण्यापूर्वी null check केला का? |
| Stack size ≤ 512 bytes | Stack overflow नाही |
| Max 1M instructions | Program खूप मोठा नाही |
| Helper functions only | Arbitrary kernel functions नाही |

**Verifier error बघायला:**
```bash
bpftool prog load my_prog.o /sys/fs/bpf/my_prog \
  2>&1 | head -50
```
```
libbpf: load bpf program failed: Permission denied
libbpf: -- BEGIN DUMP LOG ---
0: (bf) r6 = r1
1: (79) r7 = *(u64 *)(r6 +0)
2: (79) r8 = *(u64 *)(r7 +0)    ← R7 pointer दereference
invalid mem access 'inv'         ← NULL check नाही केला!
```

---

## Component 2 — BPF Maps

### Map म्हणजे काय?

BPF Maps म्हणजे **kernel आणि userspace मधला shared memory** — eBPF program data इथे store करतो, तू userspace मधून वाचतोस.

```
Kernel Space (eBPF program)     Userspace (तुझा program)
──────────────────────────      ──────────────────────
bpf_map_update_elem(map,        bpf_map_lookup_elem(map,
    &key, &value, BPF_ANY)  ←→      &key, &value)
```

### Map Types

#### `BPF_MAP_TYPE_HASH` — Key-Value store

```c
// Kernel side (eBPF program मध्ये):
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 1024);
    __type(key, u32);      // PID
    __type(value, u64);    // count
} syscall_count SEC(".maps");

// Event आला तेव्हा:
u32 pid = bpf_get_current_pid_tgid() >> 32;
u64 *count = bpf_map_lookup_elem(&syscall_count, &pid);
if (count) {
    (*count)++;
} else {
    u64 init = 1;
    bpf_map_update_elem(&syscall_count, &pid, &init, BPF_ANY);
}
```

```bash
# Userspace मधून वाचा:
bpftool map dump name syscall_count
```
```
key: 0e 30 00 00  value: 42 00 00 00 00 00 00 00
key: 1a 45 00 00  value: 07 00 00 00 00 00 00 00
# PID 12302 → 66 syscalls
# PID 17690 → 7 syscalls
```

---

#### `BPF_MAP_TYPE_ARRAY` — Fixed size array

```c
struct {
    __uint(type, BPF_MAP_TYPE_ARRAY);
    __uint(max_entries, 256);   // 256 syscall types
    __type(key, u32);           // syscall number
    __type(value, u64);         // total count
} syscall_stats SEC(".maps");
```

---

#### `BPF_MAP_TYPE_PERF_EVENT_ARRAY` — Userspace ला events पाठवा

```c
// Kernel side:
struct {
    __uint(type, BPF_MAP_TYPE_PERF_EVENT_ARRAY);
} events SEC(".maps");

// Event data पाठवा:
struct event_t {
    u32 pid;
    char comm[16];
    char filename[256];
};

struct event_t e = {};
bpf_get_current_comm(&e.comm, sizeof(e.comm));
bpf_perf_event_output(ctx, &events, BPF_F_CURRENT_CPU, &e, sizeof(e));
```

```python
# Userspace (Python/bcc) मध्ये receive करा:
def print_event(cpu, data, size):
    event = b["events"].event(data)
    print(f"PID={event.pid} COMM={event.comm} FILE={event.filename}")

b["events"].open_perf_buffer(print_event)
while True:
    b.perf_buffer_poll()
```

---

#### `BPF_MAP_TYPE_RINGBUF` — Modern event passing (kernel 5.8+)

```c
// PERF_EVENT_ARRAY पेक्षा efficient:
struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 256 * 1024);  // 256KB ring buffer
} rb SEC(".maps");

// Event लिहा:
struct event_t *e = bpf_ringbuf_reserve(&rb, sizeof(*e), 0);
if (!e) return 0;  // buffer full
e->pid = bpf_get_current_pid_tgid() >> 32;
bpf_ringbuf_submit(e, 0);
```

---

#### `BPF_MAP_TYPE_LRU_HASH` — Auto-evict old entries

```c
// Max entries भरल्यावर जुने entries automatically delete होतात:
struct {
    __uint(type, BPF_MAP_TYPE_LRU_HASH);
    __uint(max_entries, 10000);
    __type(key, u32);    // source IP
    __type(value, u64);  // packet count
} ip_stats SEC(".maps");
```

---

#### `BPF_MAP_TYPE_PROG_ARRAY` — Tail calls

```c
// एका eBPF program मधून दुसऱ्याला call करा (stack वाढत नाही):
struct {
    __uint(type, BPF_MAP_TYPE_PROG_ARRAY);
    __uint(max_entries, 8);
    __type(key, u32);
    __type(value, u32);
} jump_table SEC(".maps");

// Tail call:
bpf_tail_call(ctx, &jump_table, 0);  // index 0 च्या program ला jump
```

---

## Component 3 — Hook Points

### `kprobe` / `kretprobe` — Kernel function hook

```c
// tcp_sendmsg call होताना:
SEC("kprobe/tcp_sendmsg")
int BPF_KPROBE(trace_tcp_sendmsg, struct sock *sk,
               struct msghdr *msg, size_t size) {
    u32 pid = bpf_get_current_pid_tgid() >> 32;
    bpf_printk("PID %d sending %zu bytes\n", pid, size);
    return 0;
}

// tcp_sendmsg return होताना:
SEC("kretprobe/tcp_sendmsg")
int BPF_KRETPROBE(trace_tcp_sendmsg_ret, int ret) {
    bpf_printk("tcp_sendmsg returned %d\n", ret);
    return 0;
}
```

```bash
# Available kprobes बघा:
cat /sys/kernel/debug/kprobes/list
# किंवा:
bpftrace -l 'kprobe:tcp_*'
```
```
kprobe:tcp_sendmsg
kprobe:tcp_recvmsg
kprobe:tcp_connect
kprobe:tcp_close
kprobe:tcp_v4_connect
```

---

### `tracepoint` — Stable kernel trace points

```c
// Syscall enter tracepoint:
SEC("tracepoint/syscalls/sys_enter_openat")
int trace_openat(struct trace_event_raw_sys_enter *ctx) {
    char fname[256];
    bpf_probe_read_user_str(fname, sizeof(fname),
                            (void *)ctx->args[1]);  // filename argument
    bpf_printk("openat: %s\n", fname);
    return 0;
}
```

```bash
# Available tracepoints बघा:
bpftrace -l 'tracepoint:syscalls:*'
```
```
tracepoint:syscalls:sys_enter_openat
tracepoint:syscalls:sys_exit_openat
tracepoint:syscalls:sys_enter_read
tracepoint:syscalls:sys_exit_read
tracepoint:syscalls:sys_enter_write
...
```

**kprobe vs tracepoint:**

| | kprobe | tracepoint |
|---|---|---|
| Stability | kernel version बदलल्यावर break होऊ शकतो | Stable ABI — नाव बदलत नाही |
| Coverage | सगळ्या exported functions | Kernel developers ने explicitly add केलेले |
| Performance | थोडं slow (int3 instruction) | Fast (static patching) |
| Use case | Deep kernel debugging | Production monitoring |

---

### `uprobe` / `uretprobe` — Userspace function hook

```bash
# nginx च्या ngx_http_process_request ला hook करा:
bpftrace -e 'uprobe:/usr/sbin/nginx:ngx_http_process_request {
    printf("nginx request: PID=%d\n", pid);
}'

# Python function hook:
bpftrace -e 'uprobe:/usr/bin/python3:PyObject_Call {
    printf("Python function called by PID=%d\n", pid);
}'
```

---

### `XDP` — eXpress Data Path (Fastest networking)

```c
// Network card वर packet येताच process करतो — kernel stack bypass:
SEC("xdp")
int xdp_drop_icmp(struct xdp_md *ctx) {
    void *data_end = (void *)(long)ctx->data_end;
    void *data     = (void *)(long)ctx->data;

    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > data_end) return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end) return XDP_PASS;

    // ICMP (ping) drop करा:
    if (ip->protocol == IPPROTO_ICMP) {
        return XDP_DROP;   // ← packet drop — fastest possible
    }

    return XDP_PASS;       // ← packet normal processing ला जाऊ दे
}
```

**XDP Return values:**

| Return | म्हणजे काय |
|---|---|
| `XDP_DROP` | Packet drop करा (DDoS protection) |
| `XDP_PASS` | Normal kernel network stack ला द्या |
| `XDP_TX` | Same interface वरून परत पाठवा |
| `XDP_REDIRECT` | दुसऱ्या interface ला redirect करा |
| `XDP_ABORTED` | Error — packet drop + trace |

```bash
# XDP program attach करा:
ip link set dev eth0 xdp obj xdp_prog.o sec xdp

# Status बघा:
ip link show dev eth0 | grep xdp
# xdp/id:42 (native mode — fastest)

# Remove करा:
ip link set dev eth0 xdp off
```

---

### `TC` (Traffic Control) — Egress + Ingress

```c
// XDP फक्त ingress — TC दोन्ही:
SEC("tc")
int tc_egress(struct __sk_buff *skb) {
    // Outgoing packets modify करा
    void *data = (void *)(long)skb->data;
    // ...
    return TC_ACT_OK;     // packet जाऊ दे
    // return TC_ACT_SHOT; // packet drop
}
```

---

### `LSM` (Linux Security Module) — Security hooks

```c
// File open होताना check करा:
SEC("lsm/file_open")
int BPF_PROG(file_open_check, struct file *file) {
    char fname[256];
    struct dentry *dentry = BPF_CORE_READ(file, f_path.dentry);
    bpf_d_path(&file->f_path, fname, sizeof(fname));

    // /etc/shadow access deny करा:
    if (__builtin_memcmp(fname, "/etc/shadow", 11) == 0) {
        bpf_printk("BLOCKED: access to /etc/shadow\n");
        return -EPERM;  // ← deny
    }
    return 0;           // ← allow
}
```

---

### `cgroup` — Container/namespace level control

```c
// Container च्या network access control करा:
SEC("cgroup/connect4")
int cgroup_connect(struct bpf_sock_addr *ctx) {
    // port 4444 ला connect होऊ देऊ नको (malware C2):
    if (ctx->user_port == bpf_htons(4444)) {
        return 0;  // ← block
    }
    return 1;      // ← allow
}
```

---

## Component 4 — eBPF Helpers

### Helper functions म्हणजे काय?

eBPF programs arbitrary kernel functions call करू शकत नाहीत — फक्त **approved helper functions** call करता येतात.

```c
// सगळ्यात जास्त वापरले जाणारे helpers:

// 1. Current process info:
u32 pid = bpf_get_current_pid_tgid() >> 32;
u32 tid = bpf_get_current_pid_tgid() & 0xFFFFFFFF;
u64 uid = bpf_get_current_uid_gid() >> 32;
char comm[16];
bpf_get_current_comm(&comm, sizeof(comm));

// 2. Time:
u64 ns = bpf_ktime_get_ns();    // nanoseconds since boot
u64 boot_ns = bpf_ktime_get_boot_ns();

// 3. Memory read:
u64 value;
bpf_probe_read_kernel(&value, sizeof(value), kernel_ptr);
char str[256];
bpf_probe_read_user_str(str, sizeof(str), user_ptr);

// 4. Map operations:
void *val = bpf_map_lookup_elem(&my_map, &key);
bpf_map_update_elem(&my_map, &key, &value, BPF_ANY);
bpf_map_delete_elem(&my_map, &key);

// 5. Debug output:
bpf_printk("debug: pid=%d\n", pid);  // /sys/kernel/debug/tracing/trace_pipe

// 6. Packet manipulation (network programs):
bpf_skb_load_bytes(skb, offset, &data, sizeof(data));
bpf_skb_store_bytes(skb, offset, &data, sizeof(data), 0);

// 7. Perf event:
bpf_perf_event_output(ctx, &events, BPF_F_CURRENT_CPU, &data, sizeof(data));
```

---

## Component 5 — CO-RE (Compile Once, Run Everywhere)

### Problem: Kernel struct offsets बदलतात

```c
// kernel 5.10 मध्ये:
struct task_struct {
    // ...
    pid_t pid;        // offset: 1234
    // ...
};

// kernel 5.15 मध्ये:
struct task_struct {
    // ...
    // (नवीन field add झाले)
    pid_t pid;        // offset: 1256  ← बदललं!
    // ...
};
```

### Solution: BTF + CO-RE

```c
// CO-RE वापरून — kernel version कुठलंही असलं तरी चालतं:
#include "vmlinux.h"  // BTF-generated kernel types

SEC("kprobe/do_sys_openat2")
int trace_open(struct pt_regs *ctx) {
    struct task_struct *task = (struct task_struct *)bpf_get_current_task();

    // BPF_CORE_READ — runtime ला correct offset शोधतो:
    pid_t pid = BPF_CORE_READ(task, pid);
    pid_t tgid = BPF_CORE_READ(task, tgid);

    bpf_printk("PID=%d TGID=%d\n", pid, tgid);
    return 0;
}
```

```bash
# BTF info आहे का check करा:
ls /sys/kernel/btf/vmlinux
bpftool btf dump file /sys/kernel/btf/vmlinux | head -20
```

---

## Component 6 — libbpf आणि bpftrace

### libbpf — C program मध्ये eBPF load करा

```c
// loader.c
#include <bpf/libbpf.h>
#include "my_prog.skel.h"  // auto-generated skeleton

int main() {
    struct my_prog *skel;

    // Open + Load + Verify + JIT:
    skel = my_prog__open_and_load();
    if (!skel) {
        fprintf(stderr, "Failed to load eBPF skeleton\n");
        return 1;
    }

    // Attach to hook point:
    my_prog__attach(skel);

    // Events read करा:
    while (1) {
        // ring buffer poll किंवा perf buffer poll
        ring_buffer__poll(rb, 100 /* timeout ms */);
    }

    my_prog__destroy(skel);
    return 0;
}
```

---

### bpftrace — One-liner scripting language

```bash
# Syntax:
# probe { action }

# probe types:
# kprobe:function_name
# kretprobe:function_name
# tracepoint:category:name
# uprobe:binary:function
# usdt:binary:probe_name
# profile:hz:99          ← sampling
# interval:s:1           ← periodic

# Built-in variables:
# pid, tid, uid, gid
# comm (process name)
# nsecs (nanoseconds)
# cpu
# curtask (task_struct pointer)

# Example — syscall frequency:
bpftrace -e '
tracepoint:raw_syscalls:sys_enter {
    @syscalls[comm] = count();
}
interval:s:5 {
    print(@syscalls);
    clear(@syscalls);
}'
```

Output:
```
@syscalls[nginx]: 45231
@syscalls[python3]: 12456
@syscalls[sshd]: 234
@syscalls[systemd]: 89
```

---

### bcc (BPF Compiler Collection) — Python interface

```python
from bcc import BPF

# eBPF program (C):
prog = """
#include <uapi/linux/ptrace.h>

BPF_HASH(counts, u32);  // PID → syscall count

TRACEPOINT_PROBE(syscalls, sys_enter_openat) {
    u32 pid = bpf_get_current_pid_tgid() >> 32;
    counts.increment(pid);
    return 0;
}
"""

b = BPF(text=prog)

# 5 seconds नंतर print करा:
import time
time.sleep(5)

print("PID      COUNT")
for k, v in b["counts"].items():
    print(f"{k.value:<8} {v.value}")
```

Output:
```
PID      COUNT
1234     156
5678     43
9999     12
```

---

## Real Debugging Example — Production issue कसं debug करायचं?

### Scenario: Web server slow आहे — कारण कळत नाही

```bash
# Step 1: Syscall distribution बघा
bpftrace -e '
tracepoint:syscalls:sys_enter_* {
    @[probe] = count();
}
interval:s:10 {
    print(@);
    clear(@);
    exit();
}'
```
```
@[tracepoint:syscalls:sys_enter_epoll_wait]: 45231
@[tracepoint:syscalls:sys_enter_recvfrom]: 12456    ← जास्त!
@[tracepoint:syscalls:sys_enter_read]: 8901
```

```bash
# Step 2: recvfrom latency distribution बघा
bpftrace -e '
tracepoint:syscalls:sys_enter_recvfrom { @start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_recvfrom  {
    if (@start[tid]) {
        @lat = hist(nsecs - @start[tid]);
        delete(@start[tid]);
    }
}'
```
```
@lat:
[1K, 2K)    45  |████████                      |
[2K, 4K)    89  |████████████████              |
[4K, 8K)    234 |█████████████████████████████ |
[8K, 16K)   567 |████████████████████████████████████████|  ← 8-16ms!
[16K, 32K)  123 |████████████████              |
```

```bash
# Step 3: कोण slow recvfrom करतोय?
bpftrace -e '
tracepoint:syscalls:sys_enter_recvfrom { @start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_recvfrom  {
    $lat = nsecs - @start[tid];
    if ($lat > 10000000) {  // 10ms पेक्षा जास्त
        printf("SLOW! PID=%d COMM=%s LAT=%dms\n",
               pid, comm, $lat/1000000);
    }
    delete(@start[tid]);
}'
```
```
SLOW! PID=1234 COMM=nginx LAT=15ms
SLOW! PID=1234 COMM=nginx LAT=23ms
SLOW! PID=5678 COMM=python3 LAT=18ms
```

```bash
# Step 4: Stack trace बघा — कुठून call होतोय?
bpftrace -e '
tracepoint:syscalls:sys_enter_recvfrom {
    @stacks = ustack();
}'
```
```
@stacks:
    recv+23
    ngx_http_upstream_recv_handler+156
    ngx_epoll_process_events+412
    ngx_worker_process_cycle+234
```

**Result:** nginx upstream (backend) slow आहे — nginx नाही. Database किंवा backend service check करायची.

---

## Quick Reference Card

```
MAPS:      HASH → ARRAY → LRU_HASH → RINGBUF → PERF_EVENT_ARRAY → PROG_ARRAY
HOOKS:     kprobe → tracepoint → uprobe → XDP → TC → LSM → cgroup
HELPERS:   bpf_get_current_pid_tgid → bpf_probe_read → bpf_map_lookup_elem
           bpf_perf_event_output → bpf_ktime_get_ns → bpf_printk
TOOLS:     bpftrace (scripting) → bcc (Python) → libbpf (C) → bpftool (inspect)
PIPELINE:  C code → clang -target bpf → Verifier → JIT → Hook → Map → Userspace
DEBUG:     /sys/kernel/debug/tracing/trace_pipe  (bpf_printk output)
           bpftool prog list   (loaded programs)
           bpftool map dump    (map contents)
           bpftool net show    (XDP/TC attachments)
```

थोडक्यात — **eBPF = Kernel मध्ये तुझी स्वतःची eyes आणि hands**. Verifier safety guarantee करतो, JIT performance देतो, Maps data share करतात. Networking, Security, Observability — तिन्ही एकाच mechanism ने. Source code नसला, reboot नसला, performance overhead नसला — तरी kernel आत काय होतंय ते 100% दिसतं आणि control करता येतं.
