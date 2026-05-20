# Cuaderno Programación I Pedro José Donoso Vélez


---

## Clase 1: Introducción a Programación II

La clase marcó el inicio de Programación II, enfocándose en el cambio de perspectiva necesario para migrar de la programación estructurada tradicional hacia el paradigma moderno de desarrollo.

### Conceptos Clave
* **Cambio de Paradigma:** Transición de la resolución secuencial de pasos aislados hacia el modelado adaptativo de entidades independientes.
* **Modelado de la Realidad:** El objetivo ahora es representar el entorno real a través de estructuras lógicas llamadas **objetos**.
* **Beneficios de la POO:** Modularidad avanzada, facilidad de mantenimiento preventivo/correctivo y escalabilidad estructural para proyectos de alta complejidad técnica.

---

## Clase 2: Terminal y Primeros Programas en Java

Estructuramos el entorno de trabajo inicial. Aprendimos a interactuar de forma directa con el sistema operativo mediante la consola de comandos para optimizar tareas rutinarias y creamos las primeras aplicaciones nativas en Java.

### Comandos Esenciales de la Terminal

| Comando | Descripción Técnica |
| :--- | :--- |
| `git --version` | Verifica y muestra la versión exacta del sistema de control de versiones Git. |
| `java --version` | Verifica y muestra la versión activa del entorno de ejecución de Java (JVM/JDK). |
| `pwd` | Retorna la ruta absoluta del directorio activo actual. |
| `ls` | Lista el contenido completo (archivos y carpetas) del directorio actual. |
| `cd [carpeta]` | Cambia el directorio de trabajo actual a la ruta especificada. |
| `mkdir [nombre]` | Crea un nuevo directorio o carpeta en la ruta activa. |
| `touch [archivo]` | Instancia un archivo completamente vacío con la extensión indicada. |
| `rm [archivo]` | Elimina un archivo de forma permanente del sistema de archivos. |
| `history` | Despliega el listado cronológico de comandos ejecutados en la sesión. |
| `clear` | Vacía el búfer visual de la pantalla de la terminal. |
| `code .` | Inicializa y abre el directorio activo directamente en el entorno de VS Code. |

### Primeros Programas de Prueba

**`HelloWorld.java`**
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hola Mundo!!");
    }
}
```

**`Mate.java`**
```java
public class Mate {
    public static void main(String[] args) {
        int a = 3;
        int b = 5;
        int sum = a + b;
        
        System.out.println("La suma de:" + a + " + " + b + " es =" + sum);
    }
}
```

---

## Clase 3: Gestión de Proyectos con GitHub

Nos adentramos en el control de versiones distribuidas. Aprendimos a registrar la trazabilidad histórica de nuestro código fuente de manera incremental y a sincronizar repositorios locales con servidores en la nube.

### Comandos de Git (Configuración y Flujo de Trabajo Diario)

| Comando | Frecuencia | Descripción Funcional |
| :--- | :---: | :--- |
| `git init` | Una sola vez | Inicializa un nuevo repositorio Git local en la carpeta activa. |
| `git clone [url]` | Una sola vez | Descarga un proyecto completo de la nube hacia la máquina local. |
| `git status` | Frecuente | Muestra el estado del árbol de trabajo (archivos modificados, agregados o sin rastrear). |
| `git add [archivo]` | Diario | Traslada un archivo específico al área de preparación (*Staging Area*). |
| `git add .` | Diario | Traslada TODOS los cambios del directorio de trabajo al área de preparación. |
| `git commit -Sm "msg"` | Diario | Registra un punto de guardado inmutable en el historial, firmado digitalmente y con mensaje. |
| `git log` | Consulta | Despliega el historial cronológico invertido de los commits realizados. |
| `git push` | Diario | Sube los commits locales confirmados a la rama correspondiente en GitHub. |
| `git pull` | Diario | Descarga y fusiona los últimos cambios del repositorio remoto al entorno local. |

---

## Clase 4: Markdown, Estructura de Proyectos y Ramas

### Sintaxis de Marcado Estándar (Markdown)
* `# Título 1` : Define encabezados principales de nivel superior.
* `## Título 2` : Estructura subtítulos secundarios.
* `**texto**` : Aplica énfasis de tipo **negrita**.
* `*texto*` : Aplica énfasis de tipo *cursiva*.
* `- elemento` : Genera listas de viñetas no ordenadas.

### Estructura de un Proyecto Profesional
* `assets/` : Directorio reservado para almacenar recursos estáticos independientes (imágenes, audios, archivos de datos).
* `src/` : (*Source*) Carpeta raíz que contiene exclusivamente el código fuente del programa (`.java`).
* `README.md` : Documentación técnica inicial del repositorio escrita en Markdown.
* `.gitignore` : Archivo de exclusión que instruye a Git qué rutas o archivos omitir (ej. `/bin/`).

### Control de Ramas en Git
| Comando | Descripción Operativa |
| :--- | :--- |
| `git remote add origin [URL]` | Vincula el repositorio local con la dirección del servidor remoto en GitHub. |
| `git branch` | Lista todas las ramas locales; resalta con un asterisco la rama activa actual. |
| `git branch [nombre]` | Instancia una nueva línea de tiempo paralela (rama) sin alterar el código estable. |
| `git checkout [nombre]` | Traslada el entorno de trabajo activo hacia la rama especificada. |
| `git merge [nombre]` | Fusiona de forma automática los cambios de la rama indicada dentro de la rama activa. |

---

## Clase 5: Entorno de Trabajo y Personalización de Terminal

Establecemos los estándares de la industria para estructurar un entorno limpio, productivo y consistente.

### Configuración Recomendada
* **Oh My Posh:** Motor de temas para la terminal que optimiza la visualización del estado de los repositorios Git en tiempo real.
* **Workspace:** Convención profesional de crear una carpeta raíz estandarizada llamada `workspace` para centralizar de manera uniforme todos los desarrollos.

```bash
# Práctica de Estructuración desde Consola
mkdir prjGithub       # Instancia la carpeta principal de trabajo
cd prjGithub          # Accede al directorio creado
mkdir [nombre_p]      # Crea subcarpetas para aislar proyectos específicos
touch [nombre_a]      # Inicializa archivos de código o documentación base
```

---

## Clase 6: Colaboración Profesional, Autenticación SSH y Fusión

Analizamos el flujo de trabajo colaborativo real utilizado en la industria del software. Se enfatizó la prohibición de realizar cambios directos sobre la rama de producción (`main`).

### Autenticación Segura mediante SSH
Protocolo de red cifrado que valida la identidad de la consola local con GitHub sin requerir contraseñas manuales de texto plano.
* **Llave Pública:** Actúa como un candado digital y se registra en los ajustes de la plataforma GitHub.
* **Llave Privada:** Actúa como la llave física; se almacena de forma estrictamente secreta en la PC de desarrollo.

### Ciclo del Desarrollador (Git Merge Workflow)
La forma correcta de integrar una nueva funcionalidad (*feature*) al proyecto principal se compone de:
```bash
git commit -m "mensaje"      # Registra los avances con commits atómicos en la rama feature
git checkout main            # 1. Se traslada a la rama receptora de producción
git merge [mi_rama_feature]  # 2. Absorbe los cambios de la rama de desarrollo
git push origin main         # 3. Publica la fusión consolidada en el servidor de GitHub
```

---

## Clase 7: Ecosistema Java, Git-Flow y Algoritmia

Se introdujo formalmente el funcionamiento interno de Java, las metodologías avanzadas de ramificación y las bases analíticas de la algoritmia.

### 1. El Proceso de Compilación de Java
* **Compilador (`javac`):** Herramienta que traduce el archivo de texto plano (`.java`) a un código intermedio binario de bajo nivel llamado **Bytecode** (`.class`).
* **JVM (Java Virtual Machine):** Entorno virtualizado encargado de interpretar y ejecutar el Bytecode en el sistema operativo local.

### 2. Distribuciones Estándar de Java
* **Java SE (Standard Edition):** Núcleo fundamental del lenguaje con las API elementales.
* **Java EE (Enterprise Edition):** Extensión orientada al desarrollo corporativo masivo y arquitecturas web.
* **Java ME (Micro Edition):** Versión modular ultra-reducida diseñada para hardware de recursos restrictivos.

### 3. Modelo Git-Flow (Tipos de Rama)
* **Feature:** Ramas temporales destinadas al aislamiento del código mientras se desarrolla una funcionalidad.
* **Release:** Preparación controlada de versiones estables previas a su distribución final.
* **HotFix:** Ramas de mantenimiento urgente aplicadas directamente sobre producción para parchar fallos críticos.

### 4. Estructura Básica de una Clase Java
```java
package team.ed.course;
import java.lang.*;

public class Person {
    private String name;
    
    public static void main (String args[]) {
        Person friend = new Person();
        friend.name = "Peter";
        System.out.println("Hola " + friend.name);
    }
}
```

---

## Clase 8: Objetos, Clases, Métodos y Flujogramas

Estudiamos la interacción de los componentes en la Programación Orientada a Objetos y aprendimos a trazar la lógica de forma visual mediante diagramas normalizados.

### 1. Conceptos Fundamentales de la POO
* **Clase:** Archivo de texto que define la estructura estructural (atributos) y funcional (métodos) de una entidad. Actúa como el molde base.
* **Objeto:** Instancia real e individualizada creada en la memoria RAM a partir de una clase mediante el operador `new`.
* **Método `void`:** Bloque de código que ejecuta un algoritmo o proceso específico pero **no devuelve** ningún valor matemático al finalizar.
* **Método con Retorno:** Bloque de código que, tras procesar los datos, devuelve obligatoriamente un tipo de dato definido mediante la sentencia clave `return`.

### 2. Códigos Desarrollados en la Sesión

**`AreaRectangulo.java`**
```java
import java.util.Scanner;

public class AreaRectangulo {
    public void calcularAreaRectangulo() {
        Scanner sc = new Scanner(System.in);
        double longitud = 0, ancho = 0, areaRectangulo = 0;

        System.out.println("Ingrese la longitud del rectángulo: ");
        longitud = sc.nextDouble();
        System.out.println("Ingrese la anchura del rectángulo: ");
        ancho = sc.nextDouble();    

        areaRectangulo = longitud * ancho;
        System.out.println("El área del rectángulo es: " + areaRectangulo + " metros cuadrados.");
    }  
}
```

**`App.java` (Clase Ejecutora)**
```java
public class App {
    public static void main(String[] args) {
        AreaRectangulo ar = new AreaRectangulo();
        ar.calcularAreaRectangulo();
    }
}
```

### 3. Bloques Normalizados en Diagramas de Flujo
* **Óvalo:** Delimita los puntos de `Inicio` y `Fin` del algoritmo.
* **Paralelogramo:** Operaciones de lectura de datos (`Entrada`) o impresión en pantalla (`Salida`).
* **Rectángulo:** Bloque de `Proceso` (asignaciones en memoria, fórmulas aritméticas).
* **Rombo:** Evaluación de una condición lógica (`Decisión / if`).

---

## Clase 9: Resolución de Problemas y Pensamiento Algorítmico

Nos enfocamos en el análisis lógico previo al código. Antes de utilizar el IDE, se debe diseñar la arquitectura de la solución abstracta resolviendo patrones repetitivos.

### 1. Metodología de Resolución Paso a Paso
* **Paso 1: El Problema:** Análisis descriptivo minucioso de las restricciones y salidas deseadas.
* **Paso 2: La Solución:**
    1. *Identificación de Patrones:* Aislar variables e identificar comportamientos cíclicos.
    2. *Modelado Matemático:* Aplicar lógica aritmética (contadores, acumuladores, operadores como el módulo `%`).
    3. *Diseño Algorítmico:* Estructuración secuencial e inequívoca de los pasos requeridos.
* **Paso 3: El Pseudocódigo:** Abstracción del algoritmo libre de restricciones sintácticas rígidas de lenguajes compilados.

### 2. Caso Práctico: Secuencia Alternante (`+ - + -`)
* **Patrón Detectado:** Las posiciones impares imprimen un símbolo positivo y las pares un símbolo negativo.
* **Abstracción Matemática:** El estado se determina evaluando el residuo de la iteración mediante `posicion % 2 == 0`.

---

## Clase 10: Paquetes, Arquitectura del Proyecto y Clases Ejecutoras

Reestructuramos la arquitectura de software de nuestras soluciones aplicando el principio de **Separación de Responsabilidades**, dividiendo el proyecto en capas bien delimitadas.

### 1. Segmentación Arquitectónica del Software
Para evitar la saturación de código en el método `main`, aislamos el sistema en tres capas lógicas bien delimitadas:
1. **Lógica Pura:** Clases dedicadas de forma exclusiva a cálculos matemáticos y procesamiento algorítmico (`serieCaracter`).
2. **Capa Controladora:** Clase intermedia encargada de gestionar el flujo e instanciación de objetos (`Controlador`).
3. **Punto de Entrada:** Clase mínima que contiene el punto de arranque de la aplicación (`App`).

### 2. Código Implementado en el Proyecto

**`serieCaracter.java`**
```java
package patmicReto;

public class serieCaracter {
    public void mostrarCaracterAlterno(int nTermino) {
        for(int i = 0; i < nTermino; i++) {        
            for(int j = 0; j < i; j++) { 
                if(i % 2 == 0) System.out.print("-");
                else           System.out.print("+");
            }
            System.out.println();
        }
    }
}
```

**`Controlador.java` y `App.java`**
```java
package patmicReto;

public class Controlador {
    public void showSerie() {
        serieCaracter serieCaracter = new serieCaracter();
        serieCaracter.mostrarCaracterAlterno(5); 
    }
}

// --- Punto de Entrada ---
public class App {
    public static void main(String[] args) {
        Controlador controlador = new Controlador();
        controlador.showSerie();
    }
}
```

---

## Clase 11: Convenciones de Nomenclatura, Visibilidad y Series Lógicas

Analizamos las reglas internacionales de *Clean Code* esenciales para escribir código legible y profesional en entornos de desarrollo real.

### 1. Convenciones Estrictas de Nomenclatura
* **Clases (PascalCase):** Deben ser obligatoriamente sustantivos y comenzar con letra mayúscula (`SerieNumerica`, `ProcesadorTexto`).
* **Variables y Atributos (camelCase):** Sustantivos descriptivos con inicial minúscula, aplicando mayúsculas en las palabras siguientes (`nroTermino`).
* **Métodos (camelCase / Verbos):** Deben iniciar con un verbo en infinitivo que represente de forma directa la acción a ejecutar (`calcularImpuestos`).

### 2. Modificadores de Visibilidad
* `public` `(+)` : Visibilidad universal. Cualquier clase en cualquier paquete tiene acceso de lectura/escritura.
* `private` `(-)` : Visibilidad restrictiva absoluta. El elemento es totalmente invisible fuera de las llaves de su propia clase.
* `protected` `(#)` : El acceso se limita a las clases que comparten el mismo paquete jerárquico y a clases hijas derivadas por mecanismos de herencia.

### 3. Código Desarrollado (Serie de Fibonacci)
```java
package patmicReto;

class serieNumerica {
    public void generarSerieFibonacci(int nroTermino) {
        int a = 0, b = 1, c;
        System.out.print(a + " " + b + " ");
        
        for(int i = 2; i < nroTermino; i++) {
            c = a + b;
            System.out.print(c + " ");
            a = b;
            b = c;
        }
        System.out.println("");
    }
}
```

---

## Clase 12: Tipos de Datos y Casting

Estudiamos la distribución física de la información en los bloques de memoria asignados por la JVM.

### 1. Gestión de Datos en Memoria
* **Tipos Primitivos:** Almacenan de forma directa los bits del valor explícito dentro del bloque asignado. Son nativos y de alta eficiencia en cómputo (`int`, `char`, `double`, `boolean`).
* **Tipos por Referencia (No Primitivos):** Almacenan un puntero lógico que guarda la dirección hexadecimal donde reside el objeto complejo (`String`, arreglos, instancias).

### 2. Mecanismos de Conversión (Casting)
* **Casteo Implícito (Ampliación):** Ocurre de forma automática y transparente cuando un tipo de dato menor se asigna a una variable de mayor capacidad de almacenamiento (Ej. de `int` a `double`).
* **Casteo Explícito (Estrechamiento):** Sintaxis manual requerida para forzar el almacenamiento de un tipo de dato de gran capacidad dentro de una variable menor, asumiendo el riesgo latente de truncamiento o pérdida de precisión decimal.

---

## Clase 13: Estructuras de Control y Animaciones de UI en Terminal

Aprendimos a diseñar barras de progreso interactivas manipulando la consola nativa mediante estructuras de control e hilos del sistema.

### 1. Componentes Visuales por Consola
Se utilizó el retorno de carro `\r` para sobreescribir la misma línea en la terminal y `Thread.sleep()` para generar el efecto visual de animación o carga.

**`ComponentesTerminal.java`**
```java
package patmicReto;

public class ComponentesTerminal {

    public void showSpiner(int avance) {
        String spiner = "\\|/-";
        for (int i = 0; i < avance; i++) {
            // El uso de \r borra la línea actual y regresa el cursor al inicio de la misma
            System.out.print("\r" + spiner.charAt(i % spiner.length()) + " " + (i + 1) + "%");
            try { Thread.sleep(200); } catch (Exception e) {}
        }
    }

    public void showLoading(int avance) {
        int total = 20; 
        for (int i = 0; i < avance; i++) {
            int porcentaje = (i + 1) * 100 / avance;
            int caracteresCompletos = porcentaje * total / 100;
            String barra = "[" + "=".repeat(caracteresCompletos) + " ".repeat(total - caracteresCompletos) + "]";
            System.out.print("\r" + barra + " " + porcentaje + " %");
            try { Thread.sleep(100); } catch (Exception e) {}
        }
        System.out.println();
    }
}
```

---

## Clase 14: Cadenas de Caracteres, Validaciones y Recursión

Trabajamos con métodos avanzados de la clase `String`, técnicas de ruptura anticipada de bucles condicionales mediante palabras clave de control y la teoría base de la recursividad.

### 1. Inversión y Análisis Secuencial de Cadenas
```java
public String showStringReversa(String cadena) {
    String cadenaReversa = "";
    for (int i = cadena.length() - 1; i >= 0; i--) {
        cadenaReversa += cadena.charAt(i);
    }
    return cadenaReversa;
}
```

### 2. Algoritmia de Validación de Seguridad (Fail-Fast Rule)
Utilizamos la sentencia `break` para interrumpir inmediatamente la ejecución de un ciclo repetitivo en el momento exacto en que los datos ingresados violen los criterios de aceptación estipulados.
```java
public boolean validarClaveNumerica(String clave) {
    boolean esValida = true;
    for (int i = 0; i < clave.length(); i++) {
        if (!Character.isDigit(clave.charAt(i))) {
            esValida = false;
            break; // Interrupción inmediata del ciclo al detectar un carácter inválido
        }
    }
    return esValida;
}
```

### 3. Fundamentos Teóricos de la Recursión
Técnica algorítmica donde un método se invoca a sí mismo para resolver un problema complejo dividiéndolo en sub-instancias idénticas de menor escala. Requiere el diseño de:
* **Caso Base:** Condición lógica booleana ineludible que detiene las llamadas recursivas y previene desbordamientos de memoria de la pila (*StackOverflowError*).
* **Caso Recursivo:** Declaración donde el método se ejecuta nuevamente, enviando parámetros reducidos diseñados para aproximarse de forma progresiva al caso base.

---

## Clase 15: Recursión Avanzada y Teoría de Autómatas Finitos Deterministas (AFD)

Modelamos sistemas dinámicos lógicos basados en estados finitos discretos y estudiamos la base matemática que los sostiene.

### 1. Recursión Aplicada (Multiplicación mediante Sumas)
```java
public int multiplicarConSumas(int a, int b) {
    if (b == 0) return 0; // Caso base
    return a + multiplicarConSumas(a, b - 1); // Caso recursivo
}
```

### 2. Definición Formal de un Autómata
Un Autómata Finito Determinista (AFD) se define matemáticamente mediante una 5-tupla formal: $A = (Q, \Sigma, \delta, q_0, F)$
* $Q$ : Conjunto finito, cerrado y acotado de todos los **estados** válidos del sistema.
* $\Sigma$ : **Alfabeto** aceptado (conjunto de estímulos o entradas válidas para el sistema).
* $\delta$ : Función matemática de **transición** que mapea el flujo ($Q \times \Sigma \to Q$).
* $q_0$ : Elemento del conjunto $Q$ asignado como el estado **inicial** de arranque.
* $F$ : Subconjunto de $Q$ que agrupa los estados de **aceptación** o terminación exitosa.

---

## Clase 16: Implementación de Autómatas en Código

Trasladamos el grafo del modelo formal de la máquina expendedora a una arquitectura matricial ejecutable en Java utilizando valores centinelas de error.

### 1. Implementación de la Matriz de Transición en Código
Traducimos las reglas de transición matemáticas en una matriz bidimensional indexada `mt[][]`, donde las filas mapean el estado actual del autómata y las columnas corresponden al índice de la entrada procesada.

```java
final int er = -10; // Código centinela para estados de error absoluto
final int ch = 100; // Estado terminal de aceptación: Despachar Chicle
final int pa = 200; // Estado terminal de aceptación: Despachar Pan

final int mt[][] = { 
    {1,  2,  5,  er, er}, // q0
    {2,  3,  er, er, er}, // q1
    {3,  4,  er, ch, ch}, // q2 * Estado de Aceptación (Chicle)
    {4,  5,  er, er, er}, // q3
    {5,  er, er, er, er}, // q4
    {er, er, er, pa, pa}  // q5 * Estado de Aceptación (Pan)
};
```

### 2. Algoritmo Navegador de Estados
```java
private int getIndexAlfabeto(String moneda) {
    Scanner scAlfa = new Scanner(alfabeto).useDelimiter("-");
    for (int indexAlfa = 0; scAlfa.hasNext(); indexAlfa++) {
        if (moneda.equals(scAlfa.next())) return indexAlfa;
    }
    return -1;
}

public void validarPalabra() {
    int q = 0; // Inicialización obligatoria en el estado q0
    Scanner w = new Scanner("5-5-").useDelimiter("-");
    
    while (w.hasNext()) {
        int indexAlfa = getIndexAlfabeto(w.next());
        // Validación preventiva de límites y transiciones erróneas
        if (indexAlfa < 0 || mt[q][indexAlfa] == er) {
            q = er;
            break;
        }
        q = mt[q][indexAlfa]; // Salto indexado matricialmente al siguiente estado
    }

    switch (q) {
        case 100: System.out.println("chicle"); break;
        case 200: System.out.println("chifle"); break;
        default:  System.out.println("Error: Secuencia inválida. Devolvemos su dinero.");
    }
}
```

---

## Clase 17: Estructuras de Datos Lineales y Bidimensionales (Arreglos y Matrices)

Estudiamos el comportamiento físico, la asignación indexada y los bucles avanzados de lectura en arreglos multidimensionales.

### 1. Navegación Avanzada mediante Bucles `for-each`
```java
public void showArrayChar() {
    char[] arrVocal = new char[10];
    arrVocal[0] = 'a'; arrVocal[1] = 'e'; arrVocal[2] = 'i'; arrVocal[3] = 'o'; arrVocal[4] = 'u';

    // Lectura iterativa directa optimizada sin indexación explícita
    for (char c : arrVocal) {
        System.out.print(c + " ");
    }
}
```

### 2. Gestión de Matrices Bidimensionales Irregulares (*Jagged Arrays*)
En Java, las matrices son tratadas internamente como arreglos de arreglos. Esto permite que cada fila posea de forma independiente una longitud variable. Por tal motivo, el control de límites en ciclos anidados debe evaluarse dinámicamente utilizando la propiedad `matriz[i].length`.

```java
public void showMatrizInt() {
    int[][] matriz = { {1, 2, 3}, {4, 5}, {7, 8, 9, 0} }; // Estructura irregular

    for (int i = 0; i < matriz.length; i++) {
        for (int j = 0; j < matriz[i].length; j++) {
            System.out.print(matriz[i][j] + " ");
        }
        System.out.println(); // Formateo tabular por cada salto de fila
    }
}
```

---

## Clase 18: Programación Orientada a Objetos (POO) y Diagramas de Clases UML

Reforzamos las especificaciones normativas estandarizadas de la representación gráfica del software.

### 1. Representación Gráfica Estandarizada UML
Un diagrama de clases segmenta visualmente la estructura de un componente dividiéndolo en tres bloques cerrados:
1. **Bloque Superior:** Identificador único de la entidad (Nombre de la Clase).
2. **Bloque Central:** Listado de atributos tipados acompañados del símbolo gráfico de su modificador de acceso (`+`, `-`, `#`).
3. **Bloque Inferior:** Firmas explícitas de los métodos indicando parámetros de entrada y tipos de retorno.

---

## Clase 19: Encapsulamiento, Métodos Accesores (Getters y Setters) y Validación

Aplicamos protección de datos en las instancias mediante compuertas públicas lógicas para la lectura y escritura de atributos protegidos.

### 1. Principio de Encapsulamiento de Datos
Convención arquitectónica que prohíbe la alteración directa de los atributos de un objeto desde el exterior. Para lograr esto, las propiedades se declaran como `private` y se abren compuertas públicas:
* **Getter:** Función pública que retorna de forma controlada el valor almacenado en la propiedad interna.
* **Setter:** Método público de tipo `void` encargado de recibir un parámetro para sobreescribir el atributo interno, permitiendo interceptar e implementar filtros de seguridad condicionales.

### 2. Implementación Práctica Controlada

**`Burro.java`**
```java
public class Burro {
    private String nombre;
    private char sexo;

    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }

    public char getSexo() { return sexo; }
    
    public void setSexo(char sexo) {
        // Filtro condicional estricto para impedir que la instancia adquiera estados inconsistentes
        if (sexo == 'M' || sexo == 'm' || sexo == 'H' || sexo == 'h') {
            this.sexo = Character.toUpperCase(sexo); // Almacena el dato de manera estandarizada
        } else {
            System.out.println("Error Crítico: Asignación biológica de sexo inválida. Operación abortada.");
        }
    }
}
```

---

## Clase 20: Algoritmia Profesional y Ciclo de Vida del Software

Establecemos la metodología sistemática obligatoria para abordar problemas complejos de ingeniería de software antes de proceder a la fase de codificación.

### El Flujo de Trabajo Algorítmico Profesional
1. **Descubrimiento de Patrones:** Descomponer el requerimiento base hasta aislar de forma exacta la lógica invariante, constantes y variables dependientes del sistema.
2. **Modelado Lógico-Gráfico:** Traducir los patrones detectados a flujos lógicos abstractos mediante pseudocódigo estructurado o diagramas de flujo formalizados.
3. **Prueba de Escritorio:** Trazabilidad analítica manual exhaustiva registrando el comportamiento secuencial de las variables en una matriz de datos en papel para garantizar la ausencia de fallos lógicos antes de codificar en el IDE.

---
