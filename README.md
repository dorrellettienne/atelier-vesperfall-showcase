# Atelier Vesperfall

**I built Atelier from scratch as a toolset for making Vesperfall, my Unreal Engine game prototype.** I directed the design and used AI coding agents to help implement and iterate the tools. A local model turns a brief into a scene recipe, Blender builds editable assets, and Unreal renders them with a custom storybook look.

![Windward Vale gameplay capture: the climb through the flower meadow toward the bell](docs/showcase/windward-vale.jpg)

*Windward Vale, captured in the playable Unreal build.*

## From brief to playable scene

I built Atelier so I could change a scene without starting over in the editor.

1. **Plan locally.** A short text brief goes to Qwen in LM Studio. In the prop-study builder, Python validates the result as three numeric settings before anything runs. A numeric input can skip the model entirely.
2. **Build and preview in Blender.** The generator uses the recipe to produce an editable Blender scene, a rendered preview and FBX meshes. Each build gets its own folder, so I can compare versions without overwriting hand edits.
3. **Bring it into Unreal.** I review the Blender output before choosing to import it into a separate Unreal art-lab map. The model suggests settings; it does not run generated code or edit the live game.

![Blender render of the Atelier prop study: a tower, lantern and shelves](docs/showcase/blender-prop-study.jpg)

*An Atelier prop-study preview rendered in Blender.*

## The render system

For Windward Vale, Blender generates terrain and reusable scenery with colour baked into the mesh vertices. Unreal adds surface pigment and wind, then a storybook post-process pass applies ink at depth breaks, softens colour, adds paper grain and fades the distance. I can switch looks in play and compare them from the same camera.

I also used **Muse Glimmer in LM Studio** to compare concept images with earlier playable captures and suggest palette and composition changes. It was an art-review step, not the renderer.

| Same Unreal camera, pass off | Storybook pass on |
| --- | --- |
| ![Windward Vale with the storybook pass disabled](docs/showcase/vale-without-pass.jpg) | ![The same Windward Vale view with the storybook pass enabled](docs/showcase/vale-storybook.jpg) |

![Atelier field guide showing Windward Vale and its visual review interface](docs/showcase/atelier-field-guide.jpg)

*Atelier’s field guide brings terrain, render comparisons and gameplay captures together for review.*

## Combat and playtesting

**Combat Studio** uses Python and FFmpeg to sample clips, then sends the evidence through MCP to a model running locally in LM Studio. It proposes bounded timing or spacing changes I can audition in a separate playtest. It cannot overwrite the live take.

**Automated playtests** use seeded runs and simulated inputs to check navigation, encounters, victory, defeat and reset. Controller feel and the final look are still judged by playing the build.

These are local prototypes, not packaged releases. This showcase contains original project captures and documentation, not the game source, editor project, reference media or development history.
