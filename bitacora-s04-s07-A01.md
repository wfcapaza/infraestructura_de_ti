# Bitácora Semana 04 - Sesión 07

Código: wfcapaza@gmail.com
Entorno: Kali Linux
Estado: ejecutado
Caso simulado de Tiendas Mass, Perú.

Nota: Los comandos precedidos por $ se transcriben de la evidencia de la terminal. Cuando no hay texto entre comandos, no se registró salida visible. Las predicciones se expresan como resultados esperados, sin afirmar que se registraron previamente.

## Ejercicio 1: Preparar e inspeccionar archivos con modo 600

### Antes
Me encontraba en mi carpeta personal `/home/kali`, con el usuario normal kali. La carpeta ucps-s04 no aparecía en el listado inicial. Se esperaba crear dos archivos y restringir el acceso de ambos al propietario mediante 600.

### Comandos y salida real
```text
$ whoami
kali
$ id -un
kali
$ id
uid=1000(kali) gid=1000(kali) groups=1000(kali),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),101(scanner),111(wireshark),115(kaboxer),964(vboxsf),981(bluetooth),989(netdev),999(lpadmin)
$ ls
Desktop    Downloads  Pictures  Public     ucps-material-semana1  ucps-s02
Documents  Music      Projects  Templates  ucps-s01-clase02       Videos
$ cd ~
$ mkdir ucps-s04
$ cd ucps-s04
$ pwd
/home/kali/ucps-s04
$ printf "Reporte simulado de Tiendas Masss\n" > reporte.txt
$ cp -i reporte.txt traspaso.txt
$ ls -l
total 8
-rw-rw-r-- 1 kali kali 34 Dec 22 20:36 reporte.txt
-rw-rw-r-- 1 kali kali 34 Dec 22 20:36 traspaso.txt
$ chmod 600 reporte.txt traspaso.txt
$ ls -l
total 8
-rw------- 1 kali kali 34 Dec 22 20:36 reporte.txt
-rw------- 1 kali kali 34 Dec 22 20:36 traspaso.txt
```

### Después
Los archivos pertenecen al usuario y grupo kali. Inicialmente tenían permisos 664; luego quedaron con 600 (rw-------): solo el propietario puede leer y escribir mediante los permisos ordinarios. El grupo y otros usuarios no tienen permisos.

### Comprobación y recuperación
Esperaba que ambos archivos mostraran -rw------- y obtuve ese resultado con ls -l. No fue necesario restaurar los permisos en este ejercicio. El texto de prueba contiene «Masss» tal como fue escrito durante la ejecución, sin afectar la comprobación.

## Ejercicio 2: Agregar y retirar lectura del grupo

### Antes
El archivo reporte.txt estaba en 600; el grupo no tenía permiso de lectura. Se esperaba que g+r agregara lectura y g-r la retirara.

### Comandos y salida real
```text
$ chmod g+r reporte.txt
$ ls -l reporte.txt
-rw-r----- 1 kali kali 34 Dec 22 20:36 reporte.txt
$ chmod g-r reporte.txt
$ ls -l reporte.txt
-rw------- 1 kali kali 34 Dec 22 20:36 reporte.txt
```

### Después
Con g+r, el modo cambió a 640 y el grupo kali obtuvo lectura. Con g-r se retiró ese permiso, sin modificar los permisos del propietario ni de otros usuarios.

### Comprobación y recuperación
Las dos salidas coincidieron con lo esperado. Se restauró el modo 600 original, sin cambiar el propietario ni el contenido.

## Ejercicio 3: Aplicar 640 y explicar 600, 640 y 644

### Antes
El reporte se encontraba con permisos 600. La predicción teórica es que 640 permite lectura y escritura al propietario y lectura al grupo; 600 solo permite lectura y escritura al propietario; y 644 añade lectura al grupo y a otros usuarios.

### Comandos y salida real
```text
$ chmod 640 reporte.txt
$ ls -l reporte.txt
-rw-r----- 1 kali kali 34 Dec 22 20:36 reporte.txt
$ chmod 600 reporte.txt
$ ls -l reporte.txt
-rw------- 1 kali kali 34 Dec 22 20:36 reporte.txt
$ chmod 644 reporte.txt
$ ls -l reporte.txt
-rw-r--r-- 1 kali kali 34 Dec 22 20:36 reporte.txt
$ chmod 640 reporte.txt
$ ls -l reporte.txt
-rw-r----- 1 kali kali 34 Dec 22 20:36 reporte.txt
```

### Después
Comprobé los tres modos utilizando chmod numérico:

| Modo | Representación | Propietario | Grupo | Otros |
|---|---|---|---|---|
| 600 | rw------- | Lectura y escritura | Ninguno | Ninguno |
| 640 | rw-r----- | Lectura y escritura | Lectura | Ninguno |
| 644 | rw-r--r-- | Lectura y escritura | Lectura | Lectura |

El valor 6 representa 4 (lectura) + 2 (escritura). El valor 4 representa solo lectura y 0, ningún permiso.

### Comprobación y recuperación
Los resultados de ls -l coincidieron con los modos esperados. Al finalizar restauré el permiso 640 de reporte.txt.

## Ejercicio 4: Cambiar propietario y recuperar traspaso.txt

### Antes
traspaso.txt pertenecía a kali:kali y tenía modo 600. Se esperaba que, al transferirlo a root:root, mi usuario normal perdiera acceso a su contenido. Al devolver la propiedad a kali:kali, se esperaba recuperar la lectura.

### Comandos y salida real
```text
$ pwd
/home/kali/ucps-s04
$ ls -l traspaso.txt
-rw------- 1 kali kali 34 Dec 22 20:36 traspaso.txt
$ sudo chown root:root traspaso.txt
[sudo] password for kali:
$ ls -l traspaso.txt
-rw------- 1 root root 34 Dec 22 20:36 traspaso.txt
$ cat traspaso.txt
cat: traspaso.txt: Permission denied
$ sudo chown kali:kali traspaso.txt
$ ls -l traspaso.txt
-rw------- 1 kali kali 34 Dec 22 20:36 traspaso.txt
$ cat traspaso.txt
Reporte simulado de Tiendas Masss
$ ls -l
total 8
-rw-r----- 1 kali kali 34 Dec 22 20:36 reporte.txt
-rw------- 1 kali kali 34 Dec 22 20:36 traspaso.txt
```

### Después
chown modificó el propietario y grupo sin cambiar el modo 600. Al quedar el archivo a nombre de root, la lectura mediante cat sin sudo fue denegada. Después utilicé sudo chown kali:kali para devolver la propiedad al usuario y grupo originales.

### Comprobación y recuperación
El mensaje Permission denied era el resultado esperado, no un fallo de la práctica. Comprobé con ls -l que el propietario regresó a kali:kali y con cat que recuperé la lectura. El estado final fue reporte.txt con 640 y traspaso.txt con 600.

## Cierre

Qué aprendí: Aprendí a interpretar los permisos r, w y x, utilizar chmod en modo numérico y simbólico, y cambiar o recuperar el propietario de un archivo mediante chown. Comprobé la importancia del propietario, grupo y otros usuarios para controlar el acceso.

Qué quedó pendiente y por qué: La ejecución de los cuatro ejercicios está completa. Falta completar el código de estudiante, publicar la bitácora y comprobar el commit en GitHub.

Enlace al commit en GitHub: Pendiente de publicación.

Hash del commit: Pendiente de publicación.

No registrar contraseñas, tokens ni datos personales de otros usuarios.
