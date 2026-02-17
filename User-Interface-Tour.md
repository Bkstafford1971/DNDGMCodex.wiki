# User Interface Tour

Welcome to the **D&D Master Codex** — a clean, focused reference tool designed for quick lookups during sessions or prep.  
This page walks you through every major part of the interface so you (and your players, if you share your screen) can use it efficiently.

## 1. Overall Layout

The app uses a classic **sidebar + main content** layout:

- **Left Sidebar** (fixed-width, dark theme) – navigation & categories
- **Main Content Area** (light parchment background) – tables, welcome screen, search results, rules text
- **Global Search Bar** (top of main area)
- **Detail Modal** (centered popup that appears when clicking anything)

The design deliberately mimics old parchment tomes with red/gold accents — perfect for immersion without being distracting at the table.

## 2. Sidebar Navigation

The sidebar is divided into collapsible sections. Click the arrow (▾) to expand/collapse.

### Main Sections

- **Characters**  
  Backgrounds (General Info)  
  Feats (General Info) ← links to overview text  
  Races (General Info)  
  Alignment, Languages, Leveling Up, Multiclassing

- **Classes**  
  Individual class pages: Barbarian, Bard, Cleric, …, Wizard  
  (each shows hit dice, proficiencies, equipment, features, archetypes, spellcasting)

- **Races** (separate top-level entry)  
  All Races (Table) ← compact list view  
  Individual race pages: Dragonborn, Dwarf, Elf, …, Tiefling  
  (includes subraces when available)

- **Backgrounds**  
  Table/list of all backgrounds from Open5e

- **Feats**  
  Full table of feats pulled from your local `feats.json`  
  (offline-capable – no internet needed)

- **Combat**  
  Actions in Combat, Attacking, Combat Sequence, Cover, Damage and Healing, Mounted Combat, Underwater Combat

- **Equipment**  
  Adventuring Gear, Armor (General Info), Weapons (General Info), Coins, Equipment Packs, …, Tools, Trade Goods  
  + direct links to Weapons table and Armor table

- **Magic Items**  
  Full browsable list with rarity color tags

- **Spells**  
  All Spells (complete list)  
  Class-specific lists: Bard Spells, Cleric Spells, …, Wizard Spells

- **Monsters**  
  Complete monster list (paginated)

- **Gameplay Mechanics**  
  Abilities, Between Adventures, Environment, Movement, Rest, Saving Throws, Spellcasting, Time

- **Running a Game**  
  Conditions Info, Diseases, Madness, Magic Items, Monsters, NPCs, Objects, Pantheons, Planes, Poisons, Traps

Quick-access repeated links at bottom:  
Weapons • Armor

## 3. Global Search Bar

Located at the top of the main content area.

- Type 2+ characters → automatically searches **monsters** (current limitation)
- Results appear in a clean table format
- Click any row → opens detail modal

Future versions may expand search to spells, feats, conditions, etc.

## 4. Main Content Views

### Welcome / Start Screen

Shown when you first open the app or click the title “D&D Codex” at the top of the sidebar.

- Large D&D logo
- Dice set illustration
- Inspirational subtitle
- Session quote at bottom

### List/Table Views

Most categories show:

- **Title** (e.g. “FEATS”, “MONSTERS”, “SPELLS”)
- **Sortable/searchable table** (click row to view details)
- **Pagination buttons** (← Previous | Next →) when results span multiple pages

Special tables:

- **Feats** (local): Name | Prerequisite | Source
- **Monsters**: Name | Type | Size | Source
- **Magic Items**: usually Name | Type/Rarity | Source (with colored rarity tags)

### Detail Modal

Clicking any entry opens a large centered modal:

- **Close button** (×) top-right
- **Header** in deep red with elegant font
- **Content** rendered with proper formatting:
  - Spell stat blocks (level, school, casting time, range, components, duration…)
  - Monster stat blocks (AC, HP, Speed, ability scores grid, traits, actions)
  - Class/race/archetype features with tables & subsections
  - Markdown-rendered descriptions (bold, italics, lists, headers)
- Scrolls independently if content is long
- Click outside modal or × to close

## 5. Visual & Thematic Elements

| Element              | Description                                      | Purpose                              |
|----------------------|--------------------------------------------------|--------------------------------------|
| Sidebar background   | Near-black (#1a1a1a)                             | High contrast, low eye strain        |
| Accent color         | Deep red (#b91c1c)                               | Headings, borders, hover states     |
| Gold accents         | (#c9ad6a)                                        | Borders, submenu markers            |
| Parchment background | Light tan (#fdf1dc / #fdfdfd)                    | Readable, thematic                  |
| Rarity tags          | Colored pills (green uncommon, blue rare, etc.)  | Quick visual identification         |
| Monster ability grid | 6-column centered grid with bold stats           | Classic 5e stat block feel          |
| Source tags          | Small italic gray text (PHB, XGE, SRD…)          | Attribution & rules origin          |

## 6. Mobile / Tablet Behavior

- Sidebar becomes scrollable
- Modal takes ~90% of screen width
- Tables become horizontally scrollable if needed
- Text sizes remain readable (no tiny fonts)

Best experience still on desktop/laptop for DM screen sharing.

## Quick Tips for Session Use

- Pin the browser tab and use full-screen (F11)
- Open feats or conditions in one tab, monsters in another
- Use Ctrl+F / Cmd+F inside the modal for fast text search
- Local feats work completely offline — great for travel games

Enjoy running smoother, faster sessions!

Next: [[Getting Started]] or [[Customization & Extending]]