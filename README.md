# 2D Mobile Action-Management Prototype (Unity)

Horizontal (1920x1080) 2D mobile action-management game prototype built in Unity 6, focusing on core shop-order, persistence, and kitchen-scene transition loops with placeholder assets.

## Features Implemented
- **Resolution & UI Scaling:** Landscape `1920x1080` setup with `Canvas Scaler` (`Scale With Screen Size`, Match `0.5`) and edge-anchored controls.
- **Shop & Order Loop (`ShopScene`):** Dynamic multi-layer customer spawning (`CustomerManager`), order generation, toggleable `FridgePanel` inventory, stock deduction, and gold rewards (`EconomyManager`).
- **Persistence (`PlayerPrefs`):** Cross-scene gold, stock, and active customer/order state preservation; customer and order reset only after a completed sale.
- **Scene Navigation:** `KitchenScene` created, added to Build Settings, and connected via `SceneTransitionManager`.

## Current Limitations (WIP)
- Art assets are placeholders.
- Temporary starter stock values are used for rapid local testing and will be replaced by full hunting/crafting rewards before release.

## Next Steps
- Implement hunting/production stock generation inside `KitchenScene`.
- Add shop customization/upgrades (`Change` flow) connected to `EconomyManager`.
- Add gameplay screenshots or a short capture under `docs/`.

## Project Structure (Tracked)
- `Assets/` — Scenes, C# scripts, UI prefabs, placeholder sprites
- `ProjectSettings/` — Resolution, Build Settings, project configuration
- `Packages/manifest.json` — Package dependencies
