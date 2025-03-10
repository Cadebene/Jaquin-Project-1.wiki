# ART MOOD
***

## ANALYSIS

The visual style of ***Bomberman*** has evolved over the years, but maintains a distinctive graphic identity characterized by a cartoonish, colorful and accessible design. The following is a breakdown of the game's artistic mood:

### · KEY CHARACTERISTICS:

- **Humorous tone**: *Bomberman* features characters with exaggerated proportions, large heads and simple expressions. This style makes it appealing to players of all ages.
- **Simplistic but Expressive Design**: Despite their simplicity, the characters and settings are easily recognizable. The use of vibrant and contrasting colors helps to distinguish important elements in the gameplay.
- **Futuristic and Mechanical Themes**: In some installments, especially in *Bomberman 64* and *Super Bomberman R*, the stages feature sci-fi details, with metallic structures, neon lights and high-tech environments.
- **Retro and Pixel Art Influences**: In the classic versions (NES, SNES, Game Boy), the game uses pixelated graphics with a limited but effective palette. In modern versions, these elements have been maintained with improvements in resolution and smoothness of animations.
- **Modular Aesthetics**: Due to its grid-based nature, the stages are designed with repetitive blocks, maintaining a clear and orderly structure.


![enemies](https://github.com/helenablanco/fotos/blob/main/enemies%20bomberman.png)

## SPRITES

The game uses two-dimensional sprites in a sprite sheet format (*spritesheets*), organized in a way that allows fluid animations. These include characters, explosions, items and visual effects.

### · REQUIRED FORMAT:

- **Format:** PNG with transparency.
- **Resolution:** Always in powers of two (e.g. 256x256, 128x128, 64x64) for graphics engine optimization.
- **Organization**: Must include all animations in a logical order.### Elementos Principales en los Spritesheets:

### · **CHARACTERS (BOMBERMAN AND ENEMIES)**

- **Movement**: Walking in four directions.
- **Bomb placement**: Placement animations.
- **Explosion**: Surprise expressions and elimination effects.
- **Victory and defeat:** Celebration or fall positions.

![bomberman and enemies](https://github.com/helenablanco/fotos/blob/main/characters.png)

### · **BOMBS AND EXPLOSIONS**

- **Static bomb:** Represents the bomb before it detonates.
- **Countdown:** Optional in some versions.
- **Cross blast:** Visual representation of damage in four directions.
- **Impact on blocks and enemies:** Variations of the explosion.

### · **ITEMS AND POWER-UPS**

- **Bomb Boost:** Allows more bombs to be placed simultaneously.
- **Increased explosion range:** Extends the affected area.
- **Speed:** Increases the character's speed.
- **Other special powers:** Such as bomb traversal, temporary immunity, etc.

![items](https://github.com/helenablanco/fotos/blob/main/items.png)

## 3. LEVEL ART (Tileset)

The level art in *Bomberman* follows a modular structure with tiles (*tileset*) that repeat in a grid.

### · REQUIRED FORMAT
- **Format:** PNG with transparency.
- **Resolution:** Powers of two (e.g. 256x256, 128x64, 64x64, 32x32).
- **Organization:** Divided into categories for ease of use in graphics engines.

### · TILESET ELEMENTS:

1. **Base terrain:** Background on which the playable elements are placed.
2. **Indestructible blocks:** Create the permanent walls of the level.
3. **Destructible blocks:** They are eliminated by explosions and can contain items.
4. **Exit door:** End point of the level, which is unlocked after eliminating the enemies.
5. **Additional decorations:** Elements that enrich the environment without affecting the gameplay.

### · EXAMPLE TILESET LAYOUT (64x64 per tile):

```
+--------------------+
| Floor| Indestructible Wall | Destructible Wall |
+--------------------+
| Door | Power-up 1 | Power-up 2 |
+--------------------+
```
![tileset](https://github.com/helenablanco/fotos/blob/main/tileset.png)


---


