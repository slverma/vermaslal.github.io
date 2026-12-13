# Flat interior design — project context

Everything a fresh session needs to carry on this work. Dimensions are the real,
drawn figures: if you change one here, change it in both HTML files too.

## What this project is

Interior design for the owner's own 3BHK flat, delivered as two self-contained HTML
pages. No build step, no dependencies to install, no server needed — open either file
in a browser.

| File | What it is |
|---|---|
| `index.html` | Interactive 3D scale model. The folder's landing page. Three.js r0.160.0 from unpkg via importmap. Orbit a dollhouse cutaway, fly to each room, or walk through in first person. |
| `carpentry-drawings.html` | Print-ready shop drawings for the carpenter. 12 sheets of scaled SVG elevations, finishes, hardware, quantities. Prints to A4, one sheet per page. |
| `Floor-plan2.JPG` | The builder's floor plan — the source of every room dimension. |

Nothing is published anywhere. The pages are local files.

**The two HTML files are NOT in step right now.** `index.html` carries the puja unit, the
closed TV box run and the 1′0″ dining shift. `carpentry-drawings.html` does not — the owner
asked for the 3D first and to leave the shop drawings for later. It still draws three open
boxes on the TV wall, has no puja sheet, and its Sheet 12 lists eight site checks instead of
nine. That is the next job on this project.

## Naming

Rooms are named by compass position only — **NE, NW, SW** for the three bedrooms, plus the
hall, kitchen, utility, lobby and the two balconies. The owner asked for this explicitly:
no occupant names anywhere, in any file. Where a dimension depends on who uses a room, say
what it depends on — a reach height, a desk that re-hangs higher — and never who.

| Room | Size | What is in it |
|---|---|---|
| **NE** | 11′ × 11′ | Wardrobe north, floating desk south, single bed |
| **NW** | 11′ × 11′ | Wardrobe west, floating desk east on the growth ladder, single bed |
| **SW** | 11′ × 13′ | Wardrobe north, workstation south under the window, queen bed, attached toilet |

## The brief, in the owner's words

- Two children, about 12 and about 7. The ages stay in this file because two dimensions
  depend on them: the NW desk starts at 2′1″ and the NW wardrobe rods sit at 3′6″.
- **Two study tables in two rooms** so the children study without interrupting each other.
- **A full-width wardrobe in each of the three bedrooms**, so every belonging has its own
  place and nobody wastes time searching for clothes, books or school things.
- **One big workstation**, wide enough for a 34″ ultrawide screen, three laptops and small
  equipment. 5′ × 3′6″ is sufficient.
- In the drawing area: **one TV unit with boxes below and a closed box run above**.
  The boxes over the screen must be capped and shuttered, not open shelves, so dust does
  not fall onto the TV.
- **One dining table with four chairs**.
- **A puja place in the drawing room.** The deity must **face WEST**, so he faces east while
  praying. Floor-standing cabinet, and every bay on it shuts.
- **The desks must float and be movable** — the workstation and both study tables — so they
  can be shifted when he changes his mind.

## Site constraints (these decide almost everything)

| Fact | Consequence |
|---|---|
| Entrance faces **west**; both balconies face **east** | East is the only real daylight |
| **3′0″ gap** to four-storey blocks on both north and south | Those windows are dim light-wells, not light sources, and the neighbours are close enough to see in |
| **25′ gap** to a four-storey block on the east | Balconies get real sun |
| 1st floor of 4 | — |
| Climate needs no AC | **Ceiling fans only** — 48″ sweep, five of them. No ducting, no AC cut-out in any loft |
| 1460 sqft super built-up, ≈1056 sqft carpet | — |

Two design consequences worth keeping: every finish is pale because the flat is dark, and
the **lower half of the north and south windows is frosted** because clear glass 3′ from a
neighbour has no privacy.

**Reversed advice, on purpose:** the usual rule is to keep screens off window walls to
avoid glare. That rule is void here — those windows are dim light-wells. That is why the
workstation is allowed to sit under the south window.

## Coordinate system in `index.html`

**1 three.js unit = 1 FOOT.** Everything is written in real feet and inches.

```
-Z = EAST   (balconies)        -X = NORTH  (3' gap)
+Z = WEST   (entrance)         +X = SOUTH  (3' gap)
```

Room rectangles are `[x1, z1, x2, z2]` in the `R` object:

```js
balcNE : [0,     0,    11.17, 5   ]   // 11'2" x 5'    NE balcony
bedNE  : [0,     5,    11,    16  ]   // 11'   x 11'   BEDROOM NE
wcN    : [0,     16,   7.33,  21  ]   // 7'4"  x 5'    common toilet
pasN   : [7.33,  16,   11,    21  ]   // 3'8"  x 5'    lobby
bedNW  : [0,     21,   11,    32  ]   // 11'   x 11'   BEDROOM NW
balcH  : [11,    2.33, 22,    7.33]   // 11'   x 5'    living balcony
hall   : [11,    7.33, 22,    32  ]   // 11'   x 24'8" drawing / dining
kitch  : [22,    3,    29.17, 14  ]   // 7'2"  x 11'
util   : [29.5,  3,    33,    14  ]   // 3'6"  x 11'
pasS   : [22,    14,   25.67, 19  ]   // 3'8"  x 5'    lobby + wash basin
wcS    : [25.67, 14,   33,    19  ]   // 7'4"  x 5'    toilet, ATTACHED to SW
bedSW  : [22,    19,   33,    32  ]   // 11'   x 13'   BEDROOM SW + workstation
```

Constants: `CH = 9.5` ceiling, `WT = 0.42` internal wall, `EWT = 0.6` external wall,
`DH = 7.0` door height.

## As-built facts that corrected earlier drafts

These came from the owner after the first versions were wrong. Do not "fix" them back.

1. The **kitchen/utility partition is a 4′0″ stub only** — the rest of that opening is open.
   It is drawn at the **east (window) end**; which end it really sits at is still unconfirmed.
2. **NE's door is on its WEST wall**, off the lobby — not the south. So the NE wardrobe
   takes the north wall.
3. There is a **wash basin in the lobby** outside the bedroom SW door.
4. The **SW toilet is ATTACHED**. Its door is on the bedroom's east wall next to the
   bedroom door; the lobby↔toilet wall at x=25.67 is solid. This forced the whole SW
   re-plan: wardrobe to the north wall, workstation to the south wall, bed to the west wall.
5. All **balcony doors and window doors are sliding, with transparent glass**.
6. **NW's window is centred on its north wall**; **SW's window is centred on its south
   wall**.

## The French cleat idea

This is the design's spine and the thing to explain to any carpenter. A 4″ strip of 19 mm
BWP ply ripped down its length at 45°. The lower half anchors to the wall; the upper half
is on the back of the desk or shelf and drops onto it. Load pulls the joint tighter.

It resolves the owner's contradiction — desks that are floating *and* movable — and it
lets the NW desk rise in 3″ steps as the child grows, with no tools and no new holes.

**Anchor into masonry, 8 mm sleeve anchors, minimum four per rung. Never plastic plugs in
the plaster skim.** Each rung carries a desk plus a person leaning on it.

---

# DIMENSIONS

Room sizes on builder plans are measured wall-centre to wall-centre, so the clear span
inside is about 5″ less. The wardrobe widths below are the real wall-to-wall figures.

## Ceiling and openings

| Item | Size |
|---|---|
| Clear ceiling height | **9′6″ — ASSUMED, not measured** |
| Door height | 7′0″ |
| Room doors, all five | 2′9″ × 7′0″ |
| NE balcony slider | 5′0″ wide |
| Living balcony slider | 6′0″ wide |
| North & south windows | 5′0″ wide, sill 2′7″, head 7′0″; lower half frosted |
| Internal wall thickness | 5″ (0.42′) |
| External wall thickness | 7¼″ (0.6′) |

## Bedroom NE — 11′ × 11′

| Item | W × D × H | Notes |
|---|---|---|
| Wardrobe | 10′7″ × 2′0″ × 9′5″ | North wall. 5 shutters + continuous loft |
| Study desk | 4′0″ × 2′0″ × 2′6″ | Floating, south wall |
| Cleat rail | 5′0″ run, 4″ wide | 6 rungs: 2′0″, 2′5″, 2′11″, 3′4″, 4′7″, 5′2″ |
| Book shelves × 2 | 3′6″ × 0′11″ | On the cleat at 5′2″ and 6′4″ |
| Single bed | 3′6″ × 6′3″ | Mattress |
| Bedside table | 1′6″ × 1′6″ × 2′1″ | |
| Ceiling fan | 48″ sweep | Hung at 8′4″ |

Wardrobe bays, left to right: HANGING long rod 6′0″ · HANGING short rod 3′9″ ·
5 SHELVES · 4 DRAWERS + shelf over · OPEN CUBBIES.

Balcony light arrives from the side, across the desk — not into the screen.

## Bedroom NW — 11′ × 11′

| Item | W × D × H | Notes |
|---|---|---|
| Wardrobe | 10′6″ × 2′0″ × 9′5″ | West wall |
| Study desk | 4′0″ × 2′0″ × **2′1″ today** | East wall. Re-hangs up to 3′4″ |
| Cleat rail | 5′0″ run | **7 rungs: 1′7″, 2′0″, 2′5″, 2′11″, 3′4″** (the growth ladder, ≈ 5″ apart) **+ 4′5″ and 5′0″** for the shelf |
| Book shelf | 3′7″ × 0′10″ | On the cleat at 4′5″ |
| Single bed | 6′3″ × 3′6″ | Mattress |
| Ceiling fan | 48″ sweep | |

Wardrobe bays: HANGING **low rod 3′6″** · HANGING low rod 3′6″ + 2 drawers ·
5 SHELVES, lower 3 within a child's reach · 4 DRAWERS soft-close · OPEN CUBBIES.

Everything used daily is low enough for a small child to reach. The loft takes what has
been outgrown. The desk moves up the first five rungs over the years, from 2′1″ today to
about 3′4″; the top two rungs carry the shelf, not the desk.

## Bedroom SW + workstation — 11′ × 13′

| Item | W × D × H | Notes |
|---|---|---|
| Wardrobe | 10′8″ × 2′0″ × 9′5″ | North wall |
| Workstation | **5′0″ × 3′6″ × 2′6″** | South wall, under the window |
| Cleat rail | 5′0″ run | **Split — see below** |
| Queen bed | 5′0″ × 6′6″ | Mattress. West wall |
| Bedside tables × 2 | 1′6″ × 1′6″ × 2′1″ | |
| Ceiling fan | 48″ sweep | |

**The split cleat rail matters.** Two lower rungs at 2′2″ and 2′8″ run the full 5′0″
because they sit below the 2′7″ sill. The four upper rungs (3′1″, 4′6″, 5′4″, 6′1″) stop
at **3′0″**, clear of the window — otherwise they would be drilled into the glazing reveal.
This clash was found while drawing the elevations and is fixed in both files.

Wardrobe bays: HANGING full rod 6′0″ · HANGING full rod 6′0″ · 6 SHELVES ·
4 DRAWERS with lockable top · SHORT HANG at 3′11″ + 2 shelves over.

Clearances, measured off the model by the new space layer — **not** the 2′0″ claimed in
earlier drafts: the gap between the wardrobe and the bed is **1′8″** carcass to bed base,
about **1′7″** once the shutter stands 1″ proud. On the other side of the bed there is 1′10″.
The chair is clear of the bed by 1′7″, and the paths from both doors are clean. 1′8″ is
walkable but it is not generous; moving the bed 4″ south would buy a true 2′0″ and still
leave 1′6″ on the far side.

## Drawing / dining — 11′ × 24′8″

| Item | W × D × H | Notes |
|---|---|---|
| TV unit | 6′0″ × 1′4″ × 1′6″ | Low run on the **south** long wall. 4 closed box drawers |
| Television | 55″ | Centre 4′4″ above floor, top of screen at 5′5″ |
| Overhead box run | 6′0″ × 1′3″ × 1′4″ | Underside at 6′4″. 3 shuttered boxes, solid bottom panel |
| Sofa | 6′0″ × 2′10″ × 2′9″ | 3-seater on the **north** long wall, **6′8″ from the screen** |
| Coffee table | 3′5″ × 2′7″ × 1′6″ | |
| Dining table | 4′0″ × 3′0″ × 2′5″ | Seats 4 |
| Dining chairs × 4 | 1′6″ × 1′5″ × 2′11″ | Seat at 1′5″ |
| Shoe cabinet | 1′11″ × 1′6″ × 2′7″ | Beside the front door |
| Ceiling fans × 2 | 48″ sweep | |

**Which wall the TV is on.** The owner asked for the sofa on the left and the TV on the
right, as the Top plan reads them: left is north, right is south. So the **TV is on the
south wall, against bedroom SW**, and the **sofa is on the north wall, against bedroom
NW**. This is the mirror of the first two drafts — do not swap it back.

It is still on a long wall, not the end wall, because the east balcony is at the end: the
screen never faces daylight. Across the hall the chain reads sofa 2′9″ · clear 6′4″ ·
TV unit 1′5″, and the screen is 6′8″ from the front of the sofa.

**Worth knowing:** the TV now backs onto bedroom SW instead of bedroom NW. Late-night
sound goes to the adults' wall rather than a small child's, which is probably the right way
round, but both walls are plain masonry with no insulation. The site check about whether
the hall wall can carry a 55″ bracket now applies to the **bedroom SW wall**.

**Boxes below and above, both closed.** The low run holds four box drawers. The overhead run
replaces the three open floating boxes of the earlier draft: three shuttered compartments,
2′0″ each, and its solid bottom panel is a canopy 11″ above the top of the screen. Open
shelves over a television shed dust straight onto the panel; shutters and a closed soffit do
not. Underside at 6′4″ also keeps it clear of anyone standing at the wall.

## Puja unit — drawing room, north-east corner

Against the hall's **east wall** (z = 7′4″), at its north end — the Ishan corner. The deity
**faces WEST**, so you stand west of the unit and **face EAST**. It is the only wall in the
flat that gives that orientation without praying in the entrance lobby.

Clear wall available: **2′3½″** — from the hall's north wall face at x = 11′2½″ to the
balcony slider jamb at x = 13′6″.

| Item | W × D × H | Notes |
|---|---|---|
| Puja cabinet | 2′2″ × 1′3″ × 6′6″ | Floor-standing. 4″ kick, 2 anti-tip anchors to the wall |
| Base cabinet | 2′2″ × 1′3″ × 2′2″ | 1 samagri drawer over a shuttered cupboard |
| Altar platform | top at **2′6″** | Granite grey, honed — ash and oil wipe off stone, not laminate |
| Deity bay | 2′2″ × 1′1″ × 2′8″ | 2′6″ to 5′2″. Pair of oak **jali shutters** that close |
| Top box | 2′2″ × 1′3″ × 1′4″ | 5′2″ to 6′6″. Solid shutters |
| LED strip | 3000 K warm | Under the deity-bay top, on a 5 A point at 3′0″ |

Everything on this unit closes — the deity bay behind jali, the top box behind solid
shutters. Same reason as the TV wall: nothing open collects dust.

**Consequence — the dining table shifts 1′0″ west**, to z 11′0″–14′0″. At its drawn position
(z 10′0″–13′0″) the nearest dining chair leaves only **1′0″** of floor in front of the unit,
which is not enough to stand and do arati. Moved, there is **2′0″** — enough to stand, and
more once that chair is pulled aside. The pendant and the
dining-end ceiling fan move the same 1′0″ with it; no fan then sweeps over the unit, so a lit
diya is safe. The balcony slider is 2′3″ away — open it and the smoke goes straight out east.

## Kitchen 7′2″ × 11′ + utility 3′6″ × 11′

| Item | W × D × H | Notes |
|---|---|---|
| Main counter | 6′1″ × 1′11″ × 2′10″ | Hob and chimney |
| Window counter | 4′8″ × 1′11″ × 2′10″ | Sink under the east window |
| Overhead cabinets | 3′3″ × 1′1″ × 2′7″ | Underside at 5′4″, 2′6″ clear working height |
| Fridge | 2′5″ × 2′5″ × 5′11″ | |
| **Partition stub** | **4′0″ × 5″ × 9′5″** | The ONLY wall to the utility |
| Washing machine | 2′4″ × 2′5″ × 3′1″ | |
| Utility counter | 3′0″ × 2′2″ × 2′10″ | With sink |

No overhead cabinet may be planned past the stub.

## Lobby wash basin

Vanity 2′7″ × 1′5″ × 2′7″, counter at 2′7″, mirror base at 3′2″. It serves the dining
side, because the SW toilet is attached and opens off that bedroom.

## Finishes

| Name | Hex | Where |
|---|---|---|
| Chalk white | `#F4F1EC` | Wardrobe shutters, loft, TV unit and puja carcass, box run. Matt laminate 1 mm |
| Natural oak | `#D8B887` | Alternate shutters, all desk tops, shelves, TV unit top, puja jali shutters |
| Inner white | `#E8E4DC` | All carcass interiors and drawer boxes |
| Cleat rubberwood | `#B08D57` | The rails, left honest in clear matt PU |
| Wall off-white | `#F2EEE7` | Walls and ceilings. Matt emulsion, high LRV |
| Bedroom floor | `#C6A67C` | Light oak wood-finish vitrified or laminate |
| Hall floor | `#E6DED0` | Ivory vitrified 2 × 2 |
| Granite grey | `#7B8086` | Counters and the puja altar platform. **Honed, not polished** |
| Sage | `#8FA39A` | Upholstery and bed linen accent |
| Terracotta | `#B4613A` | One accent only |

Shutters alternate white and oak, white at both ends, five per wardrobe. Loft shutters are
white throughout so the top reads as one band.

**These are screen colours, not samples.** The carpentry page says so in a red callout: the
carpenter must approve physical laminate against daylight on site, because a laminate that
looks warm in a showroom reads grey in this flat.

## Boards

| Use | Board | Thickness |
|---|---|---|
| Wardrobe, vanity and puja carcass | BWP 710 marine ply | 19 mm |
| Shutters | BWR ply, laminate both faces | 19 mm |
| Loft carcass and shutters | BWR ply | 19 mm |
| Drawer boxes and back panels | BWR ply | 12 mm |
| Cleat rails | BWP 710 marine ply | 19 mm |
| Desk tops and floating shelves | BWP 710, laminate both faces | 25 mm |
| Edge banding | PVC, matched to laminate | 2 mm |

Wardrobe build-up, bottom to top: 4″ kick + shutter + 1″ reveal + 1′8″ loft + 3″ cap
= 9′5″ total under a 9′6″ ceiling.

## Quantities

Wardrobe front elevation **300 sqft total** (NE 100, NW 99, SW 101).
Cleat rail runs 24 rft. Kitchen base units 10′9″ rft, overheads 6′5″ rft.
3 floating desks, 3 floating shelves, 1 TV unit + 1 overhead box run, 1 puja cabinet,
1 shoe cabinet, 1 basin vanity.

Hardware: 80 soft-close hinges, 17 drawer channel pairs, 15 gas loft stays, 7 hanging rods
(25 mm oval aluminium), 44 G-profile handles, 1 drawer lock, 92 × 8 mm sleeve anchors,
3 desk task lights + 3 under-shelf LED strips (4000 K) + 1 puja LED strip (3000 K),
38 levellers, 5 ceiling fans.

Added by the TV box run and the puja cabinet, over the earlier count: +18 hinges, +5 drawer
channel pairs, +13 handles, +12 anchors, +4 levellers, +1 LED strip. The 300 sqft wardrobe
figure is unchanged — neither new unit is a wardrobe. Puja front elevation is 14 sqft.

---

# STILL OPEN

Four things are unresolved. The first two change dimensions.

1. **Ceiling height is assumed at 9′6″.** Every shutter and loft height derives from it.
   The owner has been asked three times to measure floor to slab soffit in all three
   bedrooms. A 3″ difference changes all 31 shutters.
2. **Which end the 4′0″ kitchen/utility stub sits at.** Drawn at the east (window) end.
   Asked three times, still unanswered. If it is the other end, the overhead run moves.
3. **The tallest idol or framed photo is not known.** The deity bay is drawn 2′8″ tall and
   1′1″ clear in depth. Measure the tallest piece that must stand in it, with its throne or
   chowki, before the carcass is cut — this is the one figure on the puja unit that cannot be
   fixed afterwards.
4. **Publishing to a shareable claude.ai link was denied twice** by the permission
   classifier in the original session. Do not retry or work around it; it needs the owner
   to add a permission rule.

Sheet 12 of the carpentry set lists eight site checks, including the first two. The idol
height is not on it yet — the drawings have not been redrawn for the puja unit.

---

# TECHNICAL NOTES

Hard-won details. Breaking these reintroduces bugs that were already fixed once.

- **Clipping cutaway.** `renderer.localClippingEnabled = true` with one
  `THREE.Plane(new Vector3(0,-1,0), cutHeight)` applied to **every** material in `mats`
  plus `glassMat`, `frostMat`, `frameMat`. Miss one and fans, doors or the TV float above
  the cut. Default cut 6′.
- **Z-fighting.** Wardrobe shutters must stand `P = 0.05` ft proud of the carcass with
  `T = 0.09` thickness, handles proud too. Coplanar faces flicker — the owner reported this
  as "blinking doors". The same fault was fixed on the TV screen vs its bezel.
- **Chair direction.** `chair()` draws the backrest at local −z, so the occupant faces
  local +z. West-side chairs `+Math.PI/2`, east-side `−Math.PI/2`. Getting the sign wrong
  seats everyone facing the wall.
- **Sprite labels** store `userData.base` and rescale each frame by
  `clamp(cameraDistance/42, 0.30, 1.5)`, otherwise they balloon at close range.
- **Top plan view** must not be perfectly vertical — OrbitControls' azimuth goes degenerate.
  Use `{p:[16.5,78,33], t:[16.5,0,16]}`.
- **Narrow screens.** `FITK = min(1.8, max(1, 1.45 / aspect))` backs the camera off on a
  phone so the plan is not cropped; scene fog scales by the same factor or the model washes
  out grey. Room views use `min(FITK, 1.3)` — the full pull-back is only for whole-flat views.
- **Mobile sidebar.** Panel starts folded below 820px, `✕` in a sticky header at its top
  right, `☰ Controls` bottom-left to bring it back, auto-folds after a room jump. The
  sticky header background must be opaque or content ghosts through it.
- **CDN.** Three.js comes from unpkg via importmap. Keep it — it is the allowed host.
- **Space layer** (`gSpace`, checkbox "Space used & left", off by default). Per room, a chain
  of floor dimensions where every segment is either furniture (dark chip) or the clear floor
  left over (teal chip), and the chain adds up to the room's real inside face-to-face size.
  Two rules learned the hard way: the chip carries **the figure only, never a name** — a name
  wide enough to read overruns a 2′0″ segment and collides with its neighbour; and where two
  chains cross, a **de-collision pass** (`spreadChips`) slides each chip along its own chain's
  perpendicular until nothing overlaps, sized for the Top plan view where the sprite rescale
  sits at its 1.5 ceiling. Hand-placing the labels does not survive the next layout change.

## Verification

There is no test suite. Check changes by opening the pages in a browser, confirming the
console is clean, and looking at the result. `python3 -m http.server 8777 --bind 127.0.0.1`
serves the folder if a file:// URL causes module problems.

## House style

The owner wants plain, direct answers and real figures, not hedging. When a constraint he
gives makes earlier advice wrong, say so plainly rather than quietly changing the drawing.
He is designing his own home and reads every dimension — getting a number wrong costs him
money at the carpenter.
