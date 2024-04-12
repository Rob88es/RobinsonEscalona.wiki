# Checkpoint 7

## ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?
JavaScript es un lenguaje de programación único y versátil que se destaca por varias características como se ejecuta en el navegador web o en un entorno de ejecución como Node.js, sin necesidad de compilación previa. Aparte que funciona en prácticamente cualquier navegador web y en diversos entornos, incluyendo servidores, dispositivos móviles y aplicaciones de escritorio.

### Diferencias:

- **Uso principal:**

  - **JavaScript:** Principalmente para desarrollo web del lado del cliente y del servidor.

  - **Otros lenguajes:** Amplia gama de aplicaciones, desde desarrollo web (PHP, Ruby) hasta sistemas operativos (C), bases de datos (SQL) e inteligencia artificial (Python).

- **Entorno de ejecución:**

  - **JavaScript:** Se ejecuta principalmente en navegadores web o en entornos como Node.js.

  - **Otros lenguajes:** Algunos se compilan a código como máquina virtual (C++, Java), y otros se interpretan en tiempo real (Python, Ruby).

- **Paradigma de programación:**

  - **JavaScript:** Principalmente orientado a objetos, pero también permite programación funcional y procedimental.

  - **Otros lenguajes:** Varían en paradigma, desde la programación orientada a objetos pura (como Java).

- **Tipado:**

  - **JavaScript:** Tipado dinámico, las variables no tienen un tipo de dato predefinido.

  - **Otros lenguajes:** Tipado estático (C++, Java) o dinámico (Python, Ruby).

- **Integración con tecnologías web:**

  - **JavaScript:** Se integra perfectamente con HTML y CSS para manipular el contenido y la apariencia de las páginas web.

  -  **Otros lenguajes:** Requiere interfaces o bibliotecas adicionales para interactuar con HTML y CSS.

- **Uso principal:**

En resumen JavaScript es un lenguaje de programación esencial para cualquier desarrollador web moderno. Su versatilidad, facilidad de aprendizaje, amplia comunidad y constante evolución lo convierten en una herramienta poderosa para crear experiencias web interactivas, aplicaciones web complejas y una amplia gama de soluciones innovadoras.

## ¿Cuáles son algunos tipos de datos JS?

Existen seis tipos de datos primitivos, es decir, que no son un objeto. Hay que tener cuidado con este concepto porque JavaScript en muchas situaciones convierte automáticamente los datos primitivos en objetos equivalentes a excepción de **null** y **undefined.**

  - **Undefined:** representa una variable que no ha sido declarada o a la cual no se le ha asignado un valor.
```js
let variable;

console.log(variable); // Imprime: undefined
```
  - **Boolean:** representa un valor lógico y puede tener dos valores, ya sean true o false. 
```js
let esVerdadero = true;
let esFalso = false;

console.log(esVerdadero); // Imprime: true
console.log(esFalso); // Imprime: false
```
  - **Number:** permite representar y manipular valores numéricos como «37» o «-9.25».
```js
let numeroEntero = 10;
let numeroDecimal = 3.14159;

console.log(numeroEntero); // Imprime: 10
console.log(numeroDecimal); // Imprime: 3.14159
```
  - **String:** representa datos textuales (cadenas de caracteres).
```js
let texto = "Hola mundo";

console.log(texto); // Imprime: Hola mundo
```
  - **BigInt:** representa valores numéricos que son demasiado grandes para ser representados por el tipo de dato number.
```js
const valorGrande = 9007199254740991n; // BigInt literal
const otroValorGrande = BigInt(12345678901234567890n); // Convertir a BigInt

console.log(valorGrande); // Imprime: 9007199254740991n
console.log(otroValorGrande); // Imprime: 12345678901234567890n
```
  - **Symbol:** os símbolos (Symbol) son un tipo de dato especial que representa valores únicos e inmutables. A diferencia de los tipos primitivos como strings o numbers, los símbolos no tienen un valor intrínseco y su uso principal es como identificadores privados o claves de objetos.
```js
const simboloPrivado = Symbol("miPropiedadPrivada");

console.log(typeof simboloPrivado); // Imprime: symbol
console.log(simboloPrivado.description); // Imprime: miPropiedadPrivada
```

### Los otros tipos de datos de JavaScript

  - **Null:** representa la ausencia intencional de cualquier valor, un valor nulo o «vacío».
```js
let variableNula = null;

console.log(variableNula); // Imprime: null
```
  - **Object:** representa una colección de datos definidos y entidades más complejas.
```js
const persona = {
  nombre: "Robinson Escalona",
  edad: 35,
  profesion: "Desarrollador web"
};

console.log(persona); // Imprime: { nombre: "Robinson Escalona", edad: 35, profesion: "Desarrollador web" }
console.log(persona.nombre); // Imprime: Robinson Escalona
```
  - **Function:** es una forma abreviada para funciones, aunque cada constructor de funciones se deriva del constructor Object. Son objetos con la capacidad de ser ejecutables.
```js
function saludar() {
  console.log("¡Hola!");
}

saludar(); // Imprime: ¡Hola!
```

## ¿Cuáles son las tres funciones de String en JS?
### 1. Almacenamiento y representación de texto:

Las cadenas de texto son utilizadas para almacenar y representar información textual en JavaScript. Cada cadena es una secuencia de caracteres que pueden ser letras, números, símbolos o espacios en blanco. Esta capacidad de almacenar texto es esencial para crear mensajes, interfaces de usuario, procesar datos y generar contenido dinámico.
```js
const saludo = "Hola, ¿cómo estás?";
```

### 2. Manipulación de texto:

JavaScript ofrece una amplia gama de métodos y propiedades para manipular cadenas de texto. Estas operaciones permiten realizar tareas como:

- **Obtener la longitud de una cadena:** `cadena.length`

- **Acceder a caracteres individuales:** `cadena[indice]`

- **Extraer subcadenas:** `cadena.slice(inicio, fin)`

- **Convertir a minúsculas o mayúsculas:** `cadena.toLowerCase(), cadena.toUpperCase()`

- **Buscar texto dentro de una cadena:** `cadena.indexOf(texto)`

- **Reemplazar texto en una cadena:** `cadena.replace(textoViejo, textoNuevo)`

- **Unir cadenas:** `cadena1 + cadena2`
```js
const cadena = "Esta es una cadena de texto.";

console.log(cadena.length); // Imprime: 24
console.log(cadena[5]); // Imprime: a
console.log(cadena.slice(10, 17)); // Imprime: cadena
console.log(cadena.toLowerCase()); // Imprime: esta es una cadena de texto.
console.log(cadena.indexOf("cadena")); // Imprime: 10
console.log(cadena.replace("cadena", "frase")); // Imprime: Esta es una frase de texto.
console.log("Hola" + " " + "mundo"); // Imprime: Hola mundo
```

### 3. Comparación de cadenas:

Las cadenas de texto se pueden comparar para determinar si son iguales, si una es más corta o más larga que la otra, o si una contiene a la otra. Estas comparaciones son esenciales para ordenar datos, filtrar información y validar entradas de usuario.
```js
const cadena1 = "Hola";
const cadena2 = "mundo";
const cadena3 = "Hola";

console.log(cadena1 === cadena2); // Imprime: false
console.log(cadena1.length < cadena2.length); // Imprime: true
console.log(cadena1.indexOf(cadena3) !== -1); // Imprime: true
```

## ¿Qué es una condicional?

Las condicionales, también conocidas como estructuras de control de flujo condicionales, son elementos fundamentales en la programación que permiten tomar decisiones dentro de un programa en base a la evaluación de una condición. En JavaScript, las condicionales te permiten ejecutar diferentes bloques de código dependiendo de si una condición es verdadera `true` o falsa `false`.

Imagina que estás escribiendo un programa para una máquina expendedora. La máquina necesita decidir si debe dispensar el producto solicitado por el usuario en función de si tiene suficiente dinero y si el producto está disponible.

### ¿Cómo funcionan las condicionales?

**Planteas la condición:** En este caso, la condición podría ser: ``elUsuarioTieneSuficienteDinero && elProductoEstaDisponible.``

**Evalúas la condición:** La máquina verifica si ambas condiciones son verdaderas. Si ambas son ciertas, significa que el usuario tiene suficiente dinero y el producto está disponible, por lo que la máquina procede a dispensarlo.

**Ejecutas el código correspondiente:** En base al resultado de la evaluación, se ejecuta el código correspondiente. Si la condición es verdadera, se ejecuta el código para dispensar el producto. Si la condición es falsa, se ejecuta un código alternativo, por ejemplo, mostrando un mensaje al usuario indicando que no hay suficiente dinero o que el producto no está disponible.

### Condicional if y condicional else:

Es la estructura básica para tomar decisiones. Se utiliza para evaluar una única condición y ejecutar un bloque de código si es verdadera, o un bloque alternativo si es falsa.
```js
if (expresión de condición) {
  // Bloque de código si la condición es verdadera
} else {
  // Bloque de código si la condición es falsa
}

```
**Ejemplo:**
```js
const edad = 18;

if (edad >= 18) {
  console.log("Eres mayor de edad.");
} else {
  console.log("Eres menor de edad.");
}
```

Condicional if...else:

Permite evaluar múltiples condiciones en cadena. Si la primera condición es falsa, se evalúa la siguiente, y así sucesivamente. Si una condición se evalúa como verdadera, se ejecuta el bloque de código correspondiente y se termina la evaluación.

```js
if (expresión de condición1) {
  // Bloque de código si la condición1 es verdadera
} else if (expresión de condición2) {
  // Bloque de código si la condición2 es verdadera
} else if (expresión de condición3) {
  // Bloque de código si la condición3 es verdadera
} else {
  // Bloque de código si ninguna condición es verdadera
}

```
**Ejemplo:**
```js
const calificacion = 85;

if (calificacion >= 90) {
  console.log("Excelente!");
} else if (calificacion >= 80) {
  console.log("Muy bien!");
} else if (calificacion >= 70) {
  console.log("Bien!");
} else {
  console.log("Debes estudiar más.");
}
```
## ¿Qué es un operador ternario?

El operador ternario de JavaScript (y en otros lenguajes de programación) es una forma abreviada de la sentencia if else para tomar una decisión. Usarla nos ayuda a crear código más limpio y fácil de entender y además nos ayuda a escribir código más rápido porque hay menos caracteres que escribir.

Para entenderlo mejor, veamos primero la versión larga de una condición, con un ejemplo en el que vamos a mostrar un mensaje en pantalla diciendo si alguien aprueba o falla un examen basándonos en un puntaje:

```js
let puntaje = 5;
if (puntaje >= 6) {
   alert('Aprobaste');
}
else {
   alert('Fallaste');
}
```

```js
let puntaje = 5;
alert ( puntaje >= 6 ? 'Pasaste' : 'Fallaste' );
```
El resultado es el mismo pero el código se ve más sencillo y limpio.

![Imagen](https://www.codigonaranja.com/wp-content/uploads/2018/06/if-ternario-js.jpg)

Se llama ternario porque consta de 3 partes, la primera es la condición, la segunda es el valor que regresa o ejecuta si la condición es verdadera y el tercero es el valor que retorna si la condición es falsa (esta última parte es opcional).

Ambos valores para falso y verdadero se separan entre ellos con el signo : mientras en el signo ? se usa para separar la condición de los posibles valores falso y verdadero.

** Ejemplo práctico:**

Ahora suponemos que en una variable tienes el código de género (sexo) de una persona, y deseas transformar el código a una descripción que las personas puedan leer de forma natural. Puedes usar un código como este:

```js
let genero; 
// Convertir f a femenino y m a masculino 
genero = 'm'; 
alert( (genero=='m')?'Masculino':'Femenino' )
```
En este caso la salida será: Masculino

### Desventaja 

El objetivo de este operador es mantener el código corto, más fácil de leer y más fácil de escribir, pero si esto se convierte en un código demasiado grande y confuso, entonces considera utilizar la forma larga del if-else.

Por ejemplo, este código funciona y es muy corto, pero también es muy difícil de leer.

```js
int a = b > 10 ? c < 20 ? 50 : 80 : e == 2 ? 4 : 8;
```

## ¿Cuál es la diferencia entre una declaración de función y una expresión de función?


## ¿Qué es la palabra clave "this" en JS?

## Cree una función JS que acepta 4 argumentos. Suma los dos primeros argumentos, luego los dos segundos y multiplícalos. Si el número creado es mayor que 50, la consola registra "¡El número es mayor que 50!". Si es más pequeño, la consola registra "¡El número es menor que 50!"
```js
const numeros = (a, b, c, d) => {
  const sumaNumeros = (a + b) * (c + d);

  if (sumaNumeros > 50) {
    console.log("¡El número es mayor que 50!");
  } else {
    console.log("¡El número es menor que 50!");
  }
};
```
```js

```




