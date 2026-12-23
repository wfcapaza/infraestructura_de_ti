# Examen 1 Compucenter

Código: WilderCastroApaza  
Entorno: Kali Linux  
Ruta del repositorio: /home/kali/infraestructura_de_ti  
Rama de trabajo: main  
Estado: Ejercicios ejecutados y respuestas desarrolladas; registro y publicación del commit como paso final de entrega.

## 1. Preparar el espacio

### Antes y predicción

El repositorio del curso se encontraba en mi carpeta personal y contenía las evidencias de las prácticas anteriores. Esperaba crear una carpeta independiente para el examen, con tres subdirectorios destinados a los registros originales, los resultados y los respaldos, sin modificar los trabajos anteriores.

### Comandos y salida real

```text
$ ls
bitacora-s02-s03.md  bitacora-s02-s04.md  bitacora-s04-s07-A01.md  bitacora-s04-s08-A01.md  guia-linux.md
$ pwd
/home/kali/infraestructura_de_ti
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
$ mkdir examen1-WilderCastroApaza
$ cd examen1-WilderCastroApaza
$ mkdir entrada salida backup
$ pwd
/home/kali/infraestructura_de_ti/examen1-WilderCastroApaza
$ ls
backup  entrada  salida
```

### Después y explicación

Se creó correctamente la carpeta examen1-WilderCastroApaza dentro del repositorio, con los tres subdirectorios solicitados. El comando mkdir creó los directorios, cd permitió ingresar a la carpeta de trabajo, pwd confirmó la ruta actual y ls mostró la estructura creada. Git confirmó inicialmente que la rama main estaba sincronizada con origin/main y que no existían cambios pendientes.

## 2. Crear el registro

### Antes y predicción

La carpeta entrada estaba vacía. Esperaba crear un archivo de texto con las cinco órdenes de mantenimiento del caso Compucenter, respetando su contenido y el separador de campos.

### Comandos y salida real

```text
$ nano entrada/ordenes.txt
$ cat entrada/ordenes.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
$ wc -l entrada/ordenes.txt
5 entrada/ordenes.txt
```

### Después y explicación

Utilicé nano para crear y guardar el registro. Mediante cat comprobé el contenido y con wc -l verifiqué que existieran exactamente cinco líneas. Cada línea representa una orden e incluye su identificador, tipo de equipo, repuesto y estado, separados por el carácter |.

## 3. Obtener pendientes

### Antes y predicción

El archivo ordenes.txt contenía cinco órdenes con diferentes estados. Esperaba identificar únicamente las órdenes con estado PENDIENTE y guardar dos coincidencias en un nuevo archivo, conservando el registro original.

### Comandos y salida real

```text
$ grep "PENDIENTE" entrada/ordenes.txt
OT201|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE
$ ls salida
$ grep "PENDIENTE" entrada/ordenes.txt > salida/pendientes.txt
$ cat salida/pendientes.txt
OT201|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE
$ cat entrada/ordenes.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
$ wc -l entrada/ordenes.txt salida/pendientes.txt
  5 entrada/ordenes.txt
  2 salida/pendientes.txt
  7 total
```

### Después y explicación

El comando grep buscó las líneas que contenían PENDIENTE y encontró las órdenes OT201 y OT203. Utilicé el operador `>` para redirigir la salida del comando hacia pendientes.txt. Este operador crea el archivo de destino o reemplaza su contenido si ya existe. Al utilizar una ruta diferente al archivo de entrada, no se modificó el registro original. La verificación confirmó cinco órdenes en el original y dos en el resultado.

## 4. Conservar respaldo

### Antes y predicción

El directorio backup estaba vacío. Esperaba copiar el archivo original, renombrar la copia y comprobar que su contenido fuera idéntico al registro de entrada.

### Comandos y salida real

```text
$ cp -i entrada/ordenes.txt backup/ordenes-copia.txt
$ ls backup
ordenes-copia.txt
$ mv -i backup/ordenes-copia.txt backup/ordenes-respaldo.txt
$ ls backup
ordenes-respaldo.txt
$ ls entrada
ordenes.txt
$ cat backup/ordenes-respaldo.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
$ cmp entrada/ordenes.txt backup/ordenes-respaldo.txt
$ echo $?
0
```

### Después y explicación

El comando cp creó una copia sin eliminar el archivo de origen. Después, mv cambió el nombre de la copia a ordenes-respaldo.txt. En ambos comandos utilicé -i para solicitar confirmación ante una posible sobrescritura. El respaldo contiene las cinco órdenes y el archivo de entrada sigue existiendo. La comparación mediante cmp no mostró diferencias y devolvió el código 0, confirmando que ambos archivos tienen el mismo contenido.

## 5. Cambiar permisos

### Antes y predicción

El archivo pendientes.txt tenía inicialmente permisos 664 (rw-rw-r--), con propietario kali y grupo kali. Esperaba aplicar primero 600 para restringir el acceso al propietario y luego 640 para habilitar únicamente la lectura al grupo, sin cambiar el contenido.

### Comandos y salida real

```text
$ ls -l salida/pendientes.txt
-rw-rw-r-- 1 kali kali 49 Dec 23 10:57 salida/pendientes.txt
$ chmod 600 salida/pendientes.txt
$ ls -l salida/pendientes.txt
-rw------- 1 kali kali 49 Dec 23 10:57 salida/pendientes.txt
$ chmod 640 salida/pendientes.txt
$ ls -l salida/pendientes.txt
-rw-r----- 1 kali kali 49 Dec 23 10:57 salida/pendientes.txt
$ cat salida/pendientes.txt
OT201|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE
```

### Después y explicación

| Permiso | Propietario (kali) | Grupo (kali) | Otros |
|---|---|---|---|
| 664 inicial | Lectura y escritura | Lectura y escritura | Lectura |
| 600 | Lectura y escritura | Sin permisos | Sin permisos |
| 640 final | Lectura y escritura | Solo lectura | Sin permisos |

El comando chmod modificó los permisos del archivo. Al pasar de 600 a 640, el grupo obtuvo el permiso de lectura sin recibir escritura. Los permisos del propietario y de otros usuarios permanecieron iguales. El propietario y el grupo continuaron siendo kali. Con cat comprobé que el contenido seguía mostrando las mismas dos órdenes pendientes. El archivo quedó con el modo 640 solicitado.

## 6. Resolver preguntas de roles

### Antes y predicción

El caso presenta un archivo perteneciente al usuario tecnico y al grupo cc_taller con permisos 660. El usuario tecnico02 pertenece a ese grupo, mientras que ventas01 no pertenece a él ni es propietario. Se considera que las carpetas padre permiten el paso, que no existen ACL adicionales y que las cuentas no actúan como root.

### Comandos y salida real

```text
-rw-rw----  tecnico  cc_taller  orden.txt
```

El registro anterior corresponde al escenario teórico del enunciado. No se requiere crear usuarios ni ejecutar comandos administrativos para resolverlo.

### Después y explicación

**a) ¿Quién puede leer y escribir?**

El usuario tecnico tiene lectura y escritura por ser propietario. El usuario tecnico02 también puede leer y escribir porque pertenece al grupo cc_taller. El usuario ventas01 no tiene permisos de lectura ni escritura, puesto que pertenece a la categoría de otros usuarios.

**b) ¿Qué cambia para tecnico02 si el modo pasa de 660 a 640?**

El grupo pierde el permiso de escritura y conserva el de lectura. Por lo tanto, tecnico02 puede seguir consultando el archivo, pero no puede modificar su contenido directamente. Los permisos del propietario y de otros usuarios no cambian.

**c) ¿Qué modificaría sudo chown supervisor:cc_taller orden.txt y cuál es su diferencia con chmod?**

El comando cambiaría el propietario de tecnico a supervisor, manteniendo el grupo cc_taller, siempre que dichas identidades existan y se cuente con autorización. Chown modifica la propiedad del archivo, mientras que chmod modifica los permisos de lectura, escritura y ejecución. No se ejecutó el comando porque es una pregunta de interpretación.

## 7. Registrar y entregar

### Antes y predicción

El repositorio se encontraba inicialmente en la rama main y sin cambios pendientes. Se esperaba organizar los archivos del examen, verificar su contenido y preparar exclusivamente la bitácora y el archivo salida/pendientes.txt para el control de versiones.

### Comandos y salida real

```text
$ ls -R
.:
backup  entrada  salida

./backup:
ordenes-respaldo.txt

./entrada:
ordenes.txt

./salida:
pendientes.txt
```

### Después y explicación

La estructura del examen quedó organizada según el enunciado. La bitácora documenta los comandos utilizados, sus resultados y la interpretación de los permisos.

Para registrar la entrega se utilizarán los siguientes comandos desde examen1-WilderCastroApaza, verificando que únicamente estén preparados los dos archivos solicitados:

```bash
git status
git add bitacora-examen1-WilderCastroApaza.md salida/pendientes.txt
git diff --cached --name-only
git diff --cached
git commit -m "Resuelve examen 1 de infraestructura de TI"
git rev-parse HEAD
git push origin main
```

Git add prepara los archivos para el siguiente commit; git diff --cached permite revisar lo preparado antes de confirmar los cambios. Git commit registra la versión y git rev-parse HEAD obtiene su identificador. Git push envía el commit a la rama remota main. El identificador real se comunica en el mensaje de entrega después de crear el commit, tal como indica el formato del examen.

## Cierre

Qué conservé y qué cambió: Conservé los registros originales y generé un respaldo idéntico, verificado con cmp. Creé un reporte con las dos órdenes pendientes y dejé su modo final en 640 sin modificar su contenido. Las evidencias de las prácticas anteriores permanecieron en el repositorio.

Qué quedó pendiente: La publicación y verificación del commit constituyen el paso final de entrega.

Incidencia técnica (sin credenciales): No se observan incidencias técnicas en las pruebas registradas de los ejercicios prácticos.

Enlace de entrega: https://github.com/wfcapaza/infraestructura_de_ti (repositorio del curso; la evidencia se ubicará en la carpeta examen1-WilderCastroApaza).

El hash puede comunicarse en el mensaje de entrega después de crear el commit.
