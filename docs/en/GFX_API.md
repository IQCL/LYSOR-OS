# LYSOR OS Graphics API (GFX_API)

> Language: English · [中文](../GFX_API.md)

GFX is the application's **only drawing outlet**. Applications (including the desktop, windows, and system software) must not write the framebuffer directly; every draw call is forwarded through the GFX API to the graphics component.

## 1. Call chain

```
App → ly_gfx_* (forward) → component call(slot, idx, regs)
     → graphics component (component-side private stack) → rasterize/draw → framebuffer
```

This public edition does not include the graphics component implementation (it belongs to the private full edition), but the **API contract and call indices remain stable** and are published for component developers.

## 2. Color type

```rust
pub struct LyColor { /* RGBA */ }

impl LyColor {
    pub const fn rgb(r: u8, g: u8, b: u8) -> Self;
    pub const fn surface() -> Self;   // #F5F5F5
    pub const fn accent() -> Self;    // #2196F3
    pub const fn text() -> Self;      // #212121
}
```

## 3. Call indices (component call fn_idx)

The 16 function indices of the component ABI layer (parameters start at `regs[0]`):

| idx | Name | Signature |
|-----|------|------|
| 0 | CLEAR | `clear(c)` |
| 1 | RECT | `rect(x, y, w, h, c)` |
| 2 | RRECT | `rrect(x, y, w, h, rad, c)` |
| 3 | HLINE | `hline(x, y, w, c)` |
| 4 | VLINE | `vline(x, y, h, c)` |
| 5 | LINE | `line(x0, y0, x1, y1, c)` |
| 6 | RING | `ring(cx, cy, r_outer, r_inner, c)` |
| 7 | TRI | `tri(x0, y0, x1, y1, x2, y2, c)` |
| 8 | RECT_ALPHA | `rect_alpha(x, y, w, h, c, alpha)` |
| 9 | BLIT_RGBA | `blit_rgba(src, x, y, w, h, src_w, src_h)` |
| 10 | BLIT_RGB | `blit_rgb(src, w, h)` |
| 11 | TEXT | `text(x, y, s, c)` |
| 12 | TEXT_SZ | `text_sz(x, y, s, size, c)` |
| 13 | WALLPAPER | `wallpaper(theme)` |
| 14 | FB_GEOM | `fb_geom() -> (w, h)` |
| 15 | SET_PIXEL | `set_pixel(x, y, c)` |

## 4. Application-layer function signatures

The stable wrappers used by application code, mapped one-to-one to the indices above:

```rust
pub fn ly_gfx_clear(c: LyColor);
pub fn ly_gfx_rect(x: i32, y: i32, w: i32, h: i32, c: LyColor);
pub fn ly_gfx_rrect(x: i32, y: i32, w: i32, h: i32, rad: i32, c: LyColor);
pub fn ly_gfx_round_rect(x: i32, y: i32, w: i32, h: i32, c: LyColor); // 8px rounded corners by default
pub fn ly_gfx_hline(x: i32, y: i32, w: i32, c: LyColor);
pub fn ly_gfx_vline(x: i32, y: i32, h: i32, c: LyColor);
pub fn ly_gfx_line(x0: i32, y0: i32, x1: i32, y1: i32, c: LyColor);
pub fn ly_gfx_ring(cx: i32, cy: i32, ro: i32, ri: i32, c: LyColor);
pub fn ly_gfx_tri(x0: i32, y0: i32, x1: i32, y1: i32, x2: i32, y2: i32, c: LyColor);
pub fn ly_gfx_rect_alpha(x: i32, y: i32, w: i32, h: i32, c: LyColor, a: u32);
pub fn ly_gfx_blit_rgba(src: *const u8, x: i32, y: i32, w: i32, h: i32, sw: usize, sh: usize);
pub fn ly_gfx_blit_rgb(src: *const u8, w: i32, h: i32);
pub fn ly_gfx_text(x: i32, y: i32, s: &str, c: LyColor);
pub fn ly_gfx_text_sz(x: i32, y: i32, s: &str, size: u16, c: LyColor);
pub fn ly_gfx_wallpaper(theme: u8);
pub fn ly_gfx_fb_geom() -> (u32, u32);
pub fn ly_gfx_set_pixel(x: i32, y: i32, c: LyColor);
```

## 5. Example

```rust
// Public SDK module: gfx — provides ly_gfx_clear, ly_gfx_rrect, ly_gfx_text_sz, LyColor.

ly_gfx_clear(LyColor::surface());
ly_gfx_rrect(20, 20, 200, 80, 8, LyColor::accent());
ly_gfx_text_sz(32, 44, "Hello LYSOR", 20, LyColor::text());
```

## 6. Conventions

- Text rendering is performed by the component-side vector font engine and supports full UTF-8; the application only supplies a `&str`.
- Parts of coordinates that fall outside the framebuffer are clipped on the component side.
- Application code is not aware of framebuffer addresses or resolution-switching details; query the resolution with `fb_geom()`.
