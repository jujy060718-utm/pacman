# Juego básico


## 1. Declaración de variables  a usar para el juego.

```js
// Desestructución de  módulos de Kontra.js
const { init, Sprite, GameLoop, initKeys, keyPressed, collides } = kontra;

// Inicializamos el canvas y el sistema de teclado de Kontra
const { canvas } = init("gameCanvas");
initKeys();

// Constantes de configuración de velocidad (Requisito 3)
const VELOCIDAD_MIN = 2;
const VELOCIDAD_MAX = 6;
const VELOCIDAD_NAVE = 5;

// Referencias a los elementos del DOM
const inputAliens = document.getElementById("cantidadAliens");
const btnIniciar = document.getElementById("btnIniciar");
const logEventos = document.getElementById("logEventos");

// Variables de estado del juego
let aliens = [];
let nave = null;
let juegoActivo = false;
let loop = null;
```

## 2. Mensajes para el juego

En la parte inferior se genera un cuadro con todos los eventos durante el juego.

```js
function registrarEvento(mensaje) {
  const hora = new Date().toLocaleTimeString();
  logEventos.value += `[${hora}] ${mensaje}\n`;
  // Auto-scroll hacia el último mensaje
  logEventos.scrollTop = logEventos.scrollHeight;
}

```


# 3. Carga de archivos de imágenes con promesas

```js
// Variables globales para las imágenes ya cargadas
let imgNave = null;
let imgAlien = null;

```



## 3.1. Función para cargar las imágenes

```js
/**
Prepara los recursos gráficos necesarios para iniciar el juego.
Informa al usuario del progreso y registra cualquier error ocurrido durante la carga.
@returns {Promise<void>} Una promesa que se resuelve cuando los recursos han terminado de cargarse. 
*/

async function prepararRecursos() {
  // Deshabilita el botón mientras cargan los SVG
  btnIniciar.disabled = true;
  btnIniciar.textContent = "Cargando gráficos...";

  try {
    // Promise.all descarga ambos SVG en paralelo y espera a que terminen
    [imgNave, imgAlien] = await Promise.all([
      cargarImagen("nave.svg"),
      cargarImagen("alien.svg"),
    ]);

    // Después de la carga, se habilita el botón de inicio
    btnIniciar.disabled = false;
    btnIniciar.textContent = "Iniciar Juego";
    btnIniciar.addEventListener("click", iniciarJuego);
    registrarEvento("Recursos SVG cargados correctamente. Listo para iniciar.");
  } catch (error) {
    registrarEvento(`Error: ${error.message}`);
  }
}
```


## 3.2 Agregar un llamado para cargar los recursos

```js
// carga al abrir la página
prepararRecursos();

```



## 3.3 Debe cargarse el juego

Debe generar un error


```text
[12:37:17 PM] Error: cargarImagen is not defined
```

Corregir con el siguiente código

* recordar que la promesa recibe dos parámetros, resolve y reject

```js
/**
 * Carga una imagen y devuelve una Promesa que se resuelve cuando está lista
 */
function cargarImagen(ruta) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = () => reject(new Error(`No se pudo cargar la imagen: ${ruta}`));
    img.src = ruta;
  });
}
```
# 4. Funciones auxiliares

## 4.1 Generador de números aleatorios
```js
/**
 * Genera un número entero aleatorio entre min y max (ambos inclusive)
 */
function aleatorioEntre(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
```


## 4.2 Crear alien

```js
/**
 * Crea la instancia de un alien usando Kontra Sprite
 */
function crearAlien(indice) {
  const alien = Sprite({
    width: 44,
    height: 32,
    image: imgAlien,
    nombre: `Alien #${indice + 1}`,
    enColision: false // Evita registrar múltiples veces el mismo choque continuo
  });

  posicionarEnBorde(alien);
  return alien;
}
```



## 4.3 Posicionar en el borde


* Ubica un alien en un borde aleatorio y le asigna velocidades dx/dy
para que ingrese al escenario

```js

function posicionarEnBorde(alien) {
  const borde = aleatorioEntre(0, 3); // 0: Arriba, 1: Derecha, 2: Abajo, 3: Izquierda
  const velX = aleatorioEntre(VELOCIDAD_MIN, VELOCIDAD_MAX);
  const velY = aleatorioEntre(VELOCIDAD_MIN, VELOCIDAD_MAX);
  const signoAleatorio = Math.random() < 0.5 ? -1 : 1;

  if (borde === 0) {
    // Borde SUPERIOR: aparece arriba y baja (dy positivo)
    alien.x = aleatorioEntre(0, canvas.width - alien.width);
    alien.y = -alien.height;
    alien.dx = velX * signoAleatorio;
    alien.dy = velY;
  } else if (borde === 1) {
    // Borde DERECHO: aparece a la derecha y va hacia la izquierda (dx negativo)
    alien.x = canvas.width;
    alien.y = aleatorioEntre(0, canvas.height - alien.height);
    alien.dx = -velX;
    alien.dy = velY * signoAleatorio;
  } else if (borde === 2) {
    // Borde INFERIOR: aparece abajo y sube (dy negativo)
    alien.x = aleatorioEntre(0, canvas.width - alien.width);
    alien.y = canvas.height;
    alien.dx = velX * signoAleatorio;
    alien.dy = -velY;
  } else {
    // Borde IZQUIERDO: aparece a la izquierda y va hacia la derecha (dx positivo)
    alien.x = -alien.width;
    alien.y = aleatorioEntre(0, canvas.height - alien.height);
    alien.dx = velX;
    alien.dy = velY * signoAleatorio;
  }
}
```



# 5. Control de la nave usando el mouse

```js
canvas.addEventListener('mousemove', (evento) => {
  if (!juegoActivo || !nave) return;

  const rect = canvas.getBoundingClientRect();
  // Centrar la nave respecto al puntero del ratón
  nave.x = evento.clientX - rect.left - nave.width / 2;
  nave.y = evento.clientY - rect.top - nave.height / 2;
});
```





# 6. Inicio del juego

## 6.1 creación de la nave en memoria

* terminar juego anterior, si aplica
* obtener cantidad de aliens para el juego.
* crear la nave

```js
function iniciarJuego() {
  // Si había un bucle previo corriendo, se detiene y registra fin
  if (loop && juegoActivo) {
    loop.stop();
    registrarEvento('--- Final del juego anterior ---');
  }

  const cantidad = parseInt(inputAliens.value, 10) || 1;
  logEventos.value = ''; // Limpiamos el área de eventos al iniciar

  // Creamos la nave en el centro de la pantalla (Requisito 6)
  nave = Sprite({
    x: canvas.width / 2 - 24,
    y: canvas.height / 2 - 24,
    width: 48,
    height: 48,
    image: imgNave
  });
}
```




## 6.2 creación de los aliens en memoria

* Agregar a iniciarJuego()

```js
// Crear los N aliens (Requisito 2)
  aliens = [];
  for (let i = 0; i < cantidad; i++) {
    aliens.push(crearAlien(i));
  }

  juegoActivo = true;
  registrarEvento(`Inicio del juego con ${cantidad} alien(s).`);
```



## 6.3  Loop del juego

* Agregar a iniciarJuego()


```js
// Definimos el GameLoop de Kontra
  loop = GameLoop({
    update() {
      
    },

    render() {
      
    }
  });

  loop.start();
```


## 6.3.1 Agregar a update()





```js
update() {
      // 1. Movimiento de la nave con teclas W, A, S, D (Requisito 6)
      if (keyPressed('a')) nave.x -= VELOCIDAD_NAVE;
      if (keyPressed('d')) nave.x += VELOCIDAD_NAVE;
      if (keyPressed('w')) nave.y -= VELOCIDAD_NAVE;
      if (keyPressed('s')) nave.y += VELOCIDAD_NAVE;

      // Mantener la nave dentro de los límites del canvas
      nave.x = Math.max(0, Math.min(canvas.width - nave.width, nave.x));
      nave.y = Math.max(0, Math.min(canvas.height - nave.height, nave.y));

      // 2. Actualización de cada alien
      aliens.forEach((alien) => {
        alien.update();

        // Verificar si salió completamente de la pantalla para reaparecer (Requisito 5)
        const salioIzquierda = alien.x + alien.width < 0;
        const salioDerecha = alien.x > canvas.width;
        const salioArriba = alien.y + alien.height < 0;
        const salioAbajo = alien.y > canvas.height;

        if (salioIzquierda || salioDerecha || salioArriba || salioAbajo) {
          posicionarEnBorde(alien);
          alien.enColision = false;
        }

        // 3. Detección de colisiones con la nave (Requisito 7)
        if (collides(nave, alien)) {
          if (!alien.enColision) {
            alien.enColision = true;
            const coordX = Math.round(alien.x);
            const coordY = Math.round(alien.y);
            registrarEvento(
              `Colisión: ${alien.nombre} chocó con la Nave en (X: ${coordX}, Y: ${coordY})`
            );
          }
        } else {
          alien.enColision = false;
        }
      });
    },
```



## 6.3.1 Agregar a render()


```js
render() {
      nave.render();
      aliens.forEach((alien) => alien.render());
    }
```






## 6.3 iniciar el juego 

* Agregar al final del archivo (fuera de iniciarJuego())

```js
// Evento del botón de inicio (Requisito 1)
btnIniciar.addEventListener('click', iniciarJuego);
```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```








```js

```





