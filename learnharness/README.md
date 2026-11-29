# LearnHarness en tu PC

Aprende lo difícil con IA, en tu PC. LearnHarness es un agente que te enseña paso a paso, no solo te explica.

Repositorio oficial: https://github.com/amosblomqvist/learnharness
Página oficial: https://learnharness.ai

## Qué es LearnHarness

LearnHarness es una app de escritorio de código abierto (licencia AGPL-3.0) para aprender cosas difíciles.

No es un chat que te da la respuesta y se acabó. Es un tutor que:

1. **Mide** dónde termina lo que ya sabes.
2. **Planea** un mapa de dependencias hasta tu meta.
3. **Enseña** paso a paso, te hace predecir y repara tus confusiones.
4. **Practica** contigo con problemas variados, hasta que te sale solo.

Tu conocimiento queda guardado en un grafo que persiste entre sesiones. Puedes adjuntar PDFs y fotos, dictar, y dejar investigación en segundo plano.

Datos verificados el 2026-11-29: 13.392 estrellas en GitHub, última versión **v0.7.0** (21 nov 2026).

## Qué necesitas

- Una PC con Windows x64 (también hay versión para macOS y Linux, ver abajo).
- Una forma de ponerle un modelo: tu propia API key, una suscripción, Claude Code CLI instalado, o un endpoint compatible con OpenAI, incluido un servidor local.
- No necesitas suscripción de LearnHarness. No hay recargo.

## Paso 1: Descarga el instalador oficial

Entra a https://learnharness.ai o a GitHub Releases:

https://github.com/amosblomqvist/learnharness/releases

Descarga el instalador de Windows:

```
LearnHarness-0.7.0-x64-setup.exe
```

Versión 0.7.0, Windows x64, unos 170 MB.

Descarga solo desde ahí. No uses instaladores de otras páginas.

## Paso 2: Ejecuta el .exe en tu PC

Ejecuta el archivo que descargaste.

Windows puede mostrarte un aviso de SmartScreen que dice que el editor es desconocido. Eso pasa porque el instalador **aún no está firmado**.

Si lo descargaste desde la página oficial o desde GitHub Releases, es el instalador oficial. Acepta el aviso para continuar.

## Paso 3: Sigue el asistente y abre la app

Sigue el asistente de instalación y abre LearnHarness cuando termine.

Las actualizaciones llegan dentro de la misma app.

## Paso 4: Pon tu modelo, tus claves

Al abrir la app por primera vez, elige cómo le pones el modelo:

- Tu API key de un proveedor.
- Una conexión de suscripción, desde la app de escritorio.
- Claude Code CLI, si ya lo tienes instalado.
- Un endpoint personalizado compatible con OpenAI, incluido un servidor local.

Tus claves, tus chats, tu grafo y tus ajustes quedan **en tu PC**. No se suben a LearnHarness.

## Paso 5: Empieza a aprender

Escribe qué quieres aprender y deja que el agente te guíe:

1. Te mide, para saber desde dónde empezar.
2. Te planea la ruta.
3. Te enseña paso a paso.
4. Te pone a practicar.

Si te atoras, pregúntale. Si te equivocas, te lo explica y te vuelve a poner a practicar.

## Otras plataformas

- **macOS:** DMG para Apple Silicon, firmado y notarizado.
- **Linux:** AppImage ejecutable o paquete .deb.
- **Windows:** instalador .exe, actualmente sin firmar (ver Paso 2).

## Para desarrolladores

Esto **no** es la instalación para usuarios. Solo si vas a modificar el código:

```bash
npm ci
npm run plugins:setup
npm run dev
```

Eso levanta la app en `localhost:3000`. Las pruebas se corren con `npm test`.

## Seguridad

LearnHarness es código abierto con licencia AGPL-3.0, auditable en GitHub. Tú introduces tus propias claves API, no hay claves embebidas.

Regla general, como con cualquier repo: antes de instalarlo, revísalo, descárgalo solo de su página oficial o de GitHub Releases, y nunca compartas tus claves API por chat ni por comentarios.

## Enlaces

- Repositorio: https://github.com/amosblomqvist/learnharness
- Página oficial: https://learnharness.ai
- Releases: https://github.com/amosblomqvist/learnharness/releases
