# Dune Patrol

Tavi navigates dust storms between orbital ports. Pico maps safe routes through the static.

![Captain and helper](preview.png)

Captain **Tavi** · Helper **Pico**

Palette in order of suit, trim, shadows and light

`#e09249` · `#65f2de` · `#243552` · `#fff8c4`

Select this directory using Crewdeck’s **From a folder…** option. Use **Show as** to test each state. A flag requests approval, raised hands invite your reply and the radio indicates waiting on a subagent. Every status has five animations. Fail and Rest (and their variants) play once and stay in their last pose; the falls land on alternating sides. All other animations loop. Sound uses Crewdeck defaults.

## Source

The models and animations are original, made in code by `source/build.cjs` (no 3D program, no outside textures or character assets). `node source/build.cjs` writes `captain.glb` and `helper.glb` again; edit the palette on its first line. `preview.png` shows stills rendered from those files, and `source/list.webp` is the picture for Crewdeck's theme list. MIT licence, see [LICENSE](LICENSE). Repository: `crewdeck-theme-dune-patrol`.
