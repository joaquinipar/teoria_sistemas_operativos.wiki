# Biblioteca Dinámica 

***

Cuando usamos printf(por ejemplo), no la programamos nosotros. El compilador utiliza libc, libc exporta la función printf para que la usemos nosotros. El compilados "likea" libc a nuestro programa.

¿Por que quiero usar una Shared Library?

1. Para preservar espacio en el disco. Imaginate si tuviera que programar printf por cada vez que lo usamos..

2. Para preservar espacio en la memoria RAM, si utilizo printf en 30 programas distintos, se tienen que cargar en memoria 30 veces.

3. Facilita el mantenimiento de las funciones. Si usamos una librería y tenemos que hacer un cambio, hacemos lso cambios correspondientes y recompilamos. Todos los usuarios de la librería tendrán los últimos cambios

¿Cómo funciona GCC?

Cuando compilo pasan dos procesos

1. Compilación: Es un proceso que convierte el código en C a código Assembler. Este proceso nos devuelve un artefacto intermedio llamado Object file, que tiene extensión .o Si nuestro código utilizó una función, el compilador dejará en el object file una referencia a la función que utilizará.

2. Linkeo: De todas las librerías que conoce, elige la libería que exporta la/s función/es que aparecen en el  Object file, en el caso de printf sería libc.so

Vamos a crear una libería desde cero

myMath

En main.c

```
#include <stdio.h>

int my_add(int a, int b);
int my_subtract(int a, int b);

int main() {

printf(" 1+1 es: %d\n", my_add(1,1) );

printf(" 1-1 es: %d\n", my_subtract(1,1) );

return 0;

}

```
 
Ahora tratemos de compilar este ejemplo.. `gcc -c -o main.o main.c` 
Vemos que no hubo errores, ahora vamos a verificar cuales son los simbolos que necesita el programa `nm main.o`

```
00000000 T main
         U my_add
         U my_subtract
         U printf
```

Observamos que las funciones que llamamos aparecen ahí, pero no están creadas. Por lo tanto debemos crearlas.

### Creaciones de funciones para la libería

Creamos una carpeta con el nombre de nuestra libería ```mkdir my_math```

Creamos ```my_math.c```

```
#include <stdio.h>

int my_add(int a, int b){

	return a+b;
}
int my_subtract(int a, int b){

	return a-b;
}
```

Genial, tenemos nuestro archivo .c con las funciones implementadas, pero.. ¿Cómo hago para que sea una librería?

### Creación de la liberería

Tenemos que ejecutar GCC con un par de flags especiales.

`gcc -o libmymath.so -fpic -shared mymath.c`

Hay una especificación que nos obliga a que las librerías tengan el flag `-o` y su nombre tiene que empezar con `lib` y tienen que terminar con `.so`. Sin esas condiciones, el linker no sabrá como buscar nuestras librerías.

También tenemos que agregar el flag `-fpic` que hace que nuestro código sea _Position Independent_ , o sea que pueda ser cargados en RAM en tiempo de ejecución

También tenemos que agregar el flag `-shared` para indicar que es un _Shared Object_

Y finalmente el código que queremos compilar `mymath.c`


Tiramos el comando que armamos y se creará `libmymath.so`. Este objeto exportará los simbolos my_add y my_substract, nuestras funciones.

Genial, nuestra Shared Library ya fué creada con éxito, ahora podemos probarla con el archivo `main.c` creado anteriormente.

Pero... ¿Cómo le indico al linker donde buscar las funciones?

### Linkear Shared Library a nuestro código

Para hacer esto, tenemos que seguir varios pasos

1. Compilar nuestro `main.c`. Para esto debemos tirar el comando `gcc -c main.c -o main.o`
2. Linkear la libería a nuestro Object File. Para esto debemos tirar el comando

`gcc -o main main.o -lmymath -L./my_math`

`main.o` será nuestro _output program_

Con `-lmymath` indicamos la biblioteca a linkear. Como mencionamos anteriormente, lib y .so son asumidos por el 

Con `-L$(pwd)` o `-L.` le decimos la dirección de la libería, de esta forma le indicamos que el `.so` está en la dirección actual. Nosotros tenemos el `.so` en la carpeta ./my_math 

Con eso, estaríamos creando un _Programa Dinámico_, lo podemos comprobar con: `nm -D main`

```
0804a024 B __bss_start
0804a024 D _edata
0804a028 B _end
08048664 T _fini
         w __gmon_start__
08048418 T _init
0804867c R _IO_stdin_used
         w _ITM_deregisterTMCloneTable
         w _ITM_registerTMCloneTable
         w _Jv_RegisterClasses
         U __libc_start_main
         U my_add
         U my_subtract
         U printf
```

Verifiquemos si se pudo linkear la biblioteca `ldd main`

```
	linux-gate.so.1 =>  (0xb77c2000)
	libmymath.so => not found
	libc.so.6 => /lib/i386-linux-gnu/libc.so.6 (0xb75f1000)
	/lib/ld-linux.so.2 (0xb77c3000)

```

Vemos que cargo la libería, pero no sabe donde está `libmymath.so => not found` ¿Qué hacemos?

```
./main
./main: error while loading shared libraries: libmymath.so: cannot open shared object file: No such file or directory
```
Esto pasa porque la variable de entorno `LD_LIBRARY_PATH` no está definida.

```
echo $LD_LIBRARY_PATH

(vacio)
```

Debemos especificar donde debe buscar el _Loader_ para encontrar a la librería. Indicamos que debe ser en `./my_math`, y buscará desde ahí

```
LD_LIBRARY_PATH=./my_math ./main

 1+1 es: 2
 1-1 es: 0
```

Y vemos que ejecuta el programa correctamente

[Source de la guia, la mejor lejos](https://www.youtube.com/watch?v=Slfwk28vhws)

[Más info sobre las flags de GCC](https://gcc.gnu.org/onlinedocs/gcc-2.95.3/gcc_2.html#SEC13)




### [Explicación de qué es, como crearla y como linkearla(no me sirvio mucho)](https://medium.com/@julianfrancor9/understanding-c-libraries-e5c321fd4aac)

### [Al parecer, el link anterior esta basado en esto](https://randu.org/tutorials/c/libraries.php)

### [Link explicación ](https://medium.com/@julianfrancor9/creating-a-dynamic-library-in-c-b2cb01d45876)

### Diferencias entre Bibliotecas Dinámicas y Estáticas

![diferencias](https://miro.medium.com/max/875/1*IowAJKjsnWcsmRL4wBepdQ.png)