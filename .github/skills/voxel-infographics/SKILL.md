---
name: voxel-infographics
description: Use when a user wants a voxel infographic, Minecraft-like editorial illustration, annotated isometric diorama, or block-built cutaway with screen-space callouts.
---

# Voxel Infographics

Build an original subject as a small, block-built world. Render the world without type; add the editorial layer separately so text stays exact and editable.

## Set the brief

Take the subject, purpose, exact copy, language, canvas size, and requested output from the user. Ask only for missing information that changes the design or the meaning. Default to a landscape 16:10 canvas, one central diorama and 3-5 callouts if none are supplied. Choose one visible landmark per callout. Preserve supplied case, punctuation, accents, numbers and units; never invent factual values.

| Knob | Starting point |
|---|---|
| Camera | Orthographic, approximately 45 degrees of yaw to the grid and 30-35 degrees above the horizontal; vertical edges stay vertical and receding edges stay parallel. Try 45-55 degrees of elevation for tabletop layouts with many flat objects. |
| Geometry | Dense axis-aligned cubes, slabs and stair steps. Build rims, curves and slopes from small stepped segments; keep square texels visible on close inspection. Mix 2-3 close block colors for stone, timber or foliage. |
| Lighting | One high directional key from upper left in the composition. Top faces are lightest, the lit wall reads mid-value, and the opposite wall is darker but retains its texture. Use coherent cast shadows, dark contact seams under objects and eaves, and predominantly matte materials. |
| Framing | Floating island: exposed layered cliff and muted blue sky. Cutaway: remove the near wall or roof so floors and landmarks read; keep its far half for context. Tabletop: use a bright central stage against a darker perimeter. |
| Palette | Use a neutral base and 1-2 subject accents, plus a contrasting backdrop. Echo one accent as the label stripe. Starting combinations: slate blue / teal / blossom pink; sandstone / walnut / teal; olive / gingham red / toasted gold. |
| Overlay | Warm off-white (`#F2EFE9`) flat cards with square corners, dark charcoal type (`#252525`), and a single accent stripe. Use a blocky condensed display face for the headline and label headings, and a clean sans-serif for body copy. Supplied text casing overrides display defaults. |

Angles and colors are adjustable starting points, not measurements of any reference image. Keep the 3D layer sharp without depth-of-field blur, glossy toy plastic, rounded low-poly shapes or perspective convergence.

## Compose the two layers

1. **Plan the footprint.** Put the main subject on a diagonal and leave quiet pockets for a title card, usually upper left, and for callouts around the perimeter. Allocate these pockets before rendering; don't ask for blank signboards inside the 3D world. Use a small pixel emblem on the title card only if it helps.
2. **Render text-free artwork.** Write the prompt in this order: subject and visible landmarks; framing and placement; camera; voxel geometry and materials; light and palette; reserved label pockets; canvas ratio. Specify no writing, logos, HUD, callout lines or rendered cards. A native render may only approximate the target ratio: fit or crop to the final canvas without stretching, then place anchors on the fitted image.
3. **Set the overlay in page space.** Use a flat title/intro card and compact rectangular or subtly tapered callout cards. At 1600 px canvas width, start with a 5 px accent stripe, a 2 px off-white leader (`#FFF8EA`) and a small square tip; scale these to the canvas. Route each leader horizontally or vertically, using right-angle elbows where needed. Place the tip on the actual visible feature, not nearby negative space. Keep the cards level with the canvas and move them or reroute lines to avoid crosses, faces, and focal details. Wrap copy without changing it. Give the cards generous internal padding and skip bevels, glows and drop shadows.

## Deliver the requested output

- **Finished infographic:** If an image tool is available and the user has asked to create the graphic, generate the text-free artwork. Inspect the fitted artwork before placing any leaders. Save the base PNG and a composited, editable SVG at the requested canvas size. Use SVG `text`/`tspan` and keep the overlay in a separate named group. Escape XML characters such as `&`, retain literal Unicode and provide font fallbacks. Embed the base PNG for a portable SVG; if linking it instead, use a relative reference and deliver both files together. Export a flattened PNG only if requested and supported.
- **Prompt or designer handoff:** Return the copy-ready scene prompt, canvas dimensions or ratio, palette, and a callout table with `exact text | target landmark | card position | leader route`. Use provisional normalized coordinates (top-left origin; 0-100 on both axes) when no rendered image exists, and mark targets for adjustment against the final artwork. Do not generate an image for a prompt-only request.
- **No image tool, or generation fails:** Say what could not be produced and return the prompt and designer handoff instead. Do not claim a finished or visually checked image.

## Check the result

- The top and both visible side planes read at a glance; scale does not visibly shrink toward a vanishing point; round objects have stepped edges.
- Cast shadows fall consistently and dark faces keep surface detail. Labels remain flat and readable over the artwork at intended display size.
- Compare displayed labels with the supplied copy, including punctuation and accents. Check line wraps, clipping, leader endpoints, overlap and margins. For SVG, confirm it opens with the base image visible and text still editable. Report any check you could not perform.

## Example

**Brief:** A neighborhood seed library with a roof cutaway, 1600 x 1000, exact callouts `Return & Sort` and `Take One, Plant One`.

**Base-art prompt:** "Landscape 16:10 orthographic voxel cutaway of a neighborhood seed library. Remove the near half of the timber roof; leave the rear roof and rafters visible. Put a return slot and sorting trays on the left and a bank of seed-envelope drawers on the right. Place the kiosk diagonally on a small garden plot. Use a 45-degree yaw and 35-degree elevation, square block textures, sage shelves, sandstone paving and walnut beams. Light it from upper left with distinct face values, directional cast shadows and dark seams under shelves. Leave quiet pockets above and to either side of the kiosk. Text-free artwork: no signs, logos, caption cards or pointers."

**Designer handoff (provisional):**

| Exact text | Target landmark | Card position | Leader route |
|---|---|---|---|
| Return & Sort | Return slot | Upper left, near (12, 24) | From card bottom down, then right toward (35, 44) |
| Take One, Plant One | Seed drawers | Upper right, near (76, 24) | From card bottom down, then left toward (67, 45) |
