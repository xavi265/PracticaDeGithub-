# Práctica de Control de Versiones con Git y GitHub

**Materia** Funadmentos en ingeneria de software 
**Alumno:** Acevedo Yañez Christian Xavier  
**Fecha:** 30 noviembre  de 2026 
**profesor:** Diego Alberto Bollas Paredes

---

## Introducción

El control de versiones es una práctica fundamental en el desarrollo de software que permite registrar los cambios realizados sobre un conjunto de archivos a lo largo del tiempo, facilitando el seguimiento del historial, la experimentación segura mediante ramas, la recuperación ante errores y la colaboración en equipo.

En esta práctica se trabajó con **Git** desde la terminal de Linux (`xavi@xavi`) y se sincronizó el trabajo local con un repositorio remoto en **GitHub**. A lo largo del proceso se abarcaron los flujos básicos de trabajo: inicialización de repositorios, seguimiento de archivos (`git status`, `git add`, `git commit`, `git diff`), configuración de `.gitignore`, trabajo con ramas (`git switch`, `git branch`), sincronización remota (`git remote`, `git push`, `git pull`, *Pull Request*) y reversión de cambios (`git restore`, `git revert`).

---

## Desarrollo

### 1. Inicialización del repositorio local y primer estado

Se intentó crear el directorio `practica-git` (que ya existía), se accedió a él y se inicializó un repositorio vacío de Git mediante `git init`. Al consultar `git status`, se observó que la rama inicial creada por defecto es `master` y que no existen *commits* ni archivos rastreados.

```bash
xavi@xavi:~$ mkdir practica-git
cd practica-git
git init
```

**Resultado obtenido:**

```text
mkdir: practica-git: File exists
hint: Using 'master' as the name for the initial branch. This default branch name
hint: will change to "main" in Git 3.0. ...
Initialized empty Git repository in /home/xavi/practica-git/.git/
xavi@xavi:~/practica-git$ git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

*(Espacio reservado para captura de pantalla: inicialización de repositorio y `git status` inicial).*

---

### 2. Creación de archivos, seguimiento (`add`) y confirmaciones (`commit`)

Se creó el archivo `pendientes.md` con su título inicial, se verificó su estado como archivo sin seguimiento (*untracked*), se añadió al área de preparación (*staging area*) con `git add` y se registró el primer *commit* (`c5eadd0`). Posteriormente, se añadieron dos tareas a `pendientes.md`, se inspeccionaron los cambios línea por línea con `git diff`, se confirmaron con `git commit -m "Agrega dos tareas a la lista"` (`f32f0a7`) y finalmente se creó y confirmó `README.md` (`1324454`). Con `git log --oneline` se verificó el historial compacto.

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
git add pendientes.md
git status
git commit -m "Crea lista de pendientes"

echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
git diff
git add .
git commit -m "Agrega dos tareas a la lista"

echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
git log --oneline
```

**Resultado obtenido:**

```text
[master (root-commit) c5eadd0] Crea lista de pendientes
 1 file changed, 1 insertion(+)
 create mode 100644 pendientes.md
...
diff --git a/pendientes.md b/pendientes.md
index 3110ec9..cb1a6b0 100644
--- a/pendientes.md
+++ b/pendientes.md
@@ -1 +1,3 @@
 # Mi lista de pendientes
+- Aprender Git
+- Crear mi cuenta de GitHub
...
[master f32f0a7] Agrega dos tareas a la lista
 1 file changed, 2 insertions(+)
...
[master 1324454] Agrega README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
xavi@xavi:~/practica-git$ git log --oneline
1324454 (HEAD -> master) Agrega README
f32f0a7 Agrega dos tareas a la lista
c5eadd0 Crea lista de pendientes
```

*(Espacio reservado para captura de pantalla: `git diff` y `git log --oneline`).*

---

### 3. Conexión con GitHub y autenticación (`push`)

Se vinculó el repositorio local con el remoto en GitHub (`https://github.com/xavi265/PracticaDeGithub-.git`) bajo el alias `origin`, se comprobó con `git remote -v` y se ejecutó `git push -u origin master`. En los dos primeros intentos se produjo un error de autenticación porque GitHub ya no acepta contraseñas de cuenta para operaciones Git por HTTPS (requiere un *Personal Access Token* o clave SSH). Al ingresar correctamente las credenciales/token en el tercer intento, se subió la rama `master` y quedó configurada para rastrear `origin/master`.

```bash
git remote add origin https://github.com/xavi265/PracticaDeGithub-.git
git remote -v
git branch -M master
git push -u origin master
```

**Resultado obtenido:**

```text
origin  https://github.com/xavi265/PracticaDeGithub-.git (fetch)
origin  https://github.com/xavi265/PracticaDeGithub-.git (push)
...
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/xavi265/PracticaDeGithub-.git/'
...
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (9/9), 844 bytes | 422.00 KiB/s, done.
Total 9 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/xavi265/PracticaDeGithub-.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```

*(Espacio reservado para captura de pantalla: `git push -u origin master` exitoso).*

---

### 4. Uso de `.gitignore`

Se creó el archivo `.gitignore` para excluir archivos con extensión `*.log` y el directorio `secretos/`. Al crear `prueba.log` con `touch`, `git status` únicamente mostró `.gitignore` como archivo sin seguimiento, confirmando que `prueba.log` fue ignorado. Después se añadió, confirmó (`9954d6d`) y subió `.gitignore` a GitHub.

```bash
cat << 'EOF' > .gitignore
*.log
secretos/
EOF
touch prueba.log
git status
git add .gitignore
git commit -m "Agregar .gitignore para archivos .log y carpeta secretos/"
git push
```

**Resultado obtenido:**

```text
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
...
[master 9954d6d] Agregar .gitignore para archivos .log y carpeta secretos/
 1 file changed, 2 insertions(+)
 create mode 100644 .gitignore
...
To https://github.com/xavi265/PracticaDeGithub-.git
   1324454..9954d6d  master -> master
```

*(Espacio reservado para captura de pantalla: `git status` con `.gitignore` y `prueba.log` ignorado).*

---

### 5. Trabajo con ramas, *Pull Request* y sincronización (`pull`)

Se creó y activó la rama `agrega-seccion-metas` con `git switch -c agrega-seccion-metas`. En ella se agregó la sección `## Metas` a `README.md` y se confirmó el cambio (`10e8a98`). Al cambiar temporalmente a `master` y revisar `README.md`, se comprobó el aislamiento de la rama (no mostraba la nueva sección); al volver a `agrega-seccion-metas`, sí aparecía.

Luego se publicó la rama en el remoto con `git push -u origin agrega-seccion-metas`, se integró mediante *Pull Request* (#1) en GitHub y se descargó la actualización a `master` local con `git pull` (aplicando un *Fast-forward* hasta el *commit* `f75a81b`). Finalmente, se eliminó la rama local ya fusionada con `git branch -d agrega-seccion-metas`.

```bash
git switch master
git pull
git switch -c agrega-seccion-metas
git branch

echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"

git switch master
cat README.md
git switch agrega-seccion-metas
cat README.md

git push -u origin agrega-seccion-metas
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```

**Resultado obtenido:**

```text
Switched to a new branch 'agrega-seccion-metas'
...
[agrega-seccion-metas 10e8a98] Agrega sección de metas al README
 1 file changed, 4 insertions(+)
...
From https://github.com/xavi265/PracticaDeGithub-
   9954d6d..f75a81b  master     -> origin/master
Updating 9954d6d..f75a81b
Fast-forward
 README.md | 4 ++++
 1 file changed, 4 insertions(+)
...
f75a81b (HEAD -> master, origin/master, origin/HEAD) Merge pull request #1 from xavi265/agrega-seccion-metas
10e8a98 (origin/agrega-seccion-metas, agrega-seccion-metas) Agrega sección de metas al README
...
Deleted branch agrega-seccion-metas (was 10e8a98).
```

*(Espacio reservado para captura de pantalla: historial con `Merge pull request #1` y eliminación de rama).*

---

### 6. Deshacer cambios: `git restore` y `git revert`

Primero se añadió `"TEXTO EQUIVOCADO"` a `pendientes.md` sin confirmarlo y se descartó del directorio de trabajo usando `git restore pendientes.md`, dejando el árbol limpio. Después se volvió a agregar esa línea y se confirmó (`7dac052`). Para deshacer un *commit* ya registrado de forma segura sin reescribir el historial público, se ejecutó `git revert HEAD`, generando un nuevo *commit* de reversión (`57216ed`) que eliminó la línea errónea, y se subió con `git push`.

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
git restore pendientes.md
git status

echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
git log --oneline
git revert HEAD
git log --oneline
cat pendientes.md
git push
```

**Resultado obtenido:**

```text
[master 7dac052] Agrega texto por error
 1 file changed, 1 insertion(+)
...
[master 57216ed] Revert "Agrega texto por error"
 1 file changed, 1 deletion(-)
...
xavi@xavi:~/practica-git$ cat pendientes.md
# Mi lista de pendientes
- Aprender Git
- Crear mi cuenta de GitHub
...
To https://github.com/xavi265/PracticaDeGithub-.git
   f75a81b..57216ed  master -> master
```

*(Espacio reservado para captura de pantalla: `git log --oneline` tras `git revert HEAD` y contenido final de `pendientes.md`).*

---

## Conclusiones

- El ciclo básico de Git (`working directory` $\rightarrow$ `staging area` con `git add` $\rightarrow$ repositorio local con `git commit`) permite mantener un historial claro y ordenado de cada avance del proyecto.
- Trabajar con ramas (`git switch -c`) y *Pull Requests* en GitHub aísla los cambios en desarrollo y facilita revisar e integrar nuevas funcionalidades sin alterar directamente la rama principal hasta que estén listas.
- El archivo `.gitignore` evita subir archivos temporales o sensibles (como `*.log` o `secretos/`), mientras que `git restore` y `git revert` ofrecen mecanismos seguros para corregir errores antes o después de confirmar cambios.

---

## Anexo: Investigación de Términos y Herramientas

- **Git:** Sistema de control de versiones distribuido de código abierto que guarda instantáneas del estado de los archivos y permite trabajar de forma local y colaborativa.
- **GitHub:** Plataforma web basada en Git para alojar repositorios remotos, gestionar código, colaborar mediante *Pull Requests*, revisar incidencias (*Issues*) y automatizar flujos de trabajo.
- **Repositorio (Local y Remoto / `origin`):** Directorio donde Git almacena el historial y metadatos del proyecto (`.git`). Un repositorio remoto vive en un servidor (como GitHub) y `origin` es el nombre convencional que apunta a esa URL remota.
- **Rama (`master` / `main`) y `HEAD`:** Una rama es una línea independiente de desarrollo. `HEAD` es un apuntador que indica en qué rama o *commit* te encuentras ubicado actualmente.
- **`git diff`:** Comando que muestra las diferencias exactas entre versiones de archivos (por ejemplo, entre el directorio de trabajo y el área de preparación o el último *commit*).
- **`.gitignore`:** Archivo de configuración que indica a Git qué archivos o carpetas ignorar para que no aparezcan como *untracked* ni se incluyan en futuros *commits*.
- ***Pull Request* (PR):** Solicitud en plataformas como GitHub para proponer, revisar y fusionar los cambios de una rama hacia otra (por ejemplo, de `agrega-seccion-metas` a `master`).
- ***Fast-forward*:** Tipo de fusión en Git cuando la rama destino no ha avanzado desde que se creó la rama origen; Git simplemente mueve el puntero de la rama hacia adelante.
- **`git restore` vs. `git revert`:** `git restore` descarta cambios no confirmados en el directorio de trabajo o el *staging area*; `git revert` crea un *commit* nuevo que invierte los efectos de un *commit* anterior, manteniendo la integridad del historial compartido.
- **Autenticación por Token (PAT):** En GitHub, las contraseñas normales de cuenta ya no sirven para operaciones Git por HTTPS; se utiliza un *Personal Access Token* (o llave SSH) como credencial segura.

---
