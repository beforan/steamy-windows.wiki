We want certain styles of backgrounds to be achievable
- Transparent
- Solid colour fill
- Four corner gradient (FF7)
- Linear gradient
  - 2 colour edge to edge
  - 2 colour arbitrarily angled
  - arbitrary multi-step
- Rectangle gradient
  - x/y pos for "100%" point
- Radial gradient
  - x/y post for "100%" point
- Stretched texture
- Tiled texture
- Full screen (not per window) Gradients?
- Full screen Textures?

There are multiple ways to achieve several of these, and no one way can do all of them, so which methods should we use for each style?

If we use background objects, that denote their style and then a sort of content property with the actual data for that style (an RGBA colour table, an image, a fragment shader, a mesh) then we can change the method more easily without changing the interface to the user - User asks for a style, with some added information, and then we pick the current method to achieve that in the backend.

You should also be able to store predefined background specs as presets for reuse. This is particularly useful when using meshes or runtime generated textures, to ensure each of these tasks only needs performing once.

## Methods
- Filled Rects - can be used for solid colours (and is already in use)
- Textured / Per Vertex quadrilateral Meshes
- Fragment Shaders
- Textured Quads

## Styles progress
### Transparent
This is done; we just return from Window:drawBackground() doing nothing. I don't foresee this changing.

### Solid fill

This could be done with any method, but some seem bad / wasteful.

#### Textured Quads or Meshes

Wasteful without spritebatching, and we aren't drawing enough rects to warrant spritebatching.

#### Fragment Shaders

While viable to cause a fill regardless of the object's other rules about colour, this is likely inefficient and/or annoying to code. If you use a single shader and have to update the GPU with the colour, it's inefficient. If you have to create a new shader everytime you create a new colour, it's annoying to code, and potentially inefficient (depending how often you change colour and how many windows you're drawing, so not likely to cause us any issues)

#### Filled Rects

This works fine, and performance shouldn't be an issue at the number of windows we're likely to be drawing. However, This method ONLY deals with this one background style.

#### Filled / Per-Vertex Meshes

Setting per-Vertex colours for a fill seems irritating to code, but Love has a shortcut; Meshes for whom all vertices are white (255, 255, 255, 255) adopt the current global colour set by lvoe.graphics.setColor(). So we can have a filled mesh in a very similar manner to a filled rect.

Performance testing shows filled meshes are faster than filled rects.

Also meshes in general are usable for more background styles (e.g. They are the BEST way to do FF7-style 4-corner gradients, and probably a good way (with Fragment Shaders) to achieve all the gradient styles, and some texturing styles)

**Winner: Filled Meshes**

So, we keep a single small white mesh around permanently to use for ALL solid filled windows (scale them upon drawing)

### Four Corner Gradient (FF7 Style)

Per-Vertex Coloured Meshes. No contest. The Default Vertex shader even does interpolation for us; we literally just set the vertex colours. Meshes, so presets are viable and in fact encouraged.

Users of the library should create gradient presets, and we should COPY to an "in-use" mesh, as that can then be customised in real-time using Mesh:setVertex()

