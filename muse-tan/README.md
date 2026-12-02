# muse-tan: leer X en Muse sin navegador

Lee posts, hilos y artículos largos de X (Twitter) en Muse sin abrir el navegador, sin iniciar sesión, sin cookies y sin API key.

Es una herramienta open source en Python (solo librería estándar, cero dependencias) que consulta los endpoints públicos de X: el de sindicación y la página pública del post.

Repositorio original: https://github.com/nyanshiba/muse-tan

## Qué necesitas

- Python 3 instalado.
- Muse con acceso a la terminal (VM).
- No necesitas cuenta de X, ni cookies, ni API key.

## Paso 1: Descarga el repositorio

```bash
git clone https://github.com/nyanshiba/muse-tan
```

## Paso 2: Instala el conector y la skill

Copia el conector de hilos de X:

- `workspace/custom-connectors/custom.x_thread/` → `~/workspace/custom-connectors/custom.x_thread/`
  - `bin/x_thread.py`, `bin/directnet.py`, `bin/zone.hosts`
  - `CONNECTOR.md`, `connector.yaml`, `README.md`

Copia la skill de lectura de posts:

- `workspace/custom-skills/x_post_fetch/` → `~/workspace/custom-skills/x_post_fetch/`
  - `SKILL.md`, `skill.yaml`

## Paso 3: Pruébalo con un post público

```bash
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/usuario/status/1234567890123456789"
```

Si trae el texto completo del post, ya está instalado.

## Cómo se usa en el día a día

Pégale a Muse el enlace de un post de X y pídele que lo lea. Muse usa el script y te devuelve el resumen.

Qué trae cada lectura:

- El texto completo del post y de todo el hilo del autor.
- Artículos largos de X (Articles) con su texto completo.
- Posts citados, con su autor y su texto.
- Respuestas de otros usuarios (solo las que expone la página pública sin login).

## Opciones útiles

```bash
# Solo el post, más rápido (el texto largo puede salir truncado)
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "<url>" --mode post

# También descarga las fotos del post
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "<url>" --media

# Salida en JSON en vez de texto
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "<url>" --json
```

## Límites

- No descarga vídeos ni GIFs, solo fotos.
- La lista de respuestas es solo lo que la página pública muestra sin login, no el total real.
- Si el post no está disponible por esta vía, Muse lo lee con el navegador como antes.
- Un enlace es una lectura: no es una herramienta de recolección masiva.

## Nota sobre los términos de X

Leer X sin iniciar sesión va contra los términos de X (es lectura automatizada de contenido público). Úsalo para uso personal y esporádico: leer un post o un hilo que te comparten, no para descargar cuentas enteras.

La herramienta no pide ni guarda ninguna credencial tuya: no hay login, no hay cookies y no hay API key que exponer.
