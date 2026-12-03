# Director de Animación para Muse AI

> Nota: esta skill queda como referencia para otros vídeos, no es el flujo principal para los vídeos de este canal.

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

## Estilo por defecto: Nuse (usar siempre salvo que se pida otro)

Este es el estilo usado en todos los vídeos de este canal hasta ahora (FreeBuff, duck.ai, muse-tan, gitingest, Walmart, GTA VI, ffmpeg-skill), verificado en sus frames el 2026-12-03.

- Personaje: mago elfo anciano, barba blanca larga, orejas puntiagudas, ojos azules brillantes, rostro detallado, túnica azul verdosa con capucha y bordado celta dorado, báculo con orbe brillante.
- Style Lock: `detailed cinematic fantasy 3D render, elderly elf wizard with long white beard, pointed ears, bright blue eyes, teal-blue hooded robe with intricate gold Celtic embroidery, realistic skin texture and fabric detail, dark magical background with glowing runes, warm candlelight and cool neon accents, cinematic depth of field`
- Negative: no flat cartoon, no Pixar exaggerated proportions, no anime cel-shading, no pixel art, no stickman, no flat colors, no 2D outlines, no cambiar la cara, la barba ni la túnica del mago.
- Paleta: túnica azul verdosa (#0F4C5C / #155E63), dorado (#C9A227 / #F2C14E), barba blanca, #FFFFFF, fondo oscuro #111111.
- Texto en pantalla (estilo de la casa): texto grande y en negrita en español, cian/blanco con contorno oscuro, centrado en la zona segura central, máximo 2 líneas por clip, como protagonista del fotograma. Los vídeos de este canal siempre llevan este texto, así que en estos vídeos la restricción genérica "no text" de la plantilla NO aplica: el texto de cada clip va en la parte 6 del prompt o se añade en post con ffmpeg.
- Referencia: el avatar de Nuse (mago elfo) es el único snapshot para todos los clips. Nunca regenerarlo.

## Biblioteca de estilos (Style Lock) — para después, solo si se pide explícitamente

Los estilos de abajo NO son el estilo por defecto. Se usan solo cuando se pida uno explícitamente. Elige UNO y fíjalo en el prompt de cada clip. Nombra el estilo y además describe sus atributos (los modelos responden mejor a atributos que a marcas).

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
