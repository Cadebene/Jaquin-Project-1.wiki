# ART MOOD
***

## ARTISTIC MOOD ANALYSIS

The visual style of ***Bomberman*** has evolved over the years, but maintains a distinctive graphic identity characterized by a cartoonish, colorful and accessible design. The following is a breakdown of the game's artistic mood:

### · KEY CHARACTERISTICS:

- **Humorous tone**: *Bomberman* features characters with exaggerated proportions, large heads and simple expressions. This style makes it appealing to players of all ages.
- **Simplistic but Expressive Design**: Despite their simplicity, the characters and settings are easily recognizable. The use of vibrant and contrasting colors helps to distinguish important elements in the gameplay.
- **Futuristic and Mechanical Themes**: In some installments, especially in *Bomberman 64* and *Super Bomberman R*, the stages feature sci-fi details, with metallic structures, neon lights and high-tech environments.
- **Retro and Pixel Art Influences**: In the classic versions (NES, SNES, Game Boy), the game uses pixelated graphics with a limited but effective palette. In modern versions, these elements have been maintained with improvements in resolution and smoothness of animations.
- **Modular Aesthetics**: Due to its grid-based nature, the stages are designed with repetitive blocks, maintaining a clear and orderly structure.

## SPRITES

The game uses two-dimensional sprites in a sprite sheet format (*spritesheets*), organized in a way that allows fluid animations. These include characters, explosions, items and visual effects.

### Formato Requerido:

- **Formato:** PNG con transparencia.
- **Resolución:** Siempre en potencias de dos (ej. 256x256, 128x128, 64x64) para optimización en motores gráficos.
- **Organización:** Debe incluir todas las animaciones en un orden lógico.

### Elementos Principales en los Spritesheets:

#### **Personajes (Bomberman y enemigos)**

- **Movimiento:** Caminata en cuatro direcciones.
- **Colocación de bomba:** Animaciones de colocación.
- **Explosión:** Expresiones de sorpresa y efectos de eliminación.
- **Victoria y derrota:** Posiciones de celebración o caída.

#### **Bombas y explosiones**

- **Bomba estática:** Representa la bomba antes de detonar.
- **Cuenta regresiva:** Opcional en algunas versiones.
- **Explosión en cruz:** Representación visual del daño en cuatro direcciones.
- **Impacto en bloques y enemigos:** Variaciones de la explosión.

#### **Ítems y potenciadores**

- **Aumento de bombas:** Permite colocar más bombas simultáneamente.
- **Aumento de rango de explosión:** Extiende el área afectada.
- **Velocidad:** Incrementa la rapidez del personaje.
- **Otros poderes especiales:** Como atravesar bombas, inmunidad temporal, etc.

## 3. Arte de Niveles (Tileset)

El arte de los niveles en *Bomberman* sigue una estructura modular con tiles (*tileset*) que se repiten en una cuadrícula.

### Formato Requerido:

- **Formato:** PNG con transparencia.
- **Resolución:** Potencias de dos (ej. 256x256, 128x64, 64x64, 32x32).
- **Organización:** Divididos en categorías para facilitar su uso en motores gráficos.

### Elementos del Tileset:

1. **Terreno base:** Fondo sobre el cual se colocan los elementos jugables.
2. **Bloques indestructibles:** Crean los muros permanentes del nivel.
3. **Bloques destructibles:** Se eliminan con las explosiones y pueden contener ítems.
4. **Puerta de salida:** Punto final del nivel, que se desbloquea tras eliminar a los enemigos.
5. **Decoraciones adicionales:** Elementos que enriquecen la ambientación sin afectar la jugabilidad.

### Ejemplo de Distribución en un Tileset (64x64 por tile):

```
+--------------------+
| Tierra | Muro Indestructible | Muro Destructible |
+--------------------+
| Puerta  | Potenciador 1 | Potenciador 2 |
+--------------------+
```

---

Este documento proporciona una base sólida para entender el arte de *Bomberman* y crear recursos gráficos organizados y optimizados para su implementación en un motor de juego. Si se necesitan referencias visuales o ejemplos específicos, se recomienda consultar bases de datos como *The Spriters Resource* o *OpenGameArt* para obtener inspiración y referencias legales.

