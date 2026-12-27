# Godot 4 Atlas UV-Safe 2D Pixel Outline & Hit-Flash Shader (CC0)

A lightweight, pure-math Godot 4.x `canvas_item` shader + `Sprite2D` helper that stops **neighbor-frame outline bleeding** on packed multi-frame sprite sheets (`hframes` / `vframes`), with **0 `custom_samplers` warnings** in Godot 4.3 OpenGL3 / GL Compatibility, WebGL, and Vulkan.

## Why standard 2D outline shaders bleed on sprite sheets

A typical 2D outline shader samples `UV + vec2(TEXTURE_PIXEL_SIZE.x, 0.0)` directly. On a tightly packed sprite sheet (`hframes > 1` or `vframes > 1`), pixels near a cell edge accidentally sample the adjacent animation frame and draw ghost outline bars along the border.

This shader computes the active cell bounds (`c_min`, `c_max`) from `hframes`/`vframes` and masks out any neighbor tap that leaves the current frame via `inside_cell(u, c_min, c_max)` without requiring custom sampler uniforms or extra sheet padding.

## Features

- **Atlas UV-Safe clamping:** Works on `0px`-padded multi-frame `Sprite2D` sheets (`hframes` / `vframes`).
- **4-way or 8-way crisp pixel outline:** Clean nearest-neighbor pixel silhouette.
- **Combo-safe combat hit-flash:** `atlas_uv_safe_sprite.gd` auto-syncs `hframes`/`vframes` and runs `trigger_hit_flash(0.09)` using `ignore_time_scale = true` + a token guard so rapid combos and `Engine.time_scale` hitstop never freeze a sprite white.
- **Preserves `modulate`:** Passes `COLOR` cleanly from `vertex()` via `varying vec4 v_modulate`.
- **CC0 1.0 Public Domain:** Use freely in game jam and commercial projects, no credit required.

## 30-Second Install (Godot 4.x)

1. Copy `atlas_uv_safe_outline_hitflash.gdshader` and `atlas_uv_safe_sprite.gd` into your Godot 4 project.
2. On your `Sprite2D`, assign a new `ShaderMaterial` using `atlas_uv_safe_outline_hitflash.gdshader`.
3. Attach `atlas_uv_safe_sprite.gd` to the `Sprite2D` (automatically syncs `hframes` & `vframes` on `_ready()`).
4. Set **CanvasItem -> Texture -> Filter = Nearest** for crisp pixel art.
5. Call `$Sprite2D.trigger_hit_flash(0.09, Color.WHITE)` on hit.

## Technical Write-Up & Live Browser Sandbox

- **Full technical breakdown (DEV.to):** https://dev.to/edwardlorian/how-to-fix-sprite-sheet-outline-bleeding-in-godot-4-webgl-2d-shaders-atlas-uv-safe-clamping-bmm
- **Try ShaderKnit 2D live in your browser (zero login, WebGL + Godot 4 `.gdshader` export):** https://edwardlorian2.github.io/#shaderknit
- **Free `$0+` ZIP download on Gumroad (type `0`):** https://lorialck.gumroad.com/l/atlas-uv-safe-outline-godot4
- **Full MIT Godot 4.3 Boss Juice Lite Addon (`HitstopManager` + `CameraPunch2D` + 3 shaders):** https://github.com/edwardlorian2/godot-2d-boss-juice-lite

## Optional Full Offline Suite (Winter Sale `-25%` = `$9.74` until Jan 5, 2027 at 18:00 UTC)

Want all 3 offline HTML5 Pro studios (**PixelBurst 2D v2.4**, **ShaderKnit 2D v2.4**, **ShatterKnit 2D v2.3**) plus `210` PNG FX/shatter sheets, `96` 16-bit WAV SFX, `30` Godot 4.3 shaders, the full Godot 4.3 addon, and `15` Unity 2D shaders/scripts (`367` files total)?
- **itch.io (PayPal / Card):** https://edwardlorian.itch.io/indie-2d-studio-mega-pack
- **Gumroad (PayPal / Apple Pay / Card / PPP, code `STARTER25`):** https://lorialck.gumroad.com/l/indie-2d-fx-bundle/STARTER25

> **Transparency note:** The shader math, exported pixel VFX, and WAV audio run on deterministic algorithms and DSP synthesis (zero generative image or audio AI). AI coding assistance helped build helper scripts, browser UI wrappers, and documentation.
