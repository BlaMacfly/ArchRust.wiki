<p align="right"><a href="FR-Fenetres-natives">🇫🇷 Lire en français</a></p>

# Native windows and AddOns

ArchRust's interface has two layers:

| Layer | Written in | Content |
|---|---|---|
| **Native interface** | Rust, after Archonia's windows (`UI_1024X768.ini`) | minimap, gauges and skill bar, target, inventory, character sheet, chat, menus… |
| **AddOns** | Lua, World of Warcraft-style API | what you add |

An AddOn does not replace the native interface's code, but it can **drive its windows**: each one is
a Lua frame you can move, hide, fade, or attach your own frames to. The full API guide is in the
repository's [`docs/ADDONS.en.md`](https://github.com/BlaMacfly/ArchRust/blob/main/docs/ADDONS.en.md).

## Window names

Each Archonia window is a frame named after **its section** in `UI_1024X768.ini`, created before the
AddOns load. The most useful ones also have a **WoW-style alias**:

| Alias | Window | Content |
|---|---|---|
| `Minimap`, `MinimapCluster` | `MiniMap` | minimap and its buttons |
| `PlayerFrame`, `MainMenuBar` | `UI_CharInfo` | player gauges and skill bar |
| `TargetFrame` | `UI_TargetInfo` | target |
| `PartyFrame` | `UI_Party` | party |
| `ContainerFrame1` | `UI_Inventory` | inventory |
| `CharacterFrame` | `Character_Status` | character sheet |
| `SpellBookFrame` | `UI_Skill` | skill book |
| `QuestLogFrame` | `QuestMain_UI` | quest log |
| `WorldMapFrame` | `UI_WORLD_MAP` | world map |
| `ChatFrame1EditBox` | `Chat_Input_Normal` | chat input bar |

ArchRust's own panels come on top: `ChatFrame1` (chat lines), `ArchRustInfoFrame`,
`ArchRustInventoryButton`, `ArchRustConsoleFrame`.

## What you can do

| Action | How | Effect |
|---|---|---|
| **Move** | `ClearAllPoints` + `SetPoint`, or a drag | the native window follows the frame |
| **Hide** | `Hide` | the window is no longer drawn nor clickable |
| **Give control back** | `Show` | the client shows it when the game opens it |
| **Fade** | `SetAlpha(0 to 1)` | minimap, gauges and skill bar, target |
| **Attach** | AddOn frame parented to the window, or anchored on it | it follows the window everywhere |
| **Draw on top** | `SetFrameStrata("HIGH")` (or above) | above the native interface |

As long as the AddOn has not touched a window's anchors, its frame follows the window's original
place (size and position refreshed every frame, for instance when the game window is resized). Once
the AddOn places it, the AddOn is in charge.

### Layering

| AddOn frame strata | Position | Mouse |
|---|---|---|
| `BACKGROUND`, `LOW`, `MEDIUM` | **below** native windows | only outside native windows |
| `HIGH`, `DIALOG`, `FULLSCREEN`, `FULLSCREEN_DIALOG` | **above** | everywhere |
| `TOOLTIP` | topmost | everywhere |

A native window whose mouse the AddOn enables (`EnableMouse(true)`) receives clicks even over the
interface, which lets you drag it.

## Examples

Move the minimap to the top-left corner and frame it:

```lua
Minimap:ClearAllPoints()
Minimap:SetPoint("TOPLEFT", UIParent, "TOPLEFT", 20, -60)

local border = CreateFrame("Frame", nil, Minimap)
border:SetAllPoints(Minimap)
border:SetFrameStrata("HIGH")
local fill = border:CreateTexture(nil, "OVERLAY")
fill:SetAllPoints(border)
fill:SetColorTexture(1, 0, 0, 0.25)
```

Fade the skill bar and hide the client's target frame (to replace it with yours):

```lua
MainMenuBar:SetAlpha(0.4)
TargetFrame:Hide()
```

Make the minimap draggable and remember its place:

```lua
-- ## SavedVariables: MyMinimapDB   (in the .toc)
Minimap:SetMovable(true)
Minimap:EnableMouse(true)
Minimap:RegisterForDrag("LeftButton")
Minimap:SetScript("OnDragStart", Minimap.StartMoving)
Minimap:SetScript("OnDragStop", function(self)
  self:StopMovingOrSizing()
  MyMinimapDB = { self:GetLeft(), self:GetBottom() }
end)

local f = CreateFrame("Frame")
f:RegisterEvent("PLAYER_LOGIN")
f:SetScript("OnEvent", function()
  if MyMinimapDB then
    Minimap:ClearAllPoints()
    Minimap:SetPoint("BOTTOMLEFT", UIParent, "BOTTOMLEFT", MyMinimapDB[1], MyMinimapDB[2])
  end
end)
```

## Limits

- `SetScale` and `SetSize` do not resize a native window.
- `SetAlpha` only affects the main HUD (minimap, `UI_CharInfo`, target); other windows can be moved and
  hidden.
- `Show` does not open a window the game has closed (inventory, bank…): it only hands control back to
  the client.
- `GetWidth`/`GetHeight` are right as soon as the AddOn loads; `GetRect`, `GetLeft`… from the next
  frame.
- The look of native windows can also be changed with `ArchRust.SetUIColor` (colours) and their images
  with a resource pack (see [[Creating assets|EN-Creating-assets]]).
