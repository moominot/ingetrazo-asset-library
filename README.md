# Render Studio Library for IngeTrazo

**Website of the extensions:** <https://moominot.github.io/extensions-ingetrazo/>

The **models**, **materials**, 360° **backgrounds** and **lights** to render with, in one tab of
[IngeTrazo](https://github.com/ingelibre/ingetrazo)'s tray: those of the drawing, those of your own folders, and free
ones from Poly Haven and ambientCG. A good companion of
[Render Studio](https://github.com/moominot/ingetrazo-render-studio), and it works on its own too.

![The Library beside a drawing, with the people of its Models page](docs/library.webp)

- **Find**: a page for each kind of thing, with a search by name, categories and previews.
- **Insert**: a model follows the cursor, a material loads the paint bucket, a background goes to Render Studio.
- **Keep**: **Save to catalog** for what you like of a drawing or of a site, **Export…** for files of its own.
- **Stay light**: heavy models go in as **proxies**, and Render Studio renders the full model.

## Install

In IngeTrazo, **Extensions ▸ Manage extensions…**, look for **Render Studio Library** and install it.

By hand: download `asset_manager-<version>.zip` from the
[releases](https://github.com/moominot/ingetrazo-asset-library/releases) and unpack it in IngeTrazo's plugins folder
(**Extensions ▸ Open plugins folder**; `%APPDATA%\ingetrazo\plugins\` on Windows), so that
`…/plugins/asset_manager/__init__.py` exists. Restart IngeTrazo.

It needs IngeTrazo 0.6.2.1 or later. The extension's folder and identifier are `asset_manager`, so settings, catalog
folders and updates carry on from earlier versions.

## The panel

The panel has one page for each kind of thing: **Models**, **Materials**, **Backgrounds** and **Lights**. On each page a
**source** box says where to look (the drawing, the whole catalog or one of its folders, or an online site), with a search
by name, a **category** filter, an **Update** button and a menu (≡) for the catalog's folders, the model sites and the
settings. Under the list: **Insert** (on models its arrow has **Insert as proxy**), **Save to catalog** and **Export…**.

- **Categories**: give any number of categories to an item of the catalog or of the drawing (right-click, **Categories…**)
  and filter by them. Online assets bring the site's own and keep them when saved to the catalog.
- **File…** inserts a file of your computer without adding it to the catalog (its arrow keeps it there): `.igz`, `.skp`,
  `.gltf`, `.glb` (compressed with Draco too), `.obj`, `.dae`, `.stl`, `.dxf`, `.dwg`, `.ies` and `.iglight`.
- **Export…** saves the chosen item as files of its own, wherever you say.
- While a model is being placed, the whole **box** it takes is shown.
- A very heavy download asks first, and a very heavy model goes in as a proxy; the catalog shows each item's file size.
- The mouse wheel scrolls the panel and its dialogs: it changes a drop-down or a slider only once you have clicked it.

Every change is one undo step. A long import (Insert in the catalog, a model dropped from a file) shows a progress
window: reading the file, building the parts, preparing the drawing.

## Your catalog

- **The catalog**: folders of your own **models** (`.igz`, `.skp`, `.gltf`, `.glb`), **materials** and 360° **backgrounds**
  (`.hdr`, `.exr`, and 360° photos in `.jpg` or `.png` in a folder marked as «Backgrounds»); add folders from the menu. A `.skp` shows the preview it carries; any model can have a `.png` with the
  same name next to it. Double-click, **Insert** or drag onto the view; a `.skp` comes in keeping its components and
  dynamic data: IngeTrazo's own importer (0.6.5 or later) reads them. When you add a folder you say **what is in it** (everything, or only models, materials, backgrounds or lights: it then shows only on those tabs; change it later from the menu or the settings) and whether it is **watched in
  real time** (a model saved or downloaded into it shows at once, marked ●) or read again with **Update**. Downloads as they
  come are understood too: a `.skp` or `.igz` **inside a `.zip`** is listed and taken out only when inserted, and a
  **material set** downloaded from any site — a folder or zip with a colour image and its maps (normal, roughness, AO,
  displacement…, recognised by the words in their names) — shows as a material: Insert loads the paint bucket with it, its
  maps copied with a `.pbr.json` manifest for Render Studio (the user's folder is left as it is).
- A `.skp` **dragged from the file explorer** onto the view keeps its components and dynamic data too, and follows the
  cursor to be placed.
- **Open a model site** opens, in your browser, the sites you list in **⚙ Settings**
  (Extensions ▸ Library settings…). Download into a watched folder — your Downloads
  folder, for instance — and the model is in the catalog, ready to drag onto the view.

## Models of the drawing

- **The drawing's components** (Models page, source **In this drawing**): each one once, with a preview and how many there
  are (the parts inside a dynamic component are not listed). The right-click menu has **Select all** (every instance that
  can be selected where you are editing; it says how many are inside other groups; the view's own right-click menu has it
  too, **Select all instances of «…»**), **Replace all…**, **Edit** and **Stand-in**. **Save to catalog** keeps a component
  as an `.igz` of its own.
- **Stand-in** (right-click on a component, or on any selection in the view): the component shows translucent in the
  drawing and the render leaves it out; clear it when the real thing is there. **Replace all…** swaps every placement of
  the chosen component for another one of the model (stand-ins are cleared first), **Edit** opens it for editing,
  **Select all** picks every placement.

## Materials

- **Materials with a name**: what a model brings without a name is called after the component («Armchair · 1»), so it can be
  chosen and edited in Render Studio. A model whose materials are all in **one picture** (a texture atlas) comes with them
  told apart by colour; it looks the same. Two materials of one colour stay together.
- **Materials of the drawing** are listed beside the catalog's, marked **(drawing)**, and have a folder of their own in the
  folder list (*Materials of this drawing*). **Save to catalog** keeps the chosen one in the extension's own folder
  (`Materials/`) as one **`.igmat`** — IngeTrazo's own material file, a single ZIP with the picture inside at its tile size,
  rotation and tint, the colour, the translucency and the finish — so IngeTrazo's own **Import…** and *My materials* take it too
  (it needs IngeTrazo 0.6.3; before that, and for a material whose picture has maps beside it — normal, roughness… — the
  catalog keeps a folder with a `.pbr.json` manifest, which holds the maps, and a plain colour gets a simple generated picture);
  **Save all** keeps every one that is not in the catalog yet. The catalog reads `.igmat` files wherever they are in its
  folders (one file can hold several materials, each its own entry), the manifest folders Render Studio reads, and Render
  Studio's older `.rsmat` files. It reads SketchUp's **`.skm`** material files too (a ZIP with `document.xml` and the pictures
  under `ref/`; the 290 materials of SketchUp 2026's own library all read): the picture at its tile size (the file gives it in inches),
  or the plain colour, the translucency (when the file switches it on) and the roughness, occlusion and metal maps it has,
  which painting copies with a `.pbr.json` manifest for Render Studio. The **normal map** of an `.skm` is left out on purpose:
  the file says which way its green channel points only as a number (`normalMapStyle`) that could not be checked against a
  render, and a map read the wrong way gives the relief upside down. A colourized texture (the file's type 2) is used as its
  picture, without the tint. **Insert** on an `.igmat` loads the paint bucket with its picture (or colour), tile size,
  translucency and finish; Render Studio's own settings for the material — the ones its `.igmat` carries beside — come with
  Render Studio's **Load material…**.

## Lights

- **Lights** (with Render Studio 0.38.0 or later): the lights of the
  drawing, Render Studio's ready-made ones, the ones you keep and nineteen public-domain light profiles (IES). **Insert** and
  click in the view where the light goes. Render Studio's windows of lights and materials have a **Library** button that
  keeps the chosen one in the catalog.
  A light is kept and exported as an `.iglight`, one file with its settings and its profile inside, which Render Studio's
  **Load…** opens too. The `.rslight` files of before are still read.

## Online sources

- **Online** — free CC0 assets from **Poly Haven** (polyhaven.com: HDRIs, materials, 3-D
  models) and **ambientCG** (ambientcg.com: HDRIs, materials, decals and atlases). **People** (Models page) are light, posed figures of about 1 MB made from the Microsoft Rocketbox
  avatars (MIT), fetched one at a time from github.com/moominot/ingetrazo-persones, and sixty **flat** ones that always face the
  camera, in ten drawing styles from 1620 to 2015. Choose the site in a page's
  source box. **HDRIs** become Render Studio's 360° background; **materials** come with all their maps (colour, normal, roughness, AO,
  displacement, metal…) and load the paint bucket with the colour image at the material's real
  size (ambientCG's **Decals** and **Atlases** are on the **Materials** page too, as categories of their own; they come with an opacity map), with a `<colour image>.pbr.json` manifest next to it naming the other maps for a
  renderer; **3-D models** (glTF) follow the cursor to be placed. Each source is reached only
  on its own servers, over https (redirects checked one by one); downloads are checked (MD5
  where the source gives it), kept in the extension's folder and reused. From an ambientCG zip
  only the map images (or, for an HDRI, the full-range `.exr`) are taken out. A glTF model's
  paints are registered under names that refer to the model («ArmChair_01», or «Model · Fabric»
  when the model has several), and a model comes in as a component, so Replace Component keeps
  its place. **Save to catalog** downloads the asset (if it is not here yet) and keeps a copy in the
  catalog (`Materials/`, `Models/` or `Backgrounds/` of the extension's folder), so it is there offline and in every drawing.

Two optional, unofficial modules add a source of their own to the Models page:
[IKEA furniture](https://github.com/moominot/ingetrazo-ikea) and
[BIM objects](https://github.com/moominot/ingetrazo-bim-finder). They are only in the
[author's catalog](https://github.com/moominot/ingetrazo-cataleg).

## Proxies

- **Insert as proxy** (under the arrow of **Insert**, for the catalog's and the online models): the model goes in as a
  light **envelope** in its place (its convex hull through some 64 of its outermost points, the
  gentle folds smooth; a rectangle for a flat model), and the full model is kept in an `.igz` of
  its own — in
  `<drawing>_proxies` next to a saved drawing (its path kept relative, so the project folder
  moves as a whole), in the extension's folder while the drawing has never been saved. The same
  model inserted again is a copy of the proxy already there. Good for heavy downloads (trees,
  furniture). A model holding **dynamic components** asks first: as a proxy their options and
  formulas cannot be changed until the original is shown again (while dragging it goes in as a
  proxy and the status line says so). The data follows the
  [Proxies extension](https://github.com/PESI3D/ingetrazo-proxies) (`ext["proxy_tool"]`), so its
  Show Originals / Show Proxies work on these proxies, and a renderer can swap the original in.
- **Right-click menu** on objects at the top level of the drawing — one undo step each:
  **Make proxy** (the object and every copy of its component become one proxy; name, place,
  layer, paint and lights stay; objects holding dynamic components ask first, and their dynamic
  data waits with the original), **Show original** (the full model back from its file, its
  materials registered, still marked as a proxy), **Show proxy** (back to the envelope; an
  original edited meanwhile is saved to its file first), **Open original in a new tab** (its
  `.igz` as a project of its own: edit it there and save; when the drawing comes back to the
  front, its proxies take the change — a new envelope, one undo step — and Show original and the
  render bring the edited model).

![A table set as a proxy (left: its envelope) and as the full model (right)](docs/asset_manager_proxies.png)

![The right-click menu on a proxy](docs/asset_manager_proxy_menu.png)

## With Render Studio

[Render Studio](https://github.com/moominot/ingetrazo-render-studio) makes photographic renders through Blender. Neither
extension needs the other, but they meet in the drawing's data: the Library's **HDRIs** are its 360° backgrounds, its
**materials** come with a `.pbr.json` manifest that Render Studio reads to use their maps, its **proxies** are rendered as
their full model, and a **stand-in** is left out of the render.

## Languages

Every language IngeTrazo speaks: English, Español, Català, Português (Brasil), 简体中文, 正體中文, Italiano, Bahasa
Indonesia, Français, Deutsch, Polski, Русский, Tiếng Việt, ລາວ, ไทย, 日本語, 한국어, Українська, العربية, Български and
Türkçe. It follows the language chosen in IngeTrazo.

## Tests

`bash tools/run_offline_tests.sh <IngeTrazo source folder>` runs the tests in `tests_su/`, without opening the program.

## Where it comes from

Until version 0.10.0 the Library was developed in
[ingetrazo-skp-dc-import](https://github.com/moominot/ingetrazo-skp-dc-import), where the packages of earlier versions
stay. Its history came along to this repository.

## Credits and licence

GPL-3.0-or-later.

- Proxies use the data format of PESI3D's [Proxies](https://github.com/PESI3D/ingetrazo-proxies) extension
  (GPL-3.0-or-later); no code is taken from it.
- Poly Haven's and ambientCG's assets are CC0. The people are made from the Microsoft Rocketbox avatars (MIT);
  the flat ones from 1620 to 1914 are cut out of prints of the Rijksmuseum (public domain).
