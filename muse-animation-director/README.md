# Director de Animación para Muse AI

Dirige animaciones en Muse en clips atómicos de 10 segundos, con inicio, desarrollo y cierre dentro de cada clip, pose de reposo al final y un solo estilo fijo para toda la secuencia.

Muse genera clips de 10 segundos y no puede producir clips más cortos. Por eso nunca se pide "un video de 30 segundos" como una sola instrucción: se descompone en exactamente N = duración total / 10 clips. Para 30 s son 3 clips.

## Qué hace esta skill

- **Fase 1 — Propuesta de Director (solo texto):** pide idea/tema, formato 16:9 o 9:16, estilo visual y duración (30 s por defecto), calcula N y entrega una tabla con un beat por clip, su objetivo narrativo, su prompt de 6 partes, su anclaje de continuidad y qué verificar en los frames 0 s, 5 s y 10 s. Espera aprobación explícita. No genera nada antes.
- **Fase 2 — Generación y Ensamblaje (solo tras aprobación):** genera cada clip en orden con su prompt, verifica frames en 0 s, 5 s y 10 s contra el anclaje, regenera solo el clip que derivó (nunca toda la secuencia) y ensambla con tail-frame chaining: el frame final del clip A es la referencia del clip B. Si no es posible, une con FFmpeg y añade una transición de 0.2 s (corte seco o fundido de 4 frames, nunca más).

## Regla de oro del timing

Cada clip DEBE terminar en una pose de reposo (settle pose). El último segundo (9-10 s) es siempre para que el personaje vuelva a una postura neutra y la cámara se detenga. Esto es lo que impide que Muse "estire" la escena buscando continuidad. Prohibido dejar acciones "abiertas" o "continuará" para el siguiente clip.

## Plantilla de prompt de 6 partes (obligatoria, en inglés)

1. Duration & Aspect: `[10 seconds, 9:16]` o `[10 seconds, 16:9]`
2. Character: `[Character DNA: <rasgos exactos>, same proportions, same line weight and palette as reference snapshot <ID>]`
3. Setting: `[<escenario>, same background layout as reference snapshot <ID>]`
4. Timed Beats (CRÍTICO): `[0-3s: <acción A>; 3-7s: <acción B>; 7-9s: <acción C>; 9-10s: character settles into neutral pose, camera holds still]`
5. Camera Language: `[<plano y movimiento exactos>, no zoom drift, no pan drift]`
6. Audio & Restrictions: `[<SFX puntuales sincronizados>, no dialogue, no text, no logos, no morphing, no extra characters]`

## Biblioteca de estilos (Style Lock)

Elige UNO y fíjalo en el prompt de cada clip. Nombra el estilo y además describe sus atributos (los modelos responden mejor a atributos que a marcas).

| Estilo | Style Lock (atributos clave) | Negative / Prohibiciones |
|---|---|---|
| Stickman minimalista | `thick black stick figure, round head, dot eyes, flat white background, single line ground` | no facial features, no shading, no realistic hands |
| Cartoon 2D | `flat 2D cartoon, bold clean outlines, flat colors, no gradients` | no 3D shading, no textures, no photorealism |
| Pixel Art | `16-bit pixel art, limited palette, hard pixel edges` | no anti-aliasing, no blur, no smooth gradients |
| Pixar 3D | `Pixar-style 3D animation, subsurface skin, soft global illumination, exaggerated squash-and-stretch, expressive rounded proportions, cinematic depth of field` | no photoreal skin, no gritty realism, no harsh shadows |
| Anime japonés | `Japanese anime style, cel-shaded, clean line art, expressive eyes, 2-frame hold on key poses, speed lines on fast motion` | no 3D rendering, no western cartoon proportions, no soft airbrush |
| Ghibli-esque | `hand-painted watercolor backgrounds, soft cumulus clouds, muted greens and warm sunlight, gentle rounded character design, backgrounds without outlines` | no harsh contrast, no neon colors, no 3D look |
| Claymation | `stop-motion clay look, visible fingerprint texture, matte plasticine, slight frame-to-frame jitter` | no smooth CG, no glossy surfaces |
| Flat Vector / Infografía | `flat vector illustration, geometric shapes, 2-3 accent colors, clean negative space` | no outlines, no shading, no texture |

**Nota de compatibilidad:** si Muse filtra o degrada un nombre de estudio (ej. "Pixar" o "Ghibli"), elimina la marca y deja SOLO los atributos descriptivos. El resultado suele ser más consistente y legalmente más seguro.

## Reglas de continuidad entre clips

- Un solo snapshot de personaje para todos los clips. Nunca regeneres la referencia.
- Un solo Style Lock para todos los clips. No cambies de estilo a mitad de video.
- Paleta de color idéntica: declárala explícitamente (ej. "palette: #111111, #FFFFFF, #F2C14E").
- Voz en off: si hay narración, asígnala por beat (Beat 1: frase 1, etc.) y mantén la misma voz y velocidad en todos los clips.
- Música: una sola pista continua; no cambies de tema entre clips.

## Cómo se usa

1. Lee este `README.md` y elige idea, formato, estilo y duración.
2. Copia el prompt de `PROMPT.md` y pégalo en Muse.
3. Responde al setup de la Fase 1 y revisa la tabla de beats que te propone Muse.
4. Aprueba explícitamente la tabla antes de que genere nada.
5. Muse genera clip por clip, verifica los frames 0 s, 5 s y 10 s, y ensambla el video final.

## Arco narrativo para 30 s

- Beat 1: Gancho
- Beat 2: Desarrollo
- Beat 3: Remate

Para otras duraciones, el número de beats es N = duración / 10, con el mismo principio: un beat por clip de 10 s.
