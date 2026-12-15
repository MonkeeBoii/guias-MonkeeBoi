# Guía inicial de Linux

**Objetivo:** entender qué es Linux, conocer las partes principales de un
sistema Linux y aprender a empezar a usarlo desde el escritorio y la
terminal. No hace falta experiencia previa.

## Índice

1. [¿Qué es Linux?](#1-qué-es-linux)
2. [¿De qué se compone un sistema Linux?](#2-de-qué-se-compone-un-sistema-linux)
3. [Entorno gráfico y escritorio](#3-entorno-gráfico-y-escritorio)
4. [Distribuciones](#4-distribuciones)
5. [Primeros pasos con la terminal](#5-primeros-pasos-con-la-terminal)
6. [Comandos y símbolos por sistema](#6-comandos-y-símbolos-por-sistema)
7. [Instalar programas y actualizar el sistema](#7-instalar-programas-y-actualizar-el-sistema)
8. [Utilidades útiles al empezar](#8-utilidades-útiles-al-empezar)
9. [Permisos y propiedad de archivos](#9-permisos-y-propiedad-de-archivos)
10. [Glosario](#10-glosario)


---

## 1. ¿Qué es Linux?

Linux es, en sentido estricto, el **núcleo** (*kernel*, en inglés) de un
sistema operativo. El núcleo es la parte central que coordina el procesador,
la memoria, los discos, la red y otros dispositivos, y permite que los
programas se comuniquen con ellos. Se puede imaginar como el encargado de
repartir el trabajo entre los programas y las piezas del ordenador.

En el uso cotidiano, cuando alguien dice «Linux», normalmente se refiere a un
sistema operativo completo construido alrededor del núcleo Linux. Incluye
herramientas, bibliotecas, programas y, a menudo, un escritorio gráfico.

Linux es software libre y de código abierto: se puede estudiar, modificar y
redistribuir según las licencias de cada componente. **Código abierto** quiere
decir que el código que forma el programa está disponible para que otras
personas lo revisen y, según su licencia, lo modifiquen o compartan. Lo
mantienen personas,
comunidades y empresas. Se usa en ordenadores personales, servidores,
superordenadores, dispositivos integrados y muchos otros sistemas.

Linux no es una única edición idéntica para todo el mundo. Hay distintas
**distribuciones** que reúnen componentes y programas diferentes; se explican
más adelante.

## 2. ¿De qué se compone un sistema Linux?

Un sistema Linux reúne varias capas. No es necesario aprenderlas de memoria;
este esquema ayuda a entender qué hace cada una:

| Parte                         | Para qué sirve                                                                         | Ejemplos                             |
| ----------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------ |
| Hardware                      | Componentes físicos del equipo                                                         | Procesador, memoria, pantalla, disco |
| Núcleo (*kernel*)             | Comunica los programas con el hardware y reparte recursos                              | Linux                                |
| Controladores (*drivers*)     | Ayudan al núcleo a manejar dispositivos; son instrucciones específicas para cada pieza | Gráficos, Wi-Fi, sonido              |
| Bibliotecas y servicios       | Funciones que reutilizan programas y tareas que funcionan en segundo plano             | Audio, red, inicio de sesión         |
| Shell (intérprete de órdenes) | Lee e interpreta las órdenes escritas en la terminal                                   | Bash, Zsh                            |
| Entorno de escritorio         | Muestra ventanas, paneles, menús y ajustes                                             | GNOME, KDE Plasma, Xfce              |
| Aplicaciones                  | Programas que usa la persona                                                           | Navegador, editor, reproductor       |

Al encender el equipo, un **cargador de arranque** (programa que prepara el
inicio del sistema) inicia el núcleo. Después se ponen en marcha **servicios**
(tareas que siguen funcionando sin que tengas que abrirlas cada vez) y aparece
la pantalla de inicio de sesión. A partir de ahí se puede usar un escritorio
gráfico, una terminal o ambos.

## 3. Entorno gráfico y escritorio

Un **entorno gráfico** (también llamado interfaz gráfica) permite manejar el ordenador con elementos visuales:
ventanas, iconos, menús, botones y un puntero. El **entorno de escritorio** es
el conjunto que ofrece esa experiencia; suele incluir el panel o menú de
aplicaciones, el **gestor de ventanas** (la parte que organiza cómo se colocan
y muestran las ventanas), ajustes y algunas aplicaciones básicas.

Algunos entornos conocidos son:

- **GNOME:** diseño sencillo y orientado a las actividades.
- **KDE Plasma:** muchas opciones de personalización.
- **Xfce:** ligero y tradicional.
- **Cinnamon:** escritorio familiar para quienes vienen de otros sistemas.

El entorno gráfico no es Linux entero: es una parte que funciona sobre el
sistema. También se puede usar Linux sin escritorio, algo habitual en
servidores. La **terminal** es otra forma de dar instrucciones; puede abrirse
como una aplicación dentro del escritorio.

## 4. Distribuciones

Una **distribución** (o *distro*, forma abreviada de decir distribución)
combina el núcleo Linux con un método de
instalación, programas, actualizaciones, herramientas de administración y
opciones de escritorio. Las distribuciones suelen ofrecer repositorios:
catálogos de programas preparados para esa distribución, que se pueden
instalar desde una aplicación
gráfica o desde la terminal.

Algunos ejemplos conocidos:

| Distribución | Enfoque general                                                                               |
| ------------ | --------------------------------------------------------------------------------------------- |
| Ubuntu       | Uso general, documentación amplia y versiones con soporte prolongado                          |
| Linux Mint   | Escritorio familiar y sencillo para empezar                                                   |
| Fedora       | Tecnologías recientes y herramientas de software libre                                        |
| Debian       | Estabilidad y amplia selección de paquetes                                                    |
| Arch Linux   | Distribución flexible, con instalación y configuración que suelen requerir más trabajo manual |

No existe una distribución mejor para todas las personas. Para empezar,
conviene elegir una con documentación clara y probarla primero en un equipo
secundario o una máquina virtual. Antes de instalarla en un ordenador, guarda
una copia de los archivos importantes y sigue las instrucciones oficiales de
esa distribución. Arch Linux ofrece un sistema muy configurable y su
documentación es útil, pero normalmente requiere más participación al instalar
y mantenerlo. No es necesario elegir Arch para aprender los fundamentos de
Linux.

## 5. Primeros pasos con la terminal

La terminal es una ventana donde se escriben órdenes. Una orden puede tener
un **comando** (el programa que realiza la tarea), **opciones** (que cambian
cómo trabaja) y **argumentos** (los datos sobre los que trabaja). La tabla
reúne ejemplos de los tres.

Cada usuario tiene una carpeta personal, normalmente `/home/tu_usuario`. El
símbolo `~` representa esa carpeta. Linux distingue mayúsculas de
minúsculas: `Notas.txt` y `notas.txt` son nombres distintos.

## 6. Comandos y símbolos por sistema

Las tablas separan los comandos de uso general, los comandos para instalar
programas según la distribución y los símbolos de la terminal. `archivo`,
`carpeta` y `nombre-del-paquete` son ejemplos que debes sustituir por nombres
reales. Practica en una carpeta de pruebas y revisa las rutas antes de cambiar
o borrar archivos.

### Comandos generales

| Comando                         | Para qué sirve                                                                | Cómo se usa                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `pwd`                           | Muestra la carpeta actual                                                     | `pwd`                                                                                 |
| `whoami`                        | Muestra tu nombre de usuario                                                  | `whoami`                                                                              |
| `ls`                            | Lista archivos y carpetas; `-l` muestra detalles y `-a` incluye los ocultos   | `ls -la` o `ls -l Documentos`                                                         |
| `cd carpeta`                    | Entra en una carpeta                                                          | `cd Documentos`                                                                       |
| `mkdir carpeta`                 | Crea una carpeta; `-p` también crea las carpetas superiores que falten        | `mkdir -p ~/practicas-linux`                                                          |
| `touch archivo`                 | Crea un archivo vacío si aún no existe                                        | `touch notas.txt`                                                                     |
| `cp origen destino`             | Copia archivos; para carpetas se suele añadir la opción `-r`                  | `cp notas.txt copia.txt`                                                              |
| `mv origen destino`             | Mueve un archivo o cambia su nombre                                           | `mv copia.txt respaldo.txt`                                                           |
| `rm archivo`                    | Borra un archivo; normalmente no lo manda a la papelera                       | `rm copia.txt`                                                                        |
| `cat archivo`                   | Muestra el contenido de un archivo de texto                                   | `cat notas.txt`                                                                       |
| `less archivo`                  | Lee un archivo por páginas; pulsa `q` para salir                              | `less notas.txt`                                                                      |
| `head archivo` / `tail archivo` | Muestra el principio o el final de un archivo                                 | `head notas.txt`                                                                      |
| `printf texto`                  | Imprime texto con formato                                                     | `printf 'Hola\n'`                                                                     |
| `clear`                         | Limpia la vista de la terminal                                                | `clear`                                                                               |
| `man comando`                   | Abre el manual completo; pulsa `q` para salir                                 | `man ls`                                                                              |
| `comando --help`                | Muestra ayuda breve, si el comando la ofrece                                  | `cp --help`                                                                           |
| `tldr comando`                  | Muestra ejemplos cortos de uso; es una guía comunitaria complementaria        | `tldr tar`                                                                            |
| `grep texto archivo`            | Busca texto dentro de un archivo                                              | `grep "Linux" notas.txt`                                                              |
| `find ruta -name patrón`        | Busca archivos por nombre; las comillas dejan que `find` interprete el patrón | `find ~/Documentos -name "*.txt"`                                                     |
| `df -h`                         | Muestra el espacio usado y libre en discos; `-h` usa unidades fáciles de leer | `df -h`                                                                               |
| `free -h`                       | Muestra el uso de memoria                                                     | `free -h`                                                                             |
| `uname -a`                      | Muestra información del núcleo y del equipo                                   | `uname -a`                                                                            |
| `ip addr`                       | Muestra información de las conexiones de red                                  | `ip addr`                                                                             |
| `ps`                            | Muestra procesos, es decir, programas que están ejecutándose                  | `ps`                                                                                  |
| `history`                       | Muestra órdenes usadas recientemente                                          | `history`                                                                             |
| `curl` / `wget`                 | Descargan datos de Internet y pueden guardarlos en un archivo                 | `curl -o pagina.html https://example.com` o `wget -O pagina.html https://example.com` |
| `git`                           | Herramienta para guardar y consultar cambios en archivos de proyectos         | `git --version` comprueba si está instalado                                           |

### Símbolos, opciones y atajos (no son comandos)

| Símbolo u opción | Qué significa | Ejemplo |
| --- | --- | --- |
| `~` | Tu carpeta personal | `cd ~/Documentos` |
| `/` | Separa nombres de carpetas; al principio indica una ruta absoluta | `/home/ana/Documentos` |
| `.` / `..` | La carpeta actual / la carpeta superior | `cd ..` |
| `*` | Sustituye cualquier cantidad de caracteres en un patrón de nombres | `ls *.txt` lista los archivos `.txt` |
| `?` | Sustituye un carácter en un patrón de nombres | `ls foto?.jpg` puede encontrar `foto1.jpg` |
| `>` | Envía la salida de un comando a un archivo y reemplaza lo que hubiera | `printf 'Hola\n' > saludo.txt` |
| `>>` | Envía la salida al final de un archivo sin borrar lo anterior | `printf 'Otra línea\n' >> saludo.txt` |
| `|` | Pasa la salida de un comando como entrada del siguiente (tubería) | `ls | grep ".txt"` |
| `"texto"` | Mantiene los espacios como parte del mismo argumento y permite interpretar variables | `grep "Linux Mint" notas.txt` |
| `'texto'` | Mantiene el texto literal; las variables no se expanden | `printf '%s\n' '$HOME'` |
| `$variable` | Representa el valor de una variable del entorno o de la shell | `printf '%s\n' "$HOME"` muestra la ruta de tu carpeta personal |
| `-r`, `-l`, `-a`, `-h`, `-p`, `-S`, `-y`, `-u` | Son opciones; su significado depende del comando. En Arch, `-S`, `-y` y `-u` se usan para sincronizar y actualizar paquetes | `mkdir -p practicas` o `pacman -Syu` |
| **Tab** | Completa nombres de archivos y carpetas en muchas terminales | Escribe unas letras y pulsa **Tab** |

Los patrones `*` y `?` suelen expandirse por la shell antes de ejecutar el
comando. Entre comillas, normalmente se tratan como texto literal. `>` puede
borrar el contenido anterior del archivo indicado, así que comprueba bien el
nombre y la ruta. Al escribir la contraseña de administración quizá no
aparezcan caracteres en pantalla.

## 7. Instalar programas y actualizar el sistema

Estos comandos cambian el sistema y pueden pedir la contraseña de
administración. En Arch, no interrumpas una actualización a mitad. En Debian,
Ubuntu y Mint, ejecuta primero la actualización de la lista y después la
actualización de programas.

**Debian, Ubuntu y Linux Mint (APT)**

| Comando                               | Para qué sirve                              |
| ------------------------------------- | ------------------------------------------- |
| `sudo apt update`                     | Actualiza la lista de programas disponibles |
| `sudo apt upgrade`                    | Actualiza los programas instalados          |
| `sudo apt install nombre-del-paquete` | Instala un programa                         |

**Fedora (DNF)**

| Comando                               | Para qué sirve                     |
| ------------------------------------- | ---------------------------------- |
| `sudo dnf upgrade`                    | Actualiza los programas instalados |
| `sudo dnf install nombre-del-paquete` | Instala un programa                |

**Arch Linux (`pacman`)**

| Comando                             | Para qué sirve                                               |
| ----------------------------------- | ------------------------------------------------------------ |
| `sudo pacman -Syu`                  | Sincroniza la información de paquetes y actualiza el sistema |
| `sudo pacman -S nombre-del-paquete` | Instala un programa                                          |
| `sudo pacman -S tldr`               | Instala el cliente de ejemplos `tldr`                        |

En cualquier distribución, `sudo comando` ejecuta la orden con permisos de
administración. Úsalo solo cuando entiendas qué hace la orden.

## 8. Utilidades útiles al empezar

No hace falta instalar muchas cosas de inmediato. Comprueba primero lo que
ya incluye tu sistema. Estas utilidades suelen ser útiles:

- **Gestor de archivos:** explorar carpetas, copiar archivos y usar la
  papelera.
- **Navegador web:** acceder a sitios y documentación.
- **Terminal:** practicar comandos y consultar el estado del sistema.
- **Editor de texto:** crear apuntes o editar archivos de configuración; al
  principio usa uno gráfico sencillo.
- **Gestor de software:** instalar y quitar aplicaciones desde la interfaz.
- **Copias de seguridad:** conservar una copia de documentos importantes en
  otro disco o servicio de confianza.
- **Herramienta de actualización:** instalar correcciones y versiones nuevas
  desde los repositorios configurados.
- **`curl` o `wget`:** descargar datos desde la web cuando una guía lo pida;
  no ejecutes automáticamente lo que descargues sin entenderlo.

Según lo que quieras hacer más adelante, podrías aprender Git para proyectos,
un editor de código para programar o herramientas multimedia. Puedes
añadirlas cuando las necesites, siempre desde una fuente fiable.

## 9. Permisos y propiedad de archivos

Linux guarda para cada archivo o carpeta quién es su **propietario** y a qué
**grupo** pertenece. Los permisos se aplican a tres clases: el propietario
(`u`, *user*), el grupo (`g`, *group*) y las demás personas usuarias (`o`,
*others*). `a` (*all*) representa las tres clases.

Los tres permisos básicos son:

| Permiso                    | Archivo                                        | Carpeta                                                              |
| -------------------------- | ---------------------------------------------- | -------------------------------------------------------------------- |
| `r` (*read*, lectura)      | Leer su contenido                              | Ver los nombres que contiene                                         |
| `w` (*write*, escritura)   | Modificar su contenido                         | Permite crear, borrar o renombrar nombres si también hay permiso `x` |
| `x` (*execute*, ejecución) | Ejecutar el archivo si es un programa o script | Entrar o atravesar la carpeta para acceder a ella                    |

### Ver y cambiar permisos

`ls -l` muestra una cadena como `-rwxr-xr--`. El primer carácter indica el
tipo de elemento (`-` archivo, `d` carpeta); los nueve siguientes son los
permisos del propietario, del grupo y de las demás personas, en ese orden.

`chmod` (*change mode*, cambiar modo) modifica permisos. Se puede usar con
letras o con números octales:

```bash
chmod u+x script.sh       # añade ejecución al propietario
chmod g-w notas.txt       # quita escritura al grupo
chmod o=r lectura.txt     # deja solo lectura para las demás personas
chmod u=rw,go=r informe.txt # propietario lee y escribe; grupo y demás leen
chmod 755 script.sh       # rwx para propietario; r-x para grupo y demás
chmod 644 informe.txt     # rw- para propietario; r-- para grupo y demás
```

En el modo simbólico, `+` añade permisos, `-` los quita y `=` establece
exactamente los indicados. Se pueden combinar letras y clases, por ejemplo
`chmod a+r archivo` añade lectura a todo el mundo.

### Cómo se calculan los permisos octales

En octal, cada dígito representa la suma de permisos para una clase. Los
valores básicos son `r = 4`, `w = 2` y `x = 1`; un permiso ausente vale `0`.
Se suman los valores deseados:

| Dígito | Permisos                               | Cálculo     |
| ------ | -------------------------------------- | ----------- |
| `0`    | Ninguno (`---`)                        | `0`         |
| `1`    | Ejecución (`--x`)                      | `1`         |
| `2`    | Escritura (`-w-`)                      | `2`         |
| `3`    | Escritura y ejecución (`-wx`)          | `2 + 1`     |
| `4`    | Lectura (`r--`)                        | `4`         |
| `5`    | Lectura y ejecución (`r-x`)            | `4 + 1`     |
| `6`    | Lectura y escritura (`rw-`)            | `4 + 2`     |
| `7`    | Lectura, escritura y ejecución (`rwx`) | `4 + 2 + 1` |

Un modo de tres dígitos se escribe en el orden **propietario, grupo, demás**.
Por eso `755` significa `rwxr-xr-x`: `7` (4+2+1) para el propietario y `5`
(4+1) para cada una de las otras dos clases. `644` significa `rw-r--r--`.

También existe un cuarto dígito inicial para permisos especiales: `4` activa
*setuid*, `2` activa *setgid* y `1` activa el *sticky bit*. Se pueden sumar,
por ejemplo `4755`; su efecto depende del tipo de archivo y del sistema, así
que no suelen necesitarse en tareas iniciales.

### Cambiar propietario o grupo

`chown` (*change owner*, cambiar propietario) cambia el propietario y, si se
indica, también el grupo. `chgrp` cambia solo el grupo. Normalmente hace falta
`sudo` para asignar el archivo a otra persona:

```bash
sudo chown ana informe.txt
sudo chown ana:desarrollo informe.txt
sudo chgrp desarrollo informe.txt
```

`umask` controla qué permisos se quitan al crear archivos y carpetas nuevos:
actúa como un filtro que los restringe, no como una orden que los concede.
Por ejemplo, `umask 022` suele dejar los archivos nuevos con `644` (`rw-r--r--`)
y las carpetas nuevas con `755` (`rwxr-xr-x`). `umask 077` los limita al
propietario: normalmente `600` para archivos y `700` para carpetas. El
programa que crea el elemento también puede pedir permisos más restrictivos.

Al ejecutar `umask` sin valor, muestra la máscara actual. Al indicar un valor,
como en `umask 022`, cambia la máscara de la sesión actual. No modifica los
permisos de archivos ni carpetas que ya existen.

```bash
umask
```

La opción `-R` aplica el cambio de forma recursiva a una carpeta y su
contenido. Úsala solo después de comprobar cuidadosamente la ruta, porque
puede modificar muchos archivos:

```bash
sudo chown -R ana:desarrollo proyecto/
```

Cambiar permisos o propietario puede impedir el acceso a un archivo o
debilitar su protección. Evita aplicar permisos recursivos o dar escritura a
todo el mundo (`777`) sin una razón clara.

## 10. Glosario

- **Núcleo o kernel:** parte central que administra recursos y comunica el
  software con el hardware. *Kernel* es la palabra inglesa que suele usarse
  para «núcleo».
- **Distribución:** sistema Linux preparado para instalar y usar, con
  herramientas y programas seleccionados.
- **Entorno de escritorio:** componentes visuales que ofrecen ventanas,
  paneles, menús y ajustes.
- **Terminal:** aplicación para escribir órdenes.
- **Shell:** programa que interpreta las órdenes escritas en la terminal; es
  como el traductor entre lo que escribes y el sistema.
- **Repositorio:** catálogo en línea de programas preparado y mantenido para
  una distribución.
- **Paquete:** archivo preparado con un programa y las instrucciones que el
  sistema necesita para instalarlo.
- **Permisos:** reglas que indican quién puede leer, modificar o ejecutar un
  archivo.
- **Hardware:** las partes físicas del ordenador, como la memoria o el disco.
- **Controlador o driver:** programa que ayuda al sistema a comunicarse con un
  dispositivo concreto.
- **Redirección:** enviar el resultado de un comando a un archivo u otro
  destino, en vez de mostrarlo en pantalla.
- **Proceso:** programa que está ejecutándose en ese momento.
- **Argumento:** dato que se entrega a un comando para que trabaje con él,
  como el nombre de un archivo.
- **APT, DNF y pacman:** gestores de paquetes usados, respectivamente, por
  Debian/Ubuntu/Mint, Fedora y Arch Linux.
- **Biblioteca:** conjunto de funciones que otros programas pueden reutilizar.
- **Cargador de arranque:** programa que inicia el sistema operativo al
  encender el equipo.
- **Código abierto:** forma de distribuir software cuyo código puede
  consultarse y, según su licencia, modificarse y compartirse.
- **Software libre:** software cuyas licencias permiten usarlo, estudiarlo,
  modificarlo y compartirlo, respetando sus condiciones.
- **Comando:** programa u orden que realiza una tarea en la terminal.
- **Entorno gráfico o interfaz gráfica:** parte visual del sistema que se
  maneja con ventanas, iconos, menús y botones.
- **Gestor de ventanas:** componente del escritorio que coloca y organiza las
  ventanas abiertas.
- **Gestor de paquetes:** herramienta que instala, actualiza y elimina
  programas desde los repositorios de una distribución.
- **Grupo:** conjunto de usuarios que comparte permisos sobre archivos.
- **Máquina virtual:** ordenador simulado mediante software que funciona
  dentro de otro ordenador.
- **Máscara `umask`:** filtro que quita permisos al crear archivos y carpetas;
  por ejemplo, `022` suele producir archivos `644` y carpetas `755`.
- **Modo simbólico:** forma de indicar permisos con letras y operadores,
  como `u+x` o `go=r`.
- **Modo octal:** forma numérica de representar permisos; usa los valores del
  0 al 7 para cada clase de usuario.
- **Opción:** modificador de un comando que cambia cómo se ejecuta, como `-l`
  en `ls -l`.
- **Propietario:** usuario al que pertenece un archivo o carpeta.
- **Ruta absoluta:** dirección completa que comienza desde la raíz del
  sistema, indicada por `/`.
- **Ruta relativa:** dirección interpretada desde la carpeta actual.
- **Raíz del sistema:** nivel más alto de la estructura de carpetas, escrito
  como `/`.
- **`chmod`:** comando que cambia los permisos de archivos y carpetas.
- **`chgrp`:** comando que cambia el grupo propietario de un archivo o carpeta.
- **`chown`:** comando que cambia el propietario y, opcionalmente, el grupo.
- **`sudo`:** herramienta que permite ejecutar un comando con permisos de
  administración.
- **`umask`:** comando que muestra o cambia la máscara de la sesión actual;
  solo afecta los permisos de elementos nuevos.
- **Permisos especiales:** bits adicionales de permisos; *setuid*, *setgid* y
  *sticky bit* modifican ciertos comportamientos de ejecución o acceso.
- **`setuid`:** permiso especial que puede hacer que un programa se ejecute
  con la identidad de su propietario.
- **`setgid`:** permiso especial que puede hacer que un programa use la
  identidad de grupo del archivo; en carpetas también afecta al grupo de
  elementos creados dentro.
- **Sticky bit:** permiso especial usado habitualmente en carpetas compartidas
  para limitar quién puede borrar o renombrar los archivos de otras personas.
- **Recursivo (`-R`):** operación que se aplica a una carpeta y también a los
  elementos que contiene, incluidos los que están en subcarpetas.
- **`r`, `w`, `x`:** letras que representan lectura (*read*), escritura
  (*write*) y ejecución o acceso (*execute*), respectivamente.
- **Octal:** sistema de numeración de base ocho, con dígitos del 0 al 7.
- **Usuario administrador:** cuenta con permisos para cambiar partes
  protegidas del sistema.
- **Servicio:** programa que funciona en segundo plano para ofrecer una tarea,
  como conexión de red o audio.
- **Servidor:** ordenador o programa que ofrece datos o servicios a otros
  ordenadores o programas.
- **Sistema operativo:** software principal que administra los recursos del
  equipo y permite ejecutar aplicaciones.
- **Superordenador:** ordenador de gran capacidad diseñado para cálculos muy
  exigentes.
