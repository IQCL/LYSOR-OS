# LYSOR OS System Call ABI (SYSCALL_API)

> Language: English · [中文](../SYSCALL_API.md)

## 1. Calling convention

System calls enter the kernel through an **INT 0x80** trap gate:

| Register | Purpose |
|--------|------|
| `rax` | Syscall number (entry) → return value (exit, written back by the kernel) |
| `rdi` | Argument 0 |
| `rsi` | Argument 1 |
| `rdx` | Argument 2 |

Return value: `isize`. On success it is ≥ 0; on failure it is a negative error code (e.g. `-ENOSYS = -38`).

Kernel-side wrapper example (consistent with the kernel entry self-test code):

```rust
#[inline(never)]
unsafe fn syscall3(nr: usize, a0: usize, a1: usize, a2: usize) -> isize {
    let ret: isize;
    core::arch::asm!(
        "int 0x80",
        inout("rax") nr => ret,
        in("rdi") a0,
        in("rsi") a1,
        in("rdx") a2,
        options(nostack)
    );
    ret
}
```

## 2. Syscall numbers

| nr | Name | Arguments (rdi, rsi, rdx) | Return |
|----|------|----------------------|------|
| 1 | `open` | path_ptr, flags, mode | fd (≥ 0) or a negative error code |
| 2 | `read` | fd, buf_ptr, count | Bytes read |
| 3 | `write` | fd, buf_ptr, count | Bytes written |
| 4 | `close` | fd, -, - | 0 |
| 5 | `exit` | code, -, - | Does not return |
| 10 | `ipc_send` | chan, msg_ptr, - | 0 |
| 11 | `ipc_recv` | chan, msg_ptr, - | Bytes received (0 if no message) |
| 20 | `sched_yield` | -, -, - | 0 |
| 30 | `net_socket` | -, -, - | New TCP socket fd (< 0 on failure) |
| 31 | `net_connect` | fd, ip, port | 0 (`ip` is a big-endian IPv4 u32, `port` a big-endian u16) |
| 32 | `net_send` | fd, buf_ptr, len | Bytes sent |
| 33 | `net_recv` | fd, buf_ptr, max | Bytes received (0 if no data) |
| 34 | `net_close` | fd, -, - | 0 |

An unknown syscall number returns `-38` (ENOSYS).

## 3. File operations

The `open` flags match the constants of the VFS layer (defined in the VFS layer):

| Flag | Value | Meaning |
|------|----|------|
| `O_CREAT` | see the vfs module | Create if it does not exist |
| `O_RDWR` | see the vfs module | Read/write |
| `O_DIRECTORY` | see the vfs module | Open a directory |

Example (real kernel-mode self-test code; the user-mode ABI is identical):

```rust
let path = b"/tmp/sc_test\0";
let fd = syscall3(SYS_OPEN, path.as_ptr() as usize, O_CREAT as usize, 0);
let data = b"hello lysor";
let w = syscall3(SYS_WRITE, fd as usize, data.as_ptr() as usize, data.len());
let _ = syscall3(SYS_CLOSE, fd as usize, 0, 0);
```

Standard path conventions:

| Path | Purpose |
|------|------|
| `/etc` | System configuration |
| `/home/user` | User files |
| `/bin` | Native applications (.lyx) |
| `/tmp` | Temporary files |
| `/registry` | System registry |
| `/var/log` | Logs |

## 4. IPC calls

`ipc_send` / `ipc_recv` operate on the `LyMsg` structure (layout: see [IPC_API.md](IPC_API.md)):

```rust
let ch = ly_chan_open("demo", 0).unwrap();
let mut m = LyMsg::empty();
m.dst_tid = 0;              // 0 = any receiver
m.len = 5;
m.data[..5].copy_from_slice(b"hello");
syscall3(SYS_IPC_SEND, ch, &m as *const LyMsg as usize, 0);

let mut out = LyMsg::empty();
let n = syscall3(SYS_IPC_RECV, ch, &mut out as *mut LyMsg as usize, 0);
```

## 5. Scheduling yield

```rust
syscall3(SYS_SCHED_YIELD, 0, 0, 0); // voluntarily yield the CPU; returns 0
```

## 6. Error codes

| Error | Value | Meaning |
|------|----|------|
| ENOSYS | -38 | Unknown syscall number |
| Other negative values | < 0 | The specific operation failed (invalid fd, permission denied, whitelist denied, etc.) |
