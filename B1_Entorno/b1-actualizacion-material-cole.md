- **Alumno:** Cristian Raul Horopan
- **Bloque:** B0 — Prerrequisitos
- **Fase / ejercicio:** Fase 0.1
- **Fecha de inicio:** 27/11/2026
- **Fecha de entrega:** 27/11/2026

---

## 🎯 Qué se pedía

(Dos o tres líneas con tus palabras: qué había que conseguir.)

## ⌨️ Comandos y pasos importantes

- `git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno` – Clona el repositorio de GitHub y crea la carpeta local con el nombre B1_Entorno.
    
- `cd B1_Entorno` – Entra en la carpeta del repositorio.
    
- `ls` – Muestra las carpetas y archivos que hay en el directorio.
    
- `git log --oneline -1` – Muestra el último commit para comprobar la actualización.

Pasos:
- Comprobar que no hay apuntes personales en el repositorio antiguo.
    
- Eliminar el repositorio antiguo de GitHub desde Settings → Danger Zone.
    
- Borrar la carpeta local antigua.
    
- Crear el repositorio nuevo con Use this template.
    
- Comprobar que aparecen las tres carpetas del material.

## 🛠️ Qué he hecho

Primero he comprobado que los apuntes personales deben estar guardados en la carpeta `apuntes-sor-t1` y no dentro del repositorio del Bloque 1.

Después he eliminado el repositorio antiguo de GitHub y he borrado su carpeta local llamada `B1_Entorno`.

A continuación, he entrado en el repositorio original de GitHub y he utilizado la opción **Use this template** para crear un repositorio nuevo llamado `bloque-1-entorno`, configurándolo como público.

Después he abierto Git Bash y he utilizado el comando `git clone`, indicando también `B1_Entorno` como segundo argumento para que la carpeta local tuviera el nombre correcto.

Por último, he comprobado el contenido del directorio con `ls` y he utilizado `git log --oneline -1` para revisar la versión del repositorio.

## 🚩 Qué me ha fallado y cómo lo he resuelto

También se ejecutó `git log --oneline -1` fuera de la carpeta del repositorio, mostrando el error `fatal: not a git repository`.
## 🤔 Respuestas a las preguntas

**Pregunta 1.** ¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?
Tiene estas tres carpetas nuevas B1_Lab_Comun, B1_Lab_Hyperv y B1_Lab_Virtualbox

**Pregunta 2.** ¿Por qué el segundo argumento de git clone es obligatorio? ¿Qué habría pasado sin él?
Por que no lo habria metido en ninguna carpeta, ya que al poner B1_Entorno creamos la carpeta y le decimos a git donde ponerla

**Pregunta 3.** ¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub?
Se puede volver a crear la carpeta local clonando otra vez el repositorio de GitHub. En cambio, borrar el repositorio de GitHub es una acción que no se puede deshacer fácilmente, por eso hay que asegurarse antes de eliminarlo.

**Pregunta 4.** ¿Con qué comando compruebas que estás en la versión nueva? ¿Qué tiene que decir la respuesta?
Con el git log --oneline -1 tiene que decir la fecha del commit

**Pregunta 5.** ¿Qué es Use this template y en qué se diferencia de un fork?
Use this template es una opción de GitHub que permite crear un repositorio nuevo utilizando otro como plantilla. Se diferencia de un fork en que el repositorio creado desde una plantilla es independiente del original, mientras que un fork mantiene una relación con el repositorio del que procede.

**Pregunta 6.** ¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?
No habia nada viejo.
## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/XXXXXXXXXXX
- **Playlist:** B0_Prerrequisitos

## 💭 Dudas / a repasar

Tengo que repasar cómo funciona la creación de repositorios mediante plantillas de GitHub y la diferencia entre un fork y Use this template. También debo recordar que los comandos de Git se tienen que ejecutar dentro de la carpeta del repositorio y que hay que comprobar siempre el último commit antes de dar por terminada la actualización.