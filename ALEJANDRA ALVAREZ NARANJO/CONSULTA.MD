# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[1.1: Tareas pendientes en una libreta:estoy escribiendo tareas en una libreta, una debajo de la otra. Siempre haces primero la última que escribiste.

Con el call stack: Cada función que se llama es como una nueva tarea. La última tarea que escribes es la primera que terminas antes de volver a la anterior. ]**
**[1.2: Sucede cuando la funcion se llama asi misma una y otra vez sin una condicion para detenerse ]**
** Ejemplo: function condicionInfinita () {
    condicionInfinita;
}
condicionInfinita (); **

---

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[2.1: Los callbacks nos permiten manejar el resultado de tareas asíncronas una vez que han terminado. En lugar de intentar devolver un valor de inmediato]**
**2.2: funcion1(function() {
  funcion2(function() {
    funcion3(function() {
      console.log("Todas las funciones terminadas");
    });
  });
}); 
la estructura es problematica para la legibilidad en los callbacks porque se van anidando y el código se vuelve difícil de leer y mantener.


---

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[3.1: Las APIs es un intermediario que nos permite que dos aplicaciones de software se comuniquen entre si ]**
**[3.2: es una interfaz de programación de aplicaciones que sigue los principios de la arquitectura Transferencia de Estado Representacional (REST) para permitir la comunicación entre diferentes sistemas. Sus principales caracteristicas son: Cliente-Servidor separación clara entre el cliente (quien consume la API) y el servidor (quien la provee), Cada solicitud del cliente debe contener toda la información necesaria, El servidor no guarda el estado entre peticiones, Uso de métodos HTTP, Interfaz uniforme, Cacheable]
[3.3:  Un endpoint es una URL específica dentro de una API a la que se puede hacer una solicitud para acceder o manipular ciertos datos o recurso, es como una puerta de entrada a una parte concreta de la información que la API ofrece. 
/character/2 → es el endpoint específico
 que informacion esperaria obtener -> recibir un objeto JSON con los datos detallados]
[3.4: Permiten probar, enviar y analizar solicitudes HTTP a APIs de forma rápida y sencilla, sin necesidad de escribir código desde el inicio.]
3.5: **Codigos (100-199):**Informativos (Informational responses) ->Estos códigos indican que el servidor recibió la solicitud y el proceso continúa, pero todavía no hay una respuesta final. Se usan principalmente en comunicaciones complejas o protocolos especiales.
**Codigos (200-299):** Éxito (Success)->Estos códigos indican que la solicitud del cliente fue recibida, entendida y procesada correctamente por el servidor.
**Codigos (300-399):** Redirecciones (Redirection) -> Indican que la solicitud fue recibida, pero el cliente necesita realizar otra acción para completarla, usualmente seguir una nueva URL.
**Codigos (400-499):** Errores del Cliente (Client Errors) ->Indican que hubo un problema en la solicitud enviada por el cliente (navegador, app, etc.) que impidió que el servidor la procesara correctamente.
 **Codigos (500-599):** Errores del Servidor (Server Errors) -> Estos códigos indican que el servidor falló al procesar una solicitud válida, aunque el cliente no tiene la culpa.

---

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[4.1: en JavaScript es un objeto especial que representa el resultado eventual (futuro) de una operación asíncrona.]**
pending: La promesa aún está en curso
fulfilled: La operación terminó correctamente
rejected: La operación falló
[4.2: ocurre cuando encadenas muchos callbacks anidados, haciendo que el código sea difícil de leer, mantener y depurar.
.then()	Procesar el resultado exitoso
.catch() Manejar errores
.finally() Ejecutar código independientemente] 

---

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[5.1: async: es una palabra clave que se coloca antes de una función para convertirla en una función asíncrona. Esto significa que esa función siempre devuelve una promesa, incluso si dentro no hay código explícito que retorne una promesa.
await: solo puede usarse dentro de funciones async.
Pausa la ejecución de la función hasta que una promesa se resuelva o rechace
Cuando usas .then() y .catch(), aunque mejoran respecto a callbacks anidados, el código sigue siendo un poco más difícil de leer y mantener cuando hay muchas operaciones secuenciales o dependientes. ]**
[5.2: Es un término que usamos en programación para describir una forma más sencilla y cómoda de escribir código que en realidad hace lo mismo.]
[5.3: 
const promesa = new Promise((resolve, reject) => {
  setTimeout(() => {
    const exito = Math.random() > 0.5;
    if (exito) {
      resolve("Éxito");
    } else {
      reject("Fallo");
    }
  }, 1000);
});

promesa
  .then(resultado => {
    console.log("Cumplida:", resultado);
  })
  .catch(error => {
    console.error("Rechazada:", error);
  });
]