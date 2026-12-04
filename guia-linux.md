
# Clase 02 - Primeros comandos de Linux

## Identificación
- Código de estudiante: wfcapaza@gmail.com
- Usuario de GitHub: wfcapaza
- Entorno utilizado: Kali Linux
- Estado: Ejecutado
- Ruta real de mi carpeta de práctica: /home/kali/ucps-s01-clase02

## Registro de ejecución

### Ubicación y navegación

```text
Comando: whoami
Salida real:
kali

Comando: cd ~
Comando: pwd
Salida real:
/home/kali

Comando: ls
Salida real:
Desktop    Downloads  Pictures  Public     ucps-material-semana1
Documents  Music      Projects  Templates  Videos

Comando: cd docs
Comando: pwd
Salida real:
/home/kali/ucps-s01-clase02/docs

Comando: cd ..
Comando: pwd
Salida real:
/home/kali/ucps-s01-clase02

Comando: cd respaldo
Comando: pwd
Salida real:
/home/kali/ucps-s01-clase02/respaldo

Comando: cd ..
Comando: pwd
Salida real:
/home/kali/ucps-s01-clase02
```

Predicción: Al ejecutar cd respaldo ingreso a la carpeta
respaldo y al ejecutar cd .. regreso a la carpeta principal
de la práctica. El resultado obtenido coincide con lo esperado.

### Creación de directorios

```text
Comandos:
mkdir -p ~/ucps-material-semana1
nano ~/ucps-material-semana1/caso.txt
cd ~
mkdir ucps-s01-clase02
cd ucps-s01-clase02
mkdir docs respaldo
ls

Salida de ls en la carpeta principal:
docs  respaldo
```

### Copia de archivos

```text
Comandos:
cp -i ~/ucps-material-semana1/caso.txt docs/caso.txt
ls docs

Salida de ls docs:
caso.txt

Comandos:
cp -i docs/caso.txt respaldo/caso-copia.txt
ls respaldo

Salida de ls respaldo:
caso-copia.txt

Comando:
ls docs

Salida:
caso.txt
```

## Reto individual

- Comando que propuse:

  `cp -i docs/caso.txt respaldo/segundo-caso.txt`

- Resultado observado:

```text
Comando: ls docs
caso.txt

Comando: ls respaldo
caso-copia.txt  segundo-caso.txt
```

- ¿Por qué sigue el original en docs?:

  Porque el comando cp crea una copia del archivo en la
  ubicación de destino sin eliminar ni mover el archivo
  original.

## Cierre

- Diferencia entre mkdir y cp:

  El comando mkdir permite crear nuevos directorios,
  mientras que cp permite copiar archivos y directorios.

- Cómo confirmé el archivo y el commit en GitHub:

  Verifiqué que el archivo guia-linux.md se encuentra
  publicado en mi repositorio de GitHub, en la rama main.
  También revisé el historial de commits para comprobar
  que los cambios quedaron registrados correctamente.

- Una duda:

  ¿Cómo puedo copiar una carpeta completa, incluyendo
  todos sus archivos y subdirectorios?
  
  Para copiar una carpeta completa se utiliza el comando
  cp con la opción -r, que permite realizar una copia
  recursiva de todos los archivos y subdirectorios.

  Ejemplo: cp -r docs respaldo

- Si quedó pendiente, error o dificultad concreta:

  Durante la práctica escribí incorrectamente el comando
  ls como ñs, lo que generó el mensaje "command not found".
  Corregí el comando y pude continuar sin problemas.

  Utilicé Kali Linux en lugar de Ubuntu, sin presentar
  problemas de compatibilidad con los comandos solicitados.

  La ejecución de los comandos está completa. Solo queda
  pendiente la publicación de la evidencia en GitHub.
