# LYSOR OS IPC API (IPC_API)

> Language: English · [中文](../IPC_API.md)

LYSOR OS provides a **dual-channel IPC**: Channel A (message port, copy-based) and Channel B (shared memory, whitelist-authorized).

## 1. Channel A — Message Port

A bounded ring queue with fixed-size messages; the sender copies the message in and the receiver copies it out.

### Message structure `LyMsg` (`repr(C)`, matches the source)

```rust
pub struct LyMsg {
    pub src_tid: u32,          // sender thread id
    pub dst_tid: u32,          // destination thread id (0 = any)
    pub len: u32,              // payload length (≤ MSG_SIZE)
    pub data: [u8; 128],       // MSG_SIZE = 128
}
```

### API

```rust
/// Open a named message channel and return a channel handle.
/// owner_tid = 0 means any caller may send and receive (open channel).
pub fn ly_chan_open(name: &str, owner_tid: u32) -> Result<usize, &'static str>;

/// Send a message (copied into the queue; returns an error if the queue is full).
pub fn ly_chan_send(chan: usize, msg: &LyMsg) -> Result<(), &'static str>;

/// Receive a message. Returns Ok(None) when there is no message.
pub fn ly_chan_recv(chan: usize, caller_tid: u32) -> Result<Option<LyMsg>, &'static str>;

/// Close the channel.
pub fn ly_chan_close(chan: usize) -> Result<(), &'static str>;
```

### Send/receive example

```rust
// Public SDK module: ipc channel A — provides ly_chan_open, ly_chan_send, ly_chan_recv, ly_chan_close, LyMsg.

let ch = ly_chan_open("demo", 0).unwrap();

// Send
let mut m = LyMsg::empty();
m.src_tid = 1;
m.dst_tid = 0;
m.len = 5;
m.data[..5].copy_from_slice(b"hello");
ly_chan_send(ch, &m).unwrap();

// Receive
if let Ok(Some(msg)) = ly_chan_recv(ch, 1) {
    // msg.data[..msg.len as usize] is the payload
}
ly_chan_close(ch).unwrap();
```

The same semantics are also available through syscalls: `SYS_IPC_SEND` (10) / `SYS_IPC_RECV` (11); see [SYSCALL_API.md](SYSCALL_API.md).

## 2. Channel B — Shared Memory (Whitelist)

Zero-copy shared memory. Each shared region carries an **access whitelist**: callers not on the whitelist are explicitly rejected (`"whitelist denied"`); access is never silently allowed.

```rust
/// Create a named shared memory region; the owner is the initial whitelist member.
pub fn ly_shm_create(name: &str, owner_tid: u32) -> Result<usize, &'static str>;

/// Write `len` bytes starting at `offset`. The caller must be on the whitelist.
pub fn ly_shm_write(shm: usize, offset: usize, data: &[u8],
                    caller_tid: u32, flag: u32) -> Result<(), &'static str>;

/// Read `len` bytes starting at `offset`. The caller must be on the whitelist.
pub fn ly_shm_read(shm: usize, offset: usize, buf: &mut [u8],
                   caller_tid: u32, flag: u32) -> Result<(), &'static str>;
```

### Whitelist behavior

```rust
let shm = ly_shm_create("trusted", 1).unwrap();
ly_shm_write(shm, 0, b"ipc-b", 1, 0).unwrap();          // tid 1 is on the whitelist → OK
ly_shm_read(shm, 0, &mut buf, 1, 0).unwrap();           // OK

// tid 99 is not on the whitelist → Err("whitelist denied")
assert!(ly_shm_write(shm, 0, b"x", 99, 0).is_err());
```

## 3. Usage conventions

- There is a limit on the number of channels/shared regions (kernel TCB table); `close` them to return resources when done.
- `dst_tid = 0` means broadcast to any receiver; a specific tid delivers the message directly to that thread.
- If the payload exceeds 128 bytes, split it into several messages or use Channel B shared memory instead.
- A whitelist denial is a **hard error**: callers depending on it must handle the `Err`.
