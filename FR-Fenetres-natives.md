<p align="right"><a href="EN-Native-windows">🇬🇧 Read in English</a></p>

# Fenêtres natives et AddOns

L'interface d'ArchRust a deux couches :

| Couche | Écrite en | Contenu |
|---|---|---|
| **Interface native** | Rust, d'après les fenêtres d'Archonia (`UI_1024X768.ini`) | minicarte, jauges et barre de compétences, cible, inventaire, fiche du personnage, discussion, menus… |
| **AddOns** | Lua, API façon World of Warcraft | ce que vous ajoutez |

Un AddOn ne remplace pas le code de l'interface native, mais il peut **piloter ses fenêtres** :
chacune est une frame Lua qu'on déplace, masque, estompe ou sur laquelle on accroche ses propres
frames. Le guide complet de l'API est dans
[`docs/ADDONS.md`](https://github.com/BlaMacfly/ArchRust/blob/main/docs/ADDONS.md) du dépôt.

## Le nom des fenêtres

Chaque fenêtre d'Archonia est une frame du **nom de sa section** dans `UI_1024X768.ini`, créée avant le
chargement des AddOns. Les plus utiles ont aussi un **alias façon WoW** :

| Alias | Fenêtre | Contenu |
|---|---|---|
| `Minimap`, `MinimapCluster` | `MiniMap` | minicarte et ses boutons |
| `PlayerFrame`, `MainMenuBar` | `UI_CharInfo` | jauges du joueur et barre de compétences |
| `TargetFrame` | `UI_TargetInfo` | cible |
| `PartyFrame` | `UI_Party` | groupe |
| `ContainerFrame1` | `UI_Inventory` | inventaire |
| `CharacterFrame` | `Character_Status` | fiche du personnage |
| `SpellBookFrame` | `UI_Skill` | livre des compétences |
| `QuestLogFrame` | `QuestMain_UI` | journal des quêtes |
| `WorldMapFrame` | `UI_WORLD_MAP` | carte du monde |
| `ChatFrame1EditBox` | `Chat_Input_Normal` | barre de saisie de la discussion |

S'y ajoutent les panneaux propres à ArchRust : `ChatFrame1` (lignes de discussion),
`ArchRustInfoFrame`, `ArchRustInventoryButton`, `ArchRustConsoleFrame`.

## Ce qu'on peut faire

| Action | Comment | Effet |
|---|---|---|
| **Déplacer** | `ClearAllPoints` + `SetPoint`, ou un glisser | la fenêtre native suit la frame |
| **Masquer** | `Hide` | la fenêtre n'est plus dessinée ni cliquable |
| **Rendre la main** | `Show` | le client l'affiche quand le jeu l'ouvre |
| **Estomper** | `SetAlpha(0 à 1)` | minicarte, jauges et barre de compétences, cible |
| **S'accrocher** | frame d'AddOn avec la fenêtre pour parent, ou ancrée sur elle | elle la suit partout |
| **Se dessiner par-dessus** | `SetFrameStrata("HIGH")` (ou plus) | au-dessus de l'interface native |

Tant que l'AddOn n'a pas touché aux ancres d'une fenêtre, sa frame suit la place d'origine de la
fenêtre (taille et position remises à jour à chaque image, par exemple quand la fenêtre du jeu change
de taille). Dès qu'il la place, c'est lui qui décide.

### Superposition

| Strate de la frame d'AddOn | Position | Souris |
|---|---|---|
| `BACKGROUND`, `LOW`, `MEDIUM` | **sous** les fenêtres natives | seulement hors des fenêtres natives |
| `HIGH`, `DIALOG`, `FULLSCREEN`, `FULLSCREEN_DIALOG` | **au-dessus** | partout |
| `TOOLTIP` | tout en haut | partout |

Une fenêtre native dont l'AddOn active la souris (`EnableMouse(true)`) reçoit les clics même au-dessus
de l'interface, ce qui permet de la glisser.

## Exemples

Déplacer la minicarte en haut à gauche et l'encadrer :

```lua
Minimap:ClearAllPoints()
Minimap:SetPoint("TOPLEFT", UIParent, "TOPLEFT", 20, -60)

local cadre = CreateFrame("Frame", nil, Minimap)
cadre:SetAllPoints(Minimap)
cadre:SetFrameStrata("HIGH")
local fond = cadre:CreateTexture(nil, "OVERLAY")
fond:SetAllPoints(cadre)
fond:SetColorTexture(1, 0, 0, 0.25)
```

Estomper la barre de compétences et masquer le cadre de cible du client (pour le remplacer par le
sien) :

```lua
MainMenuBar:SetAlpha(0.4)
TargetFrame:Hide()
```

Rendre la minicarte déplaçable à la souris et retenir sa place :

```lua
-- ## SavedVariables: MaMinicarteDB   (dans le .toc)
Minimap:SetMovable(true)
Minimap:EnableMouse(true)
Minimap:RegisterForDrag("LeftButton")
Minimap:SetScript("OnDragStart", Minimap.StartMoving)
Minimap:SetScript("OnDragStop", function(self)
  self:StopMovingOrSizing()
  MaMinicarteDB = { self:GetLeft(), self:GetBottom() }
end)

local f = CreateFrame("Frame")
f:RegisterEvent("PLAYER_LOGIN")
f:SetScript("OnEvent", function()
  if MaMinicarteDB then
    Minimap:ClearAllPoints()
    Minimap:SetPoint("BOTTOMLEFT", UIParent, "BOTTOMLEFT", MaMinicarteDB[1], MaMinicarteDB[2])
  end
end)
```

## Limites

- `SetScale` et `SetSize` ne redimensionnent pas une fenêtre native.
- `SetAlpha` n'agit que sur le HUD principal (minicarte, `UI_CharInfo`, cible) ; les autres fenêtres
  se déplacent et se masquent.
- `Show` n'ouvre pas une fenêtre fermée par le jeu (inventaire, banque…) : il rend seulement la main au
  client.
- `GetWidth`/`GetHeight` sont justes dès le chargement de l'AddOn ; `GetRect`, `GetLeft`… dès l'image
  suivante.
- L'apparence des fenêtres natives se règle aussi par `ArchRust.SetUIColor` (couleurs) et leurs images
  par un pack de ressources (voir [[Créer des assets|FR-Creer-des-assets]]).
