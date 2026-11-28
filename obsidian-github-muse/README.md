# Obsidian + GitHub + Muse

Conecta un vault de Obsidian con Muse a través de GitHub, para controlar bóvedas, proyectos e información compartida, sin exponer tus datos.

Escribes en Obsidian, se sube solo a tu repo privado, y Muse lo lee y lo actualiza.

## Qué necesitas

- Obsidian instalado.
- Una cuenta de GitHub.
- Muse con el conector de GitHub activado y configurado.

## Paso 0: Antes de empezar

No conectes tu vault viejo. Usa un vault nuevo solo para Muse.

Plugin de Obsidian: **Git Sync** (`git-obsi-sync`). El plugin solo va a crear el repositorio en GitHub.

## Paso 1: Crea el vault en Obsidian

Abre Obsidian y crea un vault nuevo y exclusivo para Muse.

## Paso 2: Instala el plugin

En Obsidian ve a Settings > Community plugins.

Apaga Restricted Mode si te lo pide.

Dale a Browse, busca **Git Sync**, dale a Install y luego Enable.

El ID correcto es `git-obsi-sync`. Si te sale otro, no es ese.

## Paso 3: Conecta GitHub y deja que cree el repo

Ve a Settings > Git Sync.

Dale a Connect GitHub.

Te va a mostrar una pantalla con un código de 8 caracteres, algo como `AB12-CD34` (solo un ejemplo), y la URL `github.com/login/device`.

Abre esa URL en tu navegador, escribe el código y dale a Authorize.

Regresa a Obsidian. Te debe decir: `Connected as @tu-usuario`.

En ese momento el plugin crea solo el repo privado:

```
https://github.com/TU_USUARIO/TU_BOVEDA
```

Cambia `TU_USUARIO` por tu usuario de GitHub y `TU_BOVEDA` por el nombre de tu vault.

## Paso 4: Configura qué no se sube

Ve a Settings > Git Sync > Excluded patterns y deja estos:

```
.obsidian/workspace
.obsidian/workspace.json
.obsidian/plugins/*/data.json
Privado/*
No-compartir/*
```

Esos 3 primeros ya vienen por defecto. Son los que evitan que suba tu token. Los últimos 2 son para que nunca subas carpetas privadas aunque las crees por error.

Deja Auto-sync en ON y Sync debounce en 3000 ms. Así cada que guardas, a los 3 segundos se sube solo.

## Paso 5: Verifica en GitHub que todo quedó bien

Entra a `https://github.com/TU_USUARIO/TU_BOVEDA` (con tu usuario y tu vault).

Confirma que dice **Private**.

Revisa la lista de archivos. Debe haber solo tus `.md`, no debe haber `.obsidian` ni ningún archivo con tu token.

Si ya habías creado a mano un repo con otro nombre, bórralo para no tener dos repos y no confundirte.

## Paso 6: Conecta Muse al mismo repo

Debes tener activado y configurado el conector de Muse con GitHub.

Copia el prompt de [`PROMPT.md`](PROMPT.md), cambia `TU_USUARIO` y `TU_BOVEDA` por los tuyos, y pégalo en Muse.

## Paso 7: Cómo se usa en el día a día

Tú en Obsidian: escribes, marcas una tarea como hecha, guardas. A los 3 segundos se sube a GitHub solo.

Muse: le dices `agrega a Pendientes.md: ...` o `marca como hecha...`. Él baja lo último, edita el `.md`, hace commit y push. En unos segundos te aparece en Obsidian.

Si editas lo mismo en los dos lados al mismo tiempo: el plugin te va a mostrar conflicto con vista lado a lado. Elige Keep Mine o Keep Theirs, no lo edites a mano con los marcadores `<<<<<<<`.

## Paso 8: Si quieres usarlo en tu teléfono

En el teléfono crea un vault nuevo y vacío con el mismo nombre de tu bóveda (`TU_BOVEDA`). No copies la carpeta.

Instala Git Sync en ese vault.

Ve a Settings > Git Sync y conecta la misma cuenta de GitHub.

El plugin detecta tu repo `TU_BOVEDA` y lo clona solo.

Ya con eso tienes teléfono, Obsidian y Muse en el mismo repo, sin crear el repo a mano y sin que el token se suba a GitHub.
