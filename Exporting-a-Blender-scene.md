The current scene can be exported as a Mitsuba scene under **File** -> **Export** -> **Mitsuba**

Some log messages are printed to the console. To see them under Windows, enable the console window under **Window** -> **Toggle System Console**. Under MacOS and Linux, simply run blender from the command line.

## What's supported ?

Currently, this feature only allows you to save a Blender scene as a Mitsuba-compatible scene. Future versions may support more fancy features, such as custom nodes for materials or in-blender rendering.

Export of the following Blender objects is supported:

- Objects:
  - Meshes
  - Metaballs
  - Text
  - Nurbs surfaces
- Material Nodes:
  - Diffuse BSDF :warning: *Mitsuba does not handle rough diffuse BSDFs currently*
  - Glossy BSDF
  - Emission BSDF
  - Glass BSDF
  - Principled BSDF
  - Image Texture
  - Vertex Colors
  - Mix Shader
  - Add Shader :warning: *Adding two BSDFs is not supported*
- Light Sources:
  - Point Light
  - Spot Light
  - Sun Light
  - Area Lights :warning: *Ellipse area lights are not supported*
  - Environment Maps