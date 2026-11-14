# LYSOR OS Window Management API (WM_API)

> Language: English · [中文](../WM_API.md)

`ly_wm` provides window lifecycle management, input event dispatch, and in-window drawing primitives. All drawing is forwarded to the GFX API (see [GFX_API.md](GFX_API.md)); applications never touch the framebuffer directly.

## 1. Window lifecycle

```rust
/// Create a window and return its handle idx.
pub fn ly_wm_create(title: &str, x: i32, y: i32, w: i32, h: i32)
    -> Result<usize, &'static str>;

/// Move the window.
pub fn ly_wm_move(idx: usize, x: i32, y: i32) -> Result<(), &'static str>;

/// Focus the window (raise its z-order).
pub fn ly_wm_focus(idx: usize) -> Result<(), &'static str>;

/// Maximize the window.
pub fn ly_wm_maximize(idx: usize) -> Result<(), &'static str>;

/// Destroy the window.
pub fn ly_wm_destroy(idx: usize) -> Result<(), &'static str>;

/// Query the window rectangle.
pub fn ly_wm_window_rect(idx: usize) -> LyRect;

/// Register the window's input callback (None = unregister).
pub fn ly_wm_set_handler(idx: usize, handler: Option<fn(LyInputEvent)>)
    -> Result<(), &'static str>;
```

`LyRect`:

```rust
pub struct LyRect { pub x: i32, pub y: i32, pub w: i32, pub h: i32 }
```

## 2. Input events

```rust
pub enum LyInputEvent {
    Key(u8),                    // keyboard scan code
    MouseMove(i32, i32),        // mouse position (framebuffer coordinates)
    MouseClick(i32, i32, u8),   // click position + button
}

/// Poll an input event (returns None when there is no event).
pub fn ly_wm_poll_input() -> Option<LyInputEvent>;

/// Dispatch an event to the focused window (used together with poll_input, or called by the system event pump).
pub fn ly_wm_dispatch(ev: LyInputEvent);

/// Hit test: screen coordinates → window idx.
pub fn ly_wm_hit_test(x: i32, y: i32) -> Option<usize>;
```

### Event loop (typical application skeleton)

```rust
let win = ly_wm_create("MyApp", 100, 100, 400, 300)?;

loop {
    if let Some(ev) = ly_wm_poll_input() {
        match ev {
            LyInputEvent::Key(code) => { /* keyboard handling */ }
            LyInputEvent::MouseMove(x, y) => { /* hover handling */ }
            LyInputEvent::MouseClick(x, y, btn) => { /* click handling */ }
        }
        ly_wm_dispatch(ev);
    }
}
```

## 3. Window drawing

Drawing primitives within the window area (automatically restricted to the window's own region; drawing goes through the GFX component):

```rust
pub fn ly_wm_rect(x: i32, y: i32, w: i32, h: i32, c: LyColor);
pub fn ly_wm_rrect(x: i32, y: i32, w: i32, h: i32, r: i32, c: LyColor);
pub fn ly_wm_round_rect(x: i32, y: i32, w: i32, h: i32, c: LyColor);   // 8px rounded corners
pub fn ly_wm_hline(x: i32, y: i32, w: i32, c: LyColor);
pub fn ly_wm_vline(x: i32, y: i32, h: i32, c: LyColor);
pub fn ly_wm_line(x0: i32, y0: i32, x1: i32, y1: i32, c: LyColor);
pub fn ly_wm_ring(cx: i32, cy: i32, ro: i32, ri: i32, c: LyColor);
pub fn ly_wm_tri(x0: i32, y0: i32, x1: i32, y1: i32, x2: i32, y2: i32, c: LyColor);
pub fn ly_wm_rect_alpha(x: i32, y: i32, w: i32, h: i32, c: LyColor, a: u32);
pub fn ly_wm_blit_rgba(src: *const u8, x: i32, y: i32, w: i32, h: i32, sw: usize, sh: usize);
pub fn ly_wm_blit_rgb(data: *const u8, w: i32, h: i32);
pub fn ly_wm_text(x: i32, y: i32, s: &str, c: LyColor);
pub fn ly_wm_text_sz(x: i32, y: i32, s: &str, size: u16, c: LyColor);
```

## 4. Window decoration

The system provides Win11-style title bar/border drawing and button hit-testing (minimize / maximize / close):

```rust
pub fn ly_wm_win11_frame(x: i32, y: i32, w: i32, h: i32, title: &str, focused: bool);
pub fn ly_wm_win11_btn_at(x: i32, y: i32, r: LyRect) -> i32;  // returns the button id
pub fn ly_wm_win11_hover(b: i32);
```

Applications generally do not call the decoration API directly; after a window is created, the system draws the title bar uniformly, and the application only paints the client area.

## 5. Animation and resolution

```rust
pub fn ly_wm_anim_tick();                       // advance window/taskbar animations
pub fn ly_wm_set_res(w: u16, h: u16) -> Result<(), &'static str>; // switch resolution
pub fn ly_wm_cursor() -> (i32, i32);            // query cursor position
```

## 6. Style rules

- Accent color `#2196F3` (Material Blue), background `#F5F5F5` (surface), text `#212121`.
- 8px rounded corners, flat design with no shadows.
- Solid-black square buttons and default system gray are prohibited.
