# Prompt: Obsidian + GitHub + Muse

Copia todo el bloque de abajo y pégalo en Muse, cambiando `TU_USUARIO` y `TU_BOVEDA` por tu usuario de GitHub y el nombre de tu vault.

```
Conéctate a mi vault de Obsidian que ya está en https://github.com/TU_USUARIO/TU_BOVEDA y úsalo como mi vault de tareas.

Repositorio: https://github.com/TU_USUARIO/TU_BOVEDA
Vault local en tu VM: ~/vault-tareas
Plugin que uso en Obsidian: Git Sync (git-obsi-sync), que usa git real en mi Obsidian. En tu VM el git normal no tiene credencial para GitHub, así que tú usas el conector de GitHub ya conectado para bajar y subir, no git clone ni git push directos.

1. Verifica que ya tienes acceso a https://github.com/TU_USUARIO/TU_BOVEDA con los conectores / credenciales que ya están habilitados. No me pidas un token nuevo, usa la conexión que ya tienes.

2. Si ~/vault-tareas no existe, crea la carpeta y baja los archivos .md del repo con el conector de GitHub. Si ya existe, vuelve a bajar lo último de GitHub antes de tocar nada, para no trabajar con una versión vieja. No uses git clone en la VM: por https pide usuario sin credencial y por SSH está bloqueado.

3. Revisa qué archivos .md ya hay y dime qué encontraste. No borres nada sin preguntarme.

4. Cuando yo te pida agregar o modificar una tarea o nota:

- Trabaja solo con archivos .md dentro de ~/vault-tareas
- Usa formato de tareas de Obsidian: - [ ] para pendiente y - [x] para hecha
- Usa esta estructura si no existe:
  Tareas/Pendientes.md
  Tareas/Hechas.md
  Proyectos/
  Notas/
- No toques ni subas la carpeta .obsidian, ni .obsidian/plugins/*/data.json, ni ningún archivo con tokens o claves
- No subas carpetas Privado/ ni No-compartir/ si las ves

5. Después de cada cambio:
- Guarda solo los .md que cambiaste en ~/vault-tareas
- Antes de subir, vuelve a revisar en GitHub que la rama main no haya cambiado desde que bajaste los archivos
- Sube solo esos .md a GitHub con el conector de GitHub (push_files), con un mensaje claro, ejemplo: "Agrega tarea: comprar..."
- Si hay conflicto o el archivo cambió en GitHub desde que lo bajaste, detente, no sobrescribas nada y dime qué archivo tiene conflicto para resolverlo juntos.

A partir de ahora, cada vez que te diga "agrega nota", "modifica nota" o "marca como hecha" una tarea, hazlo en ese repo y deja el cambio ya subido a GitHub para que lo vea en Obsidian.
```
