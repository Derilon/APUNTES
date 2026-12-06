## 1. Compilación, Estructura del Programa y Gestión de Errores

### Clasificación de Errores de Programación
* **Errores de compilación (sintácticos/estáticos)**:
  * Ocurren durante la fase de traducción del código fuente a código objeto.
  * Causa: Violación de las reglas gramaticales del lenguaje (e.g., omisión de `;`, cadenas de texto sin cerrar con `"`, delimitadores incompletos).
  * Instrucción: Corregir todos los errores señalados por el compilador antes de intentar la fase de enlazado.
* **Errores de ejecución (dinámicos/runtime)**:
  * Ocurren durante la ejecución del programa compilado.
  * Causa: Operaciones no válidas en tiempo de ejecución (e.g., división por cero, acceso a posiciones fuera de los límites de un array, apertura fallida de archivos).
  * Instrucción: Validar las condiciones de entrada y el estado de las variables antes de ejecutar operaciones críticas.
* **Errores lógicos**:
  * Ocurren cuando el programa se ejecuta sin fallos térmicos pero produce resultados incorrectos.
  * Causa: Mal diseño del algoritmo o implementación errónea de la lógica del problema.
  * Instrucción: Realizar trazas manuales o pruebas unitarias comparando las salidas esperadas contra las obtenidas.

### Buenas Prácticas de Estilo y Legibilidad
* **Indentación de bloques**: Aplicar sangría consistente (3 o 4 espacios) para cada subbloque delimitado por llaves `{}`.
* **Espaciado sintáctico**:
  * Insertar espacios en blanco antes y después de cada operador binario (`a + b`, `x = y`).
  * Separar las instrucciones complejas en varias líneas para evitar líneas con excesiva densidad horizontal.
* **Estructura de llaves**: Colocar la llave de apertura `{` en la misma línea de la instrucción de control o en la línea siguiente de forma uniforme en todo el proyecto.

---

## 2. Tipos de Datos, Modificadores y Conversiones (Casting)

### Tipos de Datos Fundamentales
* **`int`**: Números enteros. Rango determinado por la arquitectura del sistema (típicamente 32 bits).
* **`float`**: Números reales en precisión simple (aproximadamente 7 dígitos significativos).
* **`double`**: Números reales en doble precisión (aproximadamente 15 dígitos significativos). Mayor rango y precisión que `float`.
* **`long double`**: Números reales en precisión extendida.
* **`char`**: Caracteres individuales almacenados mediante su código ASCII / numérico (1 byte).
* **`bool`**: Valores lógicos booleans (`true` / `false`, internamente 1 / 0).
* **`void`**: Tipo nulo o ausencia de tipo (utilizado para funciones sin retorno o punteros genéricos).

### Modificadores de Tipo
* **`short` / `long` / `long long`**: Alteran la capacidad de almacenamiento de los tipos enteros.
* **`signed` / `unsigned`**:
  * `signed`: Permite representar valores positivos y negativos (opción por defecto).
  * `unsigned`: Utiliza la totalidad de los bits para representar valores exclusivamente no negativos ($[0, 2^n - 1]$).

### Conversiones de Tipo (Promoción y Cast)
* **Conversión implícita (automática)**:
  * **Promoción segura**: Cuando operan dos tipos distintos, el tipo de menor rango se promociona automáticamente al tipo de mayor rango (`short int` $\to$ `int` $\to$ `long long int` $\to$ `float` $\to$ `double` $\to$ `long double`).
  * **Conversión no segura (truncamiento)**: Asignación de un tipo de mayor precisión/rango a uno de menor precisión (e.g., de `double` a `int` pierde la parte decimal; de `int` a `char` puede causar desbordamiento).
* **Conversión explícita (Casting)**:
  * **Sintaxis C++ recomendada**: `static_cast<tipo_destino>(expresion)`.
  * **Sintaxis funcional/estilo C**: `tipo(expresion)` o `(tipo)expresion`.
  * **Instrucción de uso**: Emplear siempre `static_cast` para forzar conversiones explícitas de forma segura y rastreable en tiempo de compilación.

---

## 3. Expresiones, Operadores y Precedencia

### Clasificación de Operadores
* **Aritméticos**: `+` (suma), `-` (resta / cambio de signo), `*` (multiplicación), `/` (división real o entera según operandos), `%` (módulo / resto entero).
* **Relacionales**: `==` (igualdad), `!=` (desigualdad), `<` (menor), `<=` (menor o igual), `>` (mayor), `>=` (mayor o igual).
* **Lógicos**: `!` (NOT unario), `&&` (AND binario), `||` (OR binario).
* **Incremento / Decremento**:
  * **Prefijo (`++x`, `--x`)**: Incrementa/decrementa la variable antes de evaluar la expresión.
  * **Posfijo (`x++`, `x--`)**: Evalúa la expresión con el valor actual de la variable e incrementa/decrementa posteriormente.

### Reglas de Precedencia y Asociatividad
1. **Prioridad 1 (Máxima, asociatividad izquierda a derecha)**: Operador de acceso `::`, llamadas a función `()`, subíndices `[]`, acceso a miembros `.`.
2. **Prioridad 2 (Unarios, asociatividad derecha a izquierda)**: `++` (posfijo/prefijo), `--` (posfijo/prefijo), `!` (NOT), `-` (unario), `static_cast`, `sizeof`.
3. **Prioridad 3 (Multiplicativos, asociatividad izquierda a derecha)**: `*`, `/`, `%`.
4. **Prioridad 4 (Aditivos, asociatividad izquierda a derecha)**: `+`, `-`.
5. **Prioridad 5 (Relacionales, asociatividad izquierda a derecha)**: `<`, `<=`, `>`, `>=`.
6. **Prioridad 6 (Igualdad, asociatividad izquierda a derecha)**: `==`, `!=`.
7. **Prioridad 7 (AND Lógico, asociatividad izquierda a derecha)**: `&&`.
8. **Prioridad 8 (OR Lógico, asociatividad izquierda a derecha)**: `||`.
9. **Prioridad 9 (Asignación, asociatividad derecha a izquierda)**: `=`, `+=`, `-=`, `*=`, `/=`, `%=`.

---

## 4. Identificadores, Variables y Constantes

### Reglas de Nombrado de Identificadores
* **Sintaxis obligatoria**: Debe comenzar obligatoriamente por una letra (`a-z`, `A-Z`) o un guion bajo `_`.
* **Símbolos prohibidos**: No incluir espacios, caracteres especiales, signos de puntuación, ni caracteres fuera del conjunto ASCII básico (evitar `ñ`, `Ç`, vocales acentuadas).
* **Sensibilidad a mayúsculas**: El lenguaje distingue strictly entre mayúsculas y minúsculas (*case-sensitive*).
* **Palabras reservadas**: No emplear keywords del lenguaje (e.g., `asm`, `auto`, `bool`, `break`, `case`, `catch`, `char`, `class`, `const`, `continue`, `default`, `do`, `double`, `else`, `enum`, `explicit`, `extern`, `false`, `float`, `for`, `if`, `inline`, `int`, `long`, `namespace`, `new`, `operator`, `private`, `protected`, `public`, `return`, `short`, `signed`, `sizeof`, `static`, `struct`, `switch`, `template`, `this`, `throw`, `true`, `try`, `typedef`, `unsigned`, `using`, `virtual`, `void`, `while`).

### Reglas de Declaración y Ámbito
* **Declaración previa**: Toda variable debe ser declarada especificando su tipo antes de ser utilizada.
* **Declaración múltiple**: Variables del mismo tipo pueden declararse en la misma instrucción separadas por comas.
* **Ámbito local (Scope)**: Las variables declaradas dentro de un bloque `{}` son locales a dicho bloque y destruidas al finalizar el mismo.
* **Inicialización**: Tarea imperativa antes de la primera lectura de la variable para evitar comportamiento indeterminado por basura en memoria.

### Modificador de Acceso `const`
* **Definición**: Declara un identificador como constante inmodificable tras su inicialización.
* **Regla estricta**: Debe inicializarse en el mismo momento de su declaración. No puede figurar a la izquierda de un operador de asignación `=`.

---

## 5. Entrada y Salida en Consola (`iostream`, `iomanip`)

### Flujos Estándar
* **`std::cin`**: Flujo de entrada estándar (teclado).
* **`std::cout`**: Flujo de salida estándar (pantalla).
* **`std::cerr`**: Flujo de salida estándar no amortiguado para errores.
* **`std::clog`**: Flujo de salida estándar amortiguado para registros de auditoría.

### Manipuladores de Formato (`<iostream>` y `<iomanip>`)
* **`std::endl`**: Inserta un salto de línea e invalida/vuelca (*flush*) el buffer de salida.
* **`std::boolalpha` / `std::noboolalpha`**: Muestra valores booleanos como texto (`true`/`false`) o enteros (`1`/`0`).
* **`std::fixed`**: Muestra números reales en formato de punto fijo.
* **`std::scientific`**: Muestra números reales en notación científica.
* **`std::showpoint`**: Fuerza la impresión de la coma/punto decimal y ceros a la derecha.
* **`std::setw(n)`**: Establece el ancho de campo de la **siguiente** operación de salida a $n$ caracteres. *(Atención: Afecta únicamente a la siguiente variable/dato impreso)*.
* **`std::setprecision(p)`**: Establece la precisión decimal a $p$ dígitos (total de dígitos, o decimales fijados si se combina con `fixed`). Afecta a todas las salidas posteriores.
* **`std::left` / `std::right`**: Alinea la salida a la izquierda o derecha dentro del ancho fijado por `setw()`.

### Gestión del Buffer de Entrada
* **Comportamiento del extractor `>>`**:
  * Salta automáticamente los caracteres de espacio en blanco iniciales (espacios, tabuladores, saltos de línea).
  * Detiene la lectura al encontrar el primer espacio en blanco posterior, dejándolo pendiente en el buffer.
* **Conflicto `>>` seguido de `getline()`**:
  * Si se lee un dato con `>>` y a continuación se invoca `getline()`, el carácter de salto de línea `\n` pendiente provocará que `getline()` lea una cadena vacía.
  * **Solución imperativa**: Ejecutar `cin.ignore()` o `cin.ignore(80, '\n')` inmediatamente antes de la llamada a `getline()` para descartar el salto de línea residual.
  * **Instrucción `cin.get()`**: Lee y remueve un único carácter individual del buffer (útil para consumir el `\n` pendiente o espacios fijados).

---

## 6. Selección Múltiple (`switch`) y Tipos Enumerados (`enum`)

### Estructura y Reglas del `switch`
* **Sintaxis**:
  ```cpp
  switch (expresion_selector) {
      case constante_1:
          // Instrucciones
          break;
      case constante_2:
          // Instrucciones
          break;
      default:
          // Instrucciones por defecto
  }
  ```
* **Requisitos del selector**: La `expresion_selector` debe evaluar obligatoriamente a un tipo discreto/ordinal (`int`, `char`, `bool`, `enum`). **Prohibido evaluar `float`, `double` o `std::string`**.
* **Valores de etiqueta (`case`)**: Deben ser expresiones constantes evaluables en tiempo de compilación del mismo tipo que el selector.
* **Mecanismo de *Fall-Through***:
  * Si se omite la sentencia `break;` al final de un bloque `case`, la ejecución continúa ininterrumpidamente hacia las instrucciones del siguiente `case`.
  * **Uso técnico**: Agrupar múltiples casos que comparten el mismo código operativo (e.g., `case 'a': case 'A': ... break;`).
* **Cláusula `default`**: Opcional. Se ejecuta cuando el valor del selector no coincide con ninguna etiqueta `case`.

### Tipos Enumerados (`enum` y `enum class`)
* **Sintaxis de definición**:
  ```cpp
  enum tDiaSemana { lunes, martes, miercoles, jueves, viernes, sabado, domingo };
  ```
* **Semántica interna**:
  * Asigna internamente valores enteros consecutivos empezando desde `0` (`lunes = 0`, `martes = 1`, etc.), salvo asignación explícita.
  * Admite operadores relacionales basados en su posición ordinal en la definición (`lunes < martes`).
* **Buenas prácticas**:
  * Emplear prefijos descriptivos en el nombre del tipo (e.g., `tDiaSemana`, `tMes`).
  * Utilizar la instrucción `switch` para la gestión de valores enumerados en lugar de secuencias dilatadas de `if-else`.

---

## 7. Estructuras de Repetición y Control de Flujo

### Tipos de Bucles y Criterios de Selección
* **`for` (Bucle por contador / iteraciones conocidas)**:
  * Sintaxis: `for (inicializacion; condicion; incremento) { ... }`
  * Uso: Recomendado cuando se conoce a priori el número exacto de iteraciones a realizar.
* **`while` (Bucle pre-prueba / iteraciones indeterminadas)**:
  * Sintaxis: `while (condicion) { ... }`
  * Uso: Recomendado cuando el número de repeticiones depende de una condición evaluada antes de entrar al cuerpo (posible ejecución de 0 veces).
* **`do-while` (Bucle pos-prueba)**:
  * Sintaxis: `do { ... } while (condicion);`
  * Uso: Garantiza la ejecución del cuerpo del bucle **al menos una vez**. Recomendado para validación de entrada de datos.

### Sentencias de Control de Flujo Interno
- **`break`**: Interrumpe y finaliza inmediatamente la ejecución del bucle o `switch` adyacente, transfiriendo el control a la instrucción posterior.
- **`continue`**: Omite las instrucciones restantes de la iteración actual y salta directamente a la evaluación de la condición (o paso de incremento en `for`).
- NUNCA se deben emplear, salvo en el caso de un `switch`

---

## 8. Subprogramas, Funciones y Paso de Parámetros

### Estructura de Declaración y Definición
* **Prototipo (Declaración)**:
  * Especifica la firma de la función antes de su uso: `tipo_retorno nombre_funcion(lista_parametros);`.
  * Permite organizar el código de manera modular y resolver dependencias cruzadas.
* **Definición**:
  * Implementación del bloque de código funcional correspondiente al prototipo.

### Modos de Paso de Parámetros
* **Paso por Valor**:
  * Firma: `void funcion(int x)`
  * Mecanismo: Crea una copia local del argumento en el marco de pila de la función. Las modificaciones internas no afectan a la variable original.
* **Paso por Referencia (`&`)**:
  * Firma: `void funcion(int &x)`
  * Mecanismo: Transmite la dirección/identidad de la variable original. Permite modificar el argumento pasado en la llamada o devolver múltiples valores.
* **Paso por Referencia Constante (`const &`)**:
  * Firma: `void funcion(const std::string &cad)`
  * Mecanismo: Pasa la referencia en memoria evitando el coste computacional de copiar estructuras de datos voluminosas, mientras que el modificador `const` impide cualquier alteración del dato original.
  * **Regla de oro**: Utilizar referencias constantes para la transmisión de estructuras (`struct`), cadenas (`std::string`) y contenedores cuando no deban ser modificados.

### Reglas Especiales y Características Avanzadas
* **Paso de Arrays a Funciones**:
  * Los arrays se pasan **implícitamente por referencia** (se transmite el puntero a la primera posición). No se utiliza el operador `&` en la declaración del parámetro.
  * Si no debe modificarse el contenido del array, declararlo con el modificador `const`: `void funcion(const int array[], int tam)`.
* **Parámetros por Defecto**:
  * Permiten omitir argumentos en la llamada a la función.
  * **Regla estricta**: Deben definirse de derecha a izquierda en la lista de parámetros de la declaración/prototipo.
* **Sobrecarga de Funciones**:
  * Definición de múltiples funciones con el mismo nombre pero distintas firmas (diferente cantidad o tipo de parámetros). El compilador resuelve la llamada según los argumentos suministrados.
* **Funciones `inline`**:
  * Sugiere al compilador sustituir la llamada a la función por el cuerpo de la misma para eliminar la sobrecarga (*overhead*) del marco de llamada en la pila.

---

## 9. Arrays y Tratamiento de Secuencias

### Arrays Unidimensionales y Bidimensionales (Matrices)
* **Sintaxis de declaración**:
  * Unidimensional: `tipo_dato nombre_array[TAM_MAX];`
  * Bidimensional: `tipo_dato matriz[FILAS][COLUMNAS];`
* **Acceso a elementos**: Mediante índice con base `0` (`array[0]` hasta `array[TAM_MAX - 1]`).
* **Ausencia de control de límites**: El operador `[]` no verifica si el índice está dentro del rango válido. El acceso fuera de límites provoca corrupción de memoria o errores de ejecución.

### Algoritmos Estándar sobre Secuencias
* **Secuencia explícita**: Datos procedentes de un dispositivo externo o flujo (e.g., teclado, archivo de texto).
* **Secuencia calculada**: Datos generados mediante una fórmula o relación de recurrencia.
* **Tratamiento de secuencias**:
  * **Recorrido**: Procesamiento sistemático de todos los elementos desde el inicio hasta el final.
  * **Búsqueda**: Iteración que se interrumpe inmediatamente al encontrar el elemento buscado o alcanzar el fin de la secuencia.
  * **Condición de Búsqueda**: Si no se conoce a priori el número de elementos, **no** utilizar bucles `for`; emplear bucles `while` o `do-while` controlados por banderas booleanas o centinelas.

---

## 10. Biblioteca Estándar de Cadenas (`std::string`)

### Funciones y Métodos Principales (`<string>`)
* **`length()` / `size()`**: Devuelve el número de caracteres actuales de la cadena.
* **`empty()`**: Devuelve `true` si la cadena tiene longitud `0`.
* **`operator[]` vs `at(i)`**:
  * `cadena[i]`: Acceso rápido sin comprobación de rango.
  * `cadena.at(i)`: Acceso seguro que lanza una excepción si el índice $i$ está fuera de rango.
* **`substr(pos, count)`**: Extrae y devuelve una subcadena que comienza en `pos` y contiene `count` caracteres.
* **`find(subcadena)`**: Devuelve la posición de la primera ocurrencia de `subcadena`. Si no la encuentra, devuelve la constante `std::string::npos`.
* **`insert(pos, str)`**: Inserta la cadena `str` a partir de la posición `pos`.
* **`erase(pos, count)`**: Elimina `count` caracteres comenzando en la posición `pos`.
* **`c_str()`**: Devuelve un puntero constante a un array de caracteres terminado en nulo (compatibilidad con C-strings).

### Conversiones Numéricas y Cadenas
* **Número a `string`**: `std::to_string(valor)`
* **`string` a Número**:
  * `std::stoi(str)` $\to$ `int`
  * `std::stoll(str)` $\to$ `long long`
  * `std::stof(str)` $\to$ `float`
  * `std::stod(str)` $\to$ `double`

---

## 11. Entrada y Salida con Archivos de Texto (`fstream`)

### Tipos de Flujo de Archivos (`<fstream>`)
* **`std::ifstream`**: Flujo especializado para lectura de archivos de entrada.
* **`std::ofstream`**: Flujo especializado para escritura de archivos de salida.
* **`std::fstream`**: Flujo bidireccional de entrada y salida.

### Protocolo de Operación con Archivos
1. **Declaración del flujo**: `std::ifstream archivo;`
2. **Apertura del archivo**: `archivo.open("nombre_archivo.txt");`
3. **Verificación imperativa de apertura**:
   ```cpp
   if (archivo.is_open()) {
       // Operaciones de lectura/escritura
   } else {
       // Gestión del error de apertura
   }
   ```
4. **Verificación de estado**:
   * `archivo.fail()`: Devuelve `true` si ha ocurrido un error de formato o lectura.
   * `archivo.eof()`: Devuelve `true` si se ha alcanzado el fin del archivo.
5. **Cierre obligatorio**: `archivo.close();`

### Lectura Intercalada de Archivos
* **Regla estricta de mezcla `>>` y `getline()`**:
  * Tras leer campos numéricos o formateados con el operador `>>`, el salto de línea final permanece en el buffer del archivo.
  * **Solución**: Invocar `archivo.get()` o `archivo.ignore()` antes de llamar a `getline(archivo, cadena)`.
* **Estructura de bucle de lectura hasta fin de archivo**:
  ```cpp
  while (getline(archivo, registro)) {
      // Procesar registro
  }
  ```

---

## 12. Estructuras (`struct`), Listas y Abstracción Procedimental

### Definición y Acceso a Miembros de `struct`
* **Sintaxis de definición**:
  ```cpp
  struct tPersona {
      std::string nombre;
      int edad = 0; // Valor por defecto en C++11
      double nota;
  };
  ```
* **Acceso a miembros**: Mediante el operador punto `.`: `persona.edad = 20;`.
* **Transmisión en funciones**:
  * Por valor: Para estructuras pequeñas cuando no se deban modificar.
  * Por referencia constante (`const tPersona &`): Obligatorio para estructuras complejas/grandes para evitar el coste de copia en memoria.

### Orden de Declaración (Dependencias Ascendentes)
* **Regla del compilador C++**: Los datos y estructuras deben declararse de abajo hacia arriba en función de sus dependencias de tipo. Para usar un `struct A` como miembro de un `struct B`, el `struct A` debe estar declarado con anterioridad en el archivo.

### Patrón de Estructura de Lista Contigua
* **Definición**: Combinación de un array estático de capacidad máxima fija y un entero que actúa como contador de posiciones realmente ocupadas.
* **Sintaxis**:
  ```cpp
  const int MAX_ELEMENTOS = 100;

  struct tLista {
      tElemento elementos[MAX_ELEMENTOS];
      int contador = 0;
  };
  ```
* **Reglas de manipulación**:
  * **Inserción**: Verificar siempre que `contador < MAX_ELEMENTOS` antes de insertar. Asignar en `elementos[contador]` e incrementar `contador++`.
  * **Lectura desde archivo**: No leer directamente sobre la estructura compleja dentro del array; leer en una variable auxiliar estática de tipo elemento y asignarla al final del array.

### Sobrecarga de Operadores en Estructuras
* **Finalidad**: Permitir la comparación directa entre variables de tipos `struct` definidos por el usuario.
* **Sintaxis de firma**:
  * `bool operator==(const tTipo &a, const tTipo &b);`
  * `bool operator<(const tTipo &a, const tTipo &b);`
