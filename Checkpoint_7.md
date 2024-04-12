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

```js
int a = b > 10 ? c < 20 ? 50 : 80 : e == 2 ? 4 : 8;
```

Por ejemplo, este código funciona y es muy corto, pero también es muy difícil de leer.

## ¿Cuál es la diferencia entre una declaración de función y una expresión de función?

Para hacer una comparación y distinguir las diferencias primero tenemos que tener claros los conceptos de ambos.

Una **declaración de función** en JavaScript es un bloque de código reutilizable que define una tarea específica. Se utiliza para encapsular una serie de instrucciones que se pueden ejecutar repetidamente desde diferentes partes del programa. Las declaraciones de funciones se definen utilizando la palabra clave function seguida del nombre de la función, los parámetros entre paréntesis y el bloque de código entre llaves.

```js
function saludar(nombre) {
  console.log("¡Hola, " + nombre + "!");
}

saludar("Juan"); // Imprime "Hola, Juan!"
saludar("María"); // Imprime "Hola, María!"
```
Podemos destacar que las **Características de las declaraciones de función** son:

- **Alcance global:** Las declaraciones de funciones se definen en el ámbito global, lo que significa que son accesibles desde cualquier lugar del programa, incluso antes de su declaración.

- **Hoisting:** Las declaraciones de funciones sufren hoisting, lo que significa que se elevan al principio del ámbito donde se declaran. Esto permite que la función se llame incluso antes de su declaración en el código.

- **Retorno de valor:** Las funciones pueden retornar valores utilizando la palabra clave ``return``. El valor retornado puede ser cualquier tipo de dato en JavaScript.

**Beneficios:**

- **Reutilización de código:** Las declaraciones de funciones permiten reutilizar código similar en diferentes partes del programa, lo que hace que el código sea más organizado y eficiente.

- **Modularidad:** Las declaraciones de funciones encapsulan la lógica y el comportamiento en unidades independientes, lo que mejora la modularidad del código.

- **Lecturabilidad:** Las declaraciones de funciones hacen que el código sea más legible al agrupar las instrucciones relacionadas en bloques con nombres descriptivos.

### Expresión de función

Una expresión de función en JavaScript es una forma de definir una función sin utilizar la palabra clave function. Se almacena dentro de una variable o se asigna a una propiedad de un objeto. Las expresiones de funciones también se conocen como funciones anónimas, ya que no tienen un nombre explícito.

**Sintaxis:**

La sintaxis básica de una expresión de función es la siguiente:

```js
const nombreVariable = function (parámetros) {
  // Bloque de código de la función
};
```
- ``nombreVariable:`` Es el nombre de la variable que almacenará la función.
- ``parámetros:`` Es una lista opcional de parámetros separados por comas.
- ``bloque de código:`` Es el cuerpo de la función, donde se define la lógica que se ejecutará cuando se llame a la función.

**Ejemplo:**
```js
var saludar = function (nombre) {
  console.log("¡Hola " + nombre + "!");
};

saludar("Juan"); // Imprime "¡Hola Juan!"
```

En este ejemplo, la expresión de función ``saludar`` se almacena dentro de la variable ``saludar``. La función toma un parámetro llamado ``nombre`` y devuelve un mensaje de saludo personalizado.

### Características:

- **Ámbito:** Las expresiones de función tienen un ámbito local a la variable o propiedad donde se almacenan. Esto significa que solo son accesibles desde el bloque de código donde se definen.

- **Hoisting:** Las expresiones de función no sufren hoisting, es decir, no se elevan al principio del ámbito como las declaraciones de función. Solo son accesibles después de su declaración.

- **Nombres:** Las expresiones de función no tienen un nombre explícito por defecto. Sin embargo, se puede asignar un nombre a la variable o propiedad que la almacena.

- **Uso:** Las expresiones de función son útiles para crear funciones de forma concisa y dinámica, especialmente dentro de expresiones o bloques de código específicos.

Se puede resaltar que las expresiones de función tienen ciertas **Ventajas** porque permiten una mayor modularidad del código al encapsular funciones en variables o propiedades. Facilitan la creación de funciones dinámicamente en base a condiciones o entradas del usuario. Permiten definir funciones de forma breve y sin necesidad de la palabra clave function.

Pero también tienen las **Desventajas** de que su alcance local puede dificultar su uso en algunos casos que requieren acceso global a la función. Y al no sufrir hoisting, no se pueden utilizar antes de su declaración en el código.

## ¿Qué es la palabra clave "this" en JS?

**This** en JavaScript es una palabra clave muy utilizada dentro de funciones y clases, pues tiene un valor flexible. This significa esto en español y, como su nombre indica, hace referencia al objeto en cuestión. Es decir, si estamos creando cualquier función, la palabra clave this se usará para representar o llamar al objeto que dicha función está modificando.

**Ejemplo:**

```js
const ejemplo = {
color: azul,
func: function ( ) {
return this.color;
},
};

console.log (ejemplo.func());   // resultado esperado: azul
```
Esta variable tiene dos propiedades, function y color. Aquí, this hace referencia a la constante ejemplo, pues es el objeto al que pertenece en este contexto. Entonces, al hacer que la función nos devuelva la propiedad this.color, el programa entiende que lo que hará realmente es devolvernos la propiedad ejemplo.color.

## 
Ejemplos del uso de this en JavaScript:

### 1. En métodos de objeto:

El uso más común de this es dentro de los métodos de objeto. Cuando se llama a un método de objeto, la palabra clave this se refiere al objeto en el que se llama al método.

```js
const persona = {
  nombre: "Juan",
  saludar: function() {
    console.log(`¡Hola, mi nombre es ${this.nombre}!`);
  }
};

persona.saludar(); // Imprime "¡Hola, mi nombre es Juan!"

```
En este ejemplo, cuando se llama al método saludar en el objeto persona, this hace referencia al objeto persona en sí. Por lo tanto, this.nombre accede al valor de la propiedad nombre del objeto, que es "Juan".

### 2. En funciones constructoras:

Las funciones constructoras se utilizan para crear instancias de objetos. Dentro de una función constructora, this se refiere al nuevo objeto que se está creando.

```js
function Coche(marca, modelo) {
  this.marca = marca;
  this.modelo = modelo;
  this.mostrarInfo = function() {
    console.log(`Marca: ${this.marca}, Modelo: ${this.modelo}`);
  };
}

const auto = new Coche("Toyota", "Camry");
auto.mostrarInfo(); // Imprime "Marca: Toyota, Modelo: Camry"

```

En este ejemplo, this dentro de la función constructora Coche se refiere al nuevo objeto auto que se está creando. Por lo tanto, this.marca y this.modelo se utilizan para asignar valores a las propiedades del nuevo objeto.

### 3. En eventos:

Cuando se maneja un evento en JavaScript, this se refiere al elemento al que se adjunta el evento.

```js
const boton = document.getElementById("miBoton");

boton.addEventListener("click", function() {
  console.log(this.textContent); // Imprime el texto del botón
});
```
En este ejemplo, cuando se hace clic en el botón con el ID "miBoton", la función de controlador de eventos se llama con this refiriéndose al elemento del botón. Por lo tanto, this.textContent accede al texto del botón, que se imprime en la consola.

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




