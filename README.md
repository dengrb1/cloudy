# Cloudy PR visual evidence

Captured on Windows, 2026-11-29 (Asia/Shanghai), through cloudy-dev MCP isolated, signed-out, muted instances. No account data or authentication material is included. This evidence-only branch is not intended to merge into the application.

## Spatial/surround quality
- Before: original task baseline at 415266b.
- After: original implementation at d0f0754.
- The upstream PR carries the same feature patch on the newer dc8e42e baseline. These images document the original visual verification; they are not claimed to be recaptured against the newer commit.
- Includes light/dark playback and download menus, player menus, Now Playing settings overlay, and light/dark solid-material menus.
- The Now Playing More-menu quality child was offscreen in both versions and is not a verified interaction. Real VIP/SVIP playback and listening remain manual acceptance items.

## Search Enter
- Before: upstream/main dc8e42e.
- After: search PR commit 06f827e.
- Recaptured in this closeout: light suggestions, dark history and dark solid-material suggestions.
- Baseline: Down + Enter closed suggestions but remained on home. Fixed: the same interaction opened search for the selected song.
- Tooltip geometry is checked against popup bounds. Native Chinese IME candidate-confirmation is not covered.
