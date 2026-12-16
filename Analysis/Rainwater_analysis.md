# Rainwater Gutter and Downpipe Analysis in IFC (Blender + Bonsai + IfcOpenShell)

Workflow used on `Sreekesh.ifc` (IFC4X3, Kollam, Kerala). Updated 16 December 2026.

> Screening estimate only. Replace the placeholder capacities and design rainfall with
> project data before relying on any result.

## 1. Setup

| Item | Used |
|---|---|
| Blender | 5.2 with the Blender MCP add-on (Claude ran Python inside Blender) |
| Bonsai / IfcOpenShell | The copy bundled with Bonsai |
| Units | Metres |
| Main model | `Sreekesh.ifc` |
| Linked overlay | `Sreekesh_RainwaterAnalysis.ifc` (same folder) |
| Backup | `Sreekesh_RainwaterAnalysis_backup.ifc` (overlay before the eave-edge fix) |

```python
import bonsai.tool as tool
ifc = tool.Ifc.get()            # in-memory IFC
obj = tool.Ifc.get_object(el)   # Blender object for an element
```

Changes are in memory until you **save the IFC in Bonsai**.

## 2. Workflow

1. Inspect classes, types and existing psets.
2. Find gutters and downpipes by **type name** (`Raingutter`, `4inch RainWater`).
3. Model a gutter at every eave that receives roof water, including inner (terrace) eaves.
4. Compute catchments, flows, capacities and utilisation.
5. Write `Rainwater_Analysis` on the elements.
6. Colour by query and save the scheme.
7. Build or update the linked overlay.

### Inspect the model first

Find gutters and downpipes by type name, not by guessing the class.

```python
import ifcopenshell.util.element as E
for el in ifc.by_type("IfcPipeSegment"):
    typ = E.get_type(el)
    print(el.id(), el.GlobalId, typ.Name if typ else None, E.get_psets(el).keys())
```

- `4inch RainWater` was first classed `FLEXIBLESEGMENT`, then changed to `RIGIDSEGMENT`.
- The same type also covers horizontal underground runs. Tell vertical from horizontal
  by **world-space** height.

## 3. IFC classes and standard psets

- Gutters: `IfcPipeSegment`, type predefined type `GUTTER`.
- Downpipes: `IfcPipeSegment`, `RIGIDSEGMENT` for rigid PVC.
- Gutter capacity: `Pset_PipeSegmentTypeGutter.FlowRating` (type). Fall: `.Slope`.
- Downpipe gradient: `Pset_PipeSegmentOccurrence.Gradient`.
- If the file defines no flow unit, assume m³/s (11.8 L/s = 0.0118).
- Demand and utilisation have no standard property, so use a custom set.
  Do not name it `Pset_...`.

## 4. Custom pset `Rainwater_Analysis`

| Property | Meaning |
|---|---|
| `DesignRainfall_mm_per_h` | i (150) |
| `RunoffCoefficient` | C (0.95) |
| `CatchmentArea_m2` | Plan area (see convention below) |
| `PeakFlow_L_per_s` | C × i × A ÷ 3600 |
| `Capacity_L_per_s` | Most the element can carry |
| `Utilisation_percent` | Flow ÷ capacity × 100 |
| `FailureIntensity_mm_per_h` | Capacity ÷ (C × A) × 3600 |
| `FailureRank` | 1 = first to fail in its group |
| `Status` | Critical ≥100 %, Watch 50–100 %, OK <50 % |
| `Basis`, `Remark` | How it was worked out, and open issues |

**Area convention**
- Gutter with outlets: area **per outlet**.
- Outer gutter with no outlet: share reaching each end.
- Terrace gutter (no downpipe yet): **whole** catchment.
- Downpipe: sum of its shares from all gutters.
- Overlay plate: whole catchment of the gutter.

`Pset_PipeSegmentTypeGutter` applies only to pipe segments of predefined type `GUTTER`.
Names starting `Pset_` are reserved for buildingSMART.
`FailureIntensity_mm_per_h` is the most useful value to colour by, as it does not depend
on one assumed rainfall. `FailureRank` helps when every status reads OK.

## 5. Catchment method (downhill, eave-constrained)

1. Ray-cast the roof meshes on a 0.25 m grid and keep the highest hit.
   Include small roofs that sit on the main roof.
2. From each cell follow the steepest of 8 neighbours. Where flat or in a pit, spill over
   the lowest route.
3. When the path leaves the roof, give the cell to a gutter **only if the exit point is
   within 0.5 m of that gutter's centreline segment**.
4. Otherwise mark it **unguttered**. Never pass it to the nearest gutter regardless of
   distance.
5. Check that gutter areas plus unguttered area equal the sampled roof area.

```python
d, gutter = min((dist_to_segment(exit_pt, g), g) for g in gutters)
key = gutter if d <= 0.5 else 0      # 0 = unguttered
```

**Why this matters:** the roof has an inner opening onto the terrace. The earlier method
sent water dripping there to gutters metres away, so catchments had patches that served
no eave of theirs.

**Network:** a gutter's outlets are the downpipes at it. A gutter's roof share is split
equally between outlets. An outer gutter with no outlet passes its share equally to the
gutters it touches.

### Earlier methods (kept for reference)

**Nearest gutter (quick, can be wrong):** ray-cast a 0.25 m grid and give each roof cell
to the nearest gutter centreline. It ignores slope, so hipped and valley roofs can be
assigned wrongly.

**Downhill, first version:** steepest descent, then the gutter nearest the exit point,
with off-roof treated as a drop to z = 3.0 m. It moved the courtyard-side gutter from
43 to 56 m² compared with nearest-gutter, but had no distance limit at the exit.

```python
def next_cell(c, visited):
    best, bs = None, 0
    for dx, dy in NB:                       # 8 neighbours
        n = (c[0]+dx, c[1]+dy)
        s = (Z[c] - Z.get(n, GZ)) / (step*math.hypot(dx, dy))   # off-roof = GZ
        if s > bs + 1e-9 and n not in visited:
            bs, best = s, n
    return best
```

## 6. Terrace gutters

Terrace opening: x 10.9–14.38, y 13.76–23.16, eave about 4.0 m.

| Gutter | Length (m) | Area (m²) | Flow (L/s) |
|---|---|---|---|
| 1 west | 9.40 | 27.0 | 1.07 |
| 2 north | 3.03 | 13.9 | 0.55 |
| 3 east | 9.40 | 24.4 | 0.97 |
| 4 south | 3.03 | 10.9 | 0.43 |

How they were added: `IfcPipeSegment` occurrences of `Raingutter`, profile taken from the
type's material profile set, extruded to length, top level with the eave, corners butted,
same storey as the existing gutters.

```python
el = ifcopenshell.api.root.create_entity(ifc, ifc_class="IfcPipeSegment", name=name)
ifcopenshell.api.type.assign_type(ifc, related_objects=[el], relating_type=typ)
rep = ifcopenshell.api.geometry.add_profile_representation(
    ifc, context=body, profile=profile, depth=length)
ifcopenshell.api.geometry.assign_representation(ifc, product=el, representation=rep)
```

## 7. Capacities (placeholders)

- Gutter: 11.8 L/s (Manning, 260 × 170 mm, 80 % fill, n 0.011, slope 1:500, × 0.5).
  Assumed the same for terrace gutters.
- 4-inch downpipe: 4 L/s. Not a code value. Check manufacturer data, NBC 2016 Part 9 or
  BS EN 12056-3.

### Writing properties

```python
import ifcopenshell.api.pset
import ifcopenshell.util.element as E

def get_or_add(prod, name):
    ex = E.get_pset(prod, name, should_inherit=False)   # essential
    return ifc.by_id(ex["id"]) if ex else ifcopenshell.api.pset.add_pset(ifc, product=prod, name=name)

ps = get_or_add(el, "Rainwater_Analysis")
ifcopenshell.api.pset.edit_pset(ifc, pset=ps, properties={
    "CatchmentArea_m2": 26.8, "Utilisation_percent": 9.0, "Status": "OK"})
```

Older IfcOpenShell versions use `ifcopenshell.api.run("pset.add_pset", ifc, ...)`.

**Type-level default:** `Rainwater_Analysis` on the type with `CatchmentArea_m2 = 0` and
`Status = "NotAssessed"` makes a gutter without its own set read as 0. Occurrence values
override it. Leave utilisation out so unassessed gutters do not look safe.

## 8. Results (150 mm/h, C = 0.95)

| Gutter ID | Whole catchment (m²) |
|---|---|
| 687343 | 12.1 |
| 687394 | 52.5 |
| 687445 | 53.3 |
| 687496 | 86.1 |
| 687547 | 6.5 |
| 687598 | 68.4 |
| 687649 | 13.9 |
| 687700 | 23.5 |
| 687751 | 10.0 |
| 687802 | 7.4 |
| Terrace (4 gutters) | 76.2 |
| Unguttered | 0.8 |
| **Total sampled** | **410.7** |

- Busiest downpipe: 423131, 47.8 m², 1.89 L/s, about 47 % of 4 L/s, overflowing near
  317 mm/h.
- Gutters stay under about 13 % of the assumed capacity.

## 9. Colour by property

Panel **Colour By Property**:

| Setting | Value |
|---|---|
| Colour By | Custom Query |
| Query | `Rainwater_Analysis.CatchmentArea_m2` |
| Palette | rocket |

Click the save icon, name the scheme (for example `CatchmentArea`), then save the IFC.
The scheme is stored as an `IfcGroup` with `BBIM_Search` JSON in its description.
Elements without the property show black, so isolate gutters and pipes.
This is a viewer setting. It does not create IFC styles or recolour linked files.

**Other useful queries:** `Rainwater_Analysis.Utilisation_percent` (CoolWarm, manual
0–100), `.Status` (qualitative palette) and `.FailureRank`. Manual min/max keeps the
scale meaningful; Automatic stretches the colours.

**Load, rename, delete:** Load Colourscheme only loads. Bonsai strips spaces and `%`
from the scheme name. To rename, set `group.Name`. To delete:

```python
import ifcopenshell.api.group
g = ifc.by_id(GROUP_ID)
assert '"type": "BBIM_Search"' in (g.Description or "")
ifcopenshell.api.group.remove_group(ifc, group=g)
```

## 10. Linked overlay and its colours

Colours are real IFC styles inside the overlay file:

`IfcTriangulatedFaceSet` ← `IfcStyledItem` → `IfcSurfaceStyle` →
`IfcSurfaceStyleShading` → `IfcColourRgb`

| Style | Meaning | RGB (0–1) |
|---|---|---|
| `Rainwater_Catchment_A` | under 15 m² | 0.80, 0.91, 1.00 |
| `Rainwater_Catchment_B` | 15–30 m² | 0.55, 0.78, 0.98 |
| `Rainwater_Catchment_C` | 30–60 m² | 0.30, 0.58, 0.90 |
| `Rainwater_Catchment_D` | 60–90 m² | 0.12, 0.36, 0.72 |
| `Rainwater_Catchment_E` | over 90 m² | 0.03, 0.17, 0.45 |
| `Rainwater_FlowArrow` | flow arrows | 1.00, 0.45, 0.00 |
| `Rainwater_Unguttered` | roof with no gutter | 0.90, 0.15, 0.10 |

The main file holds only the link: `IfcDocumentInformation` (purpose `LINKED_MODEL`) and
`IfcDocumentReference` (file name and 4 × 4 placement). Set viewport colour to
**Material** to see the styles.

**Refresh after editing the overlay from Python**

```python
bpy.ops.bim.unload_link(link_index=i)
os.remove(path + ".cache.blend")       # if it exists
bpy.ops.bim.load_link(link_index=i, use_cache=False)
```

If the overlay is also open in another Blender session, **close it there without saving**
and reopen. Saving a stale copy overwrites the changes.

### Building the overlay

Why linked: analysis geometry stays out of schedules and clash checks, and can be
unloaded in one click.

1. New file, same schema as the main model: project, site, building, storey, Model
   context and Body subcontext.
2. **Set the length unit to metres.**
3. One `IfcBuildingElementProxy` plate per gutter (`ObjectType = "RainwaterCatchment"`),
   two triangles per 0.25 m cell, 0.04 m above the roof.
4. Flat double-sided arrows (`ObjectType = "RainwaterFlowArrow"`): catchment to gutter,
   and gutter to outlet. Width grows with flow.
5. Give each element `Rainwater_Analysis` (area, flow, band, linked gutter GUID).
6. Add surface styles, group everything as "Rainwater analysis", write the file.

```python
fs = f.createIfcTriangulatedFaceSet(
    Coordinates=f.createIfcCartesianPointList3D(verts),   # file units
    Closed=False, CoordIndex=[(a+1, b+1, c+1) for a, b, c in tris])   # 1-based
rep = f.createIfcShapeRepresentation(body, "Body", "Tessellation", [fs])
style = ifcopenshell.api.style.add_style(f, name="Rainwater_Catchment_A")
ifcopenshell.api.style.add_surface_style(f, style=style, ifc_class="IfcSurfaceStyleShading",
    attributes={"SurfaceColour": {"Name": None, "Red": .8, "Green": .9, "Blue": 1.0},
                "Transparency": 0.25})
ifcopenshell.api.style.assign_representation_styles(f, shape_representation=rep, styles=[style])
```

**Link it:** Project Setup → Links → Link IFC, or `bpy.ops.bim.link_ifc(filepath=path)`.
Keep both files in one folder when using a relative path.

**See it:** Solid → Color: **Material** shows IFC colours; **Object** shows the
colour-by-property colours. Hide the roof (H, Alt+H restores) to see the plates.
Link row icons: arrow = selectable, box = wireframe, eye = show or hide.

## 11. Lessons learned and mistakes to avoid

| Problem | Fix |
|---|---|
| Overlay invisible, a few cm wide at the origin | `ifcopenshell.api.unit.assign_unit(f)` defaulted to **millimetres** while coordinates were in metres. Set the length unit prefix to `None` or create the file in metres, then reload without the cache. |
| `E.get_pset(el, name)` returned the **type's** pset | It inherits by default. Use `should_inherit=False` before editing, or you edit the type's values. |
| Vertical/horizontal test wrong | `obj.dimensions` is in **local** axes. Use the world-space bounding box (`obj.matrix_world @ Vector(corner)` for each `bound_box` corner). |
| Downpipe matched to the wrong gutter | Measure distance to the gutter **segment**, not only its end points. Downpipes can sit mid-run. |
| Catchments assigned to the wrong gutter on a hipped roof | Nearest-gutter ignores slope. Use the downhill method. |
| Catchment has patches far from its gutter | Count an exit only near that gutter's eave (section 5). |
| Inner (terrace) eave had no gutter | Check openings in the height map and ask what they are. |
| Everything reads "OK" | Nothing fails at the design rainfall. Colour by `FailureRank` or `FailureIntensity_mm_per_h`. |
| Colours not in other viewers | Bonsai colour-by-property is viewer-only. Use real IFC surface styles on geometry you create. |
| A needed element had vanished from the file | Check element IDs and GlobalIds again before writing; an element deleted in Blender is gone from the IFC. |
| Variables lost between MCP runs | Redefine them in each script. |
| Stale overlay open in a second session | Close it without saving, then reopen. |
| Changes lost | Edits through the Blender connection are in memory only. Save the IFC in Bonsai. |

### Checks before trusting the numbers

- Gutter catchments plus unguttered area equal the sampled roof area.
- No cells are left stuck in a pit.
- Each downpipe is attached to a gutter, and each gutter reaches an outlet (terrace
  gutters do not yet).
- Compare the plates against the roof drawing (ridge and valley directions).
- Replace gutter and downpipe capacities with manufacturer or code values.
- Set design rainfall from local data (IMD or a local authority) and re-run at a higher
  stress value; monsoon bursts in Kerala can exceed 150 mm/h.
- A gutter with no fall modelled needs checking against the drawing; standing water can
  overflow long before capacity.
- Rain falling directly on courtyards, terraces and verandahs is not counted.

## 12. Open items

- [ ] Add outlets or downpipes to the four terrace gutters (about 3 L/s now reaches the
      terrace).
- [ ] Check the terrace floor drain.
- [ ] Check the 0.8 m² unguttered patch, probably at the gable roof above gutter 3.
- [ ] Add flow arrows for the terrace gutters in the overlay (only plates were added).
- [ ] Confirm the total roof area: 410.7 m² now against 397.1 m² in the first run.
- [ ] Model or confirm gutter falls.
- [ ] Replace capacities and design rainfall with project data, and test a higher
      intensity.

## 13. Prompts for reuse

- "List all IfcPipeSegment types and counts with their psets."
- "Compute eave-constrained catchments and show unguttered roof before writing."
- "Add gutters along these inner eaves using the existing gutter type."
- "Update the linked overlay and reload the link."
- "Colour by catchment area and tell me how to save the scheme."
- "Compute catchments with the downhill method and show a table before writing anything."
- "Write `Rainwater_Analysis` on gutters and downpipes at 200 mm/h and C = 0.9."
- "Build the linked overlay IFC in metres with five style bands and flow arrows."
- "Set up the Colour By Property query for failure rank and tell me how to save it."