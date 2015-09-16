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

This could be done with any method, but some are bad / wasteful.

#### Meshes
Meshes alone don't seem worth it to instantiate on the fly for solid fills.

#### Textured Meshes or Quads
Really? You want to create an image of a given colour and use that to texture the object rather than just setting it? There are times this is advantageous to performance of course (Doge vs Doge combines this idea with spritebatching for its tiles, but it's the spritebatching that's good and makes the one time image creation worth it)

#### Filled Rects
This is the current method, and it works. I assume meshes once generated are faster than rects, though? The problem with meshes is instancing - each instance of one mesh has the same vertex colours; you want different colours / texture then you need a new mesh.

#### Fragment Shaders
You could combine the use of fragment shaders with meshes, by using any pre-existing mesh (saving the need to instantiate a new one for the desired colour) then override the vertex colours with a customised fragment shader? This sounds good, actually. Though more complex than filled rects. But if we're using meshes elsewhere (we will be), then there's scope for code reuse anyway.

Are there performance concerns with the fragment shader, though? Do we specify a new shader (with hardcoded colour)? Or do we provide a generic colour fill shader and pass the colour as a param (CPU - GPU communication is expensive)? Experimentation needed with this method.

I'm thinking we create new shaders with hardcoded colours (expensive...), and then use these shaders with setShader() (not expensive, and therefore better than passing the colour param, which is).
Then the question becomes is creating new shaders on the fly when needed as expensive as new meshes? Is it worth it over that, or even over filled rects?

The shader method could be made more efficient if you batched same-colour windows for drawing, but drawing order defines z-order, so this may not be possible.

Are we really likely to have enough windows on screen at the same time with enough different colours to ever make this inefficient, anyway? It's not like Doge vs Doge's tilemap. (also, would that be faster with meshes?! an experiment!)