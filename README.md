# Mint for Pascal

<p align="center">
  <img src="./src/assets/mint-pascal-hero.jpg" alt="Mint for Pascal" width="640">
</p>

Generate, browse, and add Mint 3D assets in Pascal Editor.

## What you can do

- Sign in with your Mint account.
- Browse your Mint 3D asset library.
- Generate models from a prompt or reference image.
- Optimize models and add them to your Pascal scene.

## Add Mint to Pascal

Pascal maintainers can follow the [integration guide](./HOST_INTEGRATION.md) to
install the plugin and connect it to the editor.

Supports Pascal `1.0.0-beta.4` and earlier Plugin API v1 releases back to `0.9.2`.

## Development

```bash
pnpm --filter @mint/pascal-plugin compatibility
pnpm --filter @mint/pascal-plugin type-check
pnpm --filter @mint/pascal-plugin test
```

## Releases

See the [changelog](./CHANGELOG.md) for each version's updates.

## Search free CC0 3D models from Claude or Codex (no account)

Need a ready-made CC0 GLB to drop into a scene without signing in or spending Credits? Connect Mint's no-account **Free 3D Library MCP** (`https://mcp.mint.gg/mcp/library`, Streamable HTTP):

```bash
claude mcp add --transport http mint-library https://mcp.mint.gg/mcp/library
codex mcp add mint-library --url https://mcp.mint.gg/mcp/library
```

Then ask your assistant: `"Use Mint's search_free_3d_models tool to find a free CC0 wooden dining chair and give me the GLB link and page URL."` See the [Free 3D Library MCP setup guide](https://mcp.mint.gg/?utm_source=github&utm_medium=readme&utm_campaign=mint_pascal_mcp#free-library) for Cursor, VS Code, and Claude Desktop. Or add in Claude (choose **Continue → Sign in now / Register automatically → Add → Connect**): [Mint Free 3D Models](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint%20Free%203D%20Models&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Flibrary) (no account) · [Mint 3D Print Maker](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint%203D%20Print%20Maker&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Fprint) (`https://mcp.mint.gg/mcp/print`, 200+ parametric STL/3MF parts, no account) · [Full Mint MCP](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp). Or add in Cursor: [Mint Free 3D Models](https://cursor.com/link/mcp/install?name=mint-library&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9saWJyYXJ5In0%3D) (no account) · [Mint 3D Print Maker](https://cursor.com/link/mcp/install?name=mint-print&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9wcmludCJ9) (no account) · [Full Mint MCP](https://cursor.com/link/mcp/install?name=mint&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcCJ9). On `https://mcp.mint.gg/mcp`, `search_free_3d_models`, `show_free_3d_model`, and `make_simple_3d_model` all cost 0 Credits.

## Mint 3D Tools, CC0 Assets & Docs

- [3D MCP server](https://mint.gg/3d-mcp-server) · [3D model API](https://mint.gg/3d-model-api) (AI generation via MCP or REST uses a Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5) · [Mint MCP Setup Guides](https://docs.mint.gg/integrations/mcp) · [Pascal Editor Plugin Docs](https://docs.mint.gg/integrations/pascal-editor)
- [Image to 3D](https://mint.gg/image-to-3d) · [Text to 3D](https://mint.gg/text-to-3d) · [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) — browser AI 3D generation (Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5)
- [9,659 Free CC0 3D Models](https://mint.gg/free-3d-models) ([free GLB models](https://mint.gg/free-glb-models) · [free CC0 3D models](https://mint.gg/free-cc0-3d-models) · [Three.js](https://mint.gg/free-3d-models/for/three-js) · [Blender](https://mint.gg/free-3d-models/for/blender) · [STL](https://mint.gg/free-3d-models/format/stl) — 8,938 Mint originals + 721 external CC0 GLB imports; GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals, no account)
- Free local browser tools (no upload, no account): [Online 3D Viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) — inspect, validate, optimize, or convert models locally in your browser
- [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [Best AI 3D Model Generator Right Now (Dec 2026)](https://mint.gg/best-ai-3d-model-generators) · [Meshy vs Tripo vs Rodin vs Hunyuan3D](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d) · [Measured 4-Generator ISS GLB Study](https://mint.gg/compare/mint-vs-meshy-tripo-rodin)
- **Packs, Plans, CC0 Bundles & Custom Modeling:** [One-time Credit Packs from $5](https://mint.gg/packs) (5,000 Credits, never expire, no subscription) · [Compare plans](https://mint.gg/pricing) (Explorer plans $20/mo or less, 24,000 Credits/mo) · [CC0 3D Model Packs & Asset Vaults ($19–$49, no subscription)](https://mint.gg/bundles) · [Custom 3D Modeling Service](https://mint.gg/3d-modeling-service) ($79 one custom model with preview before payment · $490 ten-pack · $990 25-pack · $990/mo Studio)

MIT licensed.
