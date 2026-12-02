# Prompt: muse-tan, leer X en Muse sin navegador

Copia todo el bloque de abajo y pégalo en Muse.

```
Conéctate al repositorio https://github.com/nyanshiba/muse-tan y ayúdame a instalar la skill para leer posts de X en Muse sin navegador.

Repositorio: https://github.com/nyanshiba/muse-tan
Qué hace: lee posts, hilos y artículos largos de X sin navegador, sin login, sin cookies y sin API key, con un script en Python (solo librería estándar).

1. Antes de instalar nada, revisa el repositorio con Gemini para validar que sea seguro y no contenga nada malicioso. No instales nada si la revisión no es clara.

2. Instala el conector y la skill en tu VM:
- Conector custom.x_thread en ~/workspace/custom-connectors/custom.x_thread/ con bin/x_thread.py, bin/directnet.py, bin/zone.hosts, CONNECTOR.md, connector.yaml y README.md
- Skill x_post_fetch en ~/workspace/custom-skills/x_post_fetch/ con SKILL.md y skill.yaml

3. Pruébalo con un post público de X que yo te pase. Si trae el texto completo sin login y sin navegador, la instalación quedó bien.

4. No me pidas login, cookies ni API key de X para esto: la herramienta funciona sin credenciales y no debe guardar ninguna.

A partir de ahora, cada vez que te pase un enlace de X, léelo con esta skill y resúmelo en español. Si el post no está disponible por esta vía, dime que vas a leerlo con el navegador.
```
