# LYSOR OS XML Layout Specification (XMLUI_SPEC)

> Language: English · [中文](../XMLUI_SPEC.md)

Instant apps (`.lyap`) describe their interface layout declaratively with XML files, rendered by the XMLUI parser engine. The layout file is placed at `/layout/main.xml` inside the `.lyap` package.

## 1. Tags

### `<label>` — Text label

```xml
<label x="20" y="20" text="Hello World" />
```

### `<button>` — Button

```xml
<button x="100" y="100" w="120" h="36" text="OK" onclick="on_ok" />
```

### `<input>` — Input field

```xml
<input x="50" y="200" w="200" />
```

## 2. Attributes

| Attribute | Type | Description |
|------|------|------|
| x | int | X coordinate |
| y | int | Y coordinate |
| w | int | Width |
| h | int | Height |
| text | string | Displayed text |
| onclick | string | Name of the click-event callback |

## 3. Complete layout example

```xml
<layout>
    <label x="20" y="20" text="My Snap App" />
    <input x="20" y="60" w="200" />
    <button x="20" y="110" w="100" h="36" text="Submit" onclick="on_submit" />
    <button x="130" y="110" w="100" h="36" text="Cancel" onclick="on_cancel" />
</layout>
```

## 4. Sandbox restrictions

- An instant app's UI may only draw inside its own window.
- Reading the pixel content of other windows is prohibited.
- Event callbacks may only call APIs allowed inside the sandbox.
- Drawing that goes beyond the window bounds is clipped.

## 5. Manifest association fields

The manifest declares the layout and logic entry points (see [LYAP_SPEC.md](LYAP_SPEC.md)):

```
layout_path = "/layout/main.xml"   # path to the UI layout file
script_path = "/logic/main.js"     # path to the interpreted logic file
```

The callback name specified by `onclick` is implemented in the logic file and dispatched by name by the XMLUI runtime.
