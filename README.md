![`Portada`](Portada_el_mundo_Python.jpg)

# El mundo según Python

## Alejandro G Vera

---

## Índice

1. **Por qué Python cambió el mundo**
   Qué es Python, por qué tantas empresas y comunidades lo usan, casos de uso reales y visión general del libro: de cero absoluto a desarrollador avanzado capaz de automatizar tareas, crear APIs, GUIs y scripts profesionales.

2. **Instalación, IDEs y primer script**
   Descarga e instalación en Windows, Linux y macOS, configuración básica de terminal, uso de VS Code y otros IDEs. Tu primer “hola mundo” y cómo ejecutar scripts desde la consola sin dolor.

3. **Fundamentos de programación desde cero**
   Qué es programar, entrada-proceso-salida, variables, memoria, errores típicos de principiantes y cómo desarrollar el pensamiento algorítmico sin necesidad de conocimientos previos de informática.

4. **Tipos de datos: números, texto y booleanos**
   Enteros, flotantes, operaciones aritméticas, cadenas, formateo moderno con f-strings, caracteres especiales, valores lógicos True/False y cómo combinarlos para modelar información del mundo real.

5. **Colecciones I: listas y tuplas**
   Creación, acceso por índice, slicing, mutabilidad, métodos esenciales (`append`, `sort`, `reverse`) y patrones de uso. Cuándo elegir una lista y cuándo una tupla en tus programas.

6. **Colecciones II: diccionarios y conjuntos**
   Claves y valores, iteración sobre diccionarios, operaciones con sets para eliminar duplicados, intersecciones y diferencias. Casos prácticos: contar palabras, agrupar datos y construir pequeñas bases de conocimiento.

7. **Operadores, expresiones y precedencia**
   Operadores aritméticos, lógicos, de comparación, asignaciones compuestas y orden de evaluación. Cómo escribir expresiones legibles, evitar ambigüedades y depurar cálculos complejos.

8. **Control de flujo I: condicionales anidados**
   `if`, `elif`, `else`, expresiones condicionales, hábitos de sangría correcta y construcción de árboles de decisión. Implementar reglas de negocio sencillas con ejemplos cercanos a la vida diaria.

9. **Control de flujo II: bucles y patrones**
   Bucles `for` y `while`, instrucciones `break` y `continue`, iteración sobre colecciones y rangos. Patrones clásicos: contadores, acumuladores, búsqueda de máximos y mínimos sin usar librerías externas.

10. **Funciones: trocear el problema**
    Definición, parámetros, valores de retorno, documentación con docstrings y ámbito de variables. Cómo pensar en funciones como bloques reutilizables y diseñar APIs internas limpias desde el primer día.

11. **Estructuras algorítmicas clásicas**
    Algoritmos secuenciales, decisiones, repeticiones y combinación de estos bloques. Diagramas de flujo sencillos y traducción directa de la idea a código Python para perder el miedo a la palabra “algoritmia”.

12. **Complejidad: pensar en eficiencia sin fórmulas raras**
    Idea intuitiva de Big-O, qué significa que algo sea lineal, cuadrático o logarítmico. Comparación práctica de diferentes soluciones en tiempo real midiendo tiempos con Python.

13. **Algoritmos de búsqueda**
    Búsqueda lineal, búsqueda binaria, requisitos de ordenamiento previo, casos de uso. Implementación paso a paso y comparación de rendimiento con listas pequeñas y grandes.

14. **Algoritmos de ordenamiento**
    Bubble sort, insertion sort, selection sort y una introducción a sort nativo de Python (Timsort). Ventajas, desventajas y cuándo confiar en la biblioteca estándar en lugar de reinventar la rueda.

15. **Módulos y paquetes: organizar el caos**
    Importación de módulos, creación de tus propios archivos reutilizables, estructura de paquetes, `__init__.py` y buenas prácticas para proyectos que empiezan a crecer más allá de un solo archivo.

16. **Entornos virtuales y gestión de dependencias**
    Por qué aislar proyectos, uso de `venv`, `pip`, archivos `requirements.txt` y alternativas modernas como `pipx` o `pip-tools`. Evitar el clásico “en mi máquina funciona” desde el inicio.

17. **Entrada y salida: hablar con el usuario**
    Uso de `input`, argumentos de línea de comandos con `sys.argv` y salida formateada. Creación de pequeños asistentes interactivos que responden a las decisiones del usuario en tiempo real.

18. **Manejo de archivos y carpetas**
    Leer y escribir archivos de texto y CSV, rutas relativas y absolutas, exploración del sistema de archivos con `os` y `pathlib`. Scripts para ordenar documentos y hacer pequeños backups.

19. **Errores, excepciones y depuración**
    Tipos de errores frecuentes, uso de `try/except`, `finally`, lanzamiento de excepciones propias y mensajes claros. Introducción al depurador del IDE para entender qué pasa dentro del programa.

20. **Programación orientada a objetos I: clases básicas**
    Conceptos de clase, objeto, atributos y métodos. Modelar entidades simples (Usuario, Producto, Pedido) y entender cómo Python implementa la POO sin abrumar con teoría académica.

21. **Programación orientada a objetos II: herencia y composición**
    Subclases, métodos sobrescritos, `super()`, uso de composición en lugar de herencia excesiva. Ejemplos con jerarquías simples que se conectan con casos reales de aplicaciones.

22. **POO avanzada: propiedades, métodos especiales y dataclasses**
    Métodos `__str__`, `__repr__`, operadores sobrecargados, propiedades con `@property` y uso de `dataclasses` para crear objetos de datos limpios y concisos con poco código.

23. **Scripting para administración de sistemas**
    Automatizar tareas repetitivas: renombrar archivos, monitorear carpetas, ejecutar comandos externos con `subprocess`. Pequeñas herramientas que ahorran tiempo a cualquier usuario avanzado.

24. **Expresiones regulares sin trauma**
    Concepto de patrón, búsqueda, reemplazo y validación. Uso del módulo `re` con ejemplos prácticos: limpiar textos, validar emails, extraer datos de logs y procesar cadenas complejas.

25. **Trabajando con fechas, horas y zonas horarias**
    Módulos `datetime`, `time` y `zoneinfo`, creación y formateo de fechas, diferencias de tiempo y programación de tareas. Ejemplos orientados a logs, reportes y automatizaciones.

26. **Consumo de APIs web: tu script hablando con el mundo**
    HTTP básico, peticiones con `requests`, manejo de JSON, autenticación y paginación. Construir scripts que consultan servicios externos (clima, criptomonedas, redes sociales) de forma robusta.

27. **Web scraping responsable**
    Obtener información de páginas web con `requests` y `BeautifulSoup`, seleccionar elementos HTML y guardar datos en CSV. Normas éticas, legales y límites para no abusar de los sitios.

28. **Bases de datos I: SQLite desde cero**
    Conceptos de tablas, filas y columnas. Crear una base de datos local con `sqlite3`, ejecutar consultas básicas, insertar, actualizar y borrar registros desde scripts Python sencillos.

29. **Bases de datos II: ORM y modelos de datos**
    Qué es un ORM, ventajas frente a escribir SQL a mano. Introducción a SQLAlchemy o similar, definición de modelos, relaciones y migraciones básicas para aplicaciones más grandes.

30. **Testing: que tu código demuestre que funciona**
    Por qué testear, tipos de pruebas, uso de `unittest` y `pytest`, aserciones y organización de archivos de test. Construir una pequeña suite que te permita tocar el código sin miedo.

31. **Logging y configuración profesional**
    Uso del módulo `logging` para registrar eventos, niveles de severidad, configuración por archivo y buenas prácticas. Separar configuración de código usando archivos `.env` o YAML.

32. **Construcción de herramientas de línea de comandos (CLI)**
    Uso de `argparse` y librerías como `click` para crear comandos elegantes. Soporte de opciones, subcomandos y mensajes de ayuda para distribuir utilidades a otras personas.

33. **Concurrencia I: hilos y procesos**
    Diferencia entre CPU-bound y IO-bound, módulos `threading` y `multiprocessing`, ejemplos de descarga concurrente de archivos o procesamiento paralelo. Riesgos y cuándo realmente conviene usarlos.

34. **Concurrencia II: programación asíncrona**
    Conceptos de `async`/`await`, bucle de eventos, módulo `asyncio` y comparación con hilos tradicionales. Pequeño servidor asíncrono de ejemplo que maneja múltiples conexiones sin bloquearse.

35. **Redes: sockets y protocolos básicos**
    Modelo cliente-servidor, apertura de sockets TCP y UDP, envío y recepción de mensajes. Construcción de un chat mínimo en consola para comprender cómo viajan los datos por Internet.

36. **Interfaces gráficas I: Tkinter esencial**
    Ventanas, botones, etiquetas y campos de texto usando Tkinter incluido en la biblioteca estándar. Eventos, callbacks y primer mini-proyecto: una calculadora gráfica sencilla.

37. **Interfaces gráficas II: GUIs modernas con Qt o similares**
    Introducción a PyQt/PySide, diseño visual con herramientas de arrastrar y soltar, señales y slots. Construcción de una pequeña app de notas con menús, íconos y guardado en disco.

38. **Python y la web: introducción a frameworks**
    Concepto de aplicación web, patrón MVC y frameworks como Flask o FastAPI. Rutas, templates básicos y APIs REST. Levantar un pequeño servicio local que responda en JSON.

39. **Procesamiento de datos y análisis básico**
    Uso de `pandas` y `numpy` para cargar CSV, limpiar datos, realizar agregaciones y generar estadísticas simples. Scripts para informes rápidos sin necesidad de herramientas pesadas externas.

40. **Visualización de datos con Python**
    Gráficos de líneas, barras e histogramas con `matplotlib` o `seaborn`. Personalización de ejes, títulos y estilos. Exportación de imágenes para informes, presentaciones o dashboards sencillos.

41. **Automatización de tareas ofimáticas**
    Lectura y escritura de hojas de cálculo con `openpyxl`, generación de PDFs básicos, manipulación de documentos. Ejemplos orientados a reportes administrativos y trabajos de oficina.

42. **Interacción con hardware y sistema operativo**
    Lectura de información del sistema, monitoreo de recursos, scripts de mantenimiento. Una introducción suave a la automatización de tareas de administración sin entrar aún en bajo nivel.

43. **Buenas prácticas de estilo y legibilidad**
    PEP 8, nombres claros, comentarios útiles, uso de `black` y linters. Cómo escribir código que otros puedan leer y mantener, y por qué esto es clave para trabajar en equipo.

44. **Estructura profesional de proyectos**
    Organización de carpetas, módulos, paquetes, tests, documentación y configuración. Creación de un esqueleto de proyecto estándar que puedas reutilizar para nuevas ideas.

45. **Distribución de paquetes y publicación en PyPI**
    Creación de `pyproject.toml`, empaquetado con herramientas modernas, versionado semántico y subida del paquete a PyPI. Cómo compartir tus librerías con el mundo de manera ordenada.

46. **Documentación viva: de docstrings a sitios web**
    Uso de docstrings consistentes, generación automática de documentación con Sphinx o MkDocs, publicación estática. Convertir tu código en un producto entendible por la comunidad.

47. **Patrones de diseño en Python**
    Singleton, Factory, Strategy, Observer y otros patrones adaptados al estilo dinámico de Python. Ejemplos claros y pragmáticos, evitando sobreingeniería pero con mirada profesional.

48. **Seguridad básica en tus scripts y aplicaciones**
    Manejo seguro de contraseñas, variables de entorno, sanitización de entradas, riesgos de inyección y uso de librerías. Buenas prácticas mínimas para no exponer datos ni usuarios.

49. **De script suelto a aplicación completa**
    Integrar todo: configuración, módulos, base de datos, interfaz (CLI o GUI), tests y documentación. Desarrollo guiado de un proyecto ejemplo que acompañe todo el capítulo.

50. **Tu camino como desarrollador Python avanzado**
    Rutas de especialización: data science, web, automatización, devops, IA. Cómo seguir aprendiendo, construir portafolio, contribuir a proyectos open source y transformar Python en una carrera sostenible.

---

# Capítulo 1

## Por qué Python cambió el mundo

Python no es solo un lenguaje de programación: es una especie de idioma común que usan empresas, universidades, comunidades de software libre, científicos de datos, administradores de sistemas y personas que programan por primera vez. Si hoy escribes código, es muy probable que en algún punto te cruces con Python. En este capítulo vamos a entender qué es, por qué se convirtió en un estándar de facto y cómo este libro te llevará desde cero absoluto hasta un nivel avanzado en el que puedas automatizar tareas, crear APIs, GUIs y scripts profesionales.

---

### 1.1 Qué es exactamente Python

Python es un lenguaje de programación:

* Interpretado: no necesitas compilar manualmente; se ejecuta directamente con el intérprete.
* De alto nivel: se parece mucho al lenguaje humano; oculta muchos detalles de bajo nivel.
* Multiparadigma: permite programar de forma imperativa, orientada a objetos e incluso funcional.
* Multiplataforma: corre en Windows, Linux, macOS y otros sistemas.

Su objetivo central es que el código sea legible. La famosa frase que lo resume es:

> “El código se lee con mucha más frecuencia de la que se escribe.”

Por eso Python prioriza:

* Sintaxis clara y consistente.
* Menos símbolos raros, más palabras.
* Identación obligatoria (bloques ordenados por espacios en lugar de llaves).

Por ejemplo, el clásico “Hola, mundo” en Python:

```python
print("Hola, mundo")
```

Sin punto y coma, sin llaves, sin estructuras innecesarias. Solo la acción: imprimir un mensaje.

---

### 1.2 Por qué tantas empresas y comunidades lo usan

Python está en todas partes porque resuelve problemas reales con una curva de aprendizaje razonable. Algunas razones clave:

1. Productividad
   Se escribe menos código para lograr lo mismo que en muchos otros lenguajes. Eso se traduce en desarrollo más rápido, prototipos en horas en lugar de días y menos errores típicos de sintaxis.

2. Ecosistema de librerías
   Hay paquetes para casi todo: web, data science, automatización, testing, redes, scraping, IA, seguridad, DevOps y mucho más. Gran parte del trabajo consiste en combinar piezas ya existentes.

3. Comunidad enorme
   Miles de desarrolladores contribuyen a librerías, frameworks, tutoriales y documentación. Es raro encontrarte con un problema para el cual no haya al menos una pista o solución ya publicada.

4. Versatilidad
   Con un solo lenguaje puedes:

   * Hacer scripts de consola.
   * Construir APIs para tus aplicaciones.
   * Automatizar entornos de servidores.
   * Experimentar con machine learning.
   * Crear herramientas internas para tu equipo.

5. Integración con otros lenguajes
   Python convive bien con C, C++, JavaScript y otros. Puedes usar Python como "pegamento", conectando piezas desarrolladas en tecnologías distintas.

---

### 1.3 Casos de uso reales

Para entender por qué Python cambió el mundo, conviene salir de la teoría y mirar algunos casos de uso representativos.

1. Desarrollo web
   Frameworks como Django o Flask permiten construir aplicaciones web completas: backends para empresas, paneles de administración, APIs, servicios internos. Muchas plataformas conocidas empezaron o siguen funcionando con Python en su núcleo.

2. Ciencia de datos e inteligencia artificial
   Python se convirtió en el estándar de facto para data science y machine learning. Bibliotecas como NumPy, Pandas, scikit-learn, TensorFlow o PyTorch hacen posible que un desarrollador o analista pueda:

   * Limpiar y procesar grandes cantidades de datos.
   * Entrenar modelos de predicción.
   * Visualizar resultados en gráficos.

3. Automatización y scripting
   Administradores de sistemas y DevOps lo usan para automatizar tareas repetitivas:

   * Gestionar usuarios.
   * Desplegar aplicaciones.
   * Revisar logs.
   * Monitorear servicios.

   Un script de pocas líneas puede reemplazar horas de trabajo manual.

4. Herramientas internas y utilidades de escritorio
   Con bibliotecas para interfaces gráficas (por ejemplo, Tkinter, PyQt o similares) puedes construir pequeñas aplicaciones que mejoran el trabajo diario: formularios internos, conversores de archivos, asistentes de procesos.

5. Educación y primeros pasos
   Por su sintaxis clara, Python se utiliza en escuelas, universidades y cursos online como primer lenguaje. Permite que la gente se enfoque en aprender lógica y algoritmia sin pelearse tanto con la sintaxis.

---

### 1.4 Python para personas reales: algunos perfiles

Para aterrizar más, imaginemos algunos perfiles que podrían beneficiarse con Python y con este libro:

* Administrador o administradora de sistemas:
  Quiere automatizar backups, revisar logs, aplicar cambios en muchos equipos a la vez.

* Desarrollador web:
  Necesita crear APIs limpias y mantenibles para aplicaciones web y móviles.

* Analista de datos:
  Desea pasar de hojas de cálculo a scripts que analicen grandes volúmenes de información.

* Freelancer que resuelve “cosas técnicas”:
  Quiere ofrecer scripts, bots, automatizaciones y herramientas a sus clientes.

Este libro está pensado para que cada uno de estos perfiles pueda encontrar un camino de crecimiento en Python, empezando desde cero.

---

### 1.5 Un primer vistazo a código Python

Antes de entrar en detalle en los siguientes capítulos, veamos algunos ejemplos simples para que te familiarices con la estética del lenguaje.

#### Variables y operaciones básicas

```python
nombre = "Ana"
edad = 28
saldo = 1530.75

print("Nombre:", nombre)
print("Edad:", edad)
print("Saldo:", saldo)
print("En cinco años tendrás:", edad + 5)
```

Python no requiere declarar el tipo de las variables de forma explícita. El intérprete lo infiere a partir del valor.

#### Listas y bucles

```python
tareas = ["leer documentación", "escribir código", "probar script"]

for tarea in tareas:
    print("Hoy tengo que:", tarea)
```

La sintaxis del bucle for es clara y directa: recorres la lista y usas cada elemento.

#### Funciones

```python
def promedio(numeros):
    if not numeros:
        return 0
    return sum(numeros) / len(numeros)

notas = [8, 7, 9, 10]
print("Promedio:", promedio(notas))
```

Las funciones se definen con la palabra clave def, los parámetros entre paréntesis y el bloque identado.

#### Un pequeño script útil: renombrar archivos

Imagina que tienes muchas fotos en una carpeta y quieres renombrarlas a un formato más ordenado.

```python
import os

def renombrar_fotos(carpeta):
    contador = 1
    for nombre in os.listdir(carpeta):
        if nombre.lower().endswith(".jpg"):
            nuevo_nombre = f"foto_{contador:03d}.jpg"
            origen = os.path.join(carpeta, nombre)
            destino = os.path.join(carpeta, nuevo_nombre)
            os.rename(origen, destino)
            print("Renombrado:", nombre, "->", nuevo_nombre)
            contador += 1

renombrar_fotos("fotos_vacaciones")
```

En pocas líneas tienes un script que ahorra tiempo y errores manuales.

---

### 1.6 Visión general del libro: de cero a avanzado

Este libro está pensado como una ruta progresiva, no como una colección desordenada de trucos. De forma resumida, el recorrido será:

1. Fundamentos del lenguaje

   * Sintaxis básica, variables, tipos, operadores.
   * Estructuras de control: if, for, while.
   * Funciones, módulos y paquetes.

2. Trabajo con datos y colecciones

   * Listas, tuplas, diccionarios y conjuntos.
   * Lectura y escritura de archivos.
   * Manejo de errores y excepciones.

3. Programación orientada a objetos

   * Clases, objetos, herencia y composición.
   * Diseño de modelos claros y reutilizables.

4. Entornos y buenas prácticas

   * Entornos virtuales.
   * Gestión de dependencias.
   * Estructura de proyectos profesionales.
   * Testing básico.

5. Python para la web

   * Introducción a la creación de APIs.
   * Conceptos de HTTP, JSON y enrutamiento.
   * Ejemplo de micro API.

6. Automatización y scripting profesional

   * Scripts de sistema.
   * Interacción con procesos, archivos y redes.
   * Pequeñas herramientas reutilizables.

7. GUIs e interfaces visuales

   * Conceptos básicos de interfaces gráficas.
   * Ejemplo de aplicación de escritorio simple.

8. Proyecto integrador

   * Un proyecto que combine automatización, API y, opcionalmente, una interfaz visual.
   * Estructura de código, documentación y empaquetado.

Cada capítulo incluirá ejemplos de código listos para ejecutar y modificar. El objetivo no es que mires el código como algo distante, sino que lo copies, lo rompas, lo ajustes y lo hagas tuyo.

---

### 1.7 Cómo aprovechar este libro al máximo

Algunas recomendaciones para sacarle verdadero provecho:

* Lee con un intérprete de Python abierto
  Idealmente, ten una terminal o un entorno como VS Code, PyCharm o similar abierto y listo para probar los ejemplos.

* Escribe el código, no solo lo copies
  Al tipearlo, tu cerebro procesa la sintaxis de otra forma. Cometer errores y corregirlos es parte del aprendizaje.

* Adapta los ejemplos a tu realidad
  Si ves un script que organiza archivos, ajústalo a tus carpetas reales. Si ves un ejemplo de API, imagina qué datos de tu trabajo podrías exponer.

* Repite y refactoriza
  Vuelve sobre capítulos anteriores para mejorar código que escribiste con nuevos conocimientos: eso desarrolla criterio profesional.

---

# Capítulo 2

## Instalación, IDEs y primer script

En este capítulo vamos a pasar de la idea de “Python” al Python real funcionando en tu máquina. Veremos cómo instalarlo en Windows, Linux y macOS, cómo asegurarte de que la terminal lo reconoce, cómo usar un editor moderno como VS Code y, finalmente, cómo escribir y ejecutar tu primer “Hola mundo” sin dolor. Al terminar, tendrás un entorno listo para aprender el resto del libro.

---

### 2.1 Conceptos básicos antes de instalar

Antes de tocar nada, aclaremos tres conceptos clave:

* Intérprete de Python:
  Es el programa que “lee” y ejecuta tu código. Normalmente se llama `python` o `python3`.

* Terminal o consola:
  Es la ventana de texto donde escribes comandos. Vamos a usarla mucho para ejecutar scripts.

* IDE / editor de código:
  Es la herramienta con la que escribirás tus programas. Puede ser un editor liviano o un entorno más completo.

Nuestro objetivo es:

1. Tener un intérprete de Python accesible desde la terminal.
2. Contar con un editor cómodo (por ejemplo, VS Code).
3. Saber crear un archivo `.py` y ejecutarlo.

---

### 2.2 Instalación en Windows

#### 2.2.1 Descargar Python

1. Ve a la página oficial de Python (python.org, sección Downloads).
2. Descarga el instalador para Windows (normalmente un archivo `.exe`).
3. Ejecuta el instalador.

Muy importante en el instalador: marca la opción:

* “Add Python to PATH” (Agregar Python al PATH).

Esto permitirá que puedas escribir `python` o `py` en la terminal sin configuraciones extra.

#### 2.2.2 Verificar la instalación

Abre:

* Símbolo del sistema (cmd) o
* PowerShell

y escribe:

```powershell
python --version
```

o bien:

```powershell
py --version
```

Deberías ver algo como:

```text
Python 3.x.y
```

Si ves un error de comando no encontrado, significa que el PATH no quedó bien configurado. En ese caso:

* Revisa si puedes ejecutar `py` en lugar de `python`.
* Si nada funciona, reinstala Python asegurándote de marcar “Add Python to PATH”.

#### 2.2.3 Probar el intérprete interactivo

En la misma terminal, prueba entrar al intérprete interactivo:

```powershell
python
```

Si todo va bien, verás algo como:

```text
Python 3.x.y (tags/...)
>>> 
```

Ese `>>>` es el prompt interactivo. Puedes escribir:

```python
print("Hola desde Python en Windows")
```

y al presionar Enter, debería aparecer:

```text
Hola desde Python en Windows
```

Para salir del intérprete:

```python
exit()
```

o presiona `Ctrl + Z` y Enter.

---

### 2.3 Instalación en Linux

La mayoría de distribuciones Linux ya traen Python instalado, especialmente alguna versión de Python 3.

#### 2.3.1 Verificar si ya tienes Python

Abre una terminal y escribe:

```bash
python3 --version
```

Si ves algo como:

```text
Python 3.x.y
```

ya tienes el intérprete disponible como `python3`.

En algunas distribuciones, `python` apunta a Python 3:

```bash
python --version
```

Si ambos comandos existen, quédate con `python3` para evitar confusiones.

#### 2.3.2 Instalar o actualizar Python con el gestor de paquetes

Dependiendo de tu distribución:

* Debian / Ubuntu y derivados:

```bash
sudo apt update
sudo apt install python3 python3-pip
```

* Fedora:

```bash
sudo dnf install python3 python3-pip
```

* Arch Linux:

```bash
sudo pacman -S python python-pip
```

Luego, verifica:

```bash
python3 --version
```

#### 2.3.3 Probar el intérprete interactivo

En la terminal:

```bash
python3
```

Deberías ver el prompt `>>>`. Prueba:

```python
print("Hola desde Python en Linux")
```

y luego:

```python
exit()
```

para salir.

---

### 2.4 Instalación en macOS

En macOS suele venir una versión de Python preinstalada, pero muchas veces es antigua. Es recomendable instalar una versión actual a través de un paquete oficial o un gestor de versiones.

#### 2.4.1 Instalación usando el instalador oficial

1. Ve a python.org, sección Downloads.
2. Descarga el instalador para macOS.
3. Ejecuta el `.pkg` y sigue los pasos.

Luego, abre la app “Terminal” y escribe:

```bash
python3 --version
```

Si ves `Python 3.x.y`, la instalación fue exitosa.

#### 2.4.2 Probar el intérprete

En la misma Terminal:

```bash
python3
```

y luego:

```python
print("Hola desde Python en macOS")
exit()
```

---

### 2.5 Elegir y preparar un IDE o editor

Aunque podrías escribir código con un bloc de notas, es mucho más cómodo usar un editor diseñado para programar.

#### 2.5.1 Visual Studio Code (VS Code)

VS Code es muy popular, gratuito y multiplataforma.

Pasos generales:

1. Descarga VS Code desde su sitio oficial para tu sistema operativo.
2. Instálalo siguiendo el asistente.
3. Ábrelo y ve a la sección de extensiones.
4. Busca “Python” y instala la extensión oficial de Microsoft.

Con la extensión de Python tendrás:

* Resaltado de sintaxis.
* Ejecución integrada.
* Depuración.
* Sugerencias de código (cuando corresponda).

#### 2.5.2 Otros editores e IDEs

Algunas alternativas:

* PyCharm (IDE especializado en Python).
* Sublime Text + plugins.
* Vim/Neovim con soporte para Python.
* Atom u otros editores de texto con plugins.

Para este libro, usaremos principalmente la combinación:

* Python instalado en el sistema.
* Terminal (cmd, PowerShell, bash, etc.).
* VS Code como editor.

Pero los ejemplos no dependen de un IDE específico: puedes adaptarlos.

---

### 2.6 Tu primer script: “Hola mundo”

Ahora vamos a crear nuestro primer archivo `.py` y ejecutarlo desde la consola.

#### 2.6.1 Crear el archivo en VS Code

1. Crea una carpeta de trabajo, por ejemplo:

   * En Windows: `C:\proyectos_python\primeros_pasos`
   * En Linux/macOS: `~/proyectos_python/primeros_pasos`

2. Abre VS Code y selecciona “Open Folder” (Abrir carpeta), elige `primeros_pasos`.

3. Crea un archivo nuevo dentro de esa carpeta llamado `hola_mundo.py`.

En `hola_mundo.py` escribe:

```python
print("Hola, mundo desde mi primer script en Python")
```

Guarda el archivo.

---

### 2.7 Ejecutar scripts desde la consola sin dolor

Para ejecutar el script, vamos a usar la terminal. La idea es simple: ir a la carpeta donde está el archivo y usar el intérprete.

#### 2.7.1 En Windows (cmd o PowerShell)

Abre una terminal y ve a la carpeta del proyecto. Por ejemplo:

```powershell
cd C:\proyectos_python\primeros_pasos
```

Luego ejecuta:

```powershell
python hola_mundo.py
```

o, si usas el lanzador:

```powershell
py hola_mundo.py
```

Si todo está bien, verás:

```text
Hola, mundo desde mi primer script en Python
```

#### 2.7.2 En Linux y macOS

Abre una terminal y navega:

```bash
cd ~/proyectos_python/primeros_pasos
```

Ejecuta:

```bash
python3 hola_mundo.py
```

Deberías ver la misma salida.

---

### 2.8 Errores comunes al ejecutar tu primer script

Es muy probable que te encuentres con alguno de estos problemas al principio. Veamos los más típicos.

#### 2.8.1 “python no se reconoce como un comando interno o externo”

En Windows, esto indica que el PATH no está configurado. Soluciones:

* Prueba con `py`:

```powershell
py --version
py hola_mundo.py
```

* Si tampoco funciona, reinstala Python marcando “Add Python to PATH”.

#### 2.8.2 “python3: command not found”

En Linux/macOS, puede significar que no está instalado o que el comando es diferente.

* Verifica si `python` existe:

```bash
python --version
```

* Si tampoco existe, instala Python con tu gestor de paquetes o el instalador oficial, como vimos antes.

#### 2.8.3 Ruta incorrecta

Si la terminal no encuentra el archivo, revisa:

```bash
ls
```

o en Windows:

```powershell
dir
```

para listar archivos en la carpeta actual. Asegúrate de que `hola_mundo.py` está ahí. Si no, navega a la carpeta correcta o corrige el nombre.

---

### 2.9 Ejecutar código desde el propio VS Code

Aunque es importante saber usar la terminal, VS Code también permite ejecutar scripts desde el propio editor.

En muchos casos, con la extensión de Python instalada:

* Puedes hacer clic derecho en el editor y seleccionar “Run Python File in Terminal”.
* O usar el botón de “play” que aparece en la esquina superior derecha del editor.

Esto abrirá una terminal integrada en la parte inferior y ejecutará:

```bash
python nombre_del_archivo.py
```

o

```bash
python3 nombre_del_archivo.py
```

según el sistema.

Recuerda: aunque esto sea cómodo, nunca dejes de practicar con la terminal real. La mayoría de los servidores y entornos profesionales requieren que te sientas cómodo trabajando en consola.

---

### 2.10 Un ejemplo un poco más interesante

Para cerrar este capítulo, hagamos un script mínimo que interactúe con el usuario desde la terminal:

Crea un archivo llamado `presentacion.py`:

```python
nombre = input("¿Cómo te llamas? ")
edad = input("¿Cuántos años tienes? ")

print("Hola,", nombre)
print("Veo que tienes", edad, "años.")
print("Bienvenido al mundo de Python.")
```

Ejecuta:

* En Windows:

```powershell
python presentacion.py
```

* En Linux/macOS:

```bash
python3 presentacion.py
```

Verás algo como:

```text
¿Cómo te llamas? Ana
¿Cuántos años tienes? 28
Hola, Ana
Veo que tienes 28 años.
Bienvenido al mundo de Python.
```

Es un programa simple, pero marca un punto de inflexión: ya no es solo “hola mundo”, ahora tu código reacciona a lo que escribe la persona.

---

### 2.11 Resumen del capítulo

En este capítulo:

* Instalaste Python en Windows, Linux y macOS, o al menos verificaste que tu sistema ya lo trae.
* Probaste el intérprete interactivo en la terminal, escribiendo tu primer `print`.
* Configuraste un editor moderno (VS Code u otro) para escribir archivos `.py` con comodidad.
* Creaste tu primer script `hola_mundo.py` y aprendiste a ejecutarlo desde la consola.
* Viste errores típicos relacionados con el PATH, el comando `python` o `python3` y la ruta de archivos.
* Ejecutaste un pequeño programa interactivo que pide datos al usuario.

Con esto, tu entorno de trabajo está listo. A partir del próximo capítulo, empezaremos a construir los fundamentos del lenguaje: tipos, variables, operadores y las primeras estructuras de control. Esa base será la que te permitirá luego avanzar hacia scripts profesionales, APIs y GUIs.

---

# Capítulo 3

## Fundamentos de programación desde cero

Antes de escribir programas complejos, es fundamental entender qué significa realmente “programar”. No se trata solo de aprender la sintaxis de Python, sino de desarrollar una forma de pensar paso a paso, capaz de convertir ideas en instrucciones claras que un ordenador pueda ejecutar. En este capítulo veremos los conceptos básicos: entrada–proceso–salida, qué es una variable, cómo se relaciona todo eso con la memoria del sistema, los errores típicos al comenzar y cómo empezar a entrenar el pensamiento algorítmico sin necesidad de conocimientos previos de informática.

---

### 3.1 Qué es programar de verdad

Programar es decirle a una máquina qué hacer, paso a paso, usando un lenguaje preciso.

Una definición útil:

> Programar es diseñar y escribir una secuencia de instrucciones que transforman unos datos de entrada en unos resultados de salida.

Esa secuencia de instrucciones:

* Debe ser clara y sin ambigüedades.
* Debe estar escrita en un lenguaje que la computadora entienda (en nuestro caso, Python).
* Debe tener un objetivo concreto.

Por ejemplo, si tu objetivo es calcular el promedio de edades de un grupo de personas, programar consiste en:

1. Pensar qué datos necesitas (las edades).
2. Decidir cómo los vas a introducir (entrada).
3. Diseñar los pasos para obtener el promedio (proceso).
4. Mostrar el resultado de forma comprensible (salida).

---

### 3.2 El modelo entrada – proceso – salida

Una de las formas más simples de entender cualquier programa es verlo como una caja que recibe algo, hace algo y devuelve algo:

* Entrada (input)
* Proceso (processing)
* Salida (output)

Veamos un ejemplo muy sencillo en Python:

```python
# Entrada
edad = int(input("¿Cuántos años tienes? "))

# Proceso
edad_en_5 = edad + 5

# Salida
print("Dentro de 5 años tendrás", edad_en_5, "años.")
```

Aquí:

* Entrada: el usuario escribe un número (su edad).
* Proceso: sumamos 5 a esa edad.
* Salida: mostramos la edad que tendrá en cinco años.

Podemos aplicar el mismo modelo a casi cualquier problema: desde calcular la nota final de un estudiante hasta analizar un archivo de texto.

---

### 3.3 Variables: dar nombre a los datos

Una variable es una “caja” con nombre donde guardamos datos mientras el programa se ejecuta.

En Python, crear una variable es tan simple como escribir:

```python
nombre = "Lucía"
edad = 30
altura = 1.68
```

Aquí:

* `nombre` guarda una cadena de texto.
* `edad` guarda un número entero.
* `altura` guarda un número con decimales.

Podemos imaginar la memoria como un conjunto de casilleros. Cada vez que hacemos una asignación, reservamos un casillero y le ponemos una etiqueta:

* Etiqueta: el nombre de la variable (`edad`).
* Contenido: el valor (`30`).

Visualmente:

* `edad` → 30
* `altura` → 1.68

Lo importante es que, de ahí en adelante, cuando el programa use `edad`, se refiere a “lo que haya dentro de esa caja en ese momento”.

#### 3.3.1 Reasignar variables

El contenido de una variable puede cambiar:

```python
contador = 0
print("Contador:", contador)

contador = contador + 1
print("Contador:", contador)

contador = contador + 10
print("Contador:", contador)
```

Cada asignación sobrescribe el valor anterior. El nombre sigue siendo el mismo, pero el contenido cambia.

---

### 3.4 Memoria y modelo mental simple

No necesitas ser experto en hardware, pero sí es útil tener un modelo mental sencillo:

* Cuando ejecutas un programa, Python reserva memoria para:

  * Variables.
  * Estructuras de datos.
  * Funciones, objetos, etc.

* Mientras el programa corre, la memoria se va llenando y liberando según se crean y destruyen variables.

Cuando escribes:

```python
x = 10
y = x
x = 20
print("x =", x)
print("y =", y)
```

El flujo mental sería:

1. `x` apunta a un valor 10.
2. `y` copia la referencia (o valor, según quieras imaginarlo) de `x`: ahora también vale 10.
3. Cambias `x` a 20, pero `y` sigue apuntando al 10 original.

Por eso la salida es:

```text
x = 20
y = 10
```

Entender que cada variable tiene su propio contenido ayuda a evitar confusiones cuando empieces a trabajar con estructuras más complejas, como listas o diccionarios.

---

### 3.5 Expresiones, operadores y asignaciones

Una vez que tienes variables, quieres hacer cosas con ellas: sumas, restas, comparaciones, concatenación de textos, etc. Eso se hace con expresiones y operadores.

Ejemplos básicos en Python:

```python
a = 10
b = 3

suma = a + b        # 13
resta = a - b       # 7
producto = a * b    # 30
division = a / b    # 3.333...
division_entera = a // b  # 3
resto = a % b       # 1
potencia = a ** b   # 1000
```

La asignación `=` significa “toma el resultado de la expresión y guárdalo en la variable de la izquierda”.

Otro ejemplo con texto:

```python
nombre = "Ana"
apellido = "Pérez"
nombre_completo = nombre + " " + apellido

print(nombre_completo)
```

Aquí, el operador `+` concatena cadenas.

---

### 3.6 Errores típicos de principiantes

Todos los que empiezan a programar cometen errores. Lo importante no es evitarlos a toda costa, sino aprender a reconocerlos y entenderlos.

Veamos algunos clásicos.

#### 3.6.1 Confundir asignación con comparación

En muchos lenguajes:

* `=` asigna.
* `==` compara.

En Python:

```python
x = 5      # asignación
print(x == 5)  # comparación, devuelve True o False
```

Error típico: usar un operador pensando que hace otra cosa, por ejemplo:

```python
# Incorrecto si esperabas comparar:
if x = 5:
    print("Es cinco")
```

Esto en Python ni siquiera se puede escribir así; el intérprete se quejará con un error de sintaxis. El mensaje puede parecer críptico al principio, pero la idea es: en un `if` necesitas una expresión que devuelva True/False, no una asignación.

#### 3.6.2 Olvidarse de los tipos

Cuando mezclas texto y números, debes ser consciente de qué estás haciendo:

```python
edad = 30
mensaje = "Tu edad es " + str(edad)  # correcto
print(mensaje)
```

Si intentas:

```python
mensaje = "Tu edad es " + edad
```

Python mostrará un error porque no sabe cómo sumar una cadena y un entero directamente. La solución es convertir el entero a cadena con `str()`.

#### 3.6.3 Problemas con la identación

Python usa indentación para delimitar bloques. Error típico:

```python
if edad >= 18:
print("Eres mayor de edad")
```

Esto provoca un error de identación. La forma correcta:

```python
if edad >= 18:
    print("Eres mayor de edad")
```

Todas las líneas que pertenecen al bloque del `if` deben estar indentadas con el mismo nivel.

#### 3.6.4 Variables no definidas

Otro error común es intentar usar una variable que nunca se ha creado:

```python
print(nombre)
```

si nunca antes escribiste algo como:

```python
nombre = "Laura"
```

Python dirá algo como: `NameError: name 'nombre' is not defined`.

La solución: asegurarte de que la variable existe (se le asignó un valor) antes de usarla.

---

### 3.7 Pensamiento algorítmico sin matemáticas complicadas

“Algoritmo” puede sonar intimidante, pero en realidad significa:

> Conjunto finito de pasos ordenados para resolver un problema.

Es como una receta de cocina:

1. Tomar ingredientes.
2. Mezclarlos de cierta manera.
3. Cocinar a cierta temperatura.
4. Servir.

El pensamiento algorítmico consiste en entrenar tu mente para:

* Descomponer un problema en pasos pequeños.
* Ordenar esos pasos.
* Detectar repeticiones o decisiones.
* Traducir esos pasos a código.

Veamos un ejemplo muy simple: quieres un programa que pregunte tres notas y diga si el promedio es aprobado o no.

1. Definir el problema:

   * Entrada: tres notas numéricas.
   * Proceso: calcular el promedio.
   * Salida: mensaje “Aprobado” o “No aprobado”.

2. Escribir los pasos como receta:

   * Pedir la primera nota.
   * Pedir la segunda nota.
   * Pedir la tercera nota.
   * Calcular el promedio.
   * Si el promedio es mayor o igual a 6, mostrar “Aprobado”.
   * En caso contrario, mostrar “No aprobado”.

3. Traducir a Python:

```python
nota1 = float(input("Ingresa la primera nota: "))
nota2 = float(input("Ingresa la segunda nota: "))
nota3 = float(input("Ingresa la tercera nota: "))

promedio = (nota1 + nota2 + nota3) / 3

if promedio >= 6:
    print("Aprobado. Promedio:", promedio)
else:
    print("No aprobado. Promedio:", promedio)
```

No hay matemáticas avanzadas aquí, solo sumas, divisiones y una comparación. El desafío está más en pensar ordenadamente que en la complejidad matemática.

---

### 3.8 Dos mini ejercicios guiados

Para que empieces a ejercitar este pensamiento, veamos dos ejemplos con guía.

#### 3.8.1 Conversor de minutos a horas y minutos

Problema: dado un número de minutos, queremos expresar cuántas horas y minutos son.

1. Entrada: cantidad total de minutos (entero).
2. Proceso:

   * Horas = minutos_totales divididos por 60 (división entera).
   * Minutos_restantes = minutos_totales módulo 60.
3. Salida: mostrar “X horas y Y minutos”.

Código:

```python
minutos_totales = int(input("Ingresa la cantidad de minutos: "))

horas = minutos_totales // 60
minutos_restantes = minutos_totales % 60

print(minutos_totales, "minutos son", horas, "hora(s) y", minutos_restantes, "minuto(s).")
```

Aquí aparecen de nuevo entrada, proceso y salida de forma clara.

#### 3.8.2 Calculadora simple de precio con descuento

Problema: dado un precio y un porcentaje de descuento, calcular el precio final.

1. Entrada: precio original y porcentaje de descuento.
2. Proceso:

   * descuento = precio * porcentaje / 100
   * precio_final = precio - descuento
3. Salida: mostrar el precio final.

Código:

```python
precio = float(input("Precio original: "))
porcentaje = float(input("Porcentaje de descuento: "))

descuento = precio * porcentaje / 100
precio_final = precio - descuento

print("Descuento aplicado:", descuento)
print("Precio final:", precio_final)
```

De nuevo, nada de matemáticas avanzadas; solo aplicar el modelo entrada–proceso–salida y algo de sentido común.

---

### 3.9 Resumen del capítulo

En este capítulo:

* Entendiste que programar es diseñar y escribir una secuencia de instrucciones que transforman entradas en salidas, usando un lenguaje formal como Python.
* Conociste el modelo entrada–proceso–salida como forma de pensar cualquier programa, desde los más simples hasta los más complejos.
* Aprendiste qué es una variable: una “caja” con nombre en la memoria donde guardas datos que tu programa necesita mientras se ejecuta.
* Viste cómo imaginar la memoria como un conjunto de casilleros etiquetados y cómo la reasignación cambia el contenido de esas cajas.
* Revisaste operadores básicos y cómo construir expresiones que combinan variables y constantes.
* Identificaste errores típicos de principiantes: confundir asignación y comparación, mezclar tipos sin convertir, problemas de identación y uso de variables no definidas.
* Te acercaste al pensamiento algorítmico: descomponer problemas en pasos simples y ordenados, y luego traducir esa “receta” a código Python.
* Implementaste pequeños ejemplos prácticos (promedio de notas, conversor de minutos, descuento sobre un precio) que combinan entrada, cálculo y salida.

---

# Capítulo 4

## Tipos de datos: números, texto y booleanos

En los capítulos anteriores empezaste a escribir scripts sencillos y a pensar en términos de entrada–proceso–salida. Ahora necesitamos una pieza fundamental: entender con qué “materia prima” trabaja Python. Esa materia prima son los tipos de datos: números, texto y valores lógicos. En este capítulo verás cómo usar enteros, flotantes, cadenas y booleanos para modelar información del mundo real dentro de tus programas.

---

### 4.1 Números enteros (int)

Un número entero en Python representa valores sin parte decimal: 0, 1, -3, 42, 2024.

Ejemplos de enteros:

```python
edad = 30
cantidad_productos = 15
saldo_en_puntos = -20
```

Los enteros sirven para contar cosas, manejar índices de listas, trabajar con cantidades discretas (personas, unidades de productos, intentos, etc.).

Operaciones típicas con enteros:

```python
a = 10
b = 3

suma = a + b          # 13
resta = a - b         # 7
producto = a * b      # 30
division_entera = a // b  # 3
resto = a % b         # 1
potencia = a ** b     # 1000
```

La división entera (`//`) descarta la parte decimal, y el operador módulo (`%`) devuelve el resto de la división.

---

### 4.2 Números flotantes (float)

Los flotantes representan números con parte decimal: 3.14, -0.5, 10.0, 1.2345.

Ejemplos:

```python
precio = 19.99
temperatura = -3.5
altura = 1.68
```

Las operaciones aritméticas básicas funcionan igual:

```python
a = 10.0
b = 3.0

division = a / b          # 3.333...
suma = a + b              # 13.0
mezcla = 10 + 3.5         # 13.5
```

Python promociona a flotante cuando mezclas enteros y flotantes, para preservar la precisión.

#### 4.2.1 Precisión de los flotantes

Los flotantes se representan internamente en binario, lo que implica que algunas fracciones no se pueden representar exactamente. Ejemplo clásico:

```python
x = 0.1 + 0.2
print(x)          # 0.30000000000000004
```

Esto es normal en casi todos los lenguajes. La recomendación práctica es:

* No comparar flotantes con igualdad exacta cuando la precisión importa.
* Para muchos casos simples, basta con esta leve imprecisión; para finanzas estrictas, se usan tipos o librerías especiales.

---

### 4.3 Operaciones aritméticas básicas

Recapitulamos las operaciones principales, válidas tanto para enteros como para flotantes:

```python
x = 7
y = 2

print("x + y =", x + y)
print("x - y =", x - y)
print("x * y =", x * y)
print("x / y =", x / y)      # División real
print("x // y =", x // y)    # División entera
print("x % y =", x % y)      # Resto
print("x ** y =", x ** y)    # Potencia
```

Puedes usar estas operaciones para todo tipo de cálculos: descuentos, promedios, conversiones de unidades, etc.

---

### 4.4 Cadenas de texto (str)

Una cadena (string) es una secuencia de caracteres, usada para representar nombres, mensajes, descripciones, identificadores, entre otros.

```python
nombre = "Ana"
saludo = "Hola, mundo"
frase = 'Python es genial'
```

Python permite comillas dobles o simples para definir cadenas. Lo importante es ser consistente y cerrar con el mismo tipo de comillas con el que abriste.

#### 4.4.1 Concatenación y repetición

Puedes unir cadenas con `+` y repetirlas con `*`:

```python
nombre = "Ana"
mensaje = "Hola " + nombre + "!"
print(mensaje)   # Hola Ana!

eco = "Hola " * 3
print(eco)       # Hola Hola Hola 
```

Ten cuidado al concatenar texto y números: antes debes convertir el número a cadena con `str()`.

```python
edad = 30
mensaje = "Tienes " + str(edad) + " años."
print(mensaje)
```

---

### 4.5 Caracteres especiales y escapes

Dentro de una cadena muchas veces necesitas representar saltos de línea, comillas o caracteres especiales. Para eso se usan secuencias de escape:

* `\n` salto de línea.
* `\t` tabulador.
* `\"` comillas dobles.
* `\'` comillas simples.
* `\\` barra invertida.

Ejemplos:

```python
texto = "Línea 1\nLínea 2\nLínea 3"
print(texto)

ruta = "C:\\Usuarios\\Ana\\Documentos"
print(ruta)

frase = "Ella dijo: \"Python me gusta\""
print(frase)
```

Cuando imprimes estas cadenas, Python interpreta las secuencias de escape y muestra el resultado formateado.

---

### 4.6 Formateo moderno con f-strings

Una forma muy cómoda y legible de construir textos dinámicos es usando f-strings (strings literales formateadas), disponibles desde Python 3.6.

Sintaxis:

```python
nombre = "Carlos"
edad = 25

mensaje = f"Hola, {nombre}. Tienes {edad} años."
print(mensaje)
```

Dentro de las llaves `{}` puedes poner el nombre de variables o incluso expresiones:

```python
a = 10
b = 3
print(f"{a} dividido por {b} es {a / b:.2f}")
```

En este caso, `:.2f` indica que queremos mostrar el resultado con 2 decimales.

Otro ejemplo realista:

```python
producto = "Teclado mecánico"
precio = 59.99
stock = 12

descripcion = f"Producto: {producto} | Precio: ${precio} | Stock disponible: {stock}"
print(descripcion)
```

Las f-strings son clave para generar reportes, mensajes al usuario, logs y cualquier texto que combine variables.

---

### 4.7 Booleanos: True y False

Los booleanos representan valores lógicos: verdadero o falso.

En Python:

* `True` (con T mayúscula)
* `False` (con F mayúscula)

Se usan para expresar condiciones, resultados de comparaciones y estados lógicos.

```python
es_mayor_de_edad = True
tiene_descuento = False
```

Muchas expresiones devuelven un booleano:

```python
edad = 20
es_mayor = edad >= 18   # True
es_menor = edad < 18    # False

print(es_mayor)
print(es_menor)
```

---

### 4.8 Operadores de comparación y lógicos

Las comparaciones devuelven booleanos:

* `==` igual
* `!=` distinto
* `<` menor que
* `>` mayor que
* `<=` menor o igual que
* `>=` mayor o igual que

Ejemplos:

```python
a = 5
b = 7

print(a == b)   # False
print(a != b)   # True
print(a < b)    # True
print(a >= 5)   # True
```

Los operadores lógicos combinan booleanos:

* `and` (y lógico): True si ambas condiciones son True.
* `or` (o lógico): True si al menos una condición es True.
* `not` (no lógico): invierte el valor.

Ejemplos:

```python
edad = 20
tiene_entrada = True

puede_entrar = edad >= 18 and tiene_entrada
print(puede_entrar)   # True

es_nino = edad < 12
es_adolescente = edad >= 12 and edad < 18

print(es_nino or es_adolescente)  # False, tiene 20
print(not tiene_entrada)          # False
```

Estos operadores son la base de las decisiones que tomarán tus programas.

---

### 4.9 Modelar información del mundo real combinando tipos

En la práctica, tus programas representarán entidades del mundo real usando una combinación de tipos: números, texto y booleanos.

Imaginemos que modelas un usuario de una tienda en línea:

```python
nombre = "Laura"
apellido = "Gómez"
edad = 32
saldo = 150.75
es_cliente_premium = True

mensaje = f"Usuario: {nombre} {apellido} | Edad: {edad} | Saldo: ${saldo}"
print(mensaje)

if es_cliente_premium:
    print("Este usuario tiene beneficios premium.")
else:
    print("Este usuario es estándar.")
```

Aquí se combinan:

* Texto (nombre, apellido)
* Entero (edad)
* Flotante (saldo)
* Booleano (es_cliente_premium)

Otro ejemplo: sistema sencillo de acceso a un curso online:

```python
usuario = "Juan"
nivel = "intermedio"
curso_activo = True
porcentaje_avance = 45.5

print(f"Alumno: {usuario}")
print(f"Nivel: {nivel}")
print(f"Avance: {porcentaje_avance}%")

if curso_activo and porcentaje_avance < 100:
    print("El curso sigue en progreso.")
elif curso_activo and porcentaje_avance >= 100:
    print("El curso está completo.")
else:
    print("El curso no está activo.")
```

Observa cómo los booleanos permiten expresar estados y decisiones, mientras que texto y números describen los datos de forma más rica.

---

### 4.10 Conversión entre tipos (casting)

Es muy común necesitar convertir un dato de un tipo a otro, por ejemplo:

* Texto a entero.
* Entero a texto.
* Texto a flotante.

Funciones básicas:

* `int(valor)` convierte a entero (si es posible).
* `float(valor)` convierte a flotante.
* `str(valor)` convierte a cadena.

Ejemplos:

```python
# De texto a número
edad_texto = "30"
edad = int(edad_texto)

# De número a texto
precio = 19.99
precio_texto = str(precio)

# De texto a flotante
altura_texto = "1.75"
altura = float(altura_texto)

print(edad + 5)                   # 35
print("Precio:", precio_texto)    # Precio: 19.99
print("Altura:", altura)
```

Cuando lees datos con `input()`, siempre obtienes cadenas, así que casi siempre necesitarás convertir:

```python
a = int(input("Ingresa un número entero: "))
b = float(input("Ingresa un número flotante: "))

print(f"Suma: {a + b}")
```

---

### 4.11 Resumen del capítulo

En este capítulo:

* Conociste los tipos numéricos básicos: enteros (int) y flotantes (float), y aprendiste a usar las operaciones aritméticas fundamentales.
* Entendiste qué son las cadenas de texto (str), cómo concatenarlas, repetirlas y cómo manejar caracteres especiales mediante secuencias de escape.
* Descubriste el poder de las f-strings para construir mensajes claros y legibles que combinan variables y expresiones dentro de cadenas.
* Aprendiste qué son los booleanos (True y False), cómo se obtienen a partir de comparaciones y cómo combinarlos con operadores lógicos (and, or, not).
* Viste ejemplos de cómo combinar números, texto y booleanos para modelar entidades del mundo real: usuarios, cursos, estados de un sistema.
* Reforzaste la importancia del casting entre tipos, especialmente al leer datos desde la entrada de usuario.

---

# Capítulo 5

## Colecciones I: listas y tuplas

En los capítulos anteriores trabajamos con datos “sueltos”: un número, una cadena, un booleano. En programas reales, casi nunca manejas un solo valor; normalmente trabajas con **conjuntos de datos**: una lista de alumnos, una serie de precios, una colección de rutas de archivos, etc. Para eso Python ofrece varios tipos de colecciones. En este capítulo veremos las dos más básicas: **listas** y **tuplas**.

---

### 5.1 Qué es una colección

Una colección es un tipo de dato que agrupa varios valores bajo una misma “variable contenedora”. Algunos ejemplos de colecciones en la vida real:

* Una lista de tareas.
* Un conjunto de productos en un carrito de compras.
* Una serie de lecturas de temperatura de una semana.

En Python, las listas y tuplas son colecciones **ordenadas**: los elementos tienen una posición (índice) y se mantienen en un orden concreto.

---

### 5.2 Listas: la colección flexible por excelencia

Una **lista** es una colección ordenada y **mutable**, es decir, puedes agregar, quitar y modificar elementos después de crearla. Se escribe entre corchetes `[]`.

```python
vacia = []
numeros = [10, 20, 30, 40]
nombres = ["Ana", "Juan", "Lucía"]
mezcla = [1, "dos", 3.5, True]
```

Python permite mezclar tipos dentro de una misma lista, aunque en muchos casos es recomendable mantener cierta coherencia (por ejemplo, una lista de precios, una lista de nombres).

---

### 5.3 Acceso por índice

Cada elemento de la lista tiene un índice, empezando en 0.

```python
frutas = ["manzana", "banana", "naranja", "pera"]

print(frutas[0])  # manzana
print(frutas[1])  # banana
print(frutas[3])  # pera
```

Si intentas acceder a un índice que no existe:

```python
print(frutas[10])
```

obtendrás un error `IndexError`. Por eso es importante conocer la longitud de la lista:

```python
print(len(frutas))  # 4
```

#### 5.3.1 Índices negativos

Python permite índices negativos para contar desde el final:

```python
print(frutas[-1])  # pera (último)
print(frutas[-2])  # naranja
```

Esto es útil para acceder al final de la lista sin tener que calcular `len(frutas) - 1`.

---

### 5.4 Slicing: obtener sublistas

El **slicing** permite obtener una parte de la lista usando la notación `lista[inicio:fin]` (fin no incluido).

```python
frutas = ["manzana", "banana", "naranja", "pera", "kiwi"]

print(frutas[1:4])   # ["banana", "naranja", "pera"]
print(frutas[:3])    # ["manzana", "banana", "naranja"]
print(frutas[2:])    # ["naranja", "pera", "kiwi"]
print(frutas[:])     # copia de toda la lista
```

También puedes usar un paso opcional `lista[inicio:fin:paso]`:

```python
print(frutas[0:5:2])  # ["manzana", "naranja", "kiwi"]
```

El slicing es una herramienta muy poderosa para manipular colecciones sin escribir bucles explícitos.

---

### 5.5 Mutabilidad: modificar una lista

Las listas son **mutables**: puedes cambiar elementos existentes.

```python
numeros = [10, 20, 30]
numeros[1] = 200
print(numeros)   # [10, 200, 30]
```

También puedes modificar sublistas con slicing:

```python
letras = ["a", "b", "c", "d", "e"]
letras[1:4] = ["X", "Y", "Z"]
print(letras)    # ["a", "X", "Y", "Z", "e"]
```

Esta mutabilidad permite actualizar datos sin crear una nueva lista, algo muy útil en muchos algoritmos.

---

### 5.6 Métodos esenciales de listas

Las listas tienen muchos métodos incorporados. Veamos algunos de los más importantes.

#### 5.6.1 append: agregar al final

`append` añade un elemento al final de la lista.

```python
tareas = ["leer", "escribir"]
tareas.append("probar código")
print(tareas)  # ["leer", "escribir", "probar código"]
```

#### 5.6.2 sort: ordenar la lista

`sort` ordena la lista en el lugar (modifica la lista original).

```python
numeros = [5, 2, 9, 1]
numeros.sort()
print(numeros)  # [1, 2, 5, 9]
```

También puedes ordenar cadenas:

```python
nombres = ["Lucía", "Ana", "Pedro"]
nombres.sort()
print(nombres)  # ["Ana", "Lucía", "Pedro"]
```

Y puedes ordenar en orden descendente:

```python
numeros = [5, 2, 9, 1]
numeros.sort(reverse=True)
print(numeros)  # [9, 5, 2, 1]
```

#### 5.6.3 reverse: invertir el orden

`reverse` invierte la lista tal cual está.

```python
letras = ["a", "b", "c", "d"]
letras.reverse()
print(letras)  # ["d", "c", "b", "a"]
```

Ten en cuenta la diferencia entre `sort(reverse=True)` (ordena de mayor a menor) y `reverse()` (simplemente da vuelta el orden actual, sin reordenar por valor).

---

### 5.7 Otros métodos útiles (vista rápida)

Aunque el foco del capítulo está en `append`, `sort` y `reverse`, es útil conocer otros métodos frecuentes:

```python
lista = [10, 20, 30]

lista.append(40)      # agrega 40 al final
lista.insert(1, 15)   # inserta 15 en el índice 1
lista.remove(20)      # elimina la primera aparición de 20
ultimo = lista.pop()  # quita y devuelve el último elemento
indice = lista.index(30)  # devuelve el índice donde está 30
```

Los veremos más en detalle cuando avancemos en ejercicios más complejos, pero conviene que los tengas en el radar.

---

### 5.8 Tuplas: colecciones inmutables

Una **tupla** es similar a una lista, pero **inmutable**: una vez creada, no puedes cambiar sus elementos (no puedes agregar, borrar ni reasignar elementos). Se escribe entre paréntesis `()`.

```python
coordenada = (10, 20)
colores = ("rojo", "verde", "azul")
datos_persona = ("Ana", 30, "Argentina")
```

Puedes acceder por índice igual que con listas:

```python
print(coordenada[0])  # 10
print(colores[2])     # azul
```

También puedes usar slicing:

```python
print(colores[0:2])   # ("rojo", "verde")
```

Pero si intentas modificar:

```python
coordenada[0] = 50
```

obtendrás un error `TypeError`, porque las tuplas son inmutables.

---

### 5.9 ¿Para qué sirve una tupla si no se puede modificar?

Puede parecer una desventaja, pero la inmutabilidad tiene sentido en varios escenarios:

1. Datos que no deben cambiar
   Si algo conceptualmente es fijo (por ejemplo, una fecha, una coordenada, una configuración), usar una tupla refuerza la idea de que no se modificará por accidente.

2. Claves en estructuras más complejas
   Algunas estructuras que veremos más adelante (como diccionarios) permiten usar tuplas como claves, pero no listas, justamente porque las tuplas son inmutables.

3. Mejor semántica
   A veces, usas tupla para indicar que esa colección representa un “paquete fijo” de información. Por ejemplo, un resultado `(x, y)` de una función que devuelve dos valores.

Ejemplo de retorno múltiple con tupla:

```python
def dividir_y_resto(a, b):
    cociente = a // b
    resto = a % b
    return cociente, resto  # en realidad devuelve una tupla

c, r = dividir_y_resto(17, 5)
print("Cociente:", c)
print("Resto:", r)
```

Aquí, `dividir_y_resto` devuelve una tupla `(cociente, resto)` que desempaquetamos en dos variables.

---

### 5.10 Listas versus tuplas: criterios de elección

En muchos casos, tanto una lista como una tupla “funcionan”, pero elegir una u otra comunica una intención.

Regla general:

* Usa **listas** cuando:

  * El contenido puede cambiar en el tiempo.
  * Vas a agregar o quitar elementos.
  * El orden importa y puede evolucionar.

* Usa **tuplas** cuando:

  * El contenido es fijo o conceptualmentre inmutable.
  * Estás representando un registro pequeño y estable (por ejemplo, una coordenada, una fecha, un resultado de función).
  * Quieres poder usar esa colección como clave o elemento de otras estructuras que requieran inmutabilidad.

Ejemplos:

```python
# Lista: tareas que cambian a lo largo del día
tareas = ["leer", "escribir"]
tareas.append("probar código")

# Tupla: coordenadas de un punto en un mapa
punto = (40.7128, -74.0060)  # latitud, longitud
```

Otro uso típico: tuplas como “constantes” de opciones:

```python
ESTADOS_VALIDOS = ("pendiente", "en_proceso", "finalizado")

estado_actual = "pendiente"
if estado_actual in ESTADOS_VALIDOS:
    print("Estado válido")
```

---

### 5.11 Recorrer listas y tuplas con bucles

Tanto las listas como las tuplas son **iterables**, lo que significa que puedes recorrer sus elementos con un bucle `for`.

```python
frutas = ["manzana", "banana", "naranja"]

for fruta in frutas:
    print("Hoy voy a comer:", fruta)
```

Con tuplas:

```python
punto = (10, 20)

for valor in punto:
    print("Componente:", valor)
```

Si necesitas tanto el índice como el valor, puedes usar `enumerate`:

```python
nombres = ["Ana", "Juan", "Lucía"]

for indice, nombre in enumerate(nombres):
    print(f"Índice {indice}: {nombre}")
```

Esto es muy común cuando trabajes con listas de datos que quieras mostrar, procesar o transformar.

---

### 5.12 Ejemplo práctico: lista de precios

Veamos un ejemplo que combine creación, acceso, modificación y ordenamiento de listas.

Queremos un pequeño script que:

1. Pida al usuario varios precios.
2. Los guarde en una lista.
3. Muestre la lista original.
4. Muestre los precios ordenados de menor a mayor.
5. Muestre los precios ordenados de mayor a menor.

Código:

```python
precios = []

cantidad = int(input("¿Cuántos precios vas a ingresar? "))

for i in range(cantidad):
    valor = float(input(f"Precio {i + 1}: "))
    precios.append(valor)

print("Lista original de precios:", precios)

precios_asc = precios.copy()
precios_asc.sort()
print("Precios de menor a mayor:", precios_asc)

precios_desc = precios.copy()
precios_desc.sort(reverse=True)
print("Precios de mayor a menor:", precios_desc)
```

Observa algunos puntos clave:

* Usamos `append` para construir la lista dinámicamente.
* Usamos `copy()` para no modificar la lista original al ordenar.
* Empleamos `sort` y el parámetro `reverse=True`.

---

### 5.13 Ejemplo práctico: tupla de parámetros de conexión

Supongamos que quieres representar la configuración básica para conectarte a una base de datos: host, puerto, usuario.

Como estos valores suelen ser fijos durante la ejecución, tiene sentido usar una tupla:

```python
config_db = ("localhost", 5432, "usuario_app")

host = config_db[0]
puerto = config_db[1]
usuario = config_db[2]

print(f"Conectando a {host}:{puerto} como {usuario}")
```

Podrías usar una lista, sí, pero la tupla transmite mejor la idea de que se trata de un conjunto de parámetros fijo. Más adelante, cuando introduzcamos diccionarios y objetos, veremos otras formas más expresivas de modelar estas estructuras.

---

### 5.14 Resumen del capítulo

En este capítulo:

* Introdujiste el concepto de colección como agrupación ordenada de valores.
* Aprendiste a crear listas, acceder a sus elementos mediante índices (positivos y negativos) y obtener sublistas usando slicing.
* Descubriste la mutabilidad de las listas y cómo modificar elementos individuales o grupos de elementos.
* Practicaste con métodos esenciales de listas: `append` para agregar elementos al final, `sort` para ordenar y `reverse` para invertir el orden.
* Conociste las tuplas como colecciones ordenadas e inmutables, entraste en sus usos típicos y comprendiste por qué tiene sentido que algunos datos no se modifiquen.
* Viste criterios claros para elegir entre listas y tuplas según el contexto y la intención de tu programa.
* Recorriste listas y tuplas con bucles `for`, usando también `enumerate` para acceder a índices y valores de forma simultánea.
* Implementaste ejemplos prácticos que combinan todos estos conceptos: una lista de precios que se ordena en distintos sentidos y una tupla de configuración para representar parámetros fijos.

---

# Capítulo 6

## Colecciones II: diccionarios y conjuntos

En el capítulo anterior trabajaste con listas y tuplas, que te permiten agrupar datos ordenados. Ahora avanzaremos hacia dos estructuras igual de fundamentales: **diccionarios** y **conjuntos**. Los diccionarios modelan relaciones clave–valor (como un pequeño “mini JSON”), mientras que los conjuntos te permiten trabajar con colecciones sin duplicados y aplicar operaciones de teoría de conjuntos: unión, intersección, diferencia. Con estas herramientas podrás construir contadores de palabras, agrupar datos y crear pequeñas bases de conocimiento dentro de tus programas.

---

### 6.1 Diccionarios: pares clave–valor

Un **diccionario** (`dict`) es una colección que asocia claves con valores. A diferencia de una lista, donde accedes por índice numérico, en un diccionario accedes por clave.

Sintaxis básica:

```python
persona = {
    "nombre": "Ana",
    "edad": 30,
    "pais": "Argentina"
}
```

Aquí:

* `"nombre"`, `"edad"`, `"pais"` son las **claves**.
* `"Ana"`, `30`, `"Argentina"` son los **valores**.

Puedes pensar en un diccionario como una agenda donde buscas información por el nombre de la clave, no por posición.

---

### 6.2 Acceso, inserción y modificación

Acceder a un valor por su clave:

```python
print(persona["nombre"])  # Ana
print(persona["edad"])    # 30
```

Si intentas acceder a una clave que no existe:

```python
print(persona["ciudad"])
```

obtendrás un `KeyError`. Para evitarlo, es común usar `get`:

```python
ciudad = persona.get("ciudad", "Sin especificar")
print(ciudad)  # Sin especificar
```

Agregar o modificar valores es muy sencillo:

```python
persona["ciudad"] = "Buenos Aires"   # agrega nueva clave
persona["edad"] = 31                 # modifica valor existente

print(persona)
```

Eliminar una clave:

```python
del persona["pais"]
print(persona)
```

---

### 6.3 Iterar sobre diccionarios

Al recorrer un diccionario con un `for`, por defecto obtienes las claves:

```python
persona = {
    "nombre": "Ana",
    "edad": 31,
    "ciudad": "Buenos Aires"
}

for clave in persona:
    print("Clave:", clave, "Valor:", persona[clave])
```

Python también ofrece métodos específicos:

* `keys()` devuelve una vista de todas las claves.
* `values()` devuelve una vista de todos los valores.
* `items()` devuelve pares `(clave, valor)`.

Ejemplos:

```python
print("Claves:")
for clave in persona.keys():
    print(clave)

print("Valores:")
for valor in persona.values():
    print(valor)

print("Pares clave-valor:")
for clave, valor in persona.items():
    print(clave, "->", valor)
```

Usar `items()` es muy cómodo cuando necesitas tanto la clave como el valor en cada iteración.

---

### 6.4 Diccionarios como pequeñas bases de conocimiento

Puedes usar diccionarios para representar pequeñas bases de conocimiento. Por ejemplo, un diccionario de códigos de país:

```python
paises = {
    "AR": "Argentina",
    "ES": "España",
    "MX": "México",
    "CL": "Chile"
}

codigo = input("Ingresa código de país (AR, ES, MX, CL): ").upper()

if codigo in paises:
    print("País:", paises[codigo])
else:
    print("Código no reconocido.")
```

Este patrón es muy útil:

* Clave: un identificador (código, nombre corto, etc.).
* Valor: información asociada (descripción, datos detallados, parámetros).

Otro ejemplo: tabla de impuestos por categoría:

```python
impuestos_por_categoria = {
    "alimentos": 0.10,
    "electronica": 0.21,
    "libros": 0.05
}

categoria = input("Categoría del producto: ").lower()
precio = float(input("Precio base: "))

tasa = impuestos_por_categoria.get(categoria)

if tasa is None:
    print("Categoría desconocida.")
else:
    impuesto = precio * tasa
    total = precio + impuesto
    print(f"Impuesto: {impuesto}, Total: {total}")
```

Aquí, un diccionario reemplaza lo que de otro modo serían varias estructuras separadas o una larga cadena de condicionales.

---

### 6.5 Conjuntos (set): colecciones sin duplicados

Un **conjunto** (`set`) es una colección desordenada de elementos únicos. No importa el orden, y no puede haber duplicados.

Sintaxis:

```python
vacio = set()
numeros = {1, 2, 3, 3, 2}
print(numeros)  # {1, 2, 3}
```

Aunque escribas duplicados, el conjunto solo guarda una vez cada elemento.

Caso típico: eliminar duplicados de una lista:

```python
lista_con_duplicados = [1, 2, 2, 3, 3, 3, 4]
conjunto = set(lista_con_duplicados)
lista_sin_duplicados = list(conjunto)

print(lista_sin_duplicados)  # el orden puede variar
```

Ten en cuenta que los conjuntos no preservan el orden original. Si necesitas orden y no duplicados, luego deberás ordenar explícitamente.

---

### 6.6 Operaciones de conjuntos

Los conjuntos implementan operaciones de teoría de conjuntos: unión, intersección, diferencia, etc.

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
```

* Unión: elementos que están en `a` o en `b` (o ambos).

```python
union = a | b
print("Unión:", union)  # {1, 2, 3, 4, 5, 6}
```

* Intersección: elementos que están en `a` y en `b`.

```python
interseccion = a & b
print("Intersección:", interseccion)  # {3, 4}
```

* Diferencia: elementos que están en `a` pero no en `b`.

```python
solo_a = a - b
print("Solo en a:", solo_a)  # {1, 2}

solo_b = b - a
print("Solo en b:", solo_b)  # {5, 6}
```

* Diferencia simétrica: elementos que están en un conjunto o en el otro, pero no en ambos.

```python
dif_simetrica = a ^ b
print("Diferencia simétrica:", dif_simetrica)  # {1, 2, 5, 6}
```

Estas operaciones son muy útiles para comparar grupos de elementos (usuarios de sistemas, permisos, listas de correos, etc.).

---

### 6.7 Sets para eliminar duplicados en datos reales

Imagina que tienes una lista de correos electrónicos de usuarios, algunos repetidos:

```python
emails = [
    "ana@example.com",
    "juan@example.com",
    "ana@example.com",
    "lucia@example.com",
    "juan@example.com"
]

unicos = set(emails)
print("Correos únicos:", unicos)
```

Si luego quieres volver a una lista y ordenarla:

```python
emails_limpios = sorted(list(unicos))
print("Correos únicos ordenados:", emails_limpios)
```

Patrón típico:

1. Convierte lista a set para quitar duplicados.
2. Convierte set a lista si necesitas orden o indexación.
3. Opcionalmente ordena con `sorted()`.

---

### 6.8 Caso práctico I: contar palabras

Contar palabras es un ejercicio clásico que combina diccionarios y procesamiento de texto.

Descripción del problema:

* Entrada: una cadena de texto.
* Proceso:

  * Dividir el texto en palabras.
  * Contar cuántas veces aparece cada palabra.
* Salida: diccionario con palabra → cantidad.

Código simple:

```python
texto = input("Ingresa un texto: ")

palabras = texto.lower().split()
frecuencias = {}

for palabra in palabras:
    if palabra in frecuencias:
        frecuencias[palabra] += 1
    else:
        frecuencias[palabra] = 1

print("Frecuencia de palabras:")
for palabra, cantidad in frecuencias.items():
    print(palabra, "->", cantidad)
```

Notas:

* `lower()` homogeniza el texto a minúsculas para no contar “Python” y “python” como palabras distintas.
* `split()` separa por espacios en blanco. En contextos reales, quizás quieras limpiar signos de puntuación, pero como ejercicio es suficiente.
* Usamos un diccionario `frecuencias` donde las claves son palabras y los valores son contadores.

---

### 6.9 Caso práctico II: agrupar datos por categoría

Supón que tienes una lista de productos con su categoría y quieres agruparlos. Podrías usar un diccionario donde la clave es la categoría y el valor es una lista de productos en esa categoría.

```python
productos = [
    ("manzana", "fruta"),
    ("banana", "fruta"),
    ("zanahoria", "verdura"),
    ("tomate", "verdura"),
    ("leche", "lacteo")
]

agrupados = {}

for nombre, categoria in productos:
    if categoria not in agrupados:
        agrupados[categoria] = []
    agrupados[categoria].append(nombre)

for categoria, items in agrupados.items():
    print(f"Categoría: {categoria}")
    print("Productos:", items)
    print("---")
```

Aquí combinamos:

* Tuplas en la lista original para representar productos.
* Diccionario para agrupar por categoría.
* Listas como contenedores de productos en cada categoría.

Este patrón de “agrupar por” es muy frecuente en análisis de datos, reportes y construcción de estructuras más complejas.

---

### 6.10 Caso práctico III: sets para comparar grupos

Imagina que tienes dos cursos online y quieres saber:

* Qué estudiantes están en ambos cursos.
* Qué estudiantes están solo en el curso A.
* Qué estudiantes están solo en el curso B.

Usando conjuntos:

```python
curso_a = {"ana", "juan", "lucia", "pedro"}
curso_b = {"juan", "maria", "lucia", "sofia"}

en_ambos = curso_a & curso_b
solo_a = curso_a - curso_b
solo_b = curso_b - curso_a

print("Estudiantes en ambos cursos:", en_ambos)
print("Solo en curso A:", solo_a)
print("Solo en curso B:", solo_b)
```

Con muy pocas líneas de código puedes responder preguntas que serían mucho más engorrosas usando solo listas, especialmente si hay muchos elementos o duplicados.

---

### 6.11 Resumen del capítulo

En este capítulo:

* Introdujiste los diccionarios como colecciones clave–valor, una herramienta central para representar entidades, configuraciones y pequeñas bases de conocimiento dentro de tus programas.
* Aprendiste a acceder, insertar y modificar entradas en diccionarios, a usar `get` para evitar errores de clave inexistente y a recorrer claves, valores y pares con `keys()`, `values()` e `items()`.
* Viste cómo los diccionarios pueden reemplazar largas estructuras condicionales y servir como tablas de consulta para parámetros, impuestos, códigos y descripciones.
* Conociste los conjuntos (sets) como colecciones sin duplicados, desordenadas, ideales para eliminar repeticiones y para comparar grupos de elementos mediante operaciones de unión, intersección, diferencia y diferencia simétrica.
* Practicaste el uso de sets para limpiar listas de elementos repetidos y para responder preguntas sobre estudiantes, listas de correos y otros grupos.
* Implementaste casos prácticos que combinan estos conceptos: un contador de palabras con diccionarios, un agrupador de productos por categoría y un comparador de estudiantes usando conjuntos.

---

# Capítulo 7

## Operadores, expresiones y precedencia

En capítulos anteriores ya usamos operadores sin detenernos demasiado en su clasificación y comportamiento. A medida que tus programas crecen, las expresiones que escribes se vuelven más complejas y aparece un tema crucial: entender cómo Python evalúa cada parte, en qué orden y qué ocurre cuando combinas distintos operadores. En este capítulo veremos operadores aritméticos, de comparación, lógicos, asignaciones compuestas, el orden de evaluación y, sobre todo, cómo escribir expresiones legibles y depurar cálculos cuando algo no da el resultado esperado.

---

### 7.1 Operadores aritméticos

Los operadores aritméticos son los que aplicas a números (enteros y flotantes) para realizar cálculos.

Operadores principales:

* `+` suma
* `-` resta
* `*` multiplicación
* `/` división real
* `//` división entera
* `%` resto (módulo)
* `**` potencia

Ejemplos simples:

```python
a = 10
b = 3

print(a + b)    # 13
print(a - b)    # 7
print(a * b)    # 30
print(a / b)    # 3.333...
print(a // b)   # 3
print(a % b)    # 1
print(a ** b)   # 1000
```

Es importante distinguir:

* `a / b` siempre devuelve un flotante.
* `a // b` realiza división entera, útil para cálculos donde la parte fraccionaria no tiene sentido (por ejemplo, cantidad de cajas completas).

---

### 7.2 Operadores de comparación

Los operadores de comparación devuelven un valor booleano (`True` o `False`). Son la base de las decisiones en tus programas.

Principales operadores:

* `==` igual
* `!=` distinto
* `<` menor que
* `>` mayor que
* `<=` menor o igual
* `>=` mayor o igual

Ejemplos:

```python
x = 5
y = 8

print(x == y)   # False
print(x != y)   # True
print(x < y)    # True
print(x >= 5)   # True
```

También funcionan con cadenas, comparando según el orden lexicografico:

```python
print("Ana" == "Ana")    # True
print("Ana" < "Carlos")  # True (segun orden alfabetico)
print("zorro" > "zapato")  # True o False segun orden exacto
```

En la práctica, es importante recordar que `==` compara valores y `=` asigna. Son cosas distintas.

---

### 7.3 Operadores logicos

Los operadores logicos permiten combinar condiciones booleanas:

* `and` (y logico): True si ambas condiciones son True.
* `or` (o logico): True si al menos una condicion es True.
* `not` (no logico): invierte el valor.

Ejemplos:

```python
edad = 20
tiene_entrada = True

puede_entrar = edad >= 18 and tiene_entrada
print(puede_entrar)  # True

es_nino = edad < 12
es_adolescente = edad >= 12 and edad < 18

print(es_nino or es_adolescente)  # False
print(not tiene_entrada)          # False
```

Puedes combinarlos con comparaciones:

```python
nota = 7

aprobado = nota >= 6 and nota <= 10
print("Aprobado:", aprobado)
```

---

### 7.4 Asignaciones compuestas

Las asignaciones compuestas son una forma abreviada de actualizar una variable usando su valor actual. En lugar de escribir:

```python
contador = contador + 1
```

puedes escribir:

```python
contador += 1
```

Operadores de asignacion compuesta mas comunes:

* `+=` suma y asigna
* `-=` resta y asigna
* `*=` multiplica y asigna
* `/=` divide y asigna
* `//=` division entera y asigna
* `%=` modulo y asigna
* `**=` potencia y asigna

Ejemplo:

```python
x = 10

x += 5   # x = x + 5  -> 15
x -= 3   # x = x - 3  -> 12
x *= 2   # x = x * 2  -> 24
x //= 4  # x = x // 4 -> 6
x **= 2  # x = x ** 2 -> 36

print(x)
```

Estas formas abreviadas son especialmente utiles en acumuladores y contadores dentro de bucles.

---

### 7.5 Precedencia de operadores: quien se evalua primero

Cuando escribes una expresion con varios operadores, Python no evalua todo de izquierda a derecha sin criterio. Existe un orden de precedencia. En terminos generales:

1. Parentesis `( )`
2. Potencia `**`
3. Signos unarios `+x`, `-x`
4. Multiplicacion, division, modulo, division entera `*`, `/`, `%`, `//`
5. Suma y resta `+`, `-`
6. Comparaciones `<`, `>`, `<=`, `>=`, `==`, `!=`
7. Not logico `not`
8. And logico `and`
9. Or logico `or`

Veamos un ejemplo:

```python
resultado = 10 + 2 * 3
print(resultado)  # 16
```

No es 36 porque primero se evalua `2 * 3 = 6` y luego `10 + 6`.

Otro ejemplo:

```python
resultado = (10 + 2) * 3
print(resultado)  # 36
```

Los parentesis cambian el orden de evaluacion: primero se realiza la suma, luego la multiplicacion.

---

### 7.6 Precedencia con operadores logicos y comparaciones

Cuando mezclas comparaciones y operadores logicos, tambien interviene la precedencia.

Por ejemplo:

```python
edad = 20
puntaje = 80

condicion = edad >= 18 and puntaje > 70 or puntaje == 100
print(condicion)
```

El orden es:

1. Comparaciones: `edad >= 18`, `puntaje > 70`, `puntaje == 100`.
2. `and` se evalua antes que `or`.

Equivalente explicito:

```python
condicion = (edad >= 18 and puntaje > 70) or (puntaje == 100)
```

Si quieres un comportamiento distinto, debes usar parentesis. Ejemplo:

```python
condicion = edad >= 18 and (puntaje > 70 or puntaje == 100)
```

Esto ya expresa otra logica: exigir que la persona sea mayor de edad y ademas tenga un puntaje por encima de 70 o perfecto.

La regla practica es simple: cuando la expresion mezcla varios operadores y el significado importa, usa parentesis para dejar clara tu intencion, aunque Python pudiera deducirlo por precedencia.

---

### 7.7 Cortocircuito en operadores logicos

Python aplica una optimizacion llamada “cortocircuito” en `and` y `or`:

* En `A and B`: si `A` es False, no evalua `B`.
* En `A or B`: si `A` es True, no evalua `B`.

Esto permite escribir patrones como:

```python
usuario = None

if usuario is not None and usuario.is_active:
    print("Usuario activo")
```

Si `usuario` es `None`, Python no evaluara `usuario.is_active` porque ya sabe que el `and` sera False. Esto evita errores de acceso a atributos.

Otro ejemplo:

```python
def division_segura(a, b):
    return b != 0 and (a / b) or None

print(division_segura(10, 2))  # 5.0
print(division_segura(10, 0))  # None
```

El truco anterior utiliza el hecho de que:

* Si `b != 0` es False, la expresion `b != 0 and (a / b)` da False, y luego el `or` devuelve `None`.
* Si `b != 0` es True, se evalua `(a / b)` y luego `True and valor` devuelve el valor. El `or` no se evalua.

Este tipo de patrones se usa, pero puede ser menos legible para principiantes. Es preferible escribirlo mas claro:

```python
def division_segura(a, b):
    if b == 0:
        return None
    return a / b
```

---

### 7.8 Escribir expresiones legibles

Que una expresion sea valida para Python no significa que sea clara para un ser humano. Algunas recomendaciones:

1. No abuses de la longitud
   Expresiones muy largas son dificiles de leer. Es mejor dividir:

   ```python
   # Poco legible
   descuento_total = precio_base * 0.1 if cliente_vip and compra_mayorista or tiene_cupon else 0

   # Mas claro
   aplica_descuento = (cliente_vip and compra_mayorista) or tiene_cupon
   if aplica_descuento:
       descuento_total = precio_base * 0.1
   else:
       descuento_total = 0
   ```

2. Usa variables intermedias con nombres descriptivos
   En lugar de meter toda la logica en una sola linea, introduce pasos:

   ```python
   es_mayor_de_edad = edad >= 18
   tiene_permiso = permiso_firmado or es_tutor
   puede_entrar = es_mayor_de_edad and tiene_permiso
   ```

3. Usa parentesis incluso cuando no son estrictamente necesarios
   Esto hace que la intencion sea obvia:

   ```python
   puede_comprar = (saldo >= precio) and (not cuenta_bloqueada)
   ```

---

### 7.9 Depurar calculos complejos

Cuando una expresion da un resultado inesperado, conviene desarmarla paso a paso. Algunas estrategias:

#### 7.9.1 Imprimir subexpresiones

Supongamos:

```python
resultado = (a + b * c) / (d - e)
```

Si no estas seguro del valor, puedes desglosar:

```python
parte1 = a + b * c
parte2 = d - e
print("parte1:", parte1)
print("parte2:", parte2)
resultado = parte1 / parte2
print("resultado:", resultado)
```

Esto te permite ver donde se desvian los valores.

#### 7.9.2 Usar valores de prueba simples

Cuando depuras, es mejor usar numeros pequeños y faciles de seguir:

```python
a = 2
b = 3
c = 4
d = 10
e = 5
```

Asi puedes calcular mentalmente y verificar que el programa coincide con tu razonamiento.

#### 7.9.3 Verificar la precedencia con parentesis

Si no estas seguro de como Python esta evaluando una expresion, agrega parentesis para forzar el orden deseado y observar si el resultado cambia. Si cambia, es señal de que la precedencia no era la que imaginabas.

Ejemplo:

```python
expr1 = 10 + 2 * 3
expr2 = (10 + 2) * 3

print(expr1)  # 16
print(expr2)  # 36
```

---

### 7.10 Un ejemplo completo: calculo de sueldo

Veamos un caso practico que combina operadores aritmeticos, comparaciones, logicos y asignaciones compuestas.

Problema:

* Dado un sueldo base, cantidad de horas extra y una tarifa por hora extra, calcular el sueldo final aplicando:

  * Pago de horas extra.
  * Descuento de impuestos si supera cierto umbral.

Supongamos:

* Sueldo base: 1000
* Horas extra: 5
* Tarifa extra: 20
* Si el sueldo bruto (base + extras) es mayor que 1500, se aplica impuesto del 10 por ciento.

Codigo:

```python
sueldo_base = float(input("Sueldo base: "))
horas_extra = float(input("Horas extra: "))
tarifa_extra = float(input("Tarifa por hora extra: "))

pago_extra = horas_extra * tarifa_extra
sueldo_bruto = sueldo_base + pago_extra

aplica_impuesto = sueldo_bruto > 1500
if aplica_impuesto:
    impuesto = sueldo_bruto * 0.10
else:
    impuesto = 0.0

sueldo_neto = sueldo_bruto - impuesto

print(f"Sueldo bruto: {sueldo_bruto}")
print(f"Impuesto: {impuesto}")
print(f"Sueldo neto: {sueldo_neto}")
```

Podrias abreviarlo usando operadores compuestos:

```python
sueldo_neto = sueldo_base
sueldo_neto += pago_extra
if sueldo_neto > 1500:
    sueldo_neto -= sueldo_neto * 0.10
```

La version larga, sin embargo, es mas clara para fines didacticos y de depuracion.

---

### 7.11 Resumen del capitulo

En este capitulo:

* Repasaste los operadores aritmeticos y su uso sobre enteros y flotantes, incluyendo division real, division entera, modulo y potencia.
* Profundizaste en los operadores de comparacion y en como devuelven valores booleanos que se convierten en la base de las decisiones en tus programas.
* Reforzaste el uso de operadores logicos `and`, `or` y `not`, y viste como combinarlos con comparaciones para expresar condiciones complejas.
* Conociste las asignaciones compuestas (`+=`, `-=`, `*=`, etc.) como atajo para actualizar variables basadas en su valor actual, un patron muy habitual en contadores y acumuladores.
* Revisaste la tabla de precedencia de operadores y entendiste por que los parentesis son tus aliados para aclarar la intencion y evitar sorpresas en el orden de evaluacion.
* Descubriste el concepto de cortocircuito en los operadores logicos, que permite evitar evaluaciones innecesarias e incluso errores al trabajar con valores nulos.
* Viste buenas practicas para escribir expresiones legibles: uso de variables intermedias, parentesis explicitos y evitar lineas demasiado densas.
* Practicaste estrategias para depurar calculos complejos, como descomponer expresiones, probar con valores simples e imprimir resultados intermedios.
* Implementaste un ejemplo completo de calculo de sueldo que integra operadores aritmeticos, logicos, comparaciones y asignaciones compuestas.

---

# Capítulo 8

## Control de flujo I: condicionales anidados

Hasta ahora escribiste programas que calculan cosas y muestran resultados, pero sin tomar caminos diferentes según las circunstancias. En la vida real, casi todas las decisiones dependen de condiciones: si llueve, llevo paraguas; si no, voy liviano. En programación, esa capacidad de elegir caminos se implementa con **estructuras de control de flujo**, y las más básicas son los condicionales: `if`, `elif`, `else`. En este capítulo aprenderás a usarlos con soltura, a anidarlos de forma legible, a respetar la sangría (identación) y a construir pequeños árboles de decisión que implementen reglas de negocio cercanas a la vida diaria.

---

### 8.1 El condicional básico: `if`

La forma más simple de un condicional es:

```python
if condicion:
    # bloque de código
    # que se ejecuta solo si la condicion es True
```

La `condicion` es cualquier expresión que se evalúe a `True` o `False` (normalmente una comparación o una combinación de comparaciones).

Ejemplo:

```python
edad = int(input("¿Cuántos años tienes? "))

if edad >= 18:
    print("Eres mayor de edad.")
```

Si la condición `edad >= 18` es verdadera, el programa ejecuta el bloque indentado. Si es falsa, ignora ese bloque y continúa con lo siguiente.

---

### 8.2 `if` / `else`: dos caminos posibles

Muchas veces quieres hacer una cosa si la condición se cumple, y otra si no se cumple. Para eso usas `else`:

```python
edad = int(input("¿Cuántos años tienes? "))

if edad >= 18:
    print("Puedes entrar al sistema.")
else:
    print("No tienes la edad mínima requerida.")
```

Solo una de las ramas se ejecuta:

* Si la condición es True, se ejecuta el bloque de `if`.
* Si es False, se ejecuta el bloque de `else`.

---

### 8.3 `if` / `elif` / `else`: múltiples opciones

Cuando tienes más de dos casos, puedes encadenar condiciones con `elif` (abreviatura de “else if”):

```python
nota = float(input("Ingresa tu nota (0 a 10): "))

if nota >= 9:
    print("Sobresaliente")
elif nota >= 7:
    print("Notable")
elif nota >= 6:
    print("Aprobado")
else:
    print("Desaprobado")
```

El flujo es:

1. Python evalúa `nota >= 9`.

   * Si es True, ejecuta esa rama y salta el resto.
2. Si es False, evalúa `nota >= 7`.
3. Si también es False, evalúa `nota >= 6`.
4. Si todas las condiciones son falsas, ejecuta el `else`.

Solo se ejecuta una de las ramas, nunca más de una.

---

### 8.4 La importancia de la sangría (identación)

En Python, la sangría no es decoración: es parte de la sintaxis. Indica qué líneas pertenecen al bloque del `if`, `elif`, `else`, `for`, etc.

Ejemplo correcto:

```python
edad = 20

if edad >= 18:
    print("Eres mayor de edad.")
    print("Puedes conducir si tienes licencia.")
else:
    print("Eres menor de edad.")
```

Todo lo que está indentado a cuatro espacios (o un tab) bajo el `if` pertenece al bloque del `if`. Todo lo indentado bajo el `else` pertenece al `else`.

Ejemplo incorrecto:

```python
if edad >= 18:
print("Eres mayor de edad.")
```

Esto producirá un error de identación, porque Python espera que el bloque esté indentado después de los dos puntos (`:`).

Recomendaciones de estilo:

* Usa cuatro espacios por nivel de identación.
* No mezcles tabuladores y espacios.
* Deja clara la estructura visual: que al mirar el código sea fácil ver qué pertenece a qué bloque.

---

### 8.5 Condicionales anidados

Un condicional anidado es simplemente un `if` dentro de otro `if` (o dentro de un `else` o `elif`).

Imagina el siguiente árbol de decisión:

* Si la persona es mayor de edad:

  * Si tiene licencia, puede conducir.
  * Si no, es mayor de edad pero no puede conducir.
* Si es menor de edad:

  * No puede conducir.

En código:

```python
edad = int(input("Edad: "))
tiene_licencia = input("¿Tienes licencia? (s/n): ").lower() == "s"

if edad >= 18:
    if tiene_licencia:
        print("Puedes conducir.")
    else:
        print("Eres mayor de edad, pero no tienes licencia.")
else:
    print("Eres menor de edad, no puedes conducir.")
```

Observa los niveles de identación:

* El primer `if` y su `else` están al mismo nivel.
* El segundo `if` (anidado) está dentro del bloque del primero, más indentado.

Los condicionales anidados permiten expresar decisiones más complejas, pero hay que usarlos con cuidado para no generar código difícil de leer.

---

### 8.6 Árboles de decisión legibles

Los árboles de decisión se vuelven ilegibles cuando hay demasiados niveles de anidación. Antes de codificar, conviene pensar la lógica en términos de preguntas:

Ejemplo: sistema para calcular el tipo de envío de un paquete.

Reglas:

* Si el país es “local”:

  * Si el peso es mayor a 20 kg: envío especial.
  * Si no, envío estándar local.
* Si el país es “internacional”:

  * Si el peso es mayor a 10 kg: no se puede enviar.
  * Si no, envío internacional.

Primero, lo expresamos como árbol mental. Luego, lo traducimos con condicionales anidados:

```python
pais = input("¿Destino local o internacional? ").lower()
peso = float(input("Peso del paquete en kg: "))

if pais == "local":
    if peso > 20:
        print("Envío especial local.")
    else:
        print("Envío estándar local.")
elif pais == "internacional":
    if peso > 10:
        print("No se puede enviar por este servicio.")
    else:
        print("Envío internacional estándar.")
else:
    print("Tipo de destino no reconocido.")
```

Podríamos reescribirlo de otras maneras (por ejemplo, usando menos anidaciones), pero como ejemplo de árbol de decisión es claro y respetuoso de las reglas planteadas.

---

### 8.7 Evitar “escaleras” de `if` anidados

Demasiados niveles anidados dificultan la lectura. Observa este código:

```python
if condicion_a:
    if condicion_b:
        if condicion_c:
            # acción
        else:
            # otra acción
    else:
        # otra rama
else:
    # otra rama principal
```

Tres niveles de anidación ya empiezan a ser pesados. Dos patrones útiles para reducir la profundidad:

1. Uso de `elif` cuando las condiciones son mutuamente excluyentes.
2. Retornos tempranos en funciones (cuando veamos funciones lo explotaremos más).

Ejemplo, en vez de:

```python
if edad >= 18:
    if pais == "AR":
        print("Puedes votar en Argentina.")
    else:
        print("Eres mayor, pero estas en otro país.")
else:
    print("Eres menor, no puedes votar.")
```

Podemos reordenar la lógica:

```python
if edad < 18:
    print("Eres menor, no puedes votar.")
elif pais == "AR":
    print("Puedes votar en Argentina.")
else:
    print("Eres mayor, pero estás en otro país.")
```

La decisión es la misma, pero la estructura es más plana y clarifica qué se evalúa primero.

---

### 8.8 Expresiones condicionales (operador ternario)

Python tiene una forma compacta de escribir condicionales simples, llamada **expresión condicional** o “ternario”:

```python
mensaje = "Mayor de edad" if edad >= 18 else "Menor de edad"
```

La estructura general es:

```python
valor_si_true if condicion else valor_si_false
```

Ejemplo realista:

```python
edad = int(input("Edad: "))
estado = "mayor" if edad >= 18 else "menor"
print(f"Eres {estado} de edad.")
```

Otro ejemplo:

```python
saldo = 1200
limite = 1000
estado = "en rojo" if saldo < limite else "en regla"
print("Estado de la cuenta:", estado)
```

Recomendación:

* Úsalo para decisiones muy simples, especialmente al asignar variables.
* Evita ternarios anidados o demasiado largos; en esos casos es preferible usar un `if` normal.

---

### 8.9 Ejemplo cercano: reglas de descuento en una tienda

Implementemos una pequeña regla de negocio, típica de muchos sistemas.

Reglas:

* Si el cliente es “premium”, tiene 20 % de descuento.
* Si no es premium pero compra más de 10 unidades, tiene 10 % de descuento.
* Si no, no tiene descuento.
* Además, si el total con descuento supera 500, se agrega el mensaje “Envío gratis”.

Código:

```python
precio_unitario = float(input("Precio unitario: "))
cantidad = int(input("Cantidad: "))
tipo_cliente = input("Tipo de cliente (normal/premium): ").lower()

subtotal = precio_unitario * cantidad

if tipo_cliente == "premium":
    descuento = subtotal * 0.20
elif cantidad > 10:
    descuento = subtotal * 0.10
else:
    descuento = 0.0

total = subtotal - descuento

print(f"Subtotal: {subtotal}")
print(f"Descuento: {descuento}")
print(f"Total: {total}")

if total > 500:
    print("Envío gratis.")
else:
    print("Costo de envío estándar.")
```

Este ejemplo combina:

* `if` / `elif` / `else`.
* Cálculos con números.
* Reglas de negocio claras.

Es un buen ejercicio para practicar la lectura y construcción de árboles de decisión sencillos.

---

### 8.10 Ejemplo cercano: clasificación de turnos según la hora

Otro caso práctico: quieres clasificar la hora del día en “mañana”, “tarde” o “noche”.

Reglas:

* Mañana: de 6 a 12.
* Tarde: de 12 a 20.
* Noche: de 20 a 24 y de 0 a 6.
* Si la hora no está entre 0 y 23, es inválida.

Código:

```python
hora = int(input("Ingresa la hora (0 a 23): "))

if hora < 0 or hora > 23:
    print("Hora inválida.")
elif 6 <= hora < 12:
    print("Es mañana.")
elif 12 <= hora < 20:
    print("Es tarde.")
else:
    print("Es noche.")
```

Observa:

* Usamos condiciones compuestas (`6 <= hora < 12`).
* Manejamos primero el caso inválido para simplificar el resto de la lógica.
* Tenemos un árbol claro que cubre todos los rangos.

---

### 8.11 Patrones habituales y buenas prácticas

Algunos hábitos que te ayudarán a escribir condicionales más claros:

1. Manejar primero los casos excepcionales
   Por ejemplo, si la entrada es inválida, tratar ese caso al principio con un `if` y luego trabajar con la suposición de que el resto es válido.

2. Evitar anidación innecesaria
   Usa `elif` para cadenas de condiciones, en lugar de `if` dentro de `else` cuando se trata simplemente de condiciones alternativas.

3. Nombrar bien las variables booleanas
   En lugar de `x`, `y`, usa nombres como `es_mayor_de_edad`, `tiene_permiso`, `es_cliente_premium`. Esto hace que las condiciones sean autoexplicativas:

   ```python
   if es_mayor_de_edad and tiene_permiso:
       print("Acceso permitido.")
   ```

4. Usar expresiones condicionales solo para cosas simples
   Si el ternario se vuelve difícil de leer, es señal de que necesitas un `if` normal.

---

### 8.12 Resumen del capítulo

En este capítulo:

* Profundizaste en el uso de `if`, `elif` y `else` para controlar el flujo de tus programas según condiciones lógicas.
* Aprendiste la importancia de la sangría en Python y cómo delimita los bloques que pertenecen a cada condicional.
* Trabajaste con condicionales anidados para construir árboles de decisión, entendiendo que son útiles pero deben utilizarse con moderación para no perder legibilidad.
* Viste cómo reescribir árboles muy profundos usando `elif` o reordenando la lógica para simplificar.
* Conociste las expresiones condicionales (ternario) para asignar valores diferentes según una condición en una sola línea, siempre que la decisión sea simple.
* Implementaste reglas de negocio cercanas a la vida diaria: sistema de descuentos en una tienda y clasificación de la hora del día, integrando cálculos numéricos y condiciones compuestas.
* Revisaste buenas prácticas para escribir condicionales claros: tratar primero casos excepcionales, evitar anidaciones innecesarias, usar nombres de variables significativos y no abusar del ternario.

---

# Capítulo 9

## Control de flujo II: bucles y patrones

En el capítulo anterior aprendiste a tomar decisiones con condicionales. El otro gran pilar del control de flujo son los **bucles**, que permiten repetir acciones muchas veces sin reescribir el mismo código. Con bucles puedes recorrer listas de datos, ejecutar tareas por cada elemento de una colección, calcular sumas, buscar valores extremos y mucho más. En este capítulo verás `for`, `while`, las instrucciones `break` y `continue`, y varios patrones clásicos como contadores, acumuladores y búsqueda de máximos y mínimos sin usar librerías externas.

---

### 9.1 El bucle `for`: recorrer colecciones

En Python, el bucle `for` está pensado para **recorrer elementos de algo iterable**: listas, tuplas, cadenas, rangos, etc.

Estructura básica:

```python
for elemento in coleccion:
    # bloque que se ejecuta por cada elemento
```

Ejemplo simple con una lista:

```python
frutas = ["manzana", "banana", "naranja"]

for fruta in frutas:
    print("Hoy voy a comer:", fruta)
```

Salida:

```text
Hoy voy a comer: manzana
Hoy voy a comer: banana
Hoy voy a comer: naranja
```

Cada iteración toma un elemento de la lista y lo asigna a la variable `fruta`.

---

### 9.2 La función `range`: secuencias de números

Muchas veces quieres repetir algo un número concreto de veces. Para eso se usa `range`, que genera una secuencia de enteros.

Formas principales:

* `range(fin)` → 0, 1, 2, ..., fin-1
* `range(inicio, fin)` → inicio, inicio+1, ..., fin-1
* `range(inicio, fin, paso)` → inicio, inicio+paso, ..., hasta antes de fin

Ejemplos:

```python
# De 0 a 4
for i in range(5):
    print(i)

# De 1 a 5
for i in range(1, 6):
    print(i)

# De 0 a 10 saltando de a 2
for i in range(0, 11, 2):
    print(i)
```

Un uso común de `range` es para repetir una acción N veces:

```python
veces = int(input("¿Cuántas veces imprimir 'Hola'? "))

for _ in range(veces):
    print("Hola")
```

Aquí usamos `_` como nombre de variable cuando no necesitamos el valor del índice.

---

### 9.3 El bucle `while`: repetir mientras se cumpla una condición

El bucle `while` repite su bloque **mientras** una condición se mantenga verdadera.

Estructura:

```python
while condicion:
    # bloque a repetir
```

Ejemplo simple:

```python
contador = 1

while contador <= 5:
    print("Contador:", contador)
    contador += 1
```

Este bucle imprime los valores de 1 a 5. Si olvidas actualizar la variable que interviene en la condición, puedes crear un bucle infinito.

Ejemplo clásico de bucle controlado por entrada de usuario:

```python
texto = ""

while texto != "salir":
    texto = input("Escribe algo (o 'salir' para terminar): ")
    print("Escribiste:", texto)

print("Programa terminado.")
```

---

### 9.4 `for` o `while`: ¿cuál elegir?

Una regla práctica:

* Usa `for` cuando sabes cuántas iteraciones quieres hacer, o cuando recorres una colección (lista, rango, cadena, etc.).
* Usa `while` cuando no sabes de antemano cuántas veces se repetirá el bucle y depende de una condición dinámica (por ejemplo, entrada de usuario o lectura de datos hasta cierto estado).

En muchos casos podrías usar cualquiera de los dos, pero elegir bien hace el código más legible.

---

### 9.5 Instrucciones `break` y `continue`

Dentro de un bucle, a veces necesitas tomar decisiones especiales:

* `break` termina el bucle por completo.
* `continue` salta a la siguiente iteración, ignorando el resto del bloque.

#### 9.5.1 `break`: salir del bucle

Ejemplo: pedir números al usuario hasta que escriba 0.

```python
while True:
    numero = int(input("Ingresa un número (0 para terminar): "))
    if numero == 0:
        print("Fin del bucle.")
        break
    print("Número al cuadrado:", numero ** 2)
```

Aquí usamos un `while True` (bucle infinito) y dejamos que `break` marque el punto de salida. Es un patrón muy habitual cuando la cantidad de iteraciones depende de una condición interna al bucle.

#### 9.5.2 `continue`: saltar a la siguiente vuelta

Ejemplo: mostrar solo los números impares del 1 al 10.

```python
for i in range(1, 11):
    if i % 2 == 0:
        continue  # si es par, salta el resto del bloque
    print("Impar:", i)
```

Cuando `i` es par, se ejecuta `continue` y la línea `print` no se ejecuta. El bucle pasa directamente a la siguiente iteración.

---

### 9.6 Iterar sobre distintas colecciones

Además de listas, `for` puede recorrer muchos tipos de colecciones.

#### 9.6.1 Listas y tuplas

```python
nombres = ["Ana", "Juan", "Lucía"]

for nombre in nombres:
    print("Hola,", nombre)

punto = (10, 20)

for coordenada in punto:
    print("Valor:", coordenada)
```

#### 9.6.2 Cadenas de texto

Una cadena es una secuencia de caracteres, así que puedes recorrerla carácter por carácter:

```python
mensaje = "Python"

for caracter in mensaje:
    print(caracter)
```

#### 9.6.3 Diccionarios

Con diccionarios, puedes recorrer claves, valores o pares:

```python
persona = {"nombre": "Ana", "edad": 30}

for clave in persona:
    print("Clave:", clave, "Valor:", persona[clave])

for clave, valor in persona.items():
    print(clave, "->", valor)
```

---

### 9.7 Patrones clásicos: contadores

Un **contador** es una variable que se incrementa cada vez que se cumple cierta condición. Sirve para contar cuántos elementos cumplen algo.

Ejemplo: contar cuántos números positivos hay en una lista.

```python
numeros = [10, -3, 5, 0, -7, 8]
contador_positivos = 0

for n in numeros:
    if n > 0:
        contador_positivos += 1

print("Cantidad de números positivos:", contador_positivos)
```

También puedes contar cuántas palabras tienen más de cierta longitud:

```python
palabras = ["casa", "programación", "sol", "computadora", "mar"]
contador_largas = 0

for palabra in palabras:
    if len(palabra) > 5:
        contador_largas += 1

print("Palabras con más de 5 letras:", contador_largas)
```

---

### 9.8 Patrones clásicos: acumuladores

Un **acumulador** es similar a un contador, pero en lugar de sumar 1, suma valores que varían. Es típico para calcular sumas, totales, promedios, etc.

Ejemplo: suma de una lista de números.

```python
numeros = [10, 20, 30, 40]
suma = 0

for n in numeros:
    suma += n

print("Suma total:", suma)
```

Cálculo de promedio:

```python
numeros = [10, 20, 30, 40]

suma = 0
contador = 0

for n in numeros:
    suma += n
    contador += 1

if contador > 0:
    promedio = suma / contador
    print("Promedio:", promedio)
else:
    print("No hay números para calcular el promedio.")
```

Y un ejemplo con entrada de usuario hasta que se escriba 0:

```python
suma = 0
contador = 0

while True:
    numero = float(input("Ingresa un número (0 para terminar): "))
    if numero == 0:
        break
    suma += numero
    contador += 1

if contador > 0:
    print("Suma:", suma)
    print("Promedio:", suma / contador)
else:
    print("No ingresaste ningún número distinto de 0.")
```

Este patrón es muy frecuente: un bucle que acumula valores de entrada.

---

### 9.9 Patrones clásicos: búsqueda de máximo y mínimo

Otro patrón muy común es buscar el valor máximo o mínimo en una colección sin utilizar funciones como `max` o `min`. Esto ayuda a entender cómo funcionan estas operaciones por dentro.

#### 9.9.1 Búsqueda de máximo

Idea:

1. Tomar el primer elemento como máximo provisional.
2. Recorrer el resto de elementos.
3. Si encuentras uno mayor, actualizar el máximo.

Ejemplo:

```python
numeros = [10, 3, 25, 7, 18]

maximo = numeros[0]

for n in numeros[1:]:
    if n > maximo:
        maximo = n

print("Valor máximo:", maximo)
```

Lo mismo con un bucle `for` sobre índices:

```python
numeros = [10, 3, 25, 7, 18]

maximo = numeros[0]

for i in range(1, len(numeros)):
    if numeros[i] > maximo:
        maximo = numeros[i]

print("Valor máximo:", maximo)
```

#### 9.9.2 Búsqueda de mínimo

Es exactamente el mismo patrón, cambiando la comparación:

```python
numeros = [10, 3, 25, 7, 18]

minimo = numeros[0]

for n in numeros[1:]:
    if n < minimo:
        minimo = n

print("Valor mínimo:", minimo)
```

#### 9.9.3 Búsqueda con lista vacía o desconocida

Si los datos llegan dinámicamente, no siempre tendrás una lista predefinida. En ese caso, puedes usar una técnica con un indicador (flag):

```python
maximo = None

while True:
    texto = input("Ingresa un número (o 'fin' para terminar): ")
    if texto == "fin":
        break

    numero = float(texto)

    if maximo is None or numero > maximo:
        maximo = numero

if maximo is None:
    print("No se ingresaron números.")
else:
    print("Máximo ingresado:", maximo)
```

Usamos `maximo = None` para indicar que aún no se ha asignado ningún valor. En la primera iteración, la condición `maximo is None` se cumple y el primer número se convierte en el máximo provisional.

---

### 9.10 Patrones de búsqueda: encontrar un elemento

Otro patrón es buscar si existe un elemento que cumpla cierta condición. Por ejemplo, verificar si hay al menos un número negativo en una lista.

```python
numeros = [10, 5, 3, -2, 7]
hay_negativo = False

for n in numeros:
    if n < 0:
        hay_negativo = True
        break

if hay_negativo:
    print("Hay al menos un número negativo.")
else:
    print("No hay números negativos.")
```

Aquí combinamos:

* Un bucle `for`.
* Una bandera (flag) booleana.
* `break` para salir del bucle en cuanto encontramos lo que buscamos.

---

### 9.11 Bucles anidados

Un **bucle anidado** es un bucle dentro de otro bucle. Se usa cuando necesitas combinar elementos de dos colecciones, o trabajar con estructuras bidimensionales (tablas, matrices).

Ejemplo: tabla de multiplicar de 1 a 3.

```python
for i in range(1, 4):
    for j in range(1, 4):
        resultado = i * j
        print(f"{i} x {j} = {resultado}")
    print("----")
```

Salida aproximada:

```text
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3
----
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
----
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
----
```

Los bucles anidados pueden crecer en complejidad muy rápido, por lo que es importante mantener el código bien indentado y, cuando sea posible, extraer lógica en funciones (verás esto más adelante).

---

### 9.12 Resumen del capítulo

En este capítulo:

* Aprendiste a usar el bucle `for` para recorrer colecciones e iterar sobre secuencias de elementos.
* Conociste la función `range` como generadora de secuencias numéricas, ideal para repetir acciones un número fixo de veces o trabajar con índices.
* Exploraste el bucle `while` como mecanismo para repetir mientras una condición se mantenga verdadera, especialmente útil cuando no sabes de antemano cuántas iteraciones habrá.
* Incorporaste las instrucciones `break` y `continue` para controlar el flujo dentro de los bucles, permitiendo salir del bucle o saltar a la siguiente iteración según ciertas condiciones.
* Practicaste la iteración sobre listas, tuplas, cadenas y diccionarios, ampliando tu capacidad para recorrer y procesar distintas estructuras de datos.
* Implementaste patrones clásicos y muy utilizados: contadores (para contar eventos), acumuladores (para sumar valores y calcular promedios) y búsqueda de máximos y mínimos sin usar funciones predefinidas.
* Viste patrones de búsqueda de elementos y el uso de banderas booleanas junto con `break` para detener el bucle en cuanto se cumple una condición.
* Te introdujiste en los bucles anidados, útiles para trabajar con combinaciones de elementos y estructuras bidimensionales.

---

# Capítulo 10

## Funciones: trocear el problema

A estas alturas ya sabes trabajar con tipos de datos, colecciones, condicionales y bucles. Eso te permite resolver muchos problemas, pero si lo haces todo “en línea” dentro de un solo archivo, tu código se vuelve difícil de leer, probar y mantener. La herramienta clave para ordenar el caos son las **funciones**: bloques de código con nombre propio, que reciben datos, hacen algo y devuelven resultados. En este capítulo aprenderás a definir funciones, usar parámetros y valores de retorno, documentarlas con docstrings, entender el ámbito de las variables y, sobre todo, a pensar en funciones como piezas reutilizables para trocear problemas grandes en partes manejables.

---

### 10.1 ¿Qué es una función?

Una función es un bloque de instrucciones con:

* Un **nombre**.
* Cero o más **parámetros de entrada**.
* Un cuerpo de código que realiza alguna tarea.
* Opcionalmente, uno o más **valores de retorno**.

Definición básica en Python:

```python
def saludar():
    print("Hola desde una función")
```

Aquí:

* `def` indica que estás definiendo una función.
* `saludar` es el nombre.
* `()` indica que no recibe parámetros.
* Los dos puntos `:` y la sangría marcan el bloque de la función.

Para ejecutarla:

```python
saludar()  # llamada a la función
```

Pensar en funciones es pensar en **acciones con nombre**: “calcular_promedio”, “formatear_mensaje”, “obtener_descuento”, etc.

---

### 10.2 Parámetros: dar datos a la función

Las funciones casi siempre necesitan datos de entrada. Para eso sirven los parámetros.

Ejemplo:

```python
def saludar_persona(nombre):
    print(f"Hola, {nombre}")
```

Aquí `nombre` es un parámetro. Al llamar:

```python
saludar_persona("Ana")
saludar_persona("Juan")
```

La función imprime saludos personalizados.

Puedes definir varios parámetros:

```python
def presentar_persona(nombre, edad):
    print(f"Nombre: {nombre}")
    print(f"Edad: {edad} años")
```

Llamada:

```python
presentar_persona("Lucía", 28)
```

Los valores que pasas al llamar a la función se llaman **argumentos**. De forma simple:

* Parámetros → nombres en la definición.
* Argumentos → valores en la llamada.

---

### 10.3 Valores de retorno: devolver resultados

Hasta ahora las funciones solo muestran cosas por pantalla, pero en general es más útil que **devuelvan un resultado**, para que puedas reutilizarlo.

Se usa la palabra clave `return`:

```python
def sumar(a, b):
    resultado = a + b
    return resultado
```

Llamadas:

```python
x = sumar(3, 5)
print("Resultado:", x)

print("Otra suma:", sumar(10, 20))
```

Cuando la ejecución llega a `return`, la función termina y devuelve ese valor al punto donde fue llamada.

También puedes devolver directamente la expresión:

```python
def sumar(a, b):
    return a + b
```

Y puedes devolver más de un valor (en realidad, una tupla):

```python
def dividir_y_resto(a, b):
    cociente = a // b
    resto = a % b
    return cociente, resto

c, r = dividir_y_resto(17, 5)
print("Cociente:", c)
print("Resto:", r)
```

---

### 10.4 Funciones como forma de “trocear” el problema

La gran ventaja de las funciones no es solo reutilizar código, sino **trocear problemas grandes** en pasos más pequeños.

Supón que quieres un programa que:

1. Pida una lista de precios al usuario.
2. Calcule el total y el promedio.
3. Aplique un descuento si el total supera cierto umbral.
4. Muestre un resumen.

Versión desordenada: todo en el cuerpo principal, con variables mezcladas, bucles y condicionales. Versión organizada: dividir en funciones:

* `leer_precios()`
* `calcular_total_y_promedio(precios)`
* `aplicar_descuento(total)`
* `mostrar_resumen(total, promedio, descuento, total_final)`

Ejemplo:

```python
def leer_precios():
    precios = []
    cantidad = int(input("¿Cuántos precios vas a ingresar? "))
    for i in range(cantidad):
        valor = float(input(f"Precio {i + 1}: "))
        precios.append(valor)
    return precios


def calcular_total_y_promedio(precios):
    if not precios:
        return 0.0, 0.0
    total = 0.0
    for p in precios:
        total += p
    promedio = total / len(precios)
    return total, promedio


def aplicar_descuento(total):
    if total > 500:
        return total * 0.10  # 10 %
    return 0.0


def mostrar_resumen(total, promedio, descuento, total_final):
    print("Total:", total)
    print("Promedio:", promedio)
    print("Descuento:", descuento)
    print("Total final:", total_final)


# Programa principal
precios = leer_precios()
total, promedio = calcular_total_y_promedio(precios)
descuento = aplicar_descuento(total)
total_final = total - descuento
mostrar_resumen(total, promedio, descuento, total_final)
```

Aquí cada función tiene una responsabilidad clara. El “programa principal” se lee casi como un guion de pasos.

---

### 10.5 Parámetros con valores por defecto

A veces una función tiene parámetros que casi siempre usan el mismo valor, pero quieres poder cambiarlos si hace falta. Para eso están los **valores por defecto**:

```python
def calcular_precio_final(precio_base, impuesto=0.21, descuento=0.0):
    precio_con_impuesto = precio_base * (1 + impuesto)
    precio_final = precio_con_impuesto * (1 - descuento)
    return precio_final
```

Puedes llamar de varias formas:

```python
print(calcular_precio_final(100))                 # usa 21 % de impuesto, 0 % descuento
print(calcular_precio_final(100, impuesto=0.27)) # otro impuesto
print(calcular_precio_final(100, descuento=0.10))
```

Esto te permite diseñar funciones flexibles sin obligar al usuario a pasar siempre todos los parámetros.

---

### 10.6 Docstrings: documentar tus funciones

Una buena función no solo funciona: también se explica. En Python puedes documentar funciones con **docstrings**, cadenas de texto que se colocan justo debajo de la definición.

Ejemplo:

```python
def calcular_imc(peso, altura):
    """
    Calcula el Índice de Masa Corporal (IMC).

    Parámetros:
        peso (float): peso en kilogramos.
        altura (float): altura en metros.

    Retorna:
        float: IMC calculado como peso / (altura ** 2).
    """
    return peso / (altura ** 2)
```

Este texto:

* Se puede consultar con `help(calcular_imc)`.
* Ayuda a quien lee el código (incluido tú dentro de algunos meses).
* Describe qué hace la función, qué parámetros espera y qué devuelve.

Buenas prácticas en docstrings:

* Primera línea: resumen corto de una frase.
* Luego, si hace falta, más detalles y explicación de parámetros y retorno.
* Sé claro y directo; evita redundancias.

---

### 10.7 Ámbito de variables: local y global

El **ámbito** (scope) determina desde dónde se puede acceder a una variable.

Regla básica:

* Las variables definidas dentro de una función son **locales** a esa función.
* Las variables definidas fuera de funciones están en el ámbito **global** del módulo.

Ejemplo:

```python
mensaje_global = "Hola desde el ámbito global"

def mostrar_mensaje():
    mensaje_local = "Hola desde el ámbito local"
    print(mensaje_global)
    print(mensaje_local)

mostrar_mensaje()
print(mensaje_global)
# print(mensaje_local)  # Esto daría error: no existe fuera de la función
```

Aquí:

* `mensaje_global` es accesible tanto dentro como fuera de la función.
* `mensaje_local` solo existe dentro de `mostrar_mensaje`.

---

### 10.8 Modificar variables globales (y por qué evitarlo)

Si intentas asignar a una variable global dentro de una función, Python interpreta que estás creando una variable local nueva, a menos que uses la palabra clave `global`.

```python
contador = 0

def incrementar():
    global contador
    contador += 1

incrementar()
incrementar()
print(contador)  # 2
```

Aunque esto funciona, **no es una buena práctica** abusar de variables globales modificables:

* Hace el código más difícil de razonar.
* Puede introducir errores difíciles de rastrear.
* Complica las pruebas y el mantenimiento.

Es preferible que las funciones reciban datos como parámetros y devuelvan resultados, en lugar de modificar estados globales:

```python
def incrementar(contador_actual):
    return contador_actual + 1

contador = 0
contador = incrementar(contador)
contador = incrementar(contador)
print(contador)  # 2
```

Esta versión es más limpia y predecible.

---

### 10.9 Diseñar buenas funciones: pequeñas APIs internas

Piensa en tus funciones como una **API interna** de tu propio programa. Algunas recomendaciones:

1. Un solo propósito claro
   Una función debería hacer una cosa y hacerla bien. Si hace demasiadas tareas, es candidata a dividirse.

2. Buen nombre
   Usa verbos para acciones (`calcular_total`, `leer_datos`, `generar_reporte`) y evita nombres genéricos como `hacer_algo` o `funcion1`.

3. Parámetros necesarios, no más
   No inundes la función con parámetros que no necesita. Si tiene demasiados, quizá esté asumiendo responsabilidades de más.

4. Devuelve resultados, no imprimas todo
   Para funciones “de lógica”, es mejor que devuelvan datos en lugar de imprimir directamente. Luego, otra parte del programa decide cómo mostrar esos datos.

   Por ejemplo:

   ```python
   def calcular_total(precios):
       total = 0.0
       for p in precios:
           total += p
       return total

   precios = [10, 20, 30]
   total = calcular_total(precios)
   print("Total:", total)
   ```

5. Documenta con docstrings
   Especialmente las funciones que forman parte de la “interfaz” principal de tu programa.

---

### 10.10 Ejemplo completo: sistema simple de notas

Vamos a aplicar todo lo visto en un ejemplo cohesivo.

Objetivo:

* Leer nombres de estudiantes y sus notas.
* Calcular promedio general.
* Determinar la nota máxima y mínima.
* Generar un pequeño reporte.

Troceamos en funciones:

```python
def leer_notas():
    """
    Lee nombres de estudiantes y sus notas desde teclado.

    Retorna:
        list[tuple[str, float]]: lista de tuplas (nombre, nota).
    """
    datos = []
    cantidad = int(input("¿Cuántos estudiantes vas a cargar? "))
    for i in range(cantidad):
        nombre = input(f"Nombre del estudiante {i + 1}: ")
        nota = float(input(f"Nota de {nombre}: "))
        datos.append((nombre, nota))
    return datos


def calcular_estadisticas(datos):
    """
    Calcula promedio, nota máxima y mínima a partir de una lista de (nombre, nota).

    Retorna:
        tuple[float, tuple[str, float], tuple[str, float]]:
            (promedio, (nombre_max, nota_max), (nombre_min, nota_min))
    """
    if not datos:
        return 0.0, (None, 0.0), (None, 0.0)

    suma = 0.0
    nombre_max, nota_max = datos[0]
    nombre_min, nota_min = datos[0]

    for nombre, nota in datos:
        suma += nota
        if nota > nota_max:
            nombre_max, nota_max = nombre, nota
        if nota < nota_min:
            nombre_min, nota_min = nombre, nota

    promedio = suma / len(datos)
    return promedio, (nombre_max, nota_max), (nombre_min, nota_min)


def mostrar_reporte(datos, promedio, maximo, minimo):
    """
    Muestra un reporte simple de notas.
    """
    print("\n--- REPORTE DE NOTAS ---")
    for nombre, nota in datos:
        print(f"{nombre}: {nota}")
    print("------------------------")
    print(f"Promedio general: {promedio:.2f}")
    print(f"Máxima: {maximo[0]} con {maximo[1]}")
    print(f"Mínima: {minimo[0]} con {minimo[1]}")


# Programa principal
notas = leer_notas()
promedio, maximo, minimo = calcular_estadisticas(notas)
mostrar_reporte(notas, promedio, maximo, minimo)
```

Observa:

* Cada función hace una tarea concreta.
* Los nombres de las funciones describen su propósito.
* Usamos docstrings para explicar qué hace cada una.
* El programa principal se entiende casi en lenguaje natural.

---

### 10.11 Resumen del capítulo

En este capítulo:

* Entendiste qué es una función en Python y cómo encapsula un bloque de código con nombre propio.
* Aprendiste a definir funciones con `def`, a recibir datos mediante parámetros y a devolver resultados con `return`, incluso varios valores empaquetados en una tupla.
* Viste cómo usar parámetros con valores por defecto para crear funciones flexibles sin obligar a repetir siempre los mismos argumentos.
* Conociste los docstrings como forma estándar de documentar funciones: qué hacen, qué parámetros reciben y qué valores devuelven.
* Te familiarizaste con el concepto de ámbito: variables locales y globales, y por qué conviene evitar modificar variables globales desde dentro de las funciones.
* Empezaste a pensar en términos de diseño: funciones pequeñas, con un solo propósito, buen nombre, parámetros necesarios y retorno de resultados en lugar de imprimir siempre.
* Implementaste un ejemplo completo de sistema de notas, donde el programa principal se apoya en varias funciones bien definidas, a modo de pequeña API interna.

---

# Capítulo 11

## Estructuras algorítmicas clásicas

Cuando se habla de “algoritmia” muchas personas imaginan fórmulas complicadas, matemáticas avanzadas o problemas abstrusos. En realidad, la mayor parte de lo que haces al programar se basa en unas pocas **estructuras algorítmicas clásicas** que ya conoces: secuencia, decisión y repetición. Lo que cambia es cómo las combinas para resolver problemas reales.

En este capítulo vamos a:

* Nombrar explícitamente esas estructuras.
* Ver cómo se representan en diagramas de flujo sencillos.
* Traducirlas directamente a código Python.

La idea es que pierdas el miedo a la palabra “algoritmia” y la veas como lo que es: organización ordenada de pasos que ya estás usando.

---

### 11.1 Algoritmos secuenciales: hacer cosas una detrás de otra

La forma más simple de algoritmo es una **secuencia**: instrucciones que se ejecutan en orden, de arriba hacia abajo, sin bifurcaciones ni repeticiones.

Ejemplo cotidiano:

1. Encender la luz.
2. Ir a la cocina.
3. Servir un vaso de agua.

En diagrama de flujo:

* Inicio → Acción 1 → Acción 2 → Acción 3 → Fin.

En Python:

```python
print("Bienvenido al sistema de registro.")
nombre = input("Ingresa tu nombre: ")
edad = int(input("Ingresa tu edad: "))
print("Gracias por registrarte.")
```

No hay decisiones ni bucles; el programa sigue la secuencia tal como está escrita.

Las secuencias son la base de todos los algoritmos. Incluso cuando hay decisiones o bucles, dentro de cada bloque sigues teniendo pasos secuenciales.

---

### 11.2 Decisiones: elegir caminos

Ya conoces las estructuras de decisión (`if`, `elif`, `else`), pero ahora las situamos explícitamente como **bloques algorítmicos**.

Ejemplo cotidiano:

* Si está lloviendo, llevar paraguas.
* Si no, salir sin paraguas.

Diagrama de flujo típico:

* Rombo (decisión) con una pregunta: “¿Llueve?”
* Una flecha con “Sí” hacia la acción “Tomar paraguas”.
* Otra flecha con “No” hacia la acción “Salir sin paraguas”.
* Ambas vuelven a un punto común y continúan.

En Python:

```python
llueve = input("¿Está lloviendo? (s/n): ").lower() == "s"

if llueve:
    print("Toma el paraguas.")
else:
    print("Puedes salir sin paraguas.")
```

Estructura algorítmica:

* Entrada: respuesta del usuario.
* Decisión: `llueve` True/False.
* Acción dependiendo del resultado.

Las decisiones **dividen el flujo**: según la condición, el programa sigue un camino u otro.

---

### 11.3 Repeticiones: hacer algo varias veces

Los bucles (`for`, `while`) son la estructura de **repetición**. Desde el punto de vista algorítmico, representan:

* Repetir un bloque de instrucciones mientras se cumpla una condición.
* O repetir un bloque un número determinado de veces.

Ejemplo cotidiano:

* Mientras queden platos sucios:

  * Lavar un plato.
  * Enjuagarlo.
  * Guardarlo.

Diagrama de flujo:

* Un rombo con la pregunta “¿Quedan platos sucios?”.
* Flecha “Sí” → bloque de acciones.
* Desde el final del bloque, flecha de vuelta al rombo.
* Flecha “No” → continuar hacia el fin.

En Python con `while`:

```python
platos_sucios = int(input("¿Cuántos platos sucios hay? "))

while platos_sucios > 0:
    print("Lavando un plato...")
    platos_sucios -= 1

print("No quedan platos sucios.")
```

Desde la perspectiva algorítmica, no es más que:

* Verificar condición.
* Ejecutar acciones.
* Volver a verificar condición.
* Salir cuando deje de cumplirse.

---

### 11.4 Combinar bloques: patrón general de algoritmo

Casi cualquier problema que resuelvas en programación se puede descomponer en esta combinación:

1. **Secuencias** de instrucciones.
2. **Decisiones** (`if/elif/else`).
3. **Repeticiones** (`for/while`).

Un esquema muy común:

1. Leer datos de entrada.
2. Validar datos (decisiones).
3. Procesar datos (secuencias + decisiones + repeticiones).
4. Mostrar resultados.

Ejemplo: algoritmo para calcular el promedio de notas, con validación básica.

Diagrama conceptual:

* Inicio.
* Leer cantidad de notas.
* Si la cantidad es menor o igual a 0 → mensaje de error → Fin.
* Si es mayor a 0 → bucle para leer cada nota y acumular.
* Calcular promedio.
* Mostrar resultado.
* Fin.

Traducción a Python:

```python
cantidad = int(input("¿Cuántas notas vas a ingresar? "))

if cantidad <= 0:
    print("Cantidad no válida.")
else:
    suma = 0.0
    for i in range(cantidad):
        nota = float(input(f"Nota {i + 1}: "))
        suma += nota

    promedio = suma / cantidad
    print("Promedio:", promedio)
```

Aquí ves claramente:

* Secuencia: lectura de cantidad, inicialización de `suma`.
* Decisión: validar `cantidad`.
* Repetición: bucle `for` para acumular notas.
* Secuencia final: calcular y mostrar promedio.

---

### 11.5 Diagramas de flujo simples: del dibujo al código

No necesitas ser experto en herramientas de diagramación; basta con entender la **correspondencia básica** entre símbolos y código:

* Óvalo: Inicio/Fin → no se traduce directamente, pero marca límites del programa.
* Rectángulo: acción (asignación, cálculo, impresión).
* Rombo: decisión (`if` / `elif` / `else`).
* Flecha que vuelve: bucle (`while` o `for`).

Ejemplo: algoritmo para decidir si una persona puede entrar a un evento según edad y si tiene entrada.

Reglas:

* Si la edad es menor de 18 → no puede entrar.
* Si la edad es 18 o más, pero no tiene entrada → no puede entrar.
* Si es mayor o igual a 18 y tiene entrada → puede entrar.

En diagrama de flujo:

1. Inicio.
2. Leer edad.
3. Leer si tiene entrada.
4. Rombo: “¿Edad ≥ 18?”

   * No → “No puede entrar” → Fin.
   * Sí → siguiente rombo “¿Tiene entrada?”

     * No → “No puede entrar” → Fin.
     * Sí → “Puede entrar” → Fin.

En Python:

```python
edad = int(input("Edad: "))
tiene_entrada = input("¿Tienes entrada? (s/n): ").lower() == "s"

if edad < 18:
    print("No puedes entrar: eres menor de edad.")
else:
    if not tiene_entrada:
        print("No puedes entrar: no tienes entrada.")
    else:
        print("Puedes entrar. Bienvenido.")
```

Si lo traduces mentalmente:

* Cada rombo → un `if` (posiblemente anidado).
* Cada mensaje o acción → un rectángulo/acción en el diagrama.

A medida que practiques, podrás pasar del “dibujo” al código casi automáticamente.

---

### 11.6 Patrones algorítmicos combinados

Veamos algunos patrones típicos donde se combinan secuencias, decisiones y repeticiones.

#### 11.6.1 Validar entrada con bucle

Problema: pedir una nota entre 0 y 10 y repetir la pregunta mientras la entrada sea incorrecta.

Estructura algorítmica:

* Repetir:

  * Leer nota.
  * Si nota está entre 0 y 10 → salir del bucle.
  * Si no → mostrar mensaje de error.
* Continuar con el valor ya validado.

Código:

```python
while True:
    nota = float(input("Ingresa una nota entre 0 y 10: "))
    if 0 <= nota <= 10:
        break
    print("Valor inválido. Intenta nuevamente.")

print("Nota válida:", nota)
```

Aquí tienes:

* Repetición (`while True`).
* Decisión interna (`if` para validar, `break` para salir).
* Secuencia final con el dato ya validado.

#### 11.6.2 Menú de opciones

Menús de consola son otro clásico:

* Mostrar opciones.
* Leer elección.
* Según la opción, realizar acciones.
* Repetir hasta que el usuario elija salir.

Código:

```python
opcion = ""

while opcion != "4":
    print("\nMENÚ")
    print("1. Saludar")
    print("2. Calcular cuadrado")
    print("3. Mostrar ayuda")
    print("4. Salir")
    opcion = input("Elige una opción: ")

    if opcion == "1":
        nombre = input("Tu nombre: ")
        print(f"Hola, {nombre}")
    elif opcion == "2":
        n = float(input("Número: "))
        print("Cuadrado:", n ** 2)
    elif opcion == "3":
        print("Este es un ejemplo de menú simple.")
    elif opcion == "4":
        print("Saliendo del programa...")
    else:
        print("Opción inválida, intenta nuevamente.")
```

Estructuras presentes:

* Repetición: bucle `while`.
* Decisiones: cadena de `if/elif/else`.
* Secuencias de acciones en cada opción.

---

### 11.7 Perderle el miedo a “algoritmia”: pensar en pasos

La palabra “algoritmia” a menudo asusta porque suena teórica, pero en realidad, casi todo lo que estás haciendo es **algoritmia aplicada**. Algunas ideas para reforzar tu confianza:

1. Describe el problema en lenguaje natural
   Antes de tocar el teclado, escribe en palabras:

   * “Primero pido los datos.”
   * “Después los valido.”
   * “Luego los recorro y calculo el total.”
   * “Al final, muestro el resultado.”

2. Identifica las estructuras
   Señala qué parte es secuencia, qué parte es decisión y qué parte es repetición. No necesitas más para los problemas básicos y muchos intermedios.

3. Dibuja un diagrama rápido (aunque sea mental)

   * Un bloque detrás de otro → secuencia.
   * Un rombo que bifurca → `if`.
   * Un rombo con flecha que vuelve → `while` o `for`.

4. Traduce a código con calma

   * Cada bloque de acciones → grupo de líneas con la misma sangría.
   * Cada decisión → `if` / `elif` / `else`.
   * Cada repetición → `for` / `while`.

5. Prueba con ejemplos simples
   Antes de generalizar, usa datos pequeños (2 o 3 elementos) que puedas seguir mentalmente o incluso en papel.

---

### 11.8 Ejemplo integrador: caja registradora simple

Construyamos un ejemplo más completo que use las tres estructuras:

Objetivo:

* Registrar productos con precio.
* Seguir pidiendo productos hasta que el usuario escriba “fin”.
* Calcular total, número de productos y precio promedio.
* Aplicar un descuento si el total supera 1000.

Algoritmo en pasos:

1. Inicializar contador de productos y acumulador de total.
2. Repetir:

   * Pedir nombre del producto.
   * Si el nombre es “fin” → salir del bucle.
   * Pedir precio.
   * Sumar precio al acumulador.
   * Aumentar contador.
3. Si el contador es 0 → no hay productos, mostrar mensaje y terminar.
4. Calcular promedio = total / cantidad.
5. Si total > 1000 → aplicar descuento del 5 %.
6. Mostrar resumen.

Código:

```python
total = 0.0
cantidad = 0

while True:
    nombre = input("Nombre del producto (o 'fin' para terminar): ")
    if nombre.lower() == "fin":
        break

    precio = float(input(f"Precio de {nombre}: "))
    total += precio
    cantidad += 1

if cantidad == 0:
    print("No se registraron productos.")
else:
    promedio = total / cantidad

    if total > 1000:
        descuento = total * 0.05
    else:
        descuento = 0.0

    total_final = total - descuento

    print("\n--- RESUMEN DE COMPRA ---")
    print("Cantidad de productos:", cantidad)
    print("Total bruto:", total)
    print("Descuento aplicado:", descuento)
    print("Total final a pagar:", total_final)
    print("Precio promedio por producto:", promedio)
```

Estructuras identificadas:

* Secuencia: inicialización, cálculos finales, mensajes.
* Repetición: `while` que pide productos hasta “fin”.
* Decisiones:

  * Dentro del bucle, para salir cuando el nombre es “fin”.
  * Después, para evitar división por cero si no hay productos.
  * Luego, para aplicar o no el descuento.

Este tipo de problema es un buen ejemplo de “algoritmia” práctica: no hay fórmulas extrañas, solo organización de pasos.

---

### 11.9 Resumen del capítulo

En este capítulo:

* Identificaste las tres estructuras algorítmicas clásicas: secuencia, decisión y repetición, que son la base de casi todos tus programas.
* Viste cómo las secuencias representan acciones una detrás de otra, sin bifurcaciones.
* Revisaste las decisiones como bloques `if/elif/else` que seleccionan caminos distintos en función de condiciones lógicas.
* Repasaste las repeticiones con bucles `for` y `while`, asociados a las flechas que “vuelven” en los diagramas de flujo.
* Aprendiste a correlacionar símbolos de diagramas de flujo (óvalos, rectángulos, rombos) con estructuras concretas de Python.
* Practicaste patrones combinados: validación de entrada, menús, acumuladores de totales, promedios, descuentos y salidas condicionadas.
* Trabajaste la idea de que “algoritmia” no es más que describir un problema en pasos, identificar bloques de secuencia/decisión/repetición y traducirlos a código de forma sistemática.
* Implementaste un ejemplo integrador de caja registradora simple que combina todas las estructuras de control vistas hasta ahora.

---

# Capítulo 12

## Complejidad: pensar en eficiencia sin fórmulas raras

Hasta ahora nos centramos en que el código funcione y sea correcto. El siguiente paso natural es preguntarse: ¿qué tan rápido funciona?, ¿qué pasa si en lugar de 10 elementos tengo 10.000 o un millón? Esa conversación es la que suele introducir la famosa notación **Big-O**.

En este capítulo vamos a trabajar una **intuición práctica**, sin meternos en demostraciones matemáticas: entender qué significa que un algoritmo sea lineal, cuadrático o logarítmico, y cómo comparar soluciones distintas midiendo tiempos reales con Python.

---

### 12.1 ¿Qué es la complejidad algorítmica?

La complejidad algorítmica intenta responder a una pregunta sencilla:

> Si aumento el tamaño de los datos de entrada, ¿cómo crece el tiempo que tarda mi programa?

No nos interesa saber si tarda 0.01 o 0.02 segundos en tu máquina, sino **cómo escala** cuando pasas de 100 a 1.000, 10.000 o 1.000.000 elementos.

Ejemplo intuitivo:

* Si revisar una lista de 100 números me lleva 1 segundo, y revisar una lista de 200 números me lleva 2 segundos, puedo decir (muy informalmente) que el tiempo crece **linealmente** con la cantidad de números.
* Si revisar una lista de 100 números me lleva 1 segundo y revisar 200 me lleva 4 segundos, el crecimiento se parece más a algo **cuadrático** (crece “mucho más rápido” que lineal).

La notación Big-O sirve para expresar ese crecimiento de manera estandarizada: O(1), O(n), O(n²), O(log n), etc.

---

### 12.2 Big-O sin fórmulas raras

La notación Big-O se enfoca en el **comportamiento cuando los datos son muy grandes**. Ignora:

* Constantes (si algo tarda 2·n o 5·n se considera O(n)).
* Detalles pequeños (si hay 3 operaciones más o menos no cambia la clasificación).

La idea es:

* **O(1)**: tiempo constante, no depende del tamaño de los datos.
* **O(n)**: tiempo lineal, crece proporcionalmente al tamaño.
* **O(n²)**: tiempo cuadrático, crece como “n por n”.
* **O(log n)**: tiempo logarítmico, crece muy despacio.
* **O(n log n)**: típico de algoritmos eficientes de ordenamiento.

No se trata de que una notación sea “mágica”, sino de tener un lenguaje para comparar:

* “Esta solución recorre la lista una vez (O(n)).”
* “Esta otra compara cada elemento con todos los demás (O(n²)).”

---

### 12.3 Ejemplos de O(1): tiempo constante

Un algoritmo es O(1) cuando el número de operaciones no crece con el tamaño de la entrada.

Ejemplos:

```python
def obtener_primero(lista):
    return lista[0]  # acceso por índice: siempre cuesta lo mismo
```

```python
def es_par(n):
    return n % 2 == 0  # una operación, independientemente del valor de n
```

Da igual si la lista tiene 10 elementos o 10.000, acceder al índice 0 cuesta lo mismo en términos de operaciones. Eso es tiempo constante.

---

### 12.4 Ejemplos de O(n): tiempo lineal

Un algoritmo es O(n) cuando el tiempo crece proporcionalmente al tamaño de la entrada.

Ejemplo: recorrer una lista para imprimir sus elementos.

```python
def imprimir_todos(lista):
    for elemento in lista:
        print(elemento)
```

Si la lista tiene:

* 10 elementos, el bucle se ejecuta 10 veces.
* 1.000 elementos, el bucle se ejecuta 1.000 veces.

Otro ejemplo: buscar un elemento en una lista sin ordenar (búsqueda lineal):

```python
def contiene(lista, objetivo):
    for elemento in lista:
        if elemento == objetivo:
            return True
    return False
```

En el peor caso:

* El objetivo no está, o está al final.
* Tenemos que revisar todos los elementos → el tiempo crece con n.

Eso es O(n).

---

### 12.5 Ejemplos de O(n²): tiempo cuadrático

Un algoritmo es O(n²) cuando el tiempo crece aproximadamente como n multiplicado por n. Suelen aparecer con **bucles anidados** que recorren la misma colección.

Ejemplo clásico: comparar todos los elementos con todos los demás.

```python
def hay_duplicados(lista):
    for i in range(len(lista)):
        for j in range(i + 1, len(lista)):
            if lista[i] == lista[j]:
                return True
    return False
```

Si la lista tiene:

* 10 elementos, el número de comparaciones es del orden de 10 × 10.
* 1.000 elementos, las comparaciones son del orden de 1.000 × 1.000 (un millón).

Esto escala mucho peor que una solución lineal. Para listas pequeñas no importa, pero para datos grandes la diferencia es enorme.

Otra forma de verlo:

* Si duplicas el tamaño de la lista, el tiempo se multiplica por aproximadamente 4.
* En cambio, en O(n), duplicar la lista duplica el tiempo (factor 2).

---

### 12.6 Ejemplos de O(log n): tiempo logarítmico

El tiempo logarítmico aparece cuando en cada paso **reduce el problema a la mitad** aproximadamente. Un ejemplo clásico es la **búsqueda binaria**, que requiere que la lista esté ordenada.

Idea de la búsqueda binaria:

1. Mirar el elemento del medio.
2. Si es el que buscas, terminas.
3. Si el objetivo es menor, ignoras la mitad derecha y repites en la mitad izquierda.
4. Si es mayor, ignoras la mitad izquierda y repites en la mitad derecha.

Código simplificado:

```python
def busqueda_binaria(lista_ordenada, objetivo):
    izquierda = 0
    derecha = len(lista_ordenada) - 1

    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        valor_medio = lista_ordenada[medio]

        if valor_medio == objetivo:
            return True
        elif valor_medio < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1

    return False
```

Cada iteración descarta la mitad de los elementos. Si tenías 1.000.000 de elementos, después de una iteración quedan ~500.000, luego 250.000, luego 125.000 y así sucesivamente. El número de pasos crece muy lentamente cuando n crece: eso es O(log n).

---

### 12.7 Comparar crecimientos de forma intuitiva

Imaginemos que el tamaño de los datos se multiplica por 10: pasas de 1.000 a 10.000 elementos. ¿Cómo crece el tiempo de ejecución?

* O(1): prácticamente igual.
* O(log n): crece muy poco.
* O(n): el tiempo se multiplica aproximadamente por 10.
* O(n²): el tiempo se multiplica aproximadamente por 100.

Esto no significa que “O(n² siempre es malo” o “O(n) siempre es bueno”. Si n es pequeño, casi cualquier cosa sirve. La complejidad se vuelve importante cuando quieres programas que puedan escalar sin volverse inusables.

---

### 12.8 O(n log n): un invitado frecuente

Muchos algoritmos de ordenamiento eficientes tienen complejidad O(n log n). Por ejemplo, variantes de:

* Merge sort.
* Quick sort (en promedio).

Sin entrar en los detalles, la idea es que:

* Necesitan “tocar” los n elementos (componente lineal).
* Pero usan una estrategia de divide y vencerás que introduce el factor log n.

En la práctica, O(n log n) escala bastante bien y suele ser aceptable para tamaños grandes de datos.

---

### 12.9 Medir tiempos reales con Python

La complejidad te da una **tendencia teórica**, pero siempre es útil medir. Python ofrece varias formas; una sencilla es usar `time.perf_counter`.

Ejemplo comparando una función O(n) con otra O(n²) para listas de distintos tamaños:

```python
import time

def suma_lineal(lista):
    total = 0
    for x in lista:
        total += x
    return total


def suma_cuadratica(lista):
    total = 0
    for i in range(len(lista)):
        for j in range(len(lista)):
            if i == j:
                total += lista[i]
    return total


def medir_tiempo(funcion, datos):
    inicio = time.perf_counter()
    funcion(datos)
    fin = time.perf_counter()
    return fin - inicio


for n in [1000, 3000, 6000]:
    datos = list(range(n))
    t_lineal = medir_tiempo(suma_lineal, datos)
    t_cuadratica = medir_tiempo(suma_cuadratica, datos)
    print(f"n = {n}")
    print(f"  Tiempo O(n):   {t_lineal:.6f} segundos")
    print(f"  Tiempo O(n²):  {t_cuadratica:.6f} segundos")
```

Ideas clave:

* `time.perf_counter()` da una medida de tiempo de alta resolución.
* No te interesa el valor exacto, sino cómo crece al aumentar `n`.
* Verás que `suma_cuadratica` se dispara mucho más rápido que `suma_lineal`.

Para pruebas más serias, puedes usar el módulo `timeit`, pero `perf_counter` es suficiente para desarrollar intuición.

---

### 12.10 Medir búsqueda lineal vs binaria

Otro ejemplo práctico: comparar una búsqueda O(n) con una O(log n).

```python
import time

def busqueda_lineal(lista, objetivo):
    for x in lista:
        if x == objetivo:
            return True
    return False


def busqueda_binaria(lista_ordenada, objetivo):
    izquierda = 0
    derecha = len(lista_ordenada) - 1

    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        valor_medio = lista_ordenada[medio]

        if valor_medio == objetivo:
            return True
        elif valor_medio < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1

    return False


def medir_tiempo_busqueda(funcion, datos, objetivo):
    inicio = time.perf_counter()
    funcion(datos, objetivo)
    fin = time.perf_counter()
    return fin - inicio


for n in [10_000, 100_000, 1_000_000]:
    datos = list(range(n))
    objetivo = n - 1  # peor caso para la búsqueda lineal

    t_lineal = medir_tiempo_busqueda(busqueda_lineal, datos, objetivo)
    t_binaria = medir_tiempo_busqueda(busqueda_binaria, datos, objetivo)

    print(f"n = {n}")
    print(f"  Lineal:   {t_lineal:.6f} segundos")
    print(f"  Binaria:  {t_binaria:.66f} segundos")
```

En listas pequeñas la diferencia puede ser mínima, pero a medida que n crece, la búsqueda binaria se mantiene muy eficiente en comparación con la lineal.

---

### 12.11 Eficiencia teórica vs mundo real

La complejidad es una guía, no una religión. Hay otros factores:

* **Constantes ocultas**: a veces un algoritmo O(n) con una constante muy grande puede ser más lento que uno O(n log n) para tamaños pequeños.
* **Implementaciones optimizadas**: muchas funciones de la librería estándar de Python están implementadas en C, muy optimizadas.
* **Simples es mejor**: una solución O(n) pero clara puede ser preferible a una solución O(log n) compleja, especialmente si n no va a ser enorme.

Lo importante es:

1. Entender el orden de crecimiento.
2. Saber detectar cuándo una solución O(n²) o peor es un problema.
3. Tener alternativas más eficientes en tu caja de herramientas.

---

### 12.12 Resumen del capítulo

En este capítulo:

* Viste qué es la complejidad algorítmica como idea práctica: cómo crece el tiempo de ejecución cuando crece el tamaño de los datos de entrada.
* Te familiarizaste con la notación Big-O sin fórmulas raras, usándola como un lenguaje para hablar de eficiencia: O(1), O(n), O(n²), O(log n), O(n log n).
* Trabajaste ejemplos concretos de:

  * Tiempo constante (O(1)): accesos directos, operaciones simples.
  * Tiempo lineal (O(n)): recorridos de listas, búsqueda lineal.
  * Tiempo cuadrático (O(n²)): bucles anidados comparando todos con todos.
  * Tiempo logarítmico (O(log n)): búsqueda binaria reduciendo el problema a la mitad en cada paso.
* Viste cómo el crecimiento del tiempo cambia de manera dramática entre O(n) y O(n²) cuando el tamaño de los datos aumenta.
* Aprendiste a medir tiempos reales con `time.perf_counter` y a comparar empíricamente distintas soluciones, reforzando la intuición teórica con experimentos.
* Discutiste la diferencia entre eficiencia teórica y performance real, entendiendo que la complejidad es una guía, no una regla absoluta.

---

# Capítulo 13

## Algoritmos de búsqueda

En capítulos anteriores ya vimos cómo recorrer listas, usar condicionales y bucles, e incluso hablamos de complejidad. Todo eso se junta ahora en un tema fundamental: **buscar información dentro de una colección de datos**.

En la práctica, buscar es una de las operaciones más frecuentes: localizar un producto en un catálogo, comprobar si un usuario existe, encontrar un número en una lista, etc. En este capítulo veremos dos estrategias clásicas:

* **Búsqueda lineal**
* **Búsqueda binaria**

Analizaremos cuándo se puede usar cada una, cuáles son sus requisitos, cómo se implementan paso a paso y cómo se comportan con listas pequeñas y grandes.

---

### 13.1 ¿Qué es un algoritmo de búsqueda?

Un **algoritmo de búsqueda** responde a una pregunta simple:

> ¿Está este elemento dentro de esta colección?
> (y, en algunos casos, ¿en qué posición está?)

Más formalmente:

* Entrada:

  * Una colección de elementos (por ejemplo, una lista).
  * Un valor objetivo que queremos encontrar.
* Salida:

  * Algún tipo de respuesta:

    * Encontrado / no encontrado.
    * Índice donde se encuentra.
    * Lista de todas las posiciones donde aparece, etc.

La forma de recorrer y aprovechar la estructura de los datos es lo que define al algoritmo y su eficiencia.

---

### 13.2 Búsqueda lineal: simple y universal

La **búsqueda lineal** es la estrategia más simple: recorre los elementos uno por uno hasta encontrar el objetivo (o llegar al final).

Características:

* No requiere que la lista esté ordenada.
* Sirve para cualquier tipo de colección que se pueda recorrer secuencialmente.
* Su complejidad en el peor caso es **O(n)**.

#### 13.2.1 Implementación básica (True/False)

Primera versión: simplemente queremos saber si el elemento está o no en la lista.

```python
def busqueda_lineal(explorada, objetivo):
    """
    Devuelve True si objetivo está en la lista explorada, False en caso contrario.
    """
    for elemento in explorada:
        if elemento == objetivo:
            return True
    return False
```

Uso:

```python
numeros = [10, 3, 7, 20, 5]

print(busqueda_lineal(numeros, 7))   # True
print(busqueda_lineal(numeros, 100)) # False
```

Lógica:

* Recorre la lista desde el primer elemento hasta el último.
* Si encuentra uno igual al objetivo, responde `True` y termina.
* Si termina el bucle sin encontrar nada, responde `False`.

#### 13.2.2 Versión con posición (índice)

A veces queremos saber **en qué índice** se encontró el elemento. En ese caso podemos recorrer la lista con `range` o con `enumerate`.

```python
def busqueda_lineal_indice(explorada, objetivo):
    """
    Devuelve el índice del objetivo si se encuentra, o -1 si no está.
    """
    for i, elemento in enumerate(explorada):
        if elemento == objetivo:
            return i
    return -1
```

Uso:

```python
numeros = [10, 3, 7, 20, 5]

pos = busqueda_lineal_indice(numeros, 20)
if pos != -1:
    print("Encontrado en la posición:", pos)
else:
    print("No se encontró el elemento.")
```

Podríamos devolver `None` en lugar de `-1`, según el estilo que prefieras.

---

### 13.3 Complejidad de la búsqueda lineal

En el mejor de los casos, el elemento se encuentra en la primera posición:

* Solo se hace una comparación.

En el peor de los casos:

* El elemento no está, o está al final de la lista.
* Debemos recorrer todos los elementos.

En promedio (si suponemos que el objetivo puede estar en cualquier posición con igual probabilidad), se revisa aproximadamente la mitad de la lista. Sin embargo, cuando hablamos de Big-O, nos quedamos con el comportamiento del **peor caso**:

* Complejidad temporal: O(n).
* Complejidad espacial: O(1), solo usamos unas pocas variables adicionales.

La búsqueda lineal es razonable para listas pequeñas o cuando no podemos garantizar orden.

---

### 13.4 Búsqueda binaria: aprovechar el orden

La **búsqueda binaria** es más sofisticada y mucho más eficiente, pero tiene un requisito clave:

> La lista debe estar ordenada.

Idea general:

1. Se toma el elemento del medio de la lista.
2. Se compara con el objetivo.
3. Si es igual, terminamos.
4. Si el objetivo es menor, ignoramos la mitad derecha y repetimos en la mitad izquierda.
5. Si el objetivo es mayor, ignoramos la mitad izquierda y repetimos en la mitad derecha.

Cada vez que hacemos una comparación, descartamos aproximadamente la **mitad** de los elementos restantes. Por eso su complejidad es O(log n).

#### 13.4.1 Implementación iterativa

Supongamos que tenemos una lista ordenada de números en forma ascendente:

```python
def busqueda_binaria(lista_ordenada, objetivo):
    """
    Devuelve True si objetivo está en lista_ordenada usando búsqueda binaria,
    False en caso contrario. Requiere que la lista esté ordenada ascendentemente.
    """
    izquierda = 0
    derecha = len(lista_ordenada) - 1

    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        valor_medio = lista_ordenada[medio]

        if valor_medio == objetivo:
            return True
        elif valor_medio < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1

    return False
```

Uso:

```python
numeros = [1, 3, 5, 7, 9, 11, 13]

print(busqueda_binaria(numeros, 7))   # True
print(busqueda_binaria(numeros, 4))   # False
```

Detalles importantes:

* `izquierda` y `derecha` delimitan el segmento de la lista donde buscamos.
* `medio` es el índice que divide ese segmento en dos.
* En cada paso, actualizamos `izquierda` o `derecha` para reducir el rango.

#### 13.4.2 Versión que devuelve índice

Al igual que con la búsqueda lineal, es frecuente querer saber el índice donde se encontró el elemento.

```python
def busqueda_binaria_indice(lista_ordenada, objetivo):
    """
    Devuelve el índice del objetivo si se encuentra, o -1 si no está.
    Requiere que la lista esté ordenada ascendentemente.
    """
    izquierda = 0
    derecha = len(lista_ordenada) - 1

    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        valor_medio = lista_ordenada[medio]

        if valor_medio == objetivo:
            return medio
        elif valor_medio < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1

    return -1
```

---

### 13.5 Requisito de ordenamiento previo

La gran diferencia entre búsqueda lineal y binaria es esta:

* Búsqueda lineal → no requiere que la lista esté ordenada.
* Búsqueda binaria → solo funciona correctamente si la lista está ordenada.

Eso lleva a una pregunta práctica:

> ¿Siempre conviene ordenar la lista para poder usar búsqueda binaria?

Depende del contexto:

* Si vas a hacer **muchas búsquedas** sobre la misma lista, puede valer la pena ordenarla una vez (O(n log n)) y luego usar búsqueda binaria repetidamente (O(log n) por búsqueda).
* Si solo vas a hacer **una única búsqueda** y la lista no está ordenada, probablemente no conviene ordenarla, porque ordenar es más costoso que hacer una búsqueda lineal.

Ejemplo típico:

* Lista de usuarios que apenas cambia, pero sobre la que haces miles de búsquedas al día → ordenarla + búsqueda binaria.
* Lista de valores que solo usas una vez para una consulta rápida → búsqueda lineal.

---

### 13.6 Comparación lineal vs binaria (teórica)

Recordemos:

* Búsqueda lineal: O(n).
* Búsqueda binaria: O(log n).

Si comparamos cómo crecen estos valores:

* Para n = 1.000:

  * n ≈ 1.000
  * log₂(n) ≈ 10
* Para n = 1.000.000:

  * n ≈ 1.000.000
  * log₂(n) ≈ 20

Mientras que la búsqueda lineal necesita hasta n comparaciones en el peor caso, la binaria necesita alrededor de log₂(n), que crece muy lentamente.

En otras palabras:

* Si doblamos el tamaño de la lista, la búsqueda lineal duplica el tiempo.
* Si doblamos el tamaño de la lista, la búsqueda binaria simplemente suma una comparación más aproximadamente.

---

### 13.7 Comparación práctica midiendo tiempos

Veamos cómo medir tiempos en Python para reforzar la intuición. Aquí no buscamos precisión científica, sino comparación de tendencias.

```python
import time

def busqueda_lineal(lista, objetivo):
    for x in lista:
        if x == objetivo:
            return True
    return False


def busqueda_binaria(lista_ordenada, objetivo):
    izquierda = 0
    derecha = len(lista_ordenada) - 1

    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        valor_medio = lista_ordenada[medio]

        if valor_medio == objetivo:
            return True
        elif valor_medio < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1

    return False


def medir_tiempo(funcion, datos, objetivo):
    inicio = time.perf_counter()
    funcion(datos, objetivo)
    fin = time.perf_counter()
    return fin - inicio


for n in [10_000, 100_000, 1_000_000]:
    datos = list(range(n))  # lista ordenada de 0 a n-1
    objetivo = n - 1        # peor caso para la búsqueda lineal

    t_lineal = medir_tiempo(busqueda_lineal, datos, objetivo)
    t_binaria = medir_tiempo(busqueda_binaria, datos, objetivo)

    print(f"n = {n}")
    print(f"  Búsqueda lineal : {t_lineal:.6f} segundos")
    print(f"  Búsqueda binaria: {t_binaria:.6f} segundos")
```

En una máquina normal verás que:

* Para n = 10.000, ambas son bastante rápidas, pero la binaria ya suele ser más eficiente.
* Para n = 1.000.000, la diferencia se vuelve muy clara: la lineal tarda mucho más.

Ten en cuenta:

* La lista `datos` ya está ordenada, así que la binaria trabaja en condiciones ideales.
* Si tuvieras que ordenar antes, deberías sumar ese costo a la ecuación.

---

### 13.8 Casos de uso típicos

Algunos escenarios donde elegir uno u otro:

#### 13.8.1 Cuándo usar búsqueda lineal

* La lista es pequeña (por ejemplo, menos de unos cientos o miles de elementos).
* La lista no está ordenada y solo harás una o pocas búsquedas.
* No quieres pagar el costo de reordenar o mantener el orden.
* Estás trabajando con flujos de datos donde no tiene sentido ordenar (por ejemplo, leer línea a línea un archivo grande una única vez).

#### 13.8.2 Cuándo usar búsqueda binaria

* La lista está ordenada o puedes ordenarla una vez y reutilizarla.
* Vas a hacer muchas búsquedas sobre los mismos datos.
* Te importa que el rendimiento se mantenga aceptable incluso si la colección crece mucho.
* Estás implementando estructuras de datos más avanzadas (árboles de búsqueda, diccionarios ordenados, etc.).

En muchos casos, y sobre todo en Python, ni siquiera escribirás tú mismo la búsqueda binaria: usarás estructuras de datos y funciones de la biblioteca estándar (por ejemplo, diccionarios o el módulo `bisect`) que ya implementan búsquedas eficientes.

---

### 13.9 Búsqueda con varias coincidencias

Hasta ahora nos concentramos en saber **si existe** el elemento o en encontrar una **primera coincidencia**. Pero a veces quieres todas las posiciones donde aparece.

#### 13.9.1 Búsqueda lineal con múltiples resultados

En este caso, la búsqueda lineal vuelve a ser la herramienta natural:

```python
def buscar_todos_lineal(lista, objetivo):
    """
    Devuelve una lista con todos los índices donde aparece objetivo.
    Si no aparece, la lista será vacía.
    """
    indices = []
    for i, valor in enumerate(lista):
        if valor == objetivo:
            indices.append(i)
    return indices
```

Uso:

```python
datos = [5, 3, 7, 3, 9, 3]

posiciones = buscar_todos_lineal(datos, 3)
print("El valor 3 aparece en las posiciones:", posiciones)
```

La complejidad sigue siendo O(n), porque hay que recorrer toda la lista para estar seguros de haber encontrado todas las coincidencias.

Para múltiples coincidencias, la búsqueda binaria puede ayudar a encontrar una primera posición y luego explorar vecinos, pero la implementación es más compleja y excede el objetivo básico de este capítulo. Lo importante es que entiendas que el patrón fundamental no cambia: recorrer y comparar.

---

### 13.10 Errores comunes en búsqueda binaria

Al implementar búsqueda binaria “a mano” es fácil cometer errores sutiles en los índices. Algunos fallos típicos:

1. **Calcular mal el índice medio**
   Usar `(izquierda + derecha) / 2` en lugar de división entera. Debe usarse `//` para que el índice sea entero.

2. **No actualizar correctamente los límites**

   * Si `valor_medio < objetivo`, debes mover `izquierda` a `medio + 1`.
   * Si `valor_medio > objetivo`, debes mover `derecha` a `medio - 1`.

   Si dejas `izquierda = medio` o `derecha = medio`, puedes crear un bucle infinito en listas pequeñas.

3. **Confundir condiciones de salida**
   La condición típica del bucle es `while izquierda <= derecha:`.
   Si usas `<` en lugar de `<=`, puedes saltarte casos borde en listas de uno o dos elementos si no ajustas la lógica.

Cuando estés aprendiendo, conviene probar con listas muy pequeñas y seguir el flujo paso a paso, incluso imprimiendo `izquierda`, `derecha` y `medio` para entender cómo se va acotando la búsqueda.

---

### 13.11 Resumen del capítulo

En este capítulo:

* Entendiste qué es un algoritmo de búsqueda: dado un conjunto de datos y un objetivo, determinar si está presente y, en muchos casos, en qué posición.
* Trabajaste con la búsqueda lineal, la estrategia más sencilla y universal, que recorre la lista elemento a elemento:

  * Viste versiones que devuelven True/False y versiones que devuelven el índice.
  * Analizaste su complejidad O(n) y cuándo es suficiente.
* Aprendiste la búsqueda binaria como un algoritmo más eficiente que explota el orden de los datos:

  * Viste su requisito fundamental: la lista debe estar ordenada.
  * Implementaste versiones que devuelven True/False y que devuelven el índice.
  * Entendiste que su complejidad es O(log n), lo que la vuelve ideal para colecciones muy grandes y muchas búsquedas.
* Comparaste ambas estrategias, tanto teóricamente como mediante mediciones de tiempo usando `time.perf_counter`.
* Discutiste cuándo conviene cada una:

  * Lineal: listas pequeñas, pocas búsquedas, datos no ordenados.
  * Binaria: listas ordenadas, muchas búsquedas, necesidad de escalar bien.
* Viste cómo extender la búsqueda lineal para obtener todas las posiciones donde aparece un valor.
* Revisaste errores típicos al implementar búsqueda binaria a mano, especialmente relacionados con los índices y las condiciones del bucle.

---

# Capítulo 14

## Algoritmos de ordenamiento

Buscar datos es mucho más fácil si antes están ordenados. Por eso el ordenamiento es una operación básica en casi cualquier programa: desde mostrar una lista de usuarios por apellido, hasta ordenar resultados por fecha o precio. En este capítulo verás tres algoritmos clásicos de ordenamiento (bubble sort, selection sort e insertion sort) y luego una introducción al `sort` nativo de Python (Timsort), que es lo que realmente usarás en producción.

El objetivo no es que reinventes la rueda cada vez que quieras ordenar, sino que entiendas cómo piensan estos algoritmos, qué complejidad tienen y por qué, en la práctica, casi siempre conviene confiar en la biblioteca estándar.

---

### 14.1 ¿Por qué ordenar?

Algunas razones típicas para ordenar colecciones:

* Hacer búsqueda binaria (necesita datos ordenados).
* Mostrar información al usuario de forma legible (por nombre, por fecha, por importe).
* Detectar patrones (duplicados, máximos/mínimos en posiciones esperadas).
* Simplificar otros algoritmos que se benefician del orden.

Ordenar tiene un costo: tiempo de CPU y, a veces, memoria extra. Por eso es importante conocer la eficiencia de las distintas técnicas.

---

### 14.2 Bubble sort: el clásico de los ejemplos

**Idea general**: comparar elementos adyacentes e ir “burbujeando” los más grandes hacia el final de la lista en sucesivas pasadas.

Proceso intuitivo:

1. Recorres la lista comparando pares `(i, i+1)`.
2. Si están en orden, los dejas. Si no, los intercambias.
3. Tras una pasada completa, el elemento más grande queda al final.
4. Repites el proceso para el resto, hasta que no haya más intercambios.

#### 14.2.1 Implementación básica

```python
def bubble_sort(lista):
    n = len(lista)
    for i in range(n - 1):
        for j in range(0, n - 1 - i):
            if lista[j] > lista[j + 1]:
                lista[j], lista[j + 1] = lista[j + 1], lista[j]
```

Uso:

```python
datos = [5, 1, 4, 2, 8]
bubble_sort(datos)
print(datos)  # [1, 2, 4, 5, 8]
```

Características:

* Complejidad temporal en el peor y promedio caso: O(n²).
* Complejidad espacial: O(1) adicional (ordena “in place”).
* Suele considerarse estable (no altera el orden relativo de elementos iguales) en esta implementación.

#### 14.2.2 Optimización con bandera

Podemos mejorar ligeramente el rendimiento en listas casi ordenadas: si en una pasada no hay intercambios, la lista ya está ordenada y podemos detenernos.

```python
def bubble_sort_mejorado(lista):
    n = len(lista)
    for i in range(n - 1):
        hubo_intercambio = False
        for j in range(0, n - 1 - i):
            if lista[j] > lista[j + 1]:
                lista[j], lista[j + 1] = lista[j + 1], lista[j]
                hubo_intercambio = True
        if not hubo_intercambio:
            break
```

En el mejor caso (lista ya ordenada) esta versión se acerca a O(n).

---

### 14.3 Selection sort: seleccionar el mínimo en cada pasada

**Idea general**: en cada pasada eliges el elemento más pequeño del segmento no ordenado y lo colocas en su posición definitiva.

Proceso:

1. Buscar el mínimo desde la posición 0 hasta el final y colocarlo en la posición 0.
2. Buscar el mínimo desde la posición 1 hasta el final y colocarlo en la posición 1.
3. Repetir hasta que toda la lista esté ordenada.

#### 14.3.1 Implementación

```python
def selection_sort(lista):
    n = len(lista)
    for i in range(n - 1):
        indice_minimo = i
        for j in range(i + 1, n):
            if lista[j] < lista[indice_minimo]:
                indice_minimo = j
        if indice_minimo != i:
            lista[i], lista[indice_minimo] = lista[indice_minimo], lista[i]
```

Uso:

```python
datos = [64, 25, 12, 22, 11]
selection_sort(datos)
print(datos)  # [11, 12, 22, 25, 64]
```

Características:

* Complejidad temporal: O(n²) siempre (no mejora en el mejor caso).
* Complejidad espacial: O(1).
* No es estable en la implementación clásica (puede cambiar el orden de elementos iguales al intercambiar).

Ventaja respecto a bubble sort:

* Realiza menos intercambios (uno por iteración externa, como máximo), lo que puede ser beneficioso cuando los swaps son costosos (por ejemplo, estructuras grandes o acceso lento).

---

### 14.4 Insertion sort: insertar ordenando

**Idea general**: construir la lista ordenada de izquierda a derecha, insertando cada nuevo elemento en el lugar que corresponde dentro de la parte ya ordenada.

Proceso:

1. Considerar que el primer elemento ya está ordenado.
2. Tomar el siguiente elemento (llamémoslo “clave”).
3. Desplazar hacia la derecha los elementos de la parte ordenada que sean mayores que la “clave”.
4. Insertar la “clave” en el hueco que queda.
5. Repetir para todos los elementos.

Este es el algoritmo que intuitivamente usas al ordenar cartas en la mano.

#### 14.4.1 Implementación

```python
def insertion_sort(lista):
    n = len(lista)
    for i in range(1, n):
        clave = lista[i]
        j = i - 1
        while j >= 0 and lista[j] > clave:
            lista[j + 1] = lista[j]
            j -= 1
        lista[j + 1] = clave
```

Uso:

```python
datos = [5, 2, 4, 6, 1, 3]
insertion_sort(datos)
print(datos)  # [1, 2, 3, 4, 5, 6]
```

Características:

* Complejidad temporal:

  * Peor caso: O(n²).
  * Mejor caso (lista ya ordenada): O(n).
* Complejidad espacial: O(1).
* Es estable (no altera el orden relativo de elementos iguales).

Ventajas:

* Muy bueno para listas **pequeñas**.
* Muy eficiente cuando la lista ya está **casi ordenada**.
* Simplicidad de implementación.

Por estas razones, muchos algoritmos de ordenamiento más avanzados usan insertion sort como “motor” interno para sublistas pequeñas.

---

### 14.5 Comparando los tres algoritmos clásicos

Los tres algoritmos tienen complejidad O(n²) en el peor caso, pero su comportamiento práctico y sus propiedades pueden variar.

Resumen:

* **Bubble sort**

  * Muy simple de entender.
  * Estable.
  * Con optimización, mejora en listas casi ordenadas.
  * Pocos usos reales fuera de la enseñanza.

* **Selection sort**

  * También simple.
  * Poco uso práctico porque siempre hace O(n²) comparaciones, sin mejor caso.
  * Menos intercambios que bubble sort.
  * No es estable en su forma estándar.

* **Insertion sort**

  * Fácil de relacionar con situaciones reales (ordenar cartas).
  * Muy eficiente en listas pequeñas o casi ordenadas.
  * Estable.
  * Sí tiene aplicaciones prácticas como subrutina en otros algoritmos.

Desde el punto de vista didáctico:

* Bubble y selection sort te ayudan a entender los mecanismos básicos de comparación e intercambio.
* Insertion sort te muestra cómo una buena idea puede ser simple y a la vez más eficiente en casos concretos.

Desde el punto de vista profesional:

* Rara vez necesitarás implementar estos algoritmos manualmente.
* Son más una herramienta para entender conceptos que para usarlos en producción.

---

### 14.6 Ordenar en Python con `sort` y `sorted` (Timsort)

En Python, casi siempre deberás usar el ordenamiento que ya viene integrado:

* `lista.sort()` → ordena la lista **en sitio** (modifica la lista existente).
* `sorted(iterable)` → devuelve una **nueva lista** ordenada, sin modificar el original.

Ejemplos:

```python
numeros = [5, 2, 9, 1]
numeros.sort()
print(numeros)  # [1, 2, 5, 9]

otros = [3, 7, 4]
ordenados = sorted(otros)
print(otros)      # [3, 7, 4]
print(ordenados)  # [3, 4, 7]
```

#### 14.6.1 Timsort: qué es (sin entrar en detalles técnicos)

El algoritmo que usa Python se llama **Timsort**. Está diseñado para:

* Combinar ideas de merge sort e insertion sort.
* Aprovechar el hecho de que, en la práctica, muchas listas ya vienen parcialmente ordenadas.
* Ofrecer en promedio y en el peor caso complejidad O(n log n).
* Ser **estable** (mantiene el orden relativo de elementos iguales).

No necesitas implementar Timsort; ya viene optimizado en C dentro del intérprete.

#### 14.6.2 Ordenar por campos específicos: `key`

La mayoría de las veces no ordenarás números “desnudos”, sino objetos o estructuras más complejas. Python permite especificar una función `key` que extrae el valor por el cual se quiere ordenar.

Ejemplos:

Ordenar cadenas por longitud:

```python
palabras = ["python", "es", "genial"]
palabras.sort(key=len)
print(palabras)  # ['es', 'genial', 'python'] (dependiendo de las longitudes)
```

Ordenar una lista de diccionarios por un campo:

```python
personas = [
    {"nombre": "Ana", "edad": 30},
    {"nombre": "Juan", "edad": 25},
    {"nombre": "Lucía", "edad": 35},
]

personas.sort(key=lambda p: p["edad"])
for p in personas:
    print(p["nombre"], p["edad"])
```

Ordenar de forma descendente:

```python
numeros = [1, 4, 2, 9]
numeros.sort(reverse=True)
print(numeros)  # [9, 4, 2, 1]
```

#### 14.6.3 Ventajas de `sort` / `sorted`

* Muy optimizado (en C, no en Python).
* Estable.
* Flexible mediante `key` y `reverse`.
* Confiable y probado en millones de usos.

En resumen: en código real, **usa `sort` o `sorted` casi siempre**.

---

### 14.7 Cuándo confiar en la biblioteca estándar

Regla general:

> Si lo que quieres hacer es ordenar, usa el ordenamiento de Python.

Salvo que:

* Estés en un contexto educativo donde quieras aprender cómo funciona internamente un algoritmo.
* Necesites un comportamiento muy especial que no se logre con `key`, `reverse` u otras combinaciones (algo raro).
* Estés implementando una estructura de datos exótica como ejercicio o investigación.

Riesgos de “reinventar la rueda”:

* Implementar mal el algoritmo (errores sutiles en índices, estabilidad, casos borde).
* Conseguir peor rendimiento que el de la biblioteca estándar.
* Complicar el mantenimiento del código: otros desarrolladores esperan ver `sort()` y no un bubble sort casero.

En la práctica profesional, se valora más que el código sea:

* Claro (es evidente que ordenas algo).
* Eficiente (usas lo que el lenguaje ya optimiza).
* Mantenible.

---

### 14.8 Resumen del capítulo

En este capítulo:

* Repasaste tres algoritmos clásicos de ordenamiento:

  * **Bubble sort**: simple, didáctico, O(n²), estable en su forma básica, pero poco útil en producción.
  * **Selection sort**: también O(n²), constantes distintas, menos intercambios, no estable en su forma más habitual.
  * **Insertion sort**: O(n²) en el peor caso, pero O(n) en el mejor, muy eficiente para listas pequeñas o casi ordenadas y estable; con aplicaciones reales como subrutina.
* Practicaste sus implementaciones “a mano” y comprendiste sus ventajas y desventajas.
* Aprendiste a usar el ordenamiento nativo de Python:

  * `lista.sort()` y `sorted(iterable)`, con opciones `key` y `reverse`.
  * Entendiste que internamente usan Timsort, un algoritmo O(n log n) optimizado y estable.
* Discutiste por qué, más allá del aprendizaje, en desarrollo real casi siempre conviene confiar en la biblioteca estándar en lugar de reinventar la rueda.

---

# Capítulo 15

## Módulos y paquetes: organizar el caos

Hasta ahora has escrito ejemplos en un solo archivo: perfecto para aprender, pero insuficiente para proyectos reales. A medida que tu código crece, tener todo en un único `.py` se vuelve incómodo: es difícil de navegar, de probar, de reutilizar y de mantener. La forma de combatir ese caos es **organizar el código en módulos y paquetes**.

En este capítulo verás:

* Qué es un **módulo** y cómo importarlo.
* Cómo crear tus propios módulos reutilizables.
* Qué es un **paquete**, cómo se estructura, y para qué sirve `__init__.py`.
* Buenas prácticas para proyectos que empiezan a crecer.

---

### 15.1 ¿Qué es un módulo?

Un **módulo** en Python es simplemente un archivo `.py` que contiene código: funciones, clases, constantes, etc. Cuando lo importas, puedes reutilizar ese código en otros archivos.

Ejemplo:

Supón que tienes un archivo llamado `matematica_basica.py`:

```python
# archivo: matematica_basica.py

PI = 3.14159

def sumar(a, b):
    return a + b

def restar(a, b):
    return a - b
```

Ese archivo ya es un módulo. Puedes importarlo desde otro archivo:

```python
# archivo: main.py

import matematica_basica

resultado = matematica_basica.sumar(10, 5)
print("Resultado:", resultado)
print("PI:", matematica_basica.PI)
```

Cuando ejecutas `main.py`, Python busca `matematica_basica.py` en sus rutas de búsqueda, lo carga y te permite acceder a su contenido mediante la notación `modulo.objeto`.

---

### 15.2 Formas de importar módulos

Python ofrece varias formas de importar. Conviene entenderlas y usarlas con criterio.

#### 15.2.1 `import nombre_modulo`

Es la forma más clara y recomendada, especialmente en proyectos medianos o grandes.

```python
import matematica_basica

x = matematica_basica.sumar(2, 3)
```

Ventajas:

* Siempre sabes de dónde viene cada función o constante.
* Evitas colisiones de nombres (por ejemplo, dos módulos con funciones `sumar` distintas).

#### 15.2.2 `import modulo as alias`

Permite dar un nombre corto al módulo, muy habitual con librerías externas.

```python
import matematica_basica as mb

x = mb.sumar(2, 3)
```

Ejemplos comunes:

```python
import numpy as np
import pandas as pd
```

#### 15.2.3 `from modulo import objeto`

Importas directamente una función, clase o constante al espacio de nombres actual:

```python
from matematica_basica import sumar, PI

resultado = sumar(10, 5)
print(PI)
```

Es cómodo, pero si abusas de esta forma puede ser difícil saber de dónde sale cada nombre.

#### 15.2.4 `from modulo import *` (y por qué evitarlo)

Esta forma importa **todo** lo público del módulo al espacio de nombres actual:

```python
from matematica_basica import *
```

Después puedes usar `sumar`, `restar`, `PI` directamente, sin prefijo. El problema es:

* Puede pisar nombres que ya tenías.
* Genera confusión al leer el código (no sabes qué viene de dónde).
* Se considera mala práctica en la mayoría de los casos.

Recomendación: evita `import *` salvo en sesiones interactivas muy pequeñas, ejemplos de consola o cuando sea **muy** controlado.

---

### 15.3 Creación de tus propios módulos reutilizables

La idea clave: cuando veas que un grupo de funciones o clases se usan en varios archivos o proyectos, conviene agruparlas en un módulo.

Ejemplo: módulo de utilidades de cadena.

```python
# archivo: util_texto.py

def limpiar_espacios(texto):
    return " ".join(texto.split())

def es_palindromo(texto):
    t = limpiar_espacios(texto.lower())
    return t == t[::-1]
```

Ahora puedes usarlo desde otros archivos:

```python
# archivo: demo_texto.py

import util_texto

frase = "Anita lava la tina"
if util_texto.es_palindromo(frase):
    print("Es un palíndromo.")
else:
    print("No es un palíndromo.")
```

Ventajas:

* Evitas copiar y pegar funciones.
* Centralizas la lógica: si corriges un bug en el módulo, todos los archivos que lo usan se benefician.
* Mejoras la legibilidad: `util_texto.es_palindromo` cuenta una historia clara.

---

### 15.4 ¿Cómo encuentra Python tus módulos?

De forma simplificada, cuando haces `import algo`, Python busca:

1. En el directorio del script que estás ejecutando.
2. En las rutas definidas en `sys.path` (incluyendo el sitio donde está instalado Python y paquetes externos).

Para proyectos sencillos, basta con que tus archivos `.py` estén en la **misma carpeta** (o subcarpetas bien estructuradas) para que los imports funcionen. En proyectos más complejos, se usan paquetes y una estructura de directorios clara.

---

### 15.5 ¿Qué es un paquete?

Un **paquete** es una carpeta que agrupa módulos relacionados. Técnicamente, un paquete es un directorio que:

* Contiene un archivo `__init__.py` (en versiones modernas de Python ya no es estrictamente obligatorio, pero sigue siendo una buena práctica).
* Contiene uno o más archivos `.py` (módulos) y posiblemente subcarpetas (subpaquetes).

Ejemplo de estructura:

```text
mi_proyecto/
    main.py
    herramientas/
        __init__.py
        texto.py
        numeros.py
```

Aquí, `herramientas` es un paquete. Dentro hay dos módulos:

* `herramientas.texto`
* `herramientas.numeros`

Puedes importarlos así:

```python
# en main.py

from herramientas import texto, numeros

texto.limpiar_espacios("  hola    mundo  ")
resultado = numeros.sumar(2, 3)
```

O:

```python
import herramientas.texto as txt
import herramientas.numeros as num

txt.limpiar_espacios("  hola    mundo  ")
num.sumar(2, 3)
```

---

### 15.6 El papel de `__init__.py`

El archivo `__init__.py` le dice a Python que esa carpeta es un paquete. Puede estar vacío o puede ejecutar código (aunque conviene no abusar de esto).

Ejemplo sencillo:

```python
# archivo: herramientas/__init__.py

# Puedes dejarlo vacío
# o definir qué se expone de forma directa

from .texto import limpiar_espacios
from .numeros import sumar
```

Con ese `__init__.py`, desde fuera puedes hacer:

```python
from herramientas import limpiar_espacios, sumar

print(limpiar_espacios("  hola   "))
print(sumar(2, 3))
```

Observa:

* Usamos importaciones relativas (`from .texto import ...`), donde `.` significa “desde el mismo paquete”.
* Al hacer `from herramientas import ...`, lo que se expone es lo que está definido (o importado) en `__init__.py`.

Esto te permite diseñar una **interfaz limpia** para tu paquete, ocultando detalles internos.

---

### 15.7 Importaciones absolutas y relativas

Dentro de un paquete, puedes usar:

* **Importaciones absolutas**: `import herramientas.texto`.
* **Importaciones relativas**: `from . import texto` o `from .texto import limpiar_espacios`.

Ejemplo de importación relativa dentro del paquete:

```python
# archivo: herramientas/numeros.py

from .texto import limpiar_espacios  # import relativo

def sumar_str(a_str, b_str):
    a = float(limpiar_espacios(a_str))
    b = float(limpiar_espacios(b_str))
    return a + b
```

Ventajas de las importaciones relativas:

* Hacen explícito que estás importando **dentro del mismo paquete**.
* Menos acoplamiento con la estructura externa del proyecto.

En paquetes reales, es frecuente mezclar ambas formas: absolutas para entrar desde fuera, relativas para navegar dentro.

---

### 15.8 Ejemplo: pequeño proyecto organizado

Supón que quieres crear un proyecto con esta funcionalidad:

* `main.py`: punto de entrada.
* Paquete `core` con lógica principal:

  * `calculos.py`
  * `formato.py`

Estructura:

```text
mi_app/
    main.py
    core/
        __init__.py
        calculos.py
        formato.py
```

Contenido de `core/calculos.py`:

```python
def calcular_promedio(valores):
    if not valores:
        return 0.0
    return sum(valores) / len(valores)


def calcular_maximo(valores):
    if not valores:
        return None
    maximo = valores[0]
    for v in valores[1:]:
        if v > maximo:
            maximo = v
    return maximo
```

Contenido de `core/formato.py`:

```python
def formatear_promedio(promedio):
    return f"Promedio: {promedio:.2f}"


def formatear_maximo(maximo):
    if maximo is None:
        return "No hay datos."
    return f"Valor máximo: {maximo}"
```

Contenido de `core/__init__.py`:

```python
from .calculos import calcular_promedio, calcular_maximo
from .formato import formatear_promedio, formatear_maximo
```

Contenido de `main.py`:

```python
from core import (
    calcular_promedio,
    calcular_maximo,
    formatear_promedio,
    formatear_maximo,
)

def main():
    datos = [10, 20, 30, 40]

    prom = calcular_promedio(datos)
    maximo = calcular_maximo(datos)

    print(formatear_promedio(prom))
    print(formatear_maximo(maximo))


if __name__ == "__main__":
    main()
```

Observa varios puntos interesantes:

* `core` es un paquete que agrupa la lógica de negocio.
* `__init__.py` define qué funciones son parte de la “interfaz pública” del paquete.
* `main.py` funciona como punto de entrada y no tiene lógica compleja; delega en `core`.
* Es fácil localizar dónde están los cálculos, el formato, etc.

Este tipo de organización escala mucho mejor que un único archivo enorme.

---

### 15.9 Buenas prácticas para proyectos que empiezan a crecer

Algunas recomendaciones concretas:

1. **Separa por responsabilidad**
   No mezcles lógica de negocio, entrada/salida de usuario, acceso a base de datos, etc., todo en el mismo archivo. Usa módulos distintos para cada área de responsabilidad.

2. **Aplica nombres significativos**
   Un módulo llamado `utilidades.py` puede ser un cajón de sastre. Mejor nombres más específicos: `archivos.py`, `usuarios.py`, `reportes.py`, etc.

3. **Evita módulos gigantes**
   Si un archivo supera cientos o miles de líneas y mezcla muchos temas, es momento de dividirlo en varios módulos dentro de un paquete.

4. **Usa `__main__` para el punto de entrada**
   Deja que tus módulos definan funciones y clases, y que el código ejecutable principal esté encapsulado en un `main()` y protegido con:

   ```python
   if __name__ == "__main__":
       main()
   ```

   Esto facilita la reutilización y las pruebas.

5. **Evita lógica compleja en `__init__.py`**
   Úsalo para organizar qué se exporta, no como un lugar para lógica pesada.

6. **Piensa en la API del paquete**
   ¿Qué quieres que vea el usuario de tu paquete? ¿Qué debería quedar “oculto” como detalle interno? Usa `__init__.py` para controlar esto y evita exponer todo.

7. **Documenta**
   Usa docstrings en funciones y módulos. Considera agregar un archivo `README.md` en el proyecto explicando la estructura.

---

### 15.10 Resumen del capítulo

En este capítulo:

* Entendiste que un **módulo** es simplemente un archivo `.py` que agrupa funciones, clases y constantes reutilizables.
* Aprendiste distintas formas de importar:

  * `import modulo`
  * `import modulo as alias`
  * `from modulo import objeto`
  * Y por qué evitar `from modulo import *` en código serio.
* Viste cómo crear tus propios módulos para evitar duplicación de código y mejorar la organización.
* Conociste el concepto de **paquete** como carpeta que agrupa módulos relacionados, y cómo `__init__.py` marca esa carpeta como paquete y permite definir una interfaz pública.
* Practicaste importaciones absolutas y relativas dentro de un paquete.
* Construiste un ejemplo de pequeña aplicación organizada en un paquete `core` y un archivo `main.py` como punto de entrada.
* Revisaste buenas prácticas para proyectos que empiezan a crecer más allá de un solo archivo: separación por responsabilidad, nombres claros, evitar módulos gigantes, no abusar de `__init__.py` y pensar en la API interna del proyecto.

---

# Capítulo 16

## Entornos virtuales y gestión de dependencias

Tarde o temprano, todo desarrollador de Python se cruza con el clásico problema: “En mi máquina funciona”. Esto suele ocurrir cuando tu proyecto depende de una versión específica de Python o de ciertas librerías, y en otra máquina (o en producción) las versiones son distintas. El resultado: errores raros, crashes inesperados y muchas horas perdidas.

La solución profesional es **aislar cada proyecto** con su propio entorno de dependencias. En este capítulo veremos:

* Por qué conviene aislar proyectos.
* Cómo usar `venv` para crear entornos virtuales.
* Cómo instalar paquetes con `pip` y documentarlos con `requirements.txt`.
* Alternativas modernas como `pipx` y `pip-tools`.
* Buenas prácticas para evitar “en mi máquina funciona” desde el inicio.

---

### 16.1 El problema: dependencias globales y conflictos

Cuando instalas paquetes así:

```bash
pip install requests
pip install numpy
```

sin más, normalmente se instalan en el **entorno global** de tu instalación de Python. Al principio parece cómodo, pero aparecen problemas:

* Tienes un proyecto A que usa `Django 3.x` y otro proyecto B que requiere `Django 5.x`.
* Instalas una versión nueva de una librería y un proyecto viejo deja de funcionar.
* Compartes tu código con otra persona, pero en su máquina la versión de un paquete es distinta y los tests fallan.

En resumen: todas las aplicaciones “pelean” por el mismo conjunto global de paquetes. Cuantos más proyectos tengas, más probable es entrar en el infierno de dependencias.

La idea de los **entornos virtuales** es sencilla:

> Cada proyecto tiene su propio “mini-Python” con sus paquetes independientes del resto del sistema.

---

### 16.2 Entornos virtuales con `venv`

Desde Python 3, el módulo estándar `venv` te permite crear entornos virtuales sin instalar nada extra.

La forma general:

```bash
python -m venv nombre_entorno
```

Recomendación habitual: usar `.venv` como nombre dentro del proyecto:

```bash
python -m venv .venv
```

Esto crea una carpeta `.venv` que contiene:

* Una copia (ligera) del intérprete de Python.
* Una carpeta aislada para paquetes instalados con `pip`.

#### 16.2.1 Activar el entorno virtual

Crear el entorno no basta; hay que **activarlo** en cada terminal en la que vayas a trabajar con ese proyecto.

En Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

En Windows (CMD):

```cmd
.\.venv\Scripts\activate.bat
```

En Linux / macOS (bash, zsh, etc.):

```bash
source .venv/bin/activate
```

Si funciona, verás algo así en el prompt de la terminal:

```text
(.venv) usuario@equipo:~/mi_proyecto$
```

Ese prefijo indica que estás dentro del entorno virtual. A partir de ese momento:

* `python` apunta al Python del entorno.
* `pip` instala paquetes dentro del entorno, no en el sistema global.

Para desactivar el entorno:

```bash
deactivate
```

---

### 16.3 `pip`: instalar y gestionar paquetes

Dentro del entorno virtual, `pip` es la herramienta estándar para instalar dependencias:

```bash
pip install requests
pip install flask==3.0.0
pip install "django>=4.2,<5.0"
```

Algunos comandos útiles:

* Ver paquetes instalados:

  ```bash
  pip list
  ```

* Ver información de un paquete:

  ```bash
  pip show requests
  ```

* Desinstalar:

  ```bash
  pip uninstall paquete
  ```

#### 16.3.1 Buen hábito: `python -m pip`

Para evitar confusiones con varias instalaciones de Python, es recomendable usar:

```bash
python -m pip install requests
```

Así te aseguras de que `pip` corresponde al `python` del entorno actual.

---

### 16.4 `requirements.txt`: describir las dependencias del proyecto

Si quieres que otra persona (o tú en otra máquina) pueda reproducir el entorno, no basta con decir “usa `pip install`”. Necesitas una lista de dependencias versionadas. El estándar de facto es un archivo llamado `requirements.txt`.

#### 16.4.1 Generar `requirements.txt` desde un entorno

Una forma rápida es “congelar” el estado actual del entorno:

```bash
pip freeze > requirements.txt
```

El archivo resultante tendrá líneas como:

```text
Flask==3.0.0
Jinja2==3.1.4
requests==2.32.3
```

Esto especifica versiones concretas.

#### 16.4.2 Recrear el entorno en otra máquina

En otro equipo (o después de borrar el entorno), la receta estándar es:

```bash
python -m venv .venv
source .venv/bin/activate   # o equivalente en Windows
pip install -r requirements.txt
```

Con esto:

* Creas un nuevo entorno.
* Lo activas.
* Instalas exactamente las versiones listadas en `requirements.txt`.

Esta práctica reduce enormemente los “funciona en mi máquina, pero no en la tuya”.

#### 16.4.3 ¿Siempre conviene `pip freeze`?

`pip freeze` incluye **todo** el árbol de dependencias, también las dependencias indirectas. Para proyectos simples o personales, suele ser suficiente. Para proyectos grandes, puede ser más útil mantener:

* Un archivo con dependencias directas.
* Y generar otro con la resolución “congelada” (veremos esto con `pip-tools`).

---

### 16.5 Ignorar la carpeta del entorno en control de versiones

Importante: **no** debes subir el entorno virtual completo a Git.

Lo correcto es:

* Ignorar la carpeta `.venv` (u otro nombre de entorno) en `.gitignore`.
* Incluir `requirements.txt` (o archivos equivalentes de dependencias).

Ejemplo de `.gitignore` mínimo:

```text
.venv/
__pycache__/
*.pyc
```

La idea es que cualquier persona pueda reconstruir el entorno a partir de las dependencias declaradas, sin tener que cargar miles de archivos binarios del entorno virtual.

---

### 16.6 `pipx`: herramientas de línea de comandos aisladas

`pipx` no es para gestionar dependencias de un proyecto, sino para instalar **aplicaciones de línea de comandos** basadas en Python de forma aislada y “global”.

Ejemplos de herramientas que podrías instalar con `pipx`:

* `httpie`
* `black`
* `ruff`
* `poetry`

La idea:

* Cada herramienta vive en su propio entorno virtual, gestionado por `pipx`.
* Puedes invocarlas desde cualquier lugar como comandos globales.
* No ensucian tu site-packages principal ni tus proyectos.

Flujo típico:

1. Instalas `pipx` (una sola vez).
2. Instalas herramientas con `pipx install nombre` en lugar de `pip install nombre`.

Aunque la configuración inicial depende de tu sistema operativo, el concepto clave que debes entender es:

> Usa entornos virtuales (`venv`) para dependencias de proyectos.
> Usa `pipx` para herramientas de consola que quieras disponibles en todo el sistema, sin mezclar dependencias con tus proyectos.

---

### 16.7 `pip-tools`: controlar versiones de manera más precisa

Para proyectos que crecen, `pip-tools` ofrece un enfoque más ordenado que el simple `pip freeze`.

La idea central:

* Tienes un archivo `requirements.in` donde defines solo **dependencias directas**:

  ```text
  flask
  requests>=2.30
  ```

* `pip-tools` genera un `requirements.txt` “congelado” con todas las versiones específicas (incluyendo dependencias indirectas):

  ```bash
  pip-compile requirements.in
  ```

Esto produce un `requirements.txt` con líneas como:

```text
click==8.1.7
Flask==3.0.0
itsdangerous==2.2.0
Jinja2==3.1.4
requests==2.32.3
...
```

Luego instalas con:

```bash
pip install -r requirements.txt
```

Ventajas:

* Mantienes claro qué dependencias **eliges tú** (en `.in`).
* Tienes un archivo reproducible con la resolución completa (en `.txt`).
* Puedes regenerar el `.txt` cuando quieras actualizar versiones.

Este patrón es muy útil cuando:

* Varios desarrolladores trabajan en el mismo proyecto.
* Quieres controlar cuándo se actualizan dependencias.
* Necesitas reproducir entornos en CI/CD, contenedores, etc.

---

### 16.8 Evitar “en mi máquina funciona”: checklist práctico

Algunas prácticas concretas para minimizar problemas:

1. **Un entorno virtual por proyecto**
   No reutilices el mismo entorno para todo. Crea uno por proyecto, normalmente en una carpeta `.venv` dentro del repositorio.

2. **Siempre activa el entorno antes de trabajar**
   Si vas a correr scripts, tests o instalar paquetes, asegúrate de ver el prefijo `(.venv)` en tu terminal (o el nombre que uses).

3. **Declara tus dependencias**

   * Al menos, mantén un `requirements.txt`.
   * Si el proyecto crece, evalúa usar `pip-tools` para diferenciar entre `.in` y `.txt`.

4. **No mezcles dependencias de proyectos con herramientas globales**

   * Instalaciones como `pip install flask` “sueltas” en el sistema global generan confusión.
   * Para herramientas CLI, considera `pipx`.

5. **Prueba en limpio**
   De vez en cuando, bórrate el entorno y vuelve a crearlo con `pip install -r requirements.txt`. Si algo falla, mejor que lo descubras tú y no el usuario final.

6. **Documenta cómo levantar el proyecto**
   En un `README.md`, incluye pasos como:

   ```text
   1. python -m venv .venv
   2. source .venv/bin/activate   (o el comando equivalente en Windows)
   3. pip install -r requirements.txt
   4. python main.py
   ```

   Así reduces fricción para cualquier persona que quiera usar o colaborar en tu código.

---

### 16.9 Resumen del capítulo

En este capítulo:

* Entendiste por qué instalar paquetes en el entorno global te lleva a conflictos de versiones y al temido “en mi máquina funciona”.
* Aprendiste a usar `venv` para crear entornos virtuales aislados por proyecto, activarlos y desactivarlos en distintos sistemas operativos.
* Repasaste el uso de `pip` dentro del entorno para instalar, listar y desinstalar paquetes, con la recomendación de usar `python -m pip` para evitar confusiones.
* Conociste `requirements.txt` como forma estándar de declarar dependencias, generándolo con `pip freeze` y usándolo para recrear entornos en otras máquinas.
* Viste buenas prácticas de control de versiones: ignorar la carpeta del entorno (`.venv`) y versionar solo la definición de dependencias.
* Descubriste `pipx` como solución para instalar herramientas de línea de comandos en entornos aislados pero accesibles globalmente.
* Exploraste `pip-tools` como alternativa moderna para gestionar dependencias directas e indirectas de forma más controlada con archivos `.in` y `.txt`.
* Construiste un checklist mental de prácticas para evitar problemas de portabilidad desde el inicio del proyecto.

---

# Capítulo 17

## Entrada y salida: hablar con el usuario

Hasta ahora tus programas han hecho muchos cálculos y operaciones internas, pero en la vida real casi siempre necesitas **comunicarte** con alguien: pedir datos, mostrar resultados, hacer preguntas y reaccionar a las respuestas. Esa comunicación se llama **entrada y salida** (I/O: input/output).

En este capítulo veremos:

* Cómo leer datos del usuario con `input`.
* Cómo recibir parámetros desde la línea de comandos con `sys.argv`.
* Cómo producir salida formateada y legible.
* Cómo combinar todo para crear pequeños asistentes interactivos que toman decisiones en tiempo real según lo que el usuario responde.

---

### 17.1 `input`: pedir datos al usuario

La función integrada `input` detiene el programa y espera a que el usuario escriba algo y presione Enter. Devuelve siempre una **cadena de texto** (`str`).

Sintaxis básica:

```python
nombre = input("¿Cómo te llamas? ")
print("Hola,", nombre)
```

Puntos clave:

* El texto dentro de `input("...")` es el mensaje o **prompt** que verá el usuario.
* Lo que el usuario escriba se devuelve como `str`. Si necesitas un número, debes convertirlo.

Ejemplo con número:

```python
edad_str = input("Ingresa tu edad: ")
edad = int(edad_str)
print("El año que viene tendrás", edad + 1)
```

Versión resumida:

```python
edad = int(input("Ingresa tu edad: "))
print("El año que viene tendrás", edad + 1)
```

---

### 17.2 Validar entrada: no fiarse de cualquier cosa

En programas reales no puedes asumir que el usuario siempre tecleará algo válido. Es buena práctica validar o, al menos, gestionar errores básicos.

Ejemplo simple con manejo de excepción:

```python
try:
    edad = int(input("Ingresa tu edad: "))
    print("Edad registrada:", edad)
except ValueError:
    print("Eso no parece un número entero válido.")
```

Aquí:

* Si el usuario escribe algo que `int` no puede convertir, se lanza `ValueError`.
* El bloque `except` captura el error y muestra un mensaje amigable.

Patrón típico: bucle hasta que la entrada sea válida.

```python
def pedir_entero(mensaje):
    while True:
        valor_str = input(mensaje)
        try:
            return int(valor_str)
        except ValueError:
            print("Entrada inválida, por favor ingresa un número entero.")


edad = pedir_entero("Ingresa tu edad: ")
print("Edad registrada:", edad)
```

Con esto:

* Encapsulas la lógica de validación en una función reutilizable.
* El resto de tu programa puede asumir que `pedir_entero` devuelve un entero válido.

---

### 17.3 Interacciones condicionales: decidir según la respuesta

La entrada solo es útil si **condiciona** lo que el programa hace después.

Ejemplo: pequeño asistente de acceso.

```python
usuario = input("Usuario: ")
clave = input("Contraseña: ")

if usuario == "admin" and clave == "1234":
    print("Acceso concedido.")
else:
    print("Credenciales incorrectas.")
```

Otro ejemplo, menú simple:

```python
opcion = input("Elige una opción (a/b/c): ").lower()

if opcion == "a":
    print("Elegiste la opción A.")
elif opcion == "b":
    print("Elegiste la opción B.")
elif opcion == "c":
    print("Elegiste la opción C.")
else:
    print("Opción no válida.")
```

Aquí combinas:

* Entrada (`input`).
* Normalización (`lower` para evitar problemas con mayúsculas).
* Decisiones (`if/elif/else`).

Esto es la base de asistentes interactivos en consola.

---

### 17.4 Argumentos de línea de comandos con `sys.argv`

No siempre quieres que el usuario tenga que responder preguntas interactivas. Muchas veces es más cómodo pasar parámetros **directamente al ejecutar** el programa:

```bash
python mi_script.py argumento1 argumento2
```

Para leer esos argumentos desde Python, se usa `sys.argv`.

```python
import sys

print("Argumentos recibidos:", sys.argv)
```

Si ejecutas:

```bash
python mi_script.py hola 123
```

`sys.argv` contendrá algo como:

```python
["mi_script.py", "hola", "123"]
```

* `sys.argv[0]` → nombre del script.
* `sys.argv[1]`, `sys.argv[2]`, etc. → argumentos reales.

#### 17.4.1 Ejemplo: suma desde argumentos

Archivo `sumar.py`:

```python
import sys

if len(sys.argv) != 3:
    print("Uso: python sumar.py <numero1> <numero2>")
    sys.exit(1)

try:
    a = float(sys.argv[1])
    b = float(sys.argv[2])
except ValueError:
    print("Ambos argumentos deben ser números.")
    sys.exit(1)

resultado = a + b
print("Resultado:", resultado)
```

Si ejecutas:

```bash
python sumar.py 10 20.5
```

Obtendrás:

```text
Resultado: 30.5
```

Observa:

* Verificas el número de argumentos (`len(sys.argv)`).
* Validas que sean numéricos.
* Si algo falla, usas `sys.exit(código)` para terminar con un código de salida distinto de cero (útil en scripts de automatización).

---

### 17.5 Salida formateada: hacer que se vea bien

Mostrar resultados de forma clara es tan importante como calcularlos bien. Python ofrece varias formas de formatear salida:

1. Concatenación simple con `+` o comas.
2. Método `str.format`.
3. F-strings (recomendado).

#### 17.5.1 Concatenación y comas

```python
nombre = "Ana"
edad = 30

print("Nombre:", nombre, "- Edad:", edad)
```

Tal vez suficiente para cosas simples, pero menos flexible.

#### 17.5.2 `str.format`

```python
template = "Nombre: {} - Edad: {}"
print(template.format(nombre, edad))
```

O con nombres:

```python
template = "Nombre: {n} - Edad: {e}"
print(template.format(n=nombre, e=edad))
```

#### 17.5.3 F-strings (formato moderno)

Desde Python 3.6, las **f-strings** son la forma más clara y potente:

```python
print(f"Nombre: {nombre} - Edad: {edad}")
```

Se pueden incluir expresiones:

```python
precio = 123.456
print(f"Precio: {precio:.2f} USD")  # 2 decimales
```

Otros ejemplos útiles:

```python
x = 42
print(f"Valor: {x:05d}")  # 00042, relleno con ceros

porcentaje = 0.2534
print(f"Tasa: {porcentaje:.1%}")  # 25.3%
```

---

### 17.6 Crear un asistente interactivo simple

Combinemos `input`, decisiones y salida formateada para construir un pequeño asistente de consola.

Objetivo:

* Consultar nombre y edad.
* Preguntar qué quiere hacer el usuario.
* Realizar una acción según la opción elegida.

```python
def pedir_entero(mensaje):
    while True:
        valor_str = input(mensaje)
        try:
            return int(valor_str)
        except ValueError:
            print("Por favor, ingresa un número entero válido.")


def mostrar_menu():
    print("\n=== MENÚ PRINCIPAL ===")
    print("1. Calcular año de nacimiento aproximado")
    print("2. Calcular edad en meses")
    print("3. Salir")


def main():
    print("Bienvenido a tu asistente básico.")
    nombre = input("¿Cómo te llamas? ")
    edad = pedir_entero("¿Cuántos años tienes? ")

    while True:
        mostrar_menu()
        opcion = input("Elige una opción (1/2/3): ").strip()

        if opcion == "1":
            from datetime import datetime
            anio_actual = datetime.now().year
            anio_nacimiento = anio_actual - edad
            print(f"{nombre}, naciste aproximadamente en {anio_nacimiento}.")
        elif opcion == "2":
            meses = edad * 12
            print(f"{nombre}, has vivido unos {meses} meses.")
        elif opcion == "3":
            print("Hasta luego.")
            break
        else:
            print("Opción no válida, intenta nuevamente.")


if __name__ == "__main__":
    main()
```

Características interesantes:

* El programa “habla” con el usuario en varios pasos.
* Usa una función de utilidad `pedir_entero` para validar números.
* Usa un bucle `while True` para mantener el menú hasta que el usuario elija salir.
* Usa f-strings para presentar la información de forma clara.

Este patrón es reutilizable para muchos asistentes de consola.

---

### 17.7 Combinar `sys.argv` con interacción

No tienes que elegir entre entrada por consola (`input`) y argumentos de línea de comandos (`sys.argv`): muchas veces conviene soportar ambas cosas.

Ejemplo: script que acepta el nombre por línea de comandos, pero si no se pasa, lo pide interactivo.

```python
import sys


def obtener_nombre():
    if len(sys.argv) >= 2:
        return sys.argv[1]
    return input("¿Cómo te llamas? ")


def main():
    nombre = obtener_nombre()
    print(f"Hola, {nombre}. Bienvenido.")


if __name__ == "__main__":
    main()
```

Al ejecutarlo:

* `python saludo.py Alex` → usa `Alex` de `sys.argv`.
* `python saludo.py` → pregunta el nombre con `input`.

Esto hace tu programa más flexible:

* Puedes usarlo de forma interactiva.
* Puedes automatizarlo en scripts u otros programas pasándole parámetros directamente.

---

### 17.8 Diseñar interacciones cómodas para el usuario

Algunos consejos prácticos:

1. **Sé claro en las preguntas**
   Evita mensajes ambiguos. Mejor:

   ```python
   input("Ingresa tu edad en años: ")
   ```

   que un simple:

   ```python
   input("Edad: ")
   ```

2. **Valida y da feedback**
   Si algo sale mal, explica por qué y qué se espera:

   ```python
   print("Entrada inválida. Por favor, ingresa un número entero mayor que cero.")
   ```

3. **Muestra ejemplos**
   En los prompts que admiten varios formatos, da un ejemplo:

   ```python
   input("Ingresa la fecha (formato AAAA-MM-DD, por ejemplo 2025-11-29): ")
   ```

4. **Permite salir fácilmente**
   Por ejemplo, aceptar `q` para salir de un bucle de preguntas:

   ```python
   texto = input("Escribe algo (o 'q' para salir): ")
   if texto.lower() == "q":
       break
   ```

5. **Agrupa lógica en funciones**
   No llenes el archivo principal de llamadas a `input` y `print` mezcladas con lógica. Encapsula en funciones; facilita pruebas y mantenimiento.

---

### 17.9 Resumen del capítulo

En este capítulo:

* Aprendiste a usar `input` para leer datos desde la consola, recordando que siempre devuelve cadenas y que debes convertir tipos cuando necesitas números.
* Practicaste patrones de validación de entrada, incluyendo manejo de excepciones (`try/except`) y funciones reutilizables como `pedir_entero`.
* Conociste `sys.argv` como mecanismo para recibir argumentos desde la línea de comandos, ideal para scripts de automatización o para dar opciones al usuario al lanzar el programa.
* Revisaste varias técnicas de salida formateada, con énfasis en las f-strings como forma clara y potente de construir mensajes legibles y precisos.
* Construiste un asistente interactivo simple con menú, que combina entrada, decisiones, bucles y salida formateada.
* Viste cómo combinar argumentos de línea de comandos con interacción interactiva para hacer programas más flexibles.
* Incorporaste buenas prácticas de diseño de interacción: mensajes claros, validación, capacidad de salir fácilmente y organización de la lógica en funciones.

---

# Capítulo 18

## Manejo de archivos y carpetas

En algún momento tu programa va a necesitar algo más que hablar con el usuario por consola: tendrá que **leer datos desde archivos** y **guardar resultados en disco**. Ya sea un simple registro de logs, un listado en CSV o un pequeño backup, trabajar con el sistema de archivos es fundamental para salir del mundo “de juguete” y construir utilidades reales.

En este capítulo veremos:

* Cómo leer y escribir archivos de texto.
* Cómo trabajar con archivos CSV.
* La diferencia entre rutas relativas y absolutas.
* Cómo explorar el sistema de archivos con `os` y `pathlib`.
* Ejemplos de scripts para ordenar documentos y hacer pequeños backups.

---

### 18.1 Abrir archivos: la función `open`

La función básica para trabajar con archivos es `open`. Su forma general:

```python
open(ruta, modo, encoding=..., newline=...)
```

Por ahora nos quedaremos con los parámetros esenciales:

* `ruta`: cadena con la ruta al archivo.
* `modo`: indica si vas a leer, escribir, añadir, etc.
* `encoding`: codificación de texto (muy común usar `"utf-8"`).

Modos más comunes:

* `"r"` → leer (read), da error si el archivo no existe.
* `"w"` → escribir (write), crea el archivo o lo sobreescribe.
* `"a"` → añadir (append), agrega al final del archivo.
* `"r+"` → leer y escribir.

La forma recomendada de usar `open` es con un bloque `with`, que se encarga de cerrar el archivo automáticamente:

```python
with open("archivo.txt", "r", encoding="utf-8") as f:
    contenido = f.read()
```

---

### 18.2 Leer archivos de texto

Hay varias maneras de leer un archivo de texto según lo que necesites.

#### 18.2.1 Leer todo el contenido

```python
with open("notas.txt", "r", encoding="utf-8") as f:
    contenido = f.read()

print(contenido)
```

* `read()` devuelve una cadena con todo el contenido.
* Adecuado para archivos pequeños o medianos.
* Para archivos muy grandes puede no ser eficiente.

#### 18.2.2 Leer línea por línea

```python
with open("notas.txt", "r", encoding="utf-8") as f:
    for linea in f:
        linea = linea.rstrip("\n")
        print("Línea:", linea)
```

Ventajas:

* No cargas el archivo entero en memoria.
* Manejas cada línea por separado, lo que suele ser más útil.

También puedes usar `readlines()`, pero para flujos grandes es preferible iterar sobre el archivo.

---

### 18.3 Escribir archivos de texto

Para escribir, usas modo `"w"` (sobrescribe) o `"a"` (añade).

#### 18.3.1 Sobrescribir archivo

```python
lineas = [
    "Primera línea",
    "Segunda línea",
    "Tercera línea",
]

with open("salida.txt", "w", encoding="utf-8") as f:
    for linea in lineas:
        f.write(linea + "\n")
```

* Si `salida.txt` existía, su contenido se reemplaza.
* Si no existía, se crea.

#### 18.3.2 Añadir al final

```python
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("Nuevo evento registrado\n")
```

Modo típico para logs o historiales de actividad.

---

### 18.4 Archivos CSV: datos tabulares sencillos

Un archivo CSV (Comma-Separated Values) almacena datos tabulares (filas y columnas) usando separadores (habitualmente comas, punto y coma, etc.). Python trae el módulo estándar `csv` para manejarlos de forma segura.

Ejemplo de CSV:

```text
nombre,edad,ciudad
Ana,30,Madrid
Juan,25,Bogotá
Lucía,35,Buenos Aires
```

#### 18.4.1 Leer un CSV con `csv.reader`

```python
import csv

with open("personas.csv", "r", encoding="utf-8", newline="") as f:
    lector = csv.reader(f)
    for fila in lector:
        print(fila)
```

Cada `fila` es una lista de cadenas. El primer registro suele ser el encabezado.

#### 18.4.2 Leer un CSV con `csv.DictReader`

Si el archivo tiene encabezados, `DictReader` es muy conveniente:

```python
import csv

with open("personas.csv", "r", encoding="utf-8", newline="") as f:
    lector = csv.DictReader(f)
    for fila in lector:
        nombre = fila["nombre"]
        edad = int(fila["edad"])
        ciudad = fila["ciudad"]
        print(f"{nombre} ({edad}) - {ciudad}")
```

Aquí cada `fila` es un diccionario donde las claves son los nombres de las columnas.

#### 18.4.3 Escribir CSV con `csv.writer`

```python
import csv

personas = [
    ["nombre", "edad", "ciudad"],
    ["Ana", 30, "Madrid"],
    ["Juan", 25, "Bogotá"],
]

with open("salida_personas.csv", "w", encoding="utf-8", newline="") as f:
    escritor = csv.writer(f)
    for persona in personas:
        escritor.writerow(persona)
```

#### 18.4.4 Escribir CSV con `csv.DictWriter`

```python
import csv

personas = [
    {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"},
    {"nombre": "Juan", "edad": 25, "ciudad": "Bogotá"},
]

campos = ["nombre", "edad", "ciudad"]

with open("salida_personas_dict.csv", "w", encoding="utf-8", newline="") as f:
    escritor = csv.DictWriter(f, fieldnames=campos)
    escritor.writeheader()
    for persona in personas:
        escritor.writerow(persona)
```

Usar `DictReader` y `DictWriter` es muy cómodo cuando quieres trabajar con nombres de columna en lugar de posiciones.

---

### 18.5 Rutas relativas y absolutas

Cuando abres un archivo, la “ruta” puede ser relativa o absoluta.

* **Ruta absoluta**: parte desde la raíz del sistema.

  * Windows: `C:\Usuarios\Alexx\Documentos\archivo.txt`
  * Linux/macOS: `/home/alexx/documentos/archivo.txt`

* **Ruta relativa**: se interpreta en relación al **directorio de trabajo actual** (normalmente, donde ejecutas el script).

  * `"archivo.txt"`
  * `"datos/personas.csv"`

Ejemplo:

```python
with open("datos/personas.csv", "r", encoding="utf-8") as f:
    ...
```

Si ejecutas el script desde la carpeta que contiene la carpeta `datos`, esta ruta funcionará.

---

### 18.6 Exploración del sistema de archivos con `os` y `pathlib`

El módulo `os` y la biblioteca `pathlib` permiten listar archivos, crear carpetas, mover, copiar, etc. `os` es más antiguo; `pathlib` ofrece una API más moderna y orientada a objetos. Es buena práctica usar `pathlib` siempre que sea posible.

#### 18.6.1 `os`: listar archivos en un directorio

```python
import os

ruta = "."

for nombre in os.listdir(ruta):
    print(nombre)
```

`"."` es el directorio actual. `os.listdir` devuelve una lista de nombres (archivos y subdirectorios).

Para construir rutas de forma segura:

```python
archivo = os.path.join("datos", "personas.csv")
print(archivo)
```

#### 18.6.2 `pathlib`: rutas como objetos

```python
from pathlib import Path

# Directorio actual
ruta_actual = Path(".")
for entrada in ruta_actual.iterdir():
    print(entrada, "->", "archivo" if entrada.is_file() else "directorio")
```

Construir rutas:

```python
base = Path("datos")
archivo = base / "personas.csv"    # operador / para concatenar
print(archivo)
```

Comprobar existencia:

```python
if archivo.exists():
    print("El archivo existe.")
else:
    print("No existe.")
```

Crear carpetas:

```python
carpeta_backup = Path("backup")
carpeta_backup.mkdir(exist_ok=True)
```

* `exist_ok=True` evita error si la carpeta ya existe.

---

### 18.7 Script simple para ordenar documentos por extensión

Supongamos que tienes una carpeta con muchos archivos mezclados (PDF, imágenes, documentos de texto) y quieres ordenarlos en subcarpetas por tipo. Es un ejemplo típico de automatización útil.

Objetivo:

* En una carpeta dada, mover archivos según su extensión:

  * `*.pdf` → carpeta `pdf`
  * `*.jpg`, `*.png` → carpeta `imagenes`
  * `*.txt` → carpeta `texto`
  * Otros → carpeta `otros`

Usando `pathlib`:

```python
from pathlib import Path
import shutil

def ordenar_documentos(directorio):
    base = Path(directorio)

    carpetas_destino = {
        ".pdf": base / "pdf",
        ".txt": base / "texto",
        ".jpg": base / "imagenes",
        ".jpeg": base / "imagenes",
        ".png": base / "imagenes",
    }

    # Crear carpetas si no existen
    for ruta in carpetas_destino.values():
        ruta.mkdir(exist_ok=True)

    carpeta_otros = base / "otros"
    carpeta_otros.mkdir(exist_ok=True)

    for entrada in base.iterdir():
        if entrada.is_file():
            extension = entrada.suffix.lower()
            destino = carpetas_destino.get(extension, carpeta_otros)
            nuevo_path = destino / entrada.name
            print(f"Moviendo {entrada.name} -> {destino}")
            shutil.move(str(entrada), str(nuevo_path))


if __name__ == "__main__":
    ordenar_documentos(".")
```

Puntos clave:

* `entrada.suffix` devuelve la extensión (por ejemplo `.pdf`).
* `shutil.move` mueve el archivo.
* El script ignora subdirectorios (solo actúa sobre archivos).
* Usas `mkdir(exist_ok=True)` para crear las carpetas de destino si no existen.

Al ejecutarlo en una carpeta con archivos diversos, terminarás con una estructura ordenada.

---

### 18.8 Script sencillo de “backup” local

Otro ejemplo: hacer un pequeño backup de una carpeta, copiando todos sus archivos a una carpeta de respaldo con fecha.

Supongamos esta idea:

* Carpeta origen: `docs`
* Carpeta destino: `backups/docs_YYYYMMDD_HHMMSS`

```python
from pathlib import Path
import shutil
from datetime import datetime

def backup_carpeta(origen_str):
    origen = Path(origen_str)

    if not origen.exists() or not origen.is_dir():
        print("La carpeta de origen no existe o no es un directorio.")
        return

    marca_tiempo = datetime.now().strftime("%Y%m%d_%H%M%S")
    destino = Path("backups") / f"{origen.name}_{marca_tiempo}"
    destino.mkdir(parents=True, exist_ok=False)

    print(f"Creando backup de {origen} en {destino}")

    for entrada in origen.rglob("*"):
        if entrada.is_file():
            ruta_relativa = entrada.relative_to(origen)
            destino_archivo = destino / ruta_relativa
            destino_archivo.parent.mkdir(parents=True, exist_ok=True)
            shutil.copy2(entrada, destino_archivo)
            print(f"Copiado: {entrada} -> {destino_archivo}")


if __name__ == "__main__":
    backup_carpeta("docs")
```

Explicación:

* `rglob("*")` recorre recursivamente todos los archivos y subcarpetas dentro de `origen`.
* `relative_to(origen)` calcula la ruta relativa para poder reproducir la estructura original dentro del backup.
* `copy2` copia el archivo preservando metadatos como tiempos.
* `parents=True` permite crear toda la cadena de carpetas necesarias.

Con esto puedes crear respaldos simples de tus documentos locales antes de hacer cambios importantes.

---

### 18.9 Buenas prácticas al trabajar con archivos

Algunas recomendaciones que te ahorrarán problemas:

1. **Usa siempre `with` al abrir archivos**
   Garantiza que se cierren correctamente aunque ocurra una excepción.

2. **Especifica `encoding="utf-8"` cuando trabajes con texto**
   Evita problemas al leer/escribir caracteres especiales.

3. **Ten cuidado con `"w"`**
   El modo escritura sobrescribe archivos sin preguntar. Si quieres añadir, usa `"a"`. Si quieres evitar sobrescribir por error, comprueba antes con `Path.exists()`.

4. **Usa rutas relativas dentro del proyecto, absolutas solo cuando sea necesario**
   Y, para construir rutas, prefiere `pathlib` en lugar de concatenar cadenas a mano.

5. **No asumas que los archivos existen**
   Comprueba con `exists()` y maneja excepciones como `FileNotFoundError`.

6. **Para scripts que modifican muchas cosas (como backups u ordenadores de archivos), prueba antes con una copia pequeña**
   Añadir mensajes de log (`print`) ayuda a comprobar que el comportamiento es el esperado.

---

### 18.10 Resumen del capítulo

En este capítulo:

* Aprendiste a usar `open` en combinación con bloques `with` para leer y escribir archivos de texto de forma segura y clara.
* Viste las diferencias entre leer todo el contenido de golpe (`read`) y procesar línea a línea, algo crucial para archivos más grandes.
* Trabajaste con archivos CSV utilizando el módulo `csv`, tanto con `reader`/`writer` como con `DictReader`/`DictWriter`, lo que te permite manejar datos tabulares sencillos de forma estructurada.
* Entendiste la diferencia entre rutas relativas y absolutas y cómo afectan a la apertura de archivos según el directorio de trabajo.
* Exploraste el sistema de archivos con `os` y, sobre todo, con `pathlib`, utilizando sus métodos para listar archivos, crear carpetas, comprobar existencia y construir rutas de forma robusta.
* Construiste un script para ordenar documentos por extensión en subcarpetas, y otro para realizar un backup simple de una carpeta, practicando la combinación de rutas, creación de directorios y copias de archivos.
* Te llevaste un conjunto de buenas prácticas para trabajar con archivos sin perder datos ni generar errores difíciles de depurar.

Con estas herramientas, tus programas pasan a interactuar con el sistema de archivos de forma real: pueden registrar logs, leer configuraciones, analizar datos almacenados y automatizar tareas repetitivas sobre carpetas y documentos. En los próximos capítulos verás cómo complementar esto con manejo de errores más robusto, pruebas automatizadas y, más adelante, acceso a bases de datos y APIs, ampliando tu capacidad para construir aplicaciones completas y profesionales en Python.

---

# Capítulo 19

## Errores, excepciones y depuración

Escribir código que “compila” o se ejecuta sin romperse al primer intento ya es un buen paso, pero el siguiente nivel es aprender a **manejar los errores** de forma consciente. Ningún programa real está libre de fallos: archivos que no existen, datos mal formateados, conexiones que se caen, divisiones por cero, etc. La diferencia entre un script frágil y una aplicación profesional es cómo responde ante lo inesperado.

En este capítulo verás:

* Tipos de errores frecuentes en Python.
* Cómo usar `try/except`, `else` y `finally` para manejar excepciones.
* Cómo lanzar tus propias excepciones con `raise`.
* Cómo escribir mensajes de error claros y útiles.
* Una introducción al depurador del IDE para entender qué pasa dentro del programa paso a paso.

---

### 19.1 Tipos de errores frecuentes

En Python podemos distinguir, a grandes rasgos, dos familias de problemas:

1. **Errores de sintaxis** (SyntaxError)
2. **Excepciones en tiempo de ejecución** (ValueError, TypeError, etc.)

#### 19.1.1 Errores de sintaxis

Ocurren cuando el intérprete no puede entender el código:

```python
if x > 10
    print("Mayor")   # Falta dos puntos en la línea del if
```

Python mostrará un mensaje tipo:

```text
SyntaxError: invalid syntax
```

Estos errores se detectan **antes** de ejecutar el programa. La solución siempre es corregir el código: paréntesis, dos puntos, indentación, comillas, etc.

#### 19.1.2 Excepciones en tiempo de ejecución

Son errores que surgen mientras el programa está corriendo. Algunos ejemplos típicos:

* `ZeroDivisionError`: división por cero.

  ```python
  x = 10 / 0
  ```

* `ValueError`: conversión de tipos inválida.

  ```python
  int("hola")
  ```

* `TypeError`: usar tipos incompatibles.

  ```python
  "texto" + 5
  ```

* `IndexError`: índice fuera de rango.

  ```python
  lista = [1, 2, 3]
  lista[10]
  ```

* `KeyError`: clave inexistente en un diccionario.

  ```python
  datos = {"nombre": "Ana"}
  datos["edad"]
  ```

* `FileNotFoundError`: archivo inexistente.

  ```python
  open("no_existe.txt", "r")
  ```

Estas situaciones no se “ven” al momento de cargar el programa; aparecen cuando el flujo de ejecución llega a una línea problemática. La herramienta para controlarlas es el manejo de **excepciones**.

---

### 19.2 Manejo básico de excepciones con `try/except`

La construcción fundamental es:

```python
try:
    # código que puede fallar
except TipoDeError:
    # qué hacer si ocurre ese tipo de error
```

Por ejemplo, para manejar un `ValueError` al convertir a entero:

```python
texto = input("Ingresa un número entero: ")

try:
    numero = int(texto)
    print("Número válido:", numero)
except ValueError:
    print("Eso no es un entero válido.")
```

Comportamiento:

* Si `int(texto)` funciona, se ejecuta el `print` dentro del `try` y se salta el `except`.
* Si `int(texto)` lanza `ValueError`, se salta el resto del `try` y salta al bloque `except`.

---

### 19.3 Capturar varios tipos de error

Puedes capturar diferentes excepciones con `except` múltiples:

```python
try:
    x = int(input("Número divisor: "))
    resultado = 10 / x
    print("Resultado:", resultado)
except ValueError:
    print("Debes ingresar un número entero.")
except ZeroDivisionError:
    print("No se puede dividir por cero.")
```

También se puede capturar una tupla de excepciones en un solo bloque:

```python
try:
    x = int(input("Número divisor: "))
    resultado = 10 / x
    print("Resultado:", resultado)
except (ValueError, ZeroDivisionError) as e:
    print("Error en el valor ingresado:", e)
```

Usar `as e` te da acceso al objeto de excepción para inspeccionar o mostrar más detalles.

---

### 19.4 `else`: código que se ejecuta solo si no hubo error

La cláusula `else` en un bloque `try` se ejecuta **solo si no se produjo ninguna excepción** dentro del `try`.

```python
try:
    numero = int(input("Ingresa un entero: "))
except ValueError:
    print("Eso no es un entero.")
else:
    print("Ingresaste un número válido:", numero)
    # Aquí podrías hacer cálculos sabiendo que numero es un entero
```

Este patrón ayuda a separar:

* El código que puede lanzar el error (`try`).
* El manejo del error (`except`).
* El flujo normal si todo va bien (`else`).

---

### 19.5 `finally`: limpieza garantizada

La cláusula `finally` se ejecuta **siempre**: haya excepción o no, e incluso si hay un `return` dentro del `try` o del `except`.

Es útil para liberar recursos: cerrar archivos, conexiones, etc.

```python
f = None
try:
    f = open("datos.txt", "r", encoding="utf-8")
    contenido = f.read()
    print("Contenido leído correctamente.")
except FileNotFoundError:
    print("El archivo no existe.")
finally:
    if f is not None:
        f.close()
        print("Archivo cerrado.")
```

En la práctica moderna, muchas veces usarás `with` para manejar recursos, que ya implica un patrón parecido a `try/finally`. Pero es importante entender cómo funciona.

---

### 19.6 Lanzar excepciones propias con `raise`

No solo Python lanza excepciones; tú también puedes hacerlo cuando detectas una situación que no quieres permitir silenciosamente.

Sintaxis básica:

```python
raise TipoDeError("mensaje descriptivo")
```

Ejemplo simple:

```python
def dividir(a, b):
    if b == 0:
        raise ValueError("El divisor no puede ser cero.")
    return a / b


try:
    resultado = dividir(10, 0)
except ValueError as e:
    print("Error al dividir:", e)
```

Esto te permite:

* Validar precondiciones en funciones.
* Detener el flujo cuando algo no tiene sentido.
* Trasladar al código llamador la responsabilidad de manejar ciertas situaciones.

---

### 19.7 Definir excepciones personalizadas

Para dar más significado a tus errores, puedes crear clases propias heredando de `Exception` (o de alguna subclase).

```python
class EdadInvalidaError(Exception):
    """Se lanza cuando la edad proporcionada no tiene sentido."""
    pass


def registrar_edad(edad):
    if edad < 0 or edad > 120:
        raise EdadInvalidaError(f"Edad fuera de rango: {edad}")
    print("Edad registrada:", edad)
```

Uso:

```python
try:
    registrar_edad(150)
except EdadInvalidaError as e:
    print("Error de validación:", e)
```

Ventajas:

* Permiten distinguir tus errores de los genéricos de Python.
* Puedes capturarlos específicamente sin confundirlos con otras excepciones.
* Documentan mejor las reglas de tu dominio de problema.

---

### 19.8 Escribir mensajes de error claros

Un buen mensaje de error debe:

* Indicar **qué** salió mal.
* Indicar, si es posible, **por qué**.
* En contextos interactivos, sugerir **qué hacer**.

Ejemplos:

Malo:

```python
raise ValueError("Error")
```

Mejor:

```python
raise ValueError("La edad debe ser un entero mayor o igual que 0.")
```

En validaciones de usuario:

```python
try:
    edad = int(input("Edad en años (solo números): "))
    if edad < 0:
        raise ValueError("La edad no puede ser negativa.")
except ValueError as e:
    print("Entrada inválida:", e)
```

En scripts de línea de comandos, es habitual combinar mensajes claros con un código de salida distinto de cero:

```python
import sys

if len(sys.argv) != 2:
    print("Uso: python procesar_archivo.py <ruta_archivo>")
    sys.exit(1)
```

---

### 19.9 Introducción a la depuración (debugging) con el IDE

Por muy bien que manejes excepciones, habrá momentos en los que simplemente no entenderás qué está pasando: variables con valores inesperados, bucles que nunca terminan, condiciones que no se cumplen. Ahí entra el **depurador** (debugger) de tu IDE.

Aunque cada entorno (VS Code, PyCharm, etc.) tiene su interfaz, la idea general es la misma.

Conceptos básicos:

1. **Puntos de interrupción (breakpoints)**
   Marcas una línea de código donde quieres que la ejecución se detenga para inspeccionar el estado del programa.

2. **Paso a paso (step over, step into, step out)**
   Comandos para avanzar:

   * **Step over**: ejecuta la línea actual y pasa a la siguiente.
   * **Step into**: si la línea llama a una función, entra dentro de esa función.
   * **Step out**: termina la función actual y vuelve al llamador.

3. **Variables locales y globales**
   El depurador muestra el valor actual de las variables para que puedas ver qué se está calculando.

4. **Call stack**
   Pila de llamadas que muestra qué funciones te llevaron hasta la línea actual. Ayuda a entender el contexto.

#### 19.9.1 Ejemplo de escenario para depurar

Supón este código:

```python
def promedio(valores):
    total = 0
    for v in valores:
        total += v
    return total / len(valores)


def main():
    datos = [10, 20, 30, 40, 50]
    print("Promedio:", promedio(datos))


if __name__ == "__main__":
    main()
```

Ahora imagina que un día se ejecuta con una lista vacía por error:

```python
datos = []
print("Promedio:", promedio(datos))
```

Obtendrás:

```text
ZeroDivisionError: division by zero
```

Usar el depurador te permite:

* Detenerte en la llamada a `promedio`.
* Ver que `valores` es una lista vacía.
* Comprobar que `len(valores)` es cero.

A partir de ahí, puedes decidir cómo corregir el código:

```python
def promedio(valores):
    if not valores:
        raise ValueError("La lista de valores no puede estar vacía.")
    total = sum(valores)
    return total / len(valores)
```

---

### 19.10 Estrategias prácticas de depuración

Algunas estrategias que combinan excepciones y depurador:

1. **Reproducir el problema**
   Encuentra un conjunto mínimo de datos y pasos para reproducir siempre el error. Sin eso, depurar es pura suerte.

2. **Leer el traceback**
   Cuando Python lanza una excepción, imprime un “traceback” que indica archivo, línea y cadena de llamadas. Léelo con calma: muchas veces la explicación está ahí.

3. **Añadir prints (logging ligero)**
   Antes de usar el depurador, a veces basta con imprimir valores clave:

   ```python
   print("Debug:", variable_x, variable_y)
   ```

   En proyectos más serios, usarás el módulo `logging`, pero los `print` controlados siguen siendo una herramienta legítima.

4. **Usar breakpoints en puntos críticos**
   Coloca puntos de interrupción justo antes de donde crees que algo se rompe y recorre el código paso a paso.

5. **Verificar tus suposiciones**
   Muchas veces el problema no es “Python”, sino tus suposiciones. Depurar es un ejercicio de contraste entre lo que creías que pasaba y lo que realmente pasa.

---

### 19.11 Resumen del capítulo

En este capítulo:

* Diferencias entre **errores de sintaxis** (que impiden que el programa se ejecute) y **excepciones en tiempo de ejecución**, como `ValueError`, `TypeError`, `IndexError` o `FileNotFoundError`.
* Uso de `try/except` para atrapar y manejar errores de forma controlada, incluyendo múltiples tipos de excepción y acceso al objeto de error con `as e`.
* Introducción a `else` como bloque que se ejecuta solo si no hubo excepciones, y a `finally` como lugar para tareas de limpieza que deben ocurrir siempre.
* Uso de `raise` para lanzar excepciones cuando detectas condiciones inválidas en tu propio código, y definición de **excepciones personalizadas** heredando de `Exception` para dar más significado a los errores.
* Importancia de escribir mensajes de error claros, que expliquen qué salió mal y, cuando sea posible, cómo corregirlo.
* Conceptos fundamentales de depuración con el IDE: puntos de interrupción, ejecución paso a paso, inspección de variables y lectura de la pila de llamadas.
* Estrategias concretas de debugging: reproducir el problema, leer el traceback, usar `print` o `logging` de manera estratégica y verificar tus suposiciones con ayuda del depurador.

Con estas herramientas, pasas de ser un “escritor de scripts” que se frustra cuando algo falla a un desarrollador que entiende que los errores son parte del proceso y sabe cómo enfrentarlos de forma sistemática. En los próximos capítulos verás cómo complementar esto con pruebas automatizadas, documentación y patrones de diseño que harán tu código aún más robusto y mantenible.

---

# Capítulo 20

## Programación orientada a objetos I: clases básicas

Hasta ahora has trabajado con funciones y estructuras de datos sueltas (listas, diccionarios, etc.). Eso está muy bien para scripts, pero cuando los programas crecen, empieza a ser útil pensar en términos de **entidades**: usuarios, productos, pedidos, cuentas bancarias, etc. La **programación orientada a objetos (POO)** te ayuda justamente a modelar esas entidades de manera más ordenada y coherente.

En este capítulo verás:

* Qué son clase y objeto.
* Qué son atributos y métodos.
* Cómo definir tus primeras clases en Python.
* Cómo modelar entidades sencillas: `Usuario`, `Producto`, `Pedido`.
* Cómo usar POO sin perderse en teorías académicas.

---

### 20.1 Clase y objeto: la idea central

Las definiciones formales pueden sonar abstractas, pero la idea es simple:

* Una **clase** es un plano, plantilla o modelo de algo. Define qué datos tiene y qué sabe hacer.
* Un **objeto** es una instancia concreta de esa clase: un ejemplar real con valores específicos.

Ejemplo intuitivo:

* Clase: `Usuario` → describe qué es un usuario en tu sistema (nombre, email, métodos para saludar o cambiar contraseña).
* Objeto: un usuario particular, por ejemplo “Ana”, con email “[ana@example.com](mailto:ana@example.com)”.

En código:

* Clase → se define una sola vez con `class`.
* Objetos → se crean muchas veces a partir de esa clase, como “copias con personalidad propia”.

---

### 20.2 Primera clase en Python: `Usuario` mínima

Sintaxis básica para definir una clase:

```python
class Usuario:
    pass
```

Eso es una clase “vacía”. No hace nada, pero ya puedes crear objetos:

```python
u = Usuario()
print(u)
```

Obviamente esto no es muy útil; necesitamos que la clase tenga **atributos** (datos) y **métodos** (comportamiento).

---

### 20.3 Atributos: almacenar datos en el objeto

Un **atributo** es una variable asociada al objeto. Por ejemplo, un `Usuario` puede tener:

* `nombre`
* `email`
* `activo`

En Python, normalmente inicializamos esos atributos en el método especial `__init__`, que es el “constructor”: se ejecuta automáticamente cuando creas el objeto.

```python
class Usuario:
    def __init__(self, nombre, email):
        self.nombre = nombre
        self.email = email
        self.activo = True
```

Explicación:

* `__init__` es un método especial (doble guion bajo al principio y al final).
* `self` es la forma en que el método se refiere al objeto mismo (la instancia).
* `self.nombre`, `self.email`, `self.activo` son atributos del objeto.

Crear objetos:

```python
usuario1 = Usuario("Ana", "ana@example.com")
usuario2 = Usuario("Juan", "juan@example.com")

print(usuario1.nombre)   # Ana
print(usuario2.email)    # juan@example.com
print(usuario1.activo)   # True
```

Cada objeto `Usuario` tiene sus propios valores; no se pisan entre sí.

---

### 20.4 Métodos: comportamiento asociado a la clase

Un **método** es una función definida dentro de la clase, que actúa sobre los datos del objeto.

Continuemos con `Usuario` y agreguemos un par de métodos:

```python
class Usuario:
    def __init__(self, nombre, email):
        self.nombre = nombre
        self.email = email
        self.activo = True

    def saludar(self):
        return f"Hola, soy {self.nombre}."

    def desactivar(self):
        self.activo = False

    def cambiar_email(self, nuevo_email):
        self.email = nuevo_email
```

Uso:

```python
u = Usuario("Lucía", "lucia@example.com")

print(u.saludar())      # Hola, soy Lucía.
print(u.activo)         # True

u.desactivar()
print(u.activo)         # False

u.cambiar_email("lucia.nuevo@example.com")
print(u.email)          # lucia.nuevo@example.com
```

Notas importantes:

* El primer parámetro de todo método de instancia es `self`, que representa “este objeto”.
* Cuando llamas `u.saludar()`, Python traduce internamente a `Usuario.saludar(u)`.
* Los métodos pueden leer y modificar atributos a través de `self`.

---

### 20.5 Clases vs diccionarios: por qué molestarse

Podrías representar un usuario con diccionarios:

```python
usuario = {
    "nombre": "Ana",
    "email": "ana@example.com",
    "activo": True,
}
```

Funciona, pero tiene limitaciones:

* No hay comportamiento asociado: cada función que opere sobre usuarios debe recibir el diccionario y confiar en que tiene las claves correctas.
* Es fácil cometer errores de escritura en las claves (`"nombre"` vs `"nomrbe"`) sin que el intérprete se queje hasta que se ejecuta esa parte.
* El código queda más desorganizado si tienes muchas “entidades” distintas.

Con clases:

* Los datos y el comportamiento van juntos.
* Puedes centralizar reglas (por ejemplo, cómo desactivar un usuario).
* Puedes crear varias instancias y saber que comparten la misma lógica.

No hay que abusar de clases para todo, pero para **entidades del dominio** (usuarios, productos, pedidos, etc.) suelen ser una buena opción.

---

### 20.6 Modelando un `Producto`

Veamos una entidad típica: un producto de catálogo.

Requisitos sencillos:

* Atributos:

  * `nombre`
  * `precio`
  * `stock`
* Métodos:

  * Representar el producto como texto.
  * Actualizar stock.
  * Aplicar un descuento.

```python
class Producto:
    def __init__(self, nombre, precio, stock=0):
        self.nombre = nombre
        self.precio = float(precio)
        self.stock = int(stock)

    def __str__(self):
        return f"{self.nombre} - ${self.precio:.2f} (stock: {self.stock})"

    def agregar_stock(self, cantidad):
        if cantidad < 0:
            raise ValueError("La cantidad a agregar no puede ser negativa.")
        self.stock += cantidad

    def quitar_stock(self, cantidad):
        if cantidad < 0:
            raise ValueError("La cantidad a quitar no puede ser negativa.")
        if cantidad > self.stock:
            raise ValueError("No hay stock suficiente.")
        self.stock -= cantidad

    def aplicar_descuento(self, porcentaje):
        if porcentaje < 0 or porcentaje > 100:
            raise ValueError("El porcentaje debe estar entre 0 y 100.")
        descuento = self.precio * (porcentaje / 100)
        self.precio -= descuento
```

Uso:

```python
p = Producto("Teclado mecánico", 50.0, stock=10)
print(p)  # Teclado mecánico - $50.00 (stock: 10)

p.agregar_stock(5)
print(p.stock)  # 15

p.quitar_stock(3)
print(p.stock)  # 12

p.aplicar_descuento(10)
print(p.precio)  # 45.0
```

Observa varias cosas:

* `__str__` es un método especial que define cómo se representa el objeto al usar `print(p)`.
* Se incorporan validaciones en los métodos para mantener la consistencia del objeto (no permitir stock negativo, etc.).
* Esto encapsula la lógica: el resto del código no debe manipular los atributos a lo loco; idealmente, usa los métodos.

---

### 20.7 Modelando un `Pedido` que usa `Producto` y `Usuario`

Ahora podemos crear una clase `Pedido` que use instancias de `Usuario` y `Producto`. No vamos a entrar todavía en herencia ni temas avanzados; solo queremos ver cómo los objetos colaboran.

Requisitos:

* Cada pedido tiene:

  * Un usuario que lo realizó.
  * Una lista de ítems (producto + cantidad).
  * Estado (por ejemplo, “pendiente”, “pagado”, “enviado”).
* Métodos:

  * Agregar ítems.
  * Calcular total.
  * Mostrar resumen.

Primero, un pequeño contenedor para un ítem de pedido:

```python
class ItemPedido:
    def __init__(self, producto, cantidad):
        if cantidad <= 0:
            raise ValueError("La cantidad debe ser mayor que cero.")
        self.producto = producto
        self.cantidad = cantidad

    def subtotal(self):
        return self.producto.precio * self.cantidad
```

Luego, el `Pedido`:

```python
class Pedido:
    def __init__(self, usuario):
        self.usuario = usuario
        self.items = []
        self.estado = "pendiente"

    def agregar_item(self, producto, cantidad):
        # Podríamos verificar stock aquí
        if cantidad > producto.stock:
            raise ValueError("Stock insuficiente para este producto.")
        # Descontamos stock del producto
        producto.quitar_stock(cantidad)
        item = ItemPedido(producto, cantidad)
        self.items.append(item)

    def total(self):
        return sum(item.subtotal() for item in self.items)

    def resumen(self):
        lineas = []
        lineas.append(f"Pedido de: {self.usuario.nombre} ({self.usuario.email})")
        lineas.append(f"Estado: {self.estado}")
        lineas.append("Items:")
        for item in self.items:
            lineas.append(
                f"- {item.producto.nombre} x {item.cantidad} "
                f"= ${item.subtotal():.2f}"
            )
        lineas.append(f"Total: ${self.total():.2f}")
        return "\n".join(lineas)
```

Uso:

```python
# Creamos usuario y productos
u = Usuario("Ana", "ana@example.com")
p1 = Producto("Teclado mecánico", 50.0, stock=10)
p2 = Producto("Mouse óptico", 20.0, stock=5)

# Creamos el pedido
pedido = Pedido(u)
pedido.agregar_item(p1, 2)  # 2 teclados
pedido.agregar_item(p2, 1)  # 1 mouse

print(pedido.resumen())
```

Salida aproximada:

```text
Pedido de: Ana (ana@example.com)
Estado: pendiente
Items:
- Teclado mecánico x 2 = $100.00
- Mouse óptico x 1 = $20.00
Total: $120.00
```

Fíjate cómo se combinan las piezas:

* `Usuario` modela a quien compra.
* `Producto` modela los ítems que se venden.
* `Pedido` coordina todo: contiene `Usuario` e `ItemPedido`, que a su vez contienen `Producto`.

Esto es POO en acción: crear “objetos del mundo real” y definir cómo interactúan.

---

### 20.8 Métodos de instancia vs datos sueltos

Podríamos haber implementado un pedido con funciones sueltas y listas/diccionarios, algo así:

```python
def crear_pedido(usuario):
    return {"usuario": usuario, "items": [], "estado": "pendiente"}


def agregar_item(pedido, producto, cantidad):
    # lógica
    ...


def calcular_total(pedido):
    # lógica
    ...
```

Funciona, pero a medida que el dominio crece:

* Tendrás muchas funciones que operan sobre estructuras sueltas, sin una relación explícita.
* Es más fácil olvidar ciertas validaciones.
* El código se vuelve fragmentado.

Con clases:

* `Pedido` agrupa datos y métodos en un solo lugar.
* La forma de construir un pedido está clara (`Pedido(usuario)`).
* Aprovechas el autocompletado del IDE (`pedido.total()`, `pedido.resumen()`, etc.).

La orientación a objetos no es una obligación, pero es una herramienta valiosa cuando el dominio se vuelve complejo.

---

### 20.9 Buenas prácticas básicas en tus primeras clases

Algunos consejos para que tus clases se mantengan manejables:

1. **Da nombres claros a clases y métodos**

   * Clases en singular y con mayúscula inicial: `Usuario`, `Producto`, `Pedido`.
   * Métodos con verbos: `agregar_item`, `aplicar_descuento`, `resumen`.

2. **Mantén el `__init__` simple**

   * Inicializa atributos esenciales.
   * Evita lógica compleja; si hace falta, delega en otros métodos.

3. **Evita exponer demasiados detalles internos**

   * En lugar de manipular atributos directamente desde fuera, crea métodos que apliquen reglas de negocio.
   * Por ejemplo, mejor `producto.quitar_stock(3)` que `producto.stock -= 3` repartido por todo el código.

4. **Usa métodos especiales con moderación**

   * `__init__`, `__str__`, `__repr__` pueden mejorar mucho la experiencia.
   * No necesitas conocer todos los métodos mágicos al principio.

5. **Empieza simple**

   * No intentes aplicar patrones de diseño avanzados ni herencia complicada desde el primer día.
   * Primero acostúmbrate a pensar en términos de “entidades con datos y comportamiento”.

---

### 20.10 Resumen del capítulo

En este capítulo:

* Entendiste el concepto de **clase** como modelo o plantilla, y el de **objeto** como instancia concreta con datos propios.
* Viste cómo definir una clase en Python con `class`, cómo usar el método especial `__init__` para inicializar atributos, y cómo usar `self` para referirte al objeto actual.
* Diferenciaste entre **atributos** (datos del objeto) y **métodos** (funciones asociadas al objeto que actúan sobre esos datos).
* Construiste una clase `Usuario` con atributos básicos y métodos para saludar, desactivar y cambiar el email.
* Modelaste un `Producto` con precio, stock y métodos para gestionar inventario y aplicar descuentos, incluyendo validaciones.
* Diseñaste un `Pedido` que combina `Usuario`, `Producto` e `ItemPedido`, mostrando cómo los objetos pueden colaborar para representar un flujo real (compra de productos).
* Comparaste la representación de entidades con diccionarios y funciones frente a una solución orientada a objetos, enfatizando la mejora en organización, claridad y coherencia.
* Revisaste buenas prácticas iniciales para definir clases que sean legibles, simples y útiles sin caer en excesos teóricos.

---

# Capítulo 21

## Programación orientada a objetos II: herencia y composición

En el capítulo anterior viste cómo definir clases básicas con atributos y métodos, y cómo modelar entidades como `Usuario`, `Producto` y `Pedido`. Ese es el primer gran paso en programación orientada a objetos. El siguiente es aprender a **reutilizar** y **organizar** mejor esas clases cuando empiezan a aparecer variantes y comportamientos especializados.

En este capítulo verás:

* Qué es la **herencia** y para qué sirve.
* Cómo crear **subclases**, sobrescribir métodos y usar `super()`.
* Qué problemas trae la herencia excesiva.
* Qué es la **composición** y por qué a menudo es una alternativa más sana.
* Ejemplos con jerarquías simples basadas en casos reales.

---

### 21.1 Herencia: reutilizar y especializar

La **herencia** permite que una clase tome como base otra clase existente, reutilizando sus atributos y métodos, y añadiendo o modificando comportamientos.

Idea:

* Clase base o **superclase**: define el comportamiento general.
* Subclase: hereda de la superclase, puede añadir cosas o cambiar algunas partes.

Ejemplo típico: tienes una clase `Usuario` y quieres un tipo especializado de usuario:

* `Usuario` → datos básicos de login.
* `Admin` → un usuario con permisos adicionales.

---

### 21.2 Primera subclase: `Admin` heredando de `Usuario`

Tomemos una versión simplificada de `Usuario`:

```python
class Usuario:
    def __init__(self, nombre, email):
        self.nombre = nombre
        self.email = email
        self.activo = True

    def desactivar(self):
        self.activo = False

    def saludar(self):
        return f"Hola, soy {self.nombre}."
```

Ahora definimos `Admin` como subclase:

```python
class Admin(Usuario):
    def __init__(self, nombre, email, permisos=None):
        super().__init__(nombre, email)
        self.permisos = permisos or []

    def agregar_permiso(self, permiso):
        if permiso not in self.permisos:
            self.permisos.append(permiso)

    def listar_permisos(self):
        return ", ".join(self.permisos) if self.permisos else "Sin permisos"
```

Claves:

* `class Admin(Usuario):` indica que `Admin` hereda de `Usuario`.
* `super().__init__(nombre, email)` llama al constructor de la superclase para reutilizar la lógica de inicialización.
* `Admin` agrega el atributo `permisos` y métodos específicos.

Uso:

```python
admin = Admin("Carla", "carla@empresa.com", permisos=["ver_reportes"])
print(admin.saludar())               # Heredado de Usuario
print(admin.listar_permisos())      # Definido en Admin

admin.agregar_permiso("borrar_usuarios")
print(admin.listar_permisos())
```

La subclase:

* Hereda atributos (`nombre`, `email`, `activo`) y métodos (`desactivar`, `saludar`).
* Añade sus propios atributos y métodos (permisos, agregarlos, listarlos).

---

### 21.3 Sobrescritura de métodos (overriding)

Una subclase puede **sobrescribir** un método de la superclase para cambiar o extender su comportamiento.

Ejemplo: queremos que `Admin` tenga un saludo distinto, indicando su rol.

```python
class Admin(Usuario):
    def __init__(self, nombre, email, permisos=None):
        super().__init__(nombre, email)
        self.permisos = permisos or []

    def saludar(self):
        base = super().saludar()
        return base + " (Administrador del sistema)"

    # resto de métodos...
```

Aquí:

* `Admin.saludar` redefine el método `saludar` de `Usuario`.
* Usa `super().saludar()` para obtener el saludo base y lo extiende.

Uso:

```python
u = Usuario("Ana", "ana@example.com")
a = Admin("Carla", "carla@empresa.com")

print(u.saludar())  # Hola, soy Ana.
print(a.saludar())  # Hola, soy Carla. (Administrador del sistema)
```

Sobrescribir métodos es una herramienta potente para **especializar comportamiento** sin duplicar todo el código.

---

### 21.4 Herencia en jerarquías mínimas: `Producto` digital y físico

Otro ejemplo típico: tienes una clase `Producto` general, pero en tu aplicación hay productos físicos (que se envían) y productos digitales (que se descargan).

Clase base:

```python
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self.precio = float(precio)

    def descripcion(self):
        return f"{self.nombre} - ${self.precio:.2f}"
```

Subclases:

```python
class ProductoFisico(Producto):
    def __init__(self, nombre, precio, peso, stock=0):
        super().__init__(nombre, precio)
        self.peso = float(peso)
        self.stock = int(stock)

    def descripcion(self):
        base = super().descripcion()
        return f"{base} (Físico, {self.peso} kg, stock: {self.stock})"


class ProductoDigital(Producto):
    def __init__(self, nombre, precio, tamanio_mb):
        super().__init__(nombre, precio)
        self.tamanio_mb = float(tamanio_mb)

    def descripcion(self):
        base = super().descripcion()
        return f"{base} (Digital, {self.tamanio_mb} MB)"
```

Uso:

```python
libro_papel = ProductoFisico("Libro Python", 20.0, peso=0.5, stock=100)
ebook = ProductoDigital("Libro Python (PDF)", 10.0, tamanio_mb=5.0)

print(libro_papel.descripcion())
print(ebook.descripcion())
```

Así:

* `Producto` define lo común: nombre, precio, descripción básica.
* `ProductoFisico` y `ProductoDigital` añaden campos específicos y especializan la descripción.

---

### 21.5 Problemas de herencia excesiva

La herencia es útil, pero mal usada puede complicar mucho el diseño:

* Jerarquías profundas (`A -> B -> C -> D`) difíciles de seguir.
* Clases hijas que heredan métodos que no les aplican.
* Dificultad para probar y mantener el código.

Síntomas de herencia mal aplicada:

* Clases hijas que ignoran o anulan casi todo lo de la clase padre.
* “Árbol genealógico” de clases donde un cambio en la base rompe muchas cosas.
* Clases que mezclan varias responsabilidades solo para “aprovechar” herencia.

Regla práctica:

> Usa herencia cuando la relación “es un(a)” es clara y estable
> (por ejemplo, `Admin` es un `Usuario`, `ProductoFisico` es un `Producto`).
> No uses herencia solo para “reutilizar código”.

Cuando la relación no es “es un(a)” sino “tiene un(a)”, la herramienta adecuada suele ser la **composición**.

---

### 21.6 Composición: “tener” objetos en lugar de “ser” subclase

La **composición** significa que una clase contiene instancias de otras clases como atributos, en lugar de heredar de ellas. Es lo que ya hiciste con `Pedido`, que tenía un `Usuario` y varios `ItemPedido`.

Ejemplo sencillo:

* Un `CarritoDeCompras` **tiene** productos.
* No es un tipo especial de “lista”, ni un tipo especial de “producto”.

Clase con composición:

```python
class CarritoDeCompras:
    def __init__(self, usuario):
        self.usuario = usuario
        self.items = []  # Lista de (producto, cantidad)

    def agregar(self, producto, cantidad=1):
        self.items.append((producto, cantidad))

    def total(self):
        return sum(prod.precio * cant for prod, cant in self.items)

    def resumen(self):
        lineas = [f"Carrito de {self.usuario.nombre}:"]
        for prod, cant in self.items:
            lineas.append(f"- {prod.nombre} x {cant} = ${prod.precio * cant:.2f}")
        lineas.append(f"Total: ${self.total():.2f}")
        return "\n".join(lineas)
```

Aquí:

* `CarritoDeCompras` **compone** objetos `Usuario` y `Producto`.
* No hay herencia; la relación es “tiene un” (has-a), no “es un” (is-a).

---

### 21.7 Comparando herencia y composición con un ejemplo realista

Imagina que quieres representar notificaciones en una aplicación:

* Notificación genérica: título y mensaje.
* Notificación por email: además, dirección de correo.
* Notificación por SMS: número de teléfono.

Podrías pensar en una jerarquía de herencia:

```python
class Notificacion:
    def __init__(self, titulo, mensaje):
        self.titulo = titulo
        self.mensaje = mensaje

    def enviar(self):
        raise NotImplementedError("Implementar en subclases.")


class NotificacionEmail(Notificacion):
    def __init__(self, titulo, mensaje, email):
        super().__init__(titulo, mensaje)
        self.email = email

    def enviar(self):
        print(f"Enviando email a {self.email}: {self.titulo} - {self.mensaje}")


class NotificacionSMS(Notificacion):
    def __init__(self, titulo, mensaje, telefono):
        super().__init__(titulo, mensaje)
        self.telefono = telefono

    def enviar(self):
        print(f"Enviando SMS a {self.telefono}: {self.titulo} - {self.mensaje}")
```

La relación “es un tipo de notificación” está clara, así que la herencia tiene sentido.

Pero si quisieras, por ejemplo, hacer que un pedido pueda enviar notificaciones, ¿heredaría `Pedido` de `Notificacion`? No: un pedido no es una notificación. Lo adecuado es que el pedido **tenga** una lógica de notificación (composición):

```python
class ServicioNotificaciones:
    def enviar_notificacion(self, notificacion):
        notificacion.enviar()


class Pedido:
    def __init__(self, usuario):
        self.usuario = usuario
        self.items = []
        self.estado = "pendiente"

    # ...

    def notificar_confirmacion(self, servicio_notificaciones):
        notif = NotificacionEmail(
            "Pedido confirmado",
            "Tu pedido ha sido registrado.",
            email=self.usuario.email,
        )
        servicio_notificaciones.enviar_notificacion(notif)
```

Aquí:

* `Pedido` no hereda de `Notificacion`, pero **usa** una `NotificacionEmail`.
* `ServicioNotificaciones` se encarga de “enviar” la notificación.
* La relación es “pedido tiene notificaciones asociadas” y no “pedido es una notificación”.

Esta separación hace el sistema más flexible: puedes cambiar la forma de enviar notificaciones sin tocar la definición de `Pedido`.

---

### 21.8 Regla práctica: preferir composición antes que herencia compleja

Una recomendación común en diseño orientado a objetos es:

> Prefiere la composición a la herencia, especialmente cuando la jerarquía empieza a complicarse.

Razones:

* La composición acopla menos las clases.
* Es más fácil cambiar cómo se combinan los objetos sin reescribir toda la jerarquía.
* Evita tener clases con responsabilidades mezcladas solo para aprovechar código heredado.

¿Cuándo herencia?

* Cuando la relación “es un(a)” es clara y estable.
* Cuando quieres definir una **interfaz común** con variaciones (por ejemplo, distintas clases que implementan `enviar()`).

¿Cuándo composición?

* Cuando una clase necesita usar la funcionalidad de otra, pero no es una variante de ella.
* Cuando quieres combinar comportamientos de manera flexible, sin construir árboles profundos de herencia.

---

### 21.9 Pequeño caso de estudio: sistema de pagos

Imagina un sistema de pagos donde tienes:

* Diferentes **métodos de pago** (tarjeta, transferencia, criptomonedas, etc.).
* Entidad `Pago` que registra el intento de cobro.

Puedes modelar los métodos de pago como una jerarquía:

```python
class MetodoPago:
    def procesar(self, monto):
        raise NotImplementedError


class TarjetaCredito(MetodoPago):
    def __init__(self, numero, titular):
        self.numero = numero
        self.titular = titular

    def procesar(self, monto):
        print(f"Cobrando ${monto:.2f} a tarjeta {self.numero} de {self.titular}")


class TransferenciaBancaria(MetodoPago):
    def __init__(self, cbu, titular):
        self.cbu = cbu
        self.titular = titular

    def procesar(self, monto):
        print(f"Generando orden de transferencia de ${monto:.2f} al CBU {self.cbu}")
```

Y un `Pago` que **compone** un `MetodoPago`:

```python
class Pago:
    def __init__(self, usuario, metodo_pago, monto):
        self.usuario = usuario
        self.metodo_pago = metodo_pago
        self.monto = monto
        self.estado = "pendiente"

    def ejecutar(self):
        self.metodo_pago.procesar(self.monto)
        self.estado = "completado"
        print(f"Pago de ${self.monto:.2f} registrado para {self.usuario.nombre}.")
```

Uso:

```python
u = Usuario("Ana", "ana@example.com")

tarjeta = TarjetaCredito("4111-1111-1111-1111", "Ana")
pago1 = Pago(u, tarjeta, 100.0)
pago1.ejecutar()

transfer = TransferenciaBancaria("1234567890123456789012", "Ana")
pago2 = Pago(u, transfer, 250.0)
pago2.ejecutar()
```

Aquí combinas:

* Herencia para modelar distintos métodos de pago (`TarjetaCredito`, `TransferenciaBancaria` son “métodos de pago”).
* Composición para asociar un método de pago a un `Pago` concreto.

Es un patrón muy típico en aplicaciones reales.

---

### 21.10 Resumen del capítulo

En este capítulo:

* Entendiste la herencia como forma de reutilizar y especializar clases, con la distinción entre **superclase** y **subclase**.
* Creaste `Admin` como subclase de `Usuario`, reutilizando inicialización con `super()` y añadiendo atributos y métodos específicos.
* Practicaste la sobrescritura de métodos, viendo cómo extender el comportamiento de la superclase usando `super().metodo()`.
* Modelaste una jerarquía simple con `Producto`, `ProductoFisico` y `ProductoDigital`, separando claramente lo común de lo específico.
* Discutiste los problemas de la herencia excesiva: jerarquías profundas, clases con responsabilidades mezcladas y dificultad de mantenimiento.
* Introdujiste la **composición** como alternativa fundamental: clases que “tienen” otras clases como atributos, en lugar de “ser” variantes de ellas.
* Viste ejemplos prácticos de composición en `CarritoDeCompras`, `Pedido` con notificaciones y un pequeño sistema de pagos que combina herencia (para los métodos de pago) con composición (para los pagos concretos).
* Incorporaste una regla de diseño muy útil: usar herencia con moderación cuando la relación “es un(a)” es clara, y preferir composición para combinar comportamientos de forma flexible.

---

# Capítulo 22

## POO avanzada: propiedades, métodos especiales y dataclasses

En los capítulos anteriores ya puedes:

* Definir clases con atributos y métodos.
* Usar herencia y composición para organizar tu dominio.

El siguiente paso es **pulir** tus clases para que se comporten de forma más natural:

* Que se impriman bonito con `print`.
* Que se comparen entre sí de manera coherente.
* Que validen automáticamente valores al asignar atributos.
* Que puedas escribir menos código repetitivo para “objetos de datos”.

En este capítulo verás:

* Métodos especiales como `__str__`, `__repr__` y otros.
* Sobrecarga de operadores (comparación, suma, longitud, etc.).
* Propiedades con `@property` y setters para validación.
* `dataclasses`: una forma concisa de crear clases de datos en Python.

---

## 22.1 Métodos especiales (“dunder methods”)

Python tiene un conjunto de métodos especiales, también llamados “dunder” (de *double underscore*), porque empiezan y terminan con `__`. No los llamas directamente casi nunca, pero el intérprete los usa para dar comportamientos “mágicos”:

* Cómo se imprime un objeto → `__str__`.
* Cómo se representa en la consola / depuración → `__repr__`.
* Cómo se compara → `__eq__`, `__lt__`, etc.
* Cómo se suma → `__add__`.
* Cómo medir su longitud → `__len__`.
* Etc.

La idea es: si implementas estos métodos, tus objetos **se integran mejor** con el lenguaje.

---

## 22.2 `__str__` y `__repr__`: imprimir y representar objetos

Los dos más importantes para empezar son:

* `__str__(self)` → texto amigable para usuarios (lo que se muestra en `print`).
* `__repr__(self)` → representación “oficial” para desarrolladores, usada en la consola interactiva, logs y debugging.

Si no defines nada, verás algo como:

```python
<__main__.Usuario object at 0x0000020D...>
```

Que no ayuda mucho.

### 22.2.1 Ejemplo simple

```python
class Usuario:
    def __init__(self, nombre, email):
        self.nombre = nombre
        self.email = email

    def __str__(self):
        return f"Usuario {self.nombre} ({self.email})"

    def __repr__(self):
        return f"Usuario(nombre={self.nombre!r}, email={self.email!r})"
```

Uso:

```python
u = Usuario("Ana", "ana@example.com")

print(u)       # Llama internamente a __str__
u              # En un intérprete interactivo normalmente usa __repr__
```

Notas:

* En `__repr__` usamos `!r` dentro del f-string para aplicar `repr` a los valores (añade comillas, etc.).
* Convención: `__repr__` debería, si es posible, parecerse a algo que podrías pegar en código para reconstruir el objeto (`Usuario(nombre='Ana', email='ana@example.com')`).

Si solo defines `__repr__`, Python lo usará también como `__str__` cuando no exista este último.

---

## 22.3 Sobrecarga de operadores: comparar, sumar, medir

Sobrecargar un operador no es “magia peligrosa”; es solo implementar métodos especiales adecuados. Úsalo con moderación, cuando tenga sentido.

### 22.3.1 Comparación de igualdad con `__eq__`

Imagina una clase `Producto` donde quieres que dos productos se consideren iguales si tienen el mismo código:

```python
class Producto:
    def __init__(self, codigo, nombre, precio):
        self.codigo = codigo
        self.nombre = nombre
        self.precio = float(precio)

    def __eq__(self, other):
        if not isinstance(other, Producto):
            return NotImplemented
        return self.codigo == other.codigo

    def __repr__(self):
        return f"Producto(codigo={self.codigo!r}, nombre={self.nombre!r})"
```

Uso:

```python
p1 = Producto("A001", "Teclado", 50)
p2 = Producto("A001", "Teclado gamer", 70)
p3 = Producto("B002", "Mouse", 20)

print(p1 == p2)  # True (mismo código)
print(p1 == p3)  # False
```

* `NotImplemented` es la forma correcta de decir “no sé compararme con esto”.
* Esto permite que otros tipos intenten manejar la comparación o que Python devuelva `False` sin romper.

### 22.3.2 Longitud con `__len__`

Para permitir `len(objeto)` sobre tu clase:

```python
class Carrito:
    def __init__(self):
        self.items = []  # lista de productos

    def agregar(self, producto):
        self.items.append(producto)

    def __len__(self):
        return len(self.items)
```

Uso:

```python
c = Carrito()
c.agregar(p1)
c.agregar(p2)

print(len(c))  # 2
```

### 22.3.3 Suma con `__add__`

Solo tiene sentido si sumar instancias tiene una semántica razonable. Ejemplo: sumar dos carritos para combinarlos.

```python
class Carrito:
    def __init__(self):
        self.items = []

    def agregar(self, producto):
        self.items.append(producto)

    def __add__(self, other):
        if not isinstance(other, Carrito):
            return NotImplemented
        nuevo = Carrito()
        nuevo.items = self.items + other.items
        return nuevo

    def __repr__(self):
        return f"Carrito(items={self.items!r})"
```

Uso:

```python
c1 = Carrito()
c1.agregar(p1)

c2 = Carrito()
c2.agregar(p2)

c3 = c1 + c2
print(c3)
```

Regla de oro: si la sobrecarga de operadores hace que el código sea **más claro**, adelante. Si lo hace confuso, mejor usar métodos normales.

---

## 22.4 Propiedades con `@property`: controlar el acceso a atributos

Hasta ahora usaste atributos públicos directos:

```python
usuario.nombre = "Ana"
producto.precio = 50.0
```

Es cómodo, pero si en algún momento quieres validar o transformar ese valor, tienes un problema: tendrías que cambiar todas las partes del código que asignan directamente a ese atributo.

Las **propiedades** permiten mantener una sintaxis amigable (`obj.atributo`) pero ejecutar lógica al leer o escribir.

### 22.4.1 Ejemplo básico de `@property`

Supón un `Producto` donde no quieres permitir precios negativos.

Sin propiedades:

```python
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self.precio = float(precio)
```

Todo el mundo puede hacer:

```python
p = Producto("Teclado", 50)
p.precio = -10   # No hay validación
```

Con propiedades:

```python
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self._precio = None
        self.precio = precio  # usa la propiedad

    @property
    def precio(self):
        return self._precio

    @precio.setter
    def precio(self, valor):
        valor = float(valor)
        if valor < 0:
            raise ValueError("El precio no puede ser negativo.")
        self._precio = valor
```

Uso:

```python
p = Producto("Teclado", 50)
print(p.precio)  # Llama a getter

p.precio = 60    # Llama a setter, valida y asigna
p.precio = -10   # Lanza ValueError
```

Observa:

* El atributo real se llama `_precio` (convención de “interno”).
* `@property` define el getter para `precio`.
* `@precio.setter` define el setter.
* Desde fuera, sigues usando `p.precio` como antes; no necesitas cambiar llamadas.

### 22.4.2 Propiedades de solo lectura

No siempre quieres permitir escritura. Ejemplo: un ID que se calcula o que no debe modificarse:

```python
class Usuario:
    def __init__(self, nombre, email):
        self.nombre = nombre
        self.email = email

    @property
    def identificador(self):
        return f"{self.nombre.lower()}<{self.email}>"
```

Aquí no hay setter:

```python
u = Usuario("Ana", "ana@example.com")
print(u.identificador)         # ok
# u.identificador = "otro"     # AttributeError
```

Propiedades de solo lectura son útiles para **atributos derivados** que dependen de otros campos.

---

## 22.5 `dataclasses`: clases de datos con menos código

Muchas clases que defines son “contenedores de datos”:

* Atributos.
* Comparación de igualdad.
* Representación (`__repr__`).

Y poca lógica extra. Es molesto repetir una y otra vez `__init__`, `__repr__`, `__eq__` manualmente.

Las **dataclasses** (desde Python 3.7) están pensadas para esto:

> Generan automáticamente `__init__`, `__repr__`, `__eq__` y otros métodos a partir de la declaración de campos.

### 22.5.1 Ejemplo básico de `@dataclass`

```python
from dataclasses import dataclass

@dataclass
class Usuario:
    nombre: str
    email: str
    activo: bool = True
```

Esto equivale (aproximadamente) a escribir:

* Un `__init__(self, nombre, email, activo=True)`.
* Un `__repr__` descriptivo.
* Un `__eq__` que compara campo a campo.

Uso:

```python
u1 = Usuario("Ana", "ana@example.com")
u2 = Usuario("Ana", "ana@example.com")
u3 = Usuario("Juan", "juan@example.com")

print(u1)          # Usuario(nombre='Ana', email='ana@example.com', activo=True)
print(u1 == u2)    # True
print(u1 == u3)    # False
```

### 22.5.2 Campos con `field` y valores por defecto

Para configuraciones más avanzadas se usa `field`:

```python
from dataclasses import dataclass, field

@dataclass
class Producto:
    nombre: str
    precio: float
    etiquetas: list[str] = field(default_factory=list)

    def aplicar_descuento(self, porcentaje: float) -> None:
        if porcentaje < 0 or porcentaje > 100:
            raise ValueError("Porcentaje inválido.")
        self.precio -= self.precio * (porcentaje / 100)
```

Uso:

```python
p = Producto("Teclado", 50.0)
p.etiquetas.append("oferta")
print(p)
```

Por qué `default_factory`:

* Nunca uses listas, diccionarios u otros mutables como `valor_por_defecto = []` en la firma; se compartirían entre instancias.
* `field(default_factory=list)` crea una lista nueva para cada objeto.

---

## 22.6 Opciones útiles en `dataclass`: orden, inmutabilidad, etc.

El decorador `@dataclass` admite varios parámetros:

* `eq=True` (por defecto) → genera `__eq__`.
* `order=True` → genera métodos de orden (`__lt__`, `__le__`, etc.) según el orden de los campos.
* `frozen=True` → hace la clase inmutable (no puedes cambiar atributos).

### 22.6.1 Dataclass ordenable

```python
from dataclasses import dataclass

@dataclass(order=True)
class Tarea:
    prioridad: int
    titulo: str
```

Ahora puedes:

```python
t1 = Tarea(2, "Escribir documentación")
t2 = Tarea(1, "Corregir bugs")
t3 = Tarea(3, "Implementar nueva feature")

tareas = [t1, t2, t3]
tareas_ordenadas = sorted(tareas)
for t in tareas_ordenadas:
    print(t)
```

`sorted` usará los campos en orden de definición (`prioridad`, luego `titulo`) para comparar.

### 22.6.2 Dataclass inmutable con `frozen=True`

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Coordenada:
    x: float
    y: float
```

Uso:

```python
c = Coordenada(10, 20)
print(c.x)         # 10
# c.x = 30        # Error: cannot assign to field 'x'
```

Inmutabilidad:

* Ayuda a evitar cambios accidentales.
* Hace que los objetos sean “hashables” en muchos casos, permitiendo usarlos como claves de diccionario o elementos de conjuntos (`set`).

---

## 22.7 Combinar `dataclasses` con propiedades y métodos especiales

Aunque `dataclass` genera mucho código automáticamente, puedes seguir definiendo métodos especiales y propiedades adicionales.

Ejemplo: un `Producto` como dataclass, validando precio con propiedad.

```python
from dataclasses import dataclass, field

@dataclass
class Producto:
    nombre: str
    _precio: float = field(repr=False)

    def __post_init__(self):
        # __post_init__ se llama justo después del __init__ generado
        self.precio = self._precio  # dispara la validación del setter

    @property
    def precio(self) -> float:
        return self._precio

    @precio.setter
    def precio(self, valor: float) -> None:
        valor = float(valor)
        if valor < 0:
            raise ValueError("El precio no puede ser negativo.")
        self._precio = valor

    def __repr__(self) -> str:
        return f"Producto(nombre={self.nombre!r}, precio={self.precio:.2f})"
```

Puntos clave:

* `field(repr=False)` evita que `_precio` aparezca en el `repr` automático.
* `__post_init__` es un hook especial de `dataclasses` que se ejecuta después del `__init__` generado.
* Lo usamos para pasar por el setter de `precio` y aplicar validación.
* Sobrescribimos `__repr__` para mostrar el precio de forma personalizada.

Uso:

```python
p = Producto("Teclado", 50)
print(p)              # Producto(nombre='Teclado', precio=50.00)
p.precio = 60         # ok
# p.precio = -10      # ValueError
```

Así combinas:

* Menos código repetitivo gracias a `@dataclass`.
* Validación y lógica adicional usadas donde tiene sentido.

---

## 22.8 Buenas prácticas con métodos especiales, propiedades y dataclasses

Algunas recomendaciones para cerrar el capítulo:

1. **Implementa al menos `__repr__` en clases importantes**
   Facilita muchísimo el debugging y el trabajo en consola.

2. **Usa `@property` cuando necesites validar o cambiar la lógica de acceso a un atributo**
   No empieces complicando todo con propiedades, pero sí recurre a ellas cuando veas que un atributo ya no puede ser “tonto”.

3. **Sobrecarga operadores solo si mejora la legibilidad**
   `len`, comparaciones, sumas o combinaciones pueden ser útiles, pero evita hacer cosas sorprendentes (por ejemplo, que `+` borre datos).

4. **Aprovecha `dataclasses` para modelos de datos simples**
   Ideal para configuraciones, entidades de dominio sin mucha lógica, DTOs (objetos de transferencia de datos), etc.

5. **Usa `field(default_factory=...)` para campos mutables**
   Listas, diccionarios, conjuntos: siempre con `default_factory`.

6. **Explora `order=True` y `frozen=True` cuando tenga sentido**

   * `order=True` en listas de objetos que quieres ordenar.
   * `frozen=True` cuando quieras asegurar inmutabilidad y poder usar los objetos como claves de diccionario.

---

## 22.9 Resumen del capítulo

En este capítulo:

* Conociste los métodos especiales de Python, en particular `__str__` y `__repr__`, y cómo usarlos para hacer tus objetos más legibles y fáciles de depurar.
* Aprendiste a sobrecargar operadores como `==` (`__eq__`), `len` (`__len__`) y `+` (`__add__`), dándoles un significado coherente para tus clases.
* Descubriste las propiedades con `@property` y `@atributo.setter`, que permiten mantener la sintaxis de acceso a atributos (`obj.atributo`) mientras añades validación y lógica de cálculo.
* Introdujiste `dataclasses` como herramienta para reducir código repetitivo en clases de datos, generando automáticamente `__init__`, `__repr__` y `__eq__`.
* Viste cómo configurar dataclasses con `field`, `order=True`, `frozen=True` y cómo usar `__post_init__` para ejecutar lógica justo después de la creación del objeto.
* Combinaste dataclasses con propiedades y métodos especiales para tener objetos de datos concisos pero robustos, con validación y representaciones claras.

---

# Capítulo 23

## Scripting para administración de sistemas

Uno de los usos más potentes (y subestimados) de Python es como “cuchillo suizo” para automatizar tareas repetitivas de administración: ordenar archivos, lanzar comandos, limpiar carpetas, vigilar directorios, generar pequeños reportes, etc. Aunque no seas administrador de sistemas profesional, tener unos cuantos scripts bien pensados puede ahorrarte muchas horas de trabajo mecánico.

En este capítulo verás:

* Cómo automatizar renombrados masivos de archivos.
* Cómo recorrer y monitorear carpetas de forma periódica.
* Cómo ejecutar comandos externos con `subprocess`.
* Ideas de pequeñas herramientas que cualquier usuario avanzado puede aprovechar.

Trabajaremos principalmente con la biblioteca estándar (`pathlib`, `os`, `time`, `subprocess`), para que puedas usar estos scripts en cualquier máquina con Python instalado.

---

## 23.1 Filosofía del scripting: pequeños programas, gran impacto

El espíritu del scripting de administración es:

> “Si lo vas a hacer más de dos o tres veces a mano, probablemente merezca un script.”

Ejemplos típicos:

* Tienes una carpeta llena de fotos con nombres caóticos: `IMG_20250101_123456.jpg`, `DSC0001.JPG`, etc., y quieres renombrarlas con un patrón más ordenado.
* Generas logs todos los días y necesitas mover los de ayer a una carpeta de archivo.
* Quieres ejecutar el mismo conjunto de comandos del sistema (por ejemplo, `ping`, `df`, `ipconfig`) y guardar la salida en un archivo para inspeccionarla luego.

Python te permite escribir scripts **claros, portables y reutilizables** en muy pocas líneas.

---

## 23.2 Renombrar archivos masivamente con `pathlib`

Para manipular archivos y rutas, `pathlib` ofrece una interfaz moderna y legible. Supongamos que quieres:

* Recorrer una carpeta.
* Renombrar todos los archivos `.txt` añadiendo un prefijo numérico.

### 23.2.1 Ejemplo: numerar archivos de texto

```python
from pathlib import Path

def renombrar_txt_con_prefijo(directorio):
    base = Path(directorio)
    archivos_txt = sorted(base.glob("*.txt"))
    contador = 1

    for archivo in archivos_txt:
        nuevo_nombre = f"{contador:03d}_{archivo.name}"
        nuevo_path = archivo.with_name(nuevo_nombre)
        print(f"Renombrando: {archivo.name} -> {nuevo_nombre}")
        archivo.rename(nuevo_path)
        contador += 1


if __name__ == "__main__":
    renombrar_txt_con_prefijo(".")
```

Puntos clave:

* `Path(directorio)` crea un objeto ruta.
* `glob("*.txt")` lista los archivos que coinciden con el patrón.
* `f"{contador:03d}"` crea números con ceros a la izquierda (`001`, `002`, etc.).
* `rename` aplica el cambio de nombre.

### 23.2.2 Cambiar extensiones (por ejemplo `.txt` a `.md`)

Otro uso típico: cambiar extensiones de muchos archivos.

```python
from pathlib import Path

def cambiar_extension(directorio, vieja_ext, nueva_ext):
    base = Path(directorio)
    for archivo in base.glob(f"*{vieja_ext}"):
        nuevo_path = archivo.with_suffix(nueva_ext)
        print(f"{archivo.name} -> {nuevo_path.name}")
        archivo.rename(nuevo_path)


if __name__ == "__main__":
    cambiar_extension(".", ".txt", ".md")
```

Aquí:

* `with_suffix(".md")` reemplaza la extensión.
* Es ideal para migrar colecciones de documentos a otro formato de trabajo (por ejemplo, a Markdown).

---

## 23.3 Recorrer y filtrar archivos por criterios

Puedes combinar condiciones para decidir qué hacer con cada archivo: tamaño, fecha de modificación, extensión, etc.

### 23.3.1 Limpiar archivos temporales por tamaño

Imaginemos que quieres borrar archivos `.log` mayores a 10 MB en una carpeta de logs.

```python
from pathlib import Path

def limpiar_logs_grandes(directorio, limite_mb=10):
    base = Path(directorio)
    limite_bytes = limite_mb * 1024 * 1024

    for archivo in base.glob("*.log"):
        tam = archivo.stat().st_size
        if tam > limite_bytes:
            print(f"Eliminando {archivo.name} ({tam} bytes)")
            archivo.unlink()


if __name__ == "__main__":
    limpiar_logs_grandes("logs", limite_mb=10)
```

Explicación:

* `stat().st_size` devuelve el tamaño en bytes.
* `unlink()` borra el archivo.
* Antes de usar esto en producción, siempre es buena idea probar primero sin borrar, solo imprimiendo, para confirmar el comportamiento.

---

## 23.4 Monitorear carpetas con un bucle simple

La forma más sencilla de “monitorear” una carpeta sin usar librerías externas es un bucle que mire su contenido cada cierto tiempo. No es tan eficiente como soluciones basadas en eventos, pero es suficiente para muchos casos personales.

### 23.4.1 Detectar archivos nuevos por pooling

Supón que quieres detectar archivos nuevos que aparecen en una carpeta `entrada` y moverlos a `procesados`.

```python
from pathlib import Path
import time
import shutil

def monitorear_carpeta(origen, destino, intervalo=5):
    origen_path = Path(origen)
    destino_path = Path(destino)
    destino_path.mkdir(parents=True, exist_ok=True)

    vistos = set(archivo.name for archivo in origen_path.iterdir() if archivo.is_file())

    print(f"Monitoreando {origen_path} cada {intervalo} segundos. Ctrl+C para salir.")

    while True:
        try:
            actuales = {archivo.name for archivo in origen_path.iterdir() if archivo.is_file()}
            nuevos = actuales - vistos
            if nuevos:
                for nombre in nuevos:
                    archivo_origen = origen_path / nombre
                    archivo_destino = destino_path / nombre
                    print(f"Detectado nuevo archivo: {nombre} -> moviendo a {destino_path}")
                    shutil.move(str(archivo_origen), str(archivo_destino))
            vistos = actuales
            time.sleep(intervalo)
        except KeyboardInterrupt:
            print("\nMonitoreo detenido por el usuario.")
            break


if __name__ == "__main__":
    monitorear_carpeta("entrada", "procesados", intervalo=5)
```

Qué hace:

* Crea el conjunto `vistos` con los archivos actuales.
* En cada iteración compara con los archivos actuales y detecta los nuevos (diferencia de conjuntos).
* Cuando encuentra archivos nuevos, los mueve a `procesados`.
* Usa `time.sleep` para no saturar la CPU.

Este patrón es útil para:

* Procesar archivos que te coloca otra aplicación en una carpeta.
* Mover automáticamente descargas a subcarpetas según su tipo (combinado con lógica de extensiones).

Si más adelante necesitas algo más avanzado, puedes explorar librerías como `watchdog`, pero para un usuario avanzado que controla su entorno, este enfoque simple suele ser suficiente.

---

## 23.5 Ejecutar comandos externos con `subprocess`

No todo se puede o se quiere hacer puro Python. A veces necesitas llamar a herramientas del sistema: `ping`, `tar`, `zip`, `ipconfig`, `df`, etc. Para eso está el módulo `subprocess`.

### 23.5.1 `subprocess.run`: la forma moderna

La forma recomendada en Python 3 es `subprocess.run`, que te permite ejecutar un comando y capturar su salida.

Ejemplo básico: hacer ping a un host.

```python
import subprocess

def hacer_ping(host):
    # En Windows suele ser: ping -n 4 host
    # En Linux/macOS:       ping -c 4 host
    comando = ["ping", "-c", "4", host]  # ajusta -c / -n según tu sistema

    resultado = subprocess.run(
        comando,
        capture_output=True,
        text=True
    )

    print("Código de salida:", resultado.returncode)
    print("Salida estándar:")
    print(resultado.stdout)
    print("Error estándar:")
    print(resultado.stderr)


if __name__ == "__main__":
    hacer_ping("8.8.8.8")
```

Parámetros relevantes:

* `comando`: lista de strings (programa y argumentos). Es preferible a pasar un string con `shell=True` (más seguro y portable).
* `capture_output=True`: captura la salida estándar y de error.
* `text=True`: devuelve cadenas (`str`) en lugar de bytes.

Si `returncode` es 0, el comando normalmente se considera exitoso; si es distinto, hubo algún problema.

### 23.5.2 Lanzar comandos y fallar si algo va mal

En muchos scripts de administración quieres que, si un comando falla, el script aborte:

```python
import subprocess

def ejecutar_o_fallar(comando):
    print(f"Ejecutando: {' '.join(comando)}")
    subprocess.run(comando, check=True)


if __name__ == "__main__":
    try:
        ejecutar_o_fallar(["ls", "-l"])
        ejecutar_o_fallar(["ls", "/carpeta_que_no_existe"])
    except subprocess.CalledProcessError as e:
        print("El comando falló con código:", e.returncode)
```

* `check=True` hace que `run` lance `CalledProcessError` si el comando devuelve un código distinto de 0.
* Puedes capturar esa excepción y decidir qué hacer (por ejemplo, escribir en un log, limpiar recursos, etc.).

### 23.5.3 Guardar la salida en un archivo

Puedes combinar `subprocess` con escritura de archivos para generar reportes rápidos:

```python
import subprocess
from datetime import datetime
from pathlib import Path

def reporte_estado_sistema(archivo_salida="reporte.txt"):
    comandos = [
        ["uname", "-a"],      # info del sistema (Linux/macOS)
        ["df", "-h"],         # uso de disco
        ["ps", "aux"],        # procesos
    ]

    salida_path = Path(archivo_salida)
    with salida_path.open("w", encoding="utf-8") as f:
        f.write(f"Reporte generado: {datetime.now()}\n\n")

        for cmd in comandos:
            f.write(f"$ {' '.join(cmd)}\n")
            resultado = subprocess.run(cmd, capture_output=True, text=True)
            f.write(resultado.stdout)
            f.write("\n\n")


if __name__ == "__main__":
    reporte_estado_sistema("reporte_sistema.txt")
```

Este tipo de script:

* Puede ejecutarse manualmente cuando notes problemas.
* Puede programarse con un planificador de tareas (cron, Task Scheduler) para generar reportes periódicos.

Adáptalo a tu sistema operativo: algunos comandos son propios de Linux/macOS; en Windows podrías usar `ipconfig`, `tasklist`, etc.

---

## 23.6 Pequeñas herramientas de ejemplo que ahorran tiempo

Algunas ideas de herramientas que puedes crear combinando lo visto:

1. **Organizador de descargas**

   * Recorrer la carpeta de descargas.
   * Mover PDFs a `Descargas/PDF`, imágenes a `Descargas/Imagenes`, ejecutables a `Descargas/Instaladores`, etc.
   * Ejecutarlo manualmente cuando quieras “limpiar” o programarlo periódicamente.

2. **Compactador de logs antiguos**

   * Buscar logs `.log` con fecha de modificación anterior a cierto número de días.
   * Agruparlos en un archivo comprimido (puedes usar `shutil.make_archive` o llamar a `zip`/`tar` con `subprocess`).
   * Borrar los originales una vez confirmado el backup.

3. **Sincronizador simple de carpetas**

   * Recorrer una carpeta “origen” y copiar archivos nuevos o modificados a una carpeta “backup”.
   * Anotar en un archivo de texto qué se copió y cuándo.
   * No pretende competir con herramientas profesionales, pero puede ser suficiente para tus documentos personales.

4. **Lanzador de tareas rutinarias**

   * Un script que llame a varias utilidades del sistema que usas a menudo (por ejemplo, actualización de paquetes, limpieza de cachés).
   * Encadenar comandos con `subprocess.run` y capturar un log.

---

## 23.7 Buenas prácticas para scripting de administración

Para cerrar el capítulo, algunas recomendaciones prácticas:

1. **Empieza simple, mejora después**
   No intentes escribir el “script perfecto” a la primera. Primero haz una versión que solucione el problema básico, luego refina.

2. **Prueba con copias antes de borrar o renombrar en masa**
   Antes de un script que borra o mueve, prueba a que solo imprima qué haría:

   ```python
   print(f"[SIMULACIÓN] Borraría {archivo}")
   ```

   Cuando estés seguro, cambia a la acción real.

3. **Registra lo que hace el script**
   Aunque sea con `print`, deja claro qué está pasando: qué archivos se renombraron, qué comandos se ejecutaron, etc. Para scripts más formales, usa el módulo `logging`.

4. **Cuida la portabilidad**

   * Usa `pathlib` en lugar de concatenar rutas con `"/"` o `"\\"`.
   * Prefiere listas de argumentos en `subprocess.run` antes que strings con `shell=True`, salvo que realmente lo necesites.

5. **Mantén los scripts bajo control de versiones si se vuelven importantes**
   Aunque sea un repositorio simple, te permitirá recuperar versiones anteriores y ver qué cambió.

---

## 23.8 Resumen del capítulo

En este capítulo:

* Entendiste el enfoque del scripting para administración: pequeños programas que automatizan tareas repetitivas y te ahorran tiempo.
* Aprendiste a renombrar archivos masivamente con `pathlib`, tanto añadiendo prefijos como cambiando extensiones.
* Viste cómo recorrer una carpeta, filtrar archivos por extensión o tamaño y realizar acciones como borrar logs grandes.
* Implementaste un monitor simple de carpetas basado en un bucle con `time.sleep`, capaz de detectar archivos nuevos y moverlos automáticamente.
* Exploraste el uso de `subprocess.run` para ejecutar comandos externos, capturar su salida, detectar errores y generar reportes de estado del sistema.
* Recopilaste ideas de herramientas prácticas (organizador de descargas, compactador de logs, sincronizador básico, lanzador de tareas), que puedes adaptar a tus propias necesidades.
* Incorporaste buenas prácticas esenciales: simular antes de borrar, registrar acciones, cuidar la portabilidad y empezar por soluciones simples.

---

# Capítulo 24

## Expresiones regulares sin trauma

Tarde o temprano vas a encontrarte con cadenas de texto “feas”: logs enormes, datos pegados, correos mezclados con números, fechas en formatos raros, etc. Tratar de procesar todo eso a mano, carácter por carácter, es posible, pero puede volverse tedioso y frágil.

Las **expresiones regulares** (regex) son una mini-lengua para describir **patrones** de texto: “una cifra seguida de tres letras”, “un correo válido”, “todo lo que parezca una fecha AAAA-MM-DD”, etc. En Python se usan a través del módulo estándar `re`.

En este capítulo verás:

* Qué es un patrón y cómo se relaciona con buscar, reemplazar y validar.
* Lo esencial del módulo `re`: `search`, `match`, `findall`, `sub`.
* Ejemplos prácticos: limpiar textos, validar emails, extraer datos de logs.
* Cómo trabajar con grupos, capturas y compilación de patrones.

La idea es quitarle el trauma a las regex: las usarás a un nivel práctico, sin necesidad de memorizar todo el manual.

---

## 24.1 ¿Qué es una expresión regular?

Una **expresión regular** es una cadena especial que describe un patrón de texto. Algunos ejemplos muy simples:

* `\d` → un dígito (0–9).
* `\w` → un carácter de palabra (letra, dígito o guion bajo).
* `.` → cualquier carácter (salvo salto de línea, por defecto).
* `+` → “uno o más” del elemento anterior.
* `*` → “cero o más” del elemento anterior.
* `?` → “cero o uno” del elemento anterior (opcional).

Combinando estas piezas construyes patrones como:

* `\d+` → uno o más dígitos (por ejemplo “123” o “9”).
* `\w+@\w+\.\w+` → algo muy simple que parece un email (`texto@texto.texto`).
* `\d{4}-\d{2}-\d{2}` → cuatro dígitos, guion, dos dígitos, guion, dos dígitos (fecha tipo `2025-11-29`).

En Python, estos patrones se usan principalmente con:

```python
import re
```

---

## 24.2 `search`, `match` y `findall`: encontrar patrones

Las funciones básicas del módulo `re` son:

* `re.search(patron, texto)` → busca la **primera coincidencia** en cualquier parte del texto.
* `re.match(patron, texto)` → intenta hacer coincidir el patrón **desde el inicio** del texto.
* `re.findall(patron, texto)` → devuelve **todas** las coincidencias (como lista de cadenas o tuplas).

### 24.2.1 `re.search`: encontrar algo en medio de una cadena

```python
import re

texto = "El pedido #1234 fue enviado el 2025-11-29."

m = re.search(r"#\d+", texto)
if m:
    print("Coincidencia:", m.group())  # Coincidencia: #1234
```

Notas:

* Usamos `r"..."` para cadenas “raw” (sin escapes de Python), lo que hace más cómoda la escritura de `\d`, `\w`, etc.
* `m.group()` devuelve el texto que coincidió.
* `\d+` significa “uno o más dígitos”.

### 24.2.2 `re.match`: desde el inicio

```python
import re

linea = "ERROR: algo salió mal"

if re.match(r"ERROR", linea):
    print("La línea comienza con ERROR")
```

Si el patrón no coincide desde el primer carácter, `match` devuelve `None`. Por eso `search` es más flexible: encuentra coincidencias en cualquier posición.

### 24.2.3 `re.findall`: todas las coincidencias

```python
import re

texto = "IDs: 123, 456, 789"

ids = re.findall(r"\d+", texto)
print(ids)  # ['123', '456', '789']
```

Esto es muy útil para extraer listas de números, correos, URLs, etc.

---

## 24.3 Grupos de captura: extraer partes específicas

Muchas veces no quieres solo saber “hay un match”, sino extraer **subpartes** del patrón. Para eso están los **grupos**: paréntesis dentro de la regex.

Ejemplo: extraer fecha en formato AAAA-MM-DD en partes (año, mes, día).

```python
import re

texto = "El pedido se creó el 2025-11-29 y fue actualizado luego."

m = re.search(r"(\d{4})-(\d{2})-(\d{2})", texto)
if m:
    anio = m.group(1)
    mes = m.group(2)
    dia = m.group(3)
    print("Fecha encontrada:", m.group(0))
    print("Año:", anio, "Mes:", mes, "Día:", dia)
```

* `group(0)` es el texto completo que coincidió.
* `group(1)`, `group(2)`, etc. son los grupos definidos por paréntesis.
* También puedes usar `m.groups()` para obtener una tupla con todos los grupos.

Con `findall` y grupos:

```python
import re

texto = "Fechas: 2025-01-01, 2025-12-31"

fechas = re.findall(r"(\d{4})-(\d{2})-(\d{2})", texto)
print(fechas)  # [('2025', '01', '01'), ('2025', '12', '31')]
```

Aquí `findall` devuelve una lista de tuplas con los grupos capturados.

---

## 24.4 Limpiar texto con `re.sub`

`re.sub` se usa para **reemplazar** partes de un texto que coinciden con un patrón.

Sintaxis:

```python
re.sub(patron, reemplazo, texto)
```

### 24.4.1 Ejemplo: eliminar caracteres no alfanuméricos

Supongamos que quieres quedarte solo con letras, números y espacios:

```python
import re

texto = "Hola!!! Esto, ¿funciona? Sí: 100%."

limpio = re.sub(r"[^0-9A-Za-zÁÉÍÓÚáéíóúÑñ ]+", "", texto)
print(limpio)
```

La regex:

* `[^...]` define un conjunto **negado**: todo lo que no esté dentro.
* `+` significa “uno o más”.

Resultado aproximado:

```text
Hola Esto funciona Sí 100
```

Puedes adaptar el rango de caracteres según tu idioma y necesidades.

### 24.4.2 Normalizar espacios en blanco

Es común tener textos con espacios dobles, tabulaciones, saltos de línea. Puedes reemplazar “uno o más espacios en blanco” por un solo espacio:

```python
import re

texto = "Esto   tiene   espacios,\ny también\t tabulaciones."

normalizado = re.sub(r"\s+", " ", texto)
print(normalizado.strip())
```

* `\s` → cualquier espacio en blanco (espacio, tab, salto de línea).
* `\s+` → uno o más espacios en blanco consecutivos.
* `strip()` quita espacios al inicio y al final.

---

## 24.5 Validar patrones: ejemplo con emails

Validar entradas del usuario es un caso típico de regex: emails, teléfonos, códigos postales, etc. No es trivial validar un email de forma perfecta según todos los estándares, pero una validación razonable es suficiente en muchos casos.

Ejemplo sencillo:

```python
import re

PATRON_EMAIL = re.compile(
    r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$"
)

def es_email_valido(email: str) -> bool:
    return bool(PATRON_EMAIL.match(email))


tests = [
    "user@example.com",
    "nombre.apellido@dominio.co",
    "mal@",
    "@dominio.com",
    "otro@@ejemplo.com",
]

for t in tests:
    print(t, "->", es_email_valido(t))
```

Explicación básica del patrón:

* `^` y `$` anclan el patrón al principio y final de la cadena (debe coincidir todo).
* `[a-zA-Z0-9_.+-]+` → usuario antes de la `@`.
* `@` → símbolo literal.
* `[a-zA-Z0-9-]+` → dominio principal.
* `\.` → punto literal.
* `[a-zA-Z0-9-.]+` → resto del dominio, incluyendo posibles subdominios.

Importante:

* El patrón se compila con `re.compile`. Esto es eficiente si lo vas a usar muchas veces.
* El resultado de `match` es un objeto de coincidencia o `None`; lo convertimos a `bool`.

---

## 24.6 Extraer datos de logs

Los logs suelen tener líneas con un formato más o menos consistente: fecha, nivel, mensaje, etc. Con regex puedes extraer esos campos fácilmente.

Imagina un log de este estilo:

```text
[2025-11-29 09:15:32] INFO Usuario 'ana' inició sesión desde 192.168.1.10
[2025-11-29 09:16:01] ERROR Fallo de autenticación para 'juan'
```

Queremos extraer:

* Fecha y hora.
* Nivel (INFO, ERROR, etc.).
* Mensaje completo.

```python
import re

PATRON_LOG = re.compile(
    r"^\[(?P<fecha>[\d\- :]+)\]\s+(?P<nivel>[A-Z]+)\s+(?P<mensaje>.+)$"
)

lineas = [
    "[2025-11-29 09:15:32] INFO Usuario 'ana' inició sesión desde 192.168.1.10",
    "[2025-11-29 09:16:01] ERROR Fallo de autenticación para 'juan'",
]

for linea in lineas:
    m = PATRON_LOG.match(linea)
    if m:
        print("Fecha:", m.group("fecha"))
        print("Nivel:", m.group("nivel"))
        print("Mensaje:", m.group("mensaje"))
        print("---")
```

Detalles:

* Usamos **grupos con nombre**: `(?P<nombre>patron)`.
* `m.group("fecha")` es más legible que `m.group(1)` cuando hay varios grupos.
* El patrón aproximado:

  * `^\[` → corchete inicial al principio de la línea.
  * `(?P<fecha>[\d\- :]+)` → grupo llamado `fecha`, con dígitos, guiones, espacio y dos puntos.
  * `\]\s+` → corchete de cierre y espacios.
  * `(?P<nivel>[A-Z]+)` → grupo `nivel`: letras mayúsculas.
  * `\s+` → espacios.
  * `(?P<mensaje>.+)$` → grupo `mensaje`: el resto de la línea.

Con esto ya puedes leer un archivo de log línea por línea, aplicar el patrón y, si coincide, construir un diccionario o una estructura con los campos extraídos.

---

## 24.7 Compilar patrones para reutilizarlos

Ya lo vimos en los ejemplos, pero conviene recalcarlo: si vas a usar un patrón muchas veces (por ejemplo, dentro de un bucle grande), es más eficiente **compilarlo una vez** con `re.compile` que llamarlo como cadena cada vez.

```python
import re

patron = re.compile(r"\d+")

texto = "Numeros 1, 22, 333, 4444"
for _ in range(1000):
    patron.findall(texto)
```

Esto evita que Python tenga que recompilar la regex en cada llamada.

---

## 24.8 Pequeño resumen de sintaxis útil

No necesitas memorizar todo, pero estas piezas cubren la mayoría de casos comunes:

* Clases de caracteres:

  * `\d` → dígito
  * `\w` → carácter de palabra (letra, dígito, `_`)
  * `\s` → espacio en blanco
  * `.` → cualquier carácter excepto salto de línea
* Cuantificadores:

  * `*` → cero o más
  * `+` → uno o más
  * `?` → cero o uno (opcional)
  * `{n}` → exactamente `n` veces
  * `{m,n}` → entre `m` y `n` veces
* Agrupación:

  * `( ... )` → grupo de captura
  * `(?: ... )` → grupo sin captura (útil para agrupación lógica)
* Anclas:

  * `^` → inicio de línea
  * `$` → fin de línea
* Conjuntos:

  * `[abc]` → cualquiera de `a`, `b`, `c`
  * `[^abc]` → cualquiera excepto `a`, `b`, `c`

Y lo esencial del módulo `re`:

* `re.search`, `re.match`, `re.findall`, `re.sub`, `re.compile`.

Con eso puedes hacer casi todo lo que necesitas en un uso cotidiano.

---

## 24.9 Estrategia mental para no volverse loco

Trabajar con expresiones regulares puede ser intimidante si intentas escribir patrones perfectos en la cabeza. Mejor:

1. **Empieza simple**
   Construye un patrón pequeño que detecte el caso más sencillo. Luego añade poco a poco más restricciones.

2. **Prueba con ejemplos concretos**
   Crea una lista de cadenas que deberían coincidir y otra que no. Ve ajustando la regex hasta que responda como esperas.

3. **Usa grupos con nombre cuando haya muchos campos**
   Facilitan la lectura del código y reducen errores.

4. **Documenta las regex complejas**
   Un comentario corto explicando lo que hace el patrón puede ahorrarte tiempo en el futuro.

5. **Recuerda que no todo se resuelve con regex**
   Hay casos en los que un parser específico, una biblioteca de HTML/JSON o lógica manual es más clara o robusta que una expresión regular enorme.

---

## 24.10 Resumen del capítulo

En este capítulo:

* Entendiste el concepto de **patrón de texto** y cómo las expresiones regulares permiten describirlo de forma compacta.
* Aprendiste a usar `re.search`, `re.match` y `re.findall` para encontrar coincidencias, tanto individuales como múltiples.
* Practicaste el uso de grupos de captura para extraer partes específicas de una coincidencia, incluyendo grupos con nombre.
* Usaste `re.sub` para limpiar textos, normalizar espacios y eliminar caracteres no deseados.
* Construiste un validador básico de emails con `re.compile` y viste la importancia de anclar patrones con `^` y `$`.
* Extraíste información estructurada de líneas de log con grupos con nombre, transformando cadenas caóticas en datos organizados.
* Viste la utilidad de compilar patrones para reutilizarlos en bucles y la sintaxis más frecuente de regex en Python.
* Incorporaste estrategias para trabajar con expresiones regulares sin frustración: empezar simple, probar con ejemplos, comentar patrones complejos y saber cuándo usar otras herramientas.

---

# Capítulo 25

## Trabajando con fechas, horas y zonas horarias

En aplicaciones reales, tarde o temprano tendrás que lidiar con **fechas, horas y zonas horarias**: logs, reportes diarios, caducidad de tokens, programación de tareas, métricas por día/semana/mes, etc. Hacer esto “a mano” con cadenas de texto suele derivar en errores sutiles; Python trae herramientas sólidas para manejar el tiempo de forma correcta.

En este capítulo verás:

* Módulos clave: `datetime`, `time` y `zoneinfo`.
* Cómo crear, formatear y parsear fechas y horas.
* Cómo calcular diferencias de tiempo (duraciones, expiraciones).
* Introducción a zonas horarias y conversiones.
* Ejemplos prácticos orientados a logs, reportes y automatizaciones sencillas.

---

## 25.1 Módulos principales: `datetime`, `time` y `zoneinfo`

Python ofrece varias capas para trabajar con tiempo:

* `time`
  Capa más cercana al sistema operativo. Maneja timestamps (segundos desde la época Unix), funciones como `time.time()`, `sleep`, etc.

* `datetime`
  Capa de alto nivel: fechas (`date`), horas (`time`), combinadas (`datetime`) e intervalos (`timedelta`).

* `zoneinfo` (desde Python 3.9)
  Soporte para zonas horarias IANA (por ejemplo `"Europe/Madrid"`, `"America/Argentina/Buenos_Aires"`), sin necesidad de librerías externas.

En la práctica, usarás sobre todo `datetime` y `zoneinfo`. `time` queda para interacciones con el sistema o cuando necesitas timestamps directos.

---

## 25.2 Fechas y horas básicas con `datetime`

El módulo `datetime` define varias clases importantes:

* `datetime.date` → solo fecha (año, mes, día).
* `datetime.time` → solo hora (horas, minutos, segundos, microsegundos).
* `datetime.datetime` → fecha y hora combinadas.
* `datetime.timedelta` → diferencias de tiempo (duraciones).

Importación típica:

```python
from datetime import date, time, datetime, timedelta
```

### 25.2.1 Crear fechas (`date`)

```python
from datetime import date

hoy = date.today()
print("Hoy:", hoy)                 # Ej: 2025-11-29
print("Año:", hoy.year)
print("Mes:", hoy.month)
print("Día:", hoy.day)

fecha_nacimiento = date(1990, 5, 17)
print("Nacimiento:", fecha_nacimiento)
```

### 25.2.2 Crear horas (`time`)

```python
from datetime import time

hora_simple = time(14, 30)       # 14:30:00
hora_con_segundos = time(14, 30, 15)  # 14:30:15

print("Hora simple:", hora_simple)
print("Hora con segundos:", hora_con_segundos)
print("Hora:", hora_con_segundos.hour)
print("Minuto:", hora_con_segundos.minute)
print("Segundo:", hora_con_segundos.second)
```

### 25.2.3 Fechas y horas combinadas (`datetime`)

```python
from datetime import datetime

ahora = datetime.now()
print("Ahora:", ahora)

solo_fecha = ahora.date()
solo_hora = ahora.time()

print("Solo fecha:", solo_fecha)
print("Solo hora:", solo_hora)

instante_especifico = datetime(2025, 1, 1, 9, 0, 0)
print("Instante específico:", instante_especifico)
```

---

## 25.3 Formateo y parsing de fechas: `strftime` y `strptime`

Trabajar con fechas como objetos es cómodo; pero para mostrarlas a usuarios, escribir logs o parsear entradas, debes convertirlas a cadenas y viceversa.

### 25.3.1 Formatear con `strftime`

Método: `obj.strftime(formato)`.

Algunos códigos comunes:

* `%Y` → año con 4 dígitos (2025).
* `%m` → mes con 2 dígitos (01–12).
* `%d` → día con 2 dígitos (01–31).
* `%H` → hora 00–23.
* `%M` → minuto 00–59.
* `%S` → segundo 00–59.

Ejemplo:

```python
from datetime import datetime

ahora = datetime.now()
formateada = ahora.strftime("%Y-%m-%d %H:%M:%S")
print("Formateada:", formateada)   # Ej: 2025-11-29 09:45:12
```

Puedes crear formatos más amigables para humanos:

```python
legible = ahora.strftime("%d/%m/%Y a las %H:%M")
print(legible)   # Ej: 29/11/2025 a las 09:45
```

### 25.3.2 Parsear cadenas con `strptime`

Método de clase: `datetime.strptime(cadena, formato)`.

```python
from datetime import datetime

texto = "2025-11-29 09:30:00"
instante = datetime.strptime(texto, "%Y-%m-%d %H:%M:%S")

print("Instante:", instante)
print("Año:", instante.year)
```

Es crucial que la cadena coincida exactamente con el formato. Si no, Python lanzará `ValueError`. Esto es típico en:

* Procesar fechas de un archivo CSV.
* Parsear timestamps de logs.
* Convertir entrada del usuario en objetos `datetime`.

---

## 25.4 Diferencias de tiempo con `timedelta`

Las diferencias entre fechas u horas se representan con `timedelta`. Esto es útil para:

* Calcular cuántos días faltan para una fecha límite.
* Saber si un token ya expiró.
* Desplazar fechas hacia adelante o atrás.

### 25.4.1 Restar fechas

```python
from datetime import date

hoy = date.today()
fin_de_anio = date(hoy.year, 12, 31)

delta = fin_de_anio - hoy
print("Días hasta fin de año:", delta.days)
```

`delta` es un `timedelta`. Sus atributos más usados:

* `days` → número de días (puede ser negativo).
* `seconds` → segundos restantes (menos de un día).
* `total_seconds()` → duración completa en segundos (incluyendo días y microsegundos).

### 25.4.2 Sumar o restar `timedelta` a `datetime`

```python
from datetime import datetime, timedelta

ahora = datetime.now()
en_dos_horas = ahora + timedelta(hours=2)
hace_una_semana = ahora - timedelta(days=7)

print("Ahora:", ahora)
print("En dos horas:", en_dos_horas)
print("Hace una semana:", hace_una_semana)
```

Esto es ideal para:

* Calcular ventanas de validez: “expira en 15 minutos”.
* Generar rangos de fechas: “los últimos 30 días”.
* Desplazar el inicio de un reporte: “desde hace 7 días hasta hoy”.

---

## 25.5 El módulo `time`: timestamps y esperas

Aunque `datetime` resulta más cómodo, a veces necesitas timestamps “crudos” o temporizaciones.

### 25.5.1 Timestamps con `time.time()`

```python
import time

ahora_ts = time.time()
print("Timestamp actual:", ahora_ts)
```

* Devuelve segundos desde la época Unix (1/1/1970 UTC).
* Útil para medidas de rendimiento o cuando necesitas compatibilidad con otras APIs.

Puedes convertir entre `datetime` y timestamp:

```python
from datetime import datetime

ahora = datetime.now()
ts = ahora.timestamp()
print("Timestamp:", ts)

recuperado = datetime.fromtimestamp(ts)
print("Recuperado:", recuperado)
```

### 25.5.2 Pausas con `time.sleep`

Para programar esperas sencillas (por ejemplo, entre iteraciones de un monitor):

```python
import time

print("Esperando 3 segundos...")
time.sleep(3)
print("Continuamos.")
```

Esto se combina con scripts de automatización que no deben saturar la CPU ni hacer consultas constantemente.

---

## 25.6 Zonas horarias con `zoneinfo`

Hasta ahora hemos trabajado con `datetime` “ingenuos” (naive), sin información de zona horaria. En sistemas distribuidos, logs multi-región o aplicaciones serias, necesitas manejar zonas horarias explícitas.

Desde Python 3.9, `zoneinfo` proporciona soporte para zonas IANA sin librerías externas.

### 25.6.1 `datetime` ingenuo vs consciente

* **Ingenuo (naive)**: no tiene información de zona horaria (`tzinfo=None`).
* **Consciente (aware)**: incluye una zona horaria en `tzinfo`.

Ejemplo ingenuo:

```python
from datetime import datetime

ahora = datetime.now()
print(ahora, "tzinfo:", ahora.tzinfo)   # tzinfo: None
```

### 25.6.2 Crear datetimes con zona horaria

```python
from datetime import datetime
from zoneinfo import ZoneInfo

ahora_utc = datetime.now(ZoneInfo("UTC"))
print("Ahora en UTC:", ahora_utc, "tzinfo:", ahora_utc.tzinfo)

ahora_bsas = datetime.now(ZoneInfo("America/Argentina/Buenos_Aires"))
print("Ahora en Buenos Aires:", ahora_bsas)
```

### 25.6.3 Convertir entre zonas horarias

```python
from datetime import datetime
from zoneinfo import ZoneInfo

evento_utc = datetime(2025, 11, 29, 15, 0, tzinfo=ZoneInfo("UTC"))
print("Evento UTC:", evento_utc)

evento_bsas = evento_utc.astimezone(ZoneInfo("America/Argentina/Buenos_Aires"))
print("Evento en Buenos Aires:", evento_bsas)

evento_madrid = evento_utc.astimezone(ZoneInfo("Europe/Madrid"))
print("Evento en Madrid:", evento_madrid)
```

Idea clave:

* Guarda internamente las fechas importantes en UTC o en una zona clara.
* Convierte al huso horario del usuario cuando muestres información.

### 25.6.4 Convertir naive a aware (con cuidado)

Si tienes un `datetime` ingenuo que quieres interpretar en una zona concreta:

```python
from datetime import datetime
from zoneinfo import ZoneInfo

# Suponemos que esta fecha es "local" de Buenos Aires
naive = datetime(2025, 11, 29, 10, 0, 0)
local_bsas = naive.replace(tzinfo=ZoneInfo("America/Argentina/Buenos_Aires"))

print("Local BA:", local_bsas)
print("En UTC:", local_bsas.astimezone(ZoneInfo("UTC")))
```

`replace` aquí no ajusta la hora, solo “pega” la zona horaria. Úsalo solo si sabes en qué zona deberías interpretar el `datetime` original.

---

## 25.7 Ejemplos prácticos: logs, reportes y automatizaciones

### 25.7.1 Timestamp consistente en logs

Imagina un script que escribe logs en un archivo. Es buena práctica usar fechas en ISO 8601 (`YYYY-MM-DD HH:MM:SS`) y, si puedes, en UTC.

```python
from datetime import datetime, timezone

def log(mensaje: str) -> None:
    ahora_utc = datetime.now(timezone.utc)
    timestamp = ahora_utc.strftime("%Y-%m-%d %H:%M:%S")
    linea = f"[{timestamp} UTC] {mensaje}"
    print(linea)
    # Aquí podrías escribirlo a un archivo en vez de imprimir


if __name__ == "__main__":
    log("Inicio del script")
    log("Operación completada")
```

Si luego procesas estos logs, es muy fácil parsear el timestamp con `strptime`.

### 25.7.2 Reporte de últimos N días

Supón que tienes un archivo CSV con registros diarios y quieres filtrar los últimos 7 días. Primero calculas el umbral:

```python
from datetime import date, timedelta

hoy = date.today()
hace_7_dias = hoy - timedelta(days=7)
print("Desde:", hace_7_dias, "hasta:", hoy)
```

Luego, si las fechas vienen como texto `YYYY-MM-DD`, las parseas y comparas:

```python
from datetime import datetime

def es_en_ultimos_7_dias(texto_fecha: str) -> bool:
    fecha = datetime.strptime(texto_fecha, "%Y-%m-%d").date()
    hoy = date.today()
    hace_7 = hoy - timedelta(days=7)
    return hace_7 <= fecha <= hoy
```

Puedes usar esto para filtrar filas de un CSV y generar reportes parciales.

### 25.7.3 Programar tareas sencillas en un bucle

Para automatizaciones ligeras, sin usar cron ni otros schedulers, puedes hacer un bucle que se ejecute cada cierto intervalo y tome decisiones basadas en la hora actual.

Ejemplo: tarea que se ejecuta cada minuto, pero hace algo especial a las 03:00.

```python
import time
from datetime import datetime

def tarea_diaria():
    print("Ejecutando tarea diaria a las 03:00")

def bucle_principal():
    print("Iniciando bucle de automatización. Ctrl+C para detener.")
    while True:
        ahora = datetime.now()
        if ahora.hour == 3 and ahora.minute == 0:
            tarea_diaria()
            # Esperar 61 segundos para no repetir dentro del mismo minuto
            time.sleep(61)
        else:
            # Pequeña espera para no saturar la CPU
            time.sleep(5)


if __name__ == "__main__":
    try:
        bucle_principal()
    except KeyboardInterrupt:
        print("Detenido por el usuario.")
```

Para producción es mejor un planificador del sistema (cron, Task Scheduler) o librerías como `schedule`, pero este patrón muestra cómo combinar `datetime` y `time.sleep` para automatizaciones básicas.

---

## 25.8 Buenas prácticas al trabajar con fechas y horas

Algunas recomendaciones que te evitarán problemas:

1. **Distingue entre naive y aware**
   Decide si tus `datetime` tendrán zona horaria. Para sistemas serios, usa siempre UTC internamente y convierte en los extremos.

2. **Usa formatos claros y estables en logs y almacenamiento**
   Formato ISO (`%Y-%m-%d %H:%M:%S`) es fácil de leer y de parsear.

3. **No confíes en la zona horaria por defecto del sistema sin pensarlo**
   Puede cambiar, o el script puede ejecutarse en otra máquina. Usar `ZoneInfo("UTC")` explícitamente evita sorpresas.

4. **Usa `timedelta` para sumar y restar tiempo**
   No manipules manualmente años, meses, días con sumas de enteros; el módulo `datetime` ya se ocupa de los detalles.

5. **Para medidas de rendimiento, usa timestamps o funciones de alta resolución**
   Por ejemplo, `time.perf_counter()` en lugar de `datetime.now()` cuando solo te interesa medir duración relativa.

---

## 25.9 Resumen del capítulo

En este capítulo:

* Conociste los módulos clave para trabajar con tiempo en Python: `datetime` para fechas, horas y duraciones; `time` para timestamps y esperas; `zoneinfo` para zonas horarias.
* Aprendiste a crear y usar objetos `date`, `time` y `datetime`, obteniendo componentes como año, mes, día, hora, minuto y segundo.
* Usaste `strftime` y `strptime` para formatear fechas a texto y parsear cadenas en objetos de fecha y hora.
* Trabajaste con `timedelta` para calcular diferencias de tiempo, desplazando fechas hacia el futuro o el pasado (por ejemplo, “hace 7 días”, “en 2 horas”).
* Viste cómo obtener timestamps, pausas con `time.sleep` y cuándo tiene sentido usar el módulo `time`.
* Introdujiste el manejo de zonas horarias con `zoneinfo`, creando `datetime` conscientes, convirtiendo entre UTC y zonas locales, y transformando datetimes ingenuos en otros con zona horaria.
* Aplicaste todo esto en ejemplos orientados a la práctica: logs con timestamps consistentes, reportes de los últimos N días y automatizaciones simples basadas en horas específicas.
* Incorporaste buenas prácticas fundamentales: preferir UTC para lógica interna, formatos estables para almacenamiento/logs, uso de `timedelta` en lugar de cálculos manuales y distinción clara entre naive y aware.

---

# Capítulo 26

## Consumo de APIs web: tu script hablando con el mundo

Hasta ahora Python ha trabajado sobre todo con tu disco, tus datos locales y tus propios programas. Pero una parte enorme del poder real hoy está en **conectarse con servicios externos**: clima, criptomonedas, redes sociales, automatización de tareas, tableros de control, etc. Casi todo eso se hace mediante **APIs web**.

En este capítulo verás:

* Conceptos básicos de HTTP: métodos, códigos de estado y cabeceras.
* Uso de la librería `requests` para hacer peticiones.
* Manejo de JSON: parseo, acceso y envío de datos.
* Autenticación típica: API keys, tokens Bearer.
* Paginación: cómo recorrer resultados “por páginas” de forma robusta.
* Patrones para escribir scripts que consultan APIs de manera segura y mantenible.

No entraremos en detalles de cada servicio específico, sino en un **patrón general** que podrás aplicar a casi cualquier API.

---

## 26.1 Brevísima introducción a HTTP

HTTP es el protocolo que se usa para la mayoría de APIs web. Lo mínimo que debes conocer:

* **Métodos** más comunes:

  * `GET`: obtener datos (lectura).
  * `POST`: enviar datos (crear recursos, ejecutar operaciones).
  * `PUT` / `PATCH`: actualizar recursos.
  * `DELETE`: eliminar recursos.

* **Códigos de estado** (status codes) típicos:

  * `200 OK`: todo bien.
  * `201 Created`: recurso creado.
  * `204 No Content`: operación exitosa sin cuerpo.
  * `400 Bad Request`: petición mal formada.
  * `401 Unauthorized` / `403 Forbidden`: problemas de autenticación/autorización.
  * `404 Not Found`: recurso inexistente.
  * `500`–`599`: errores del servidor.

* **Cabeceras (headers)**: metadatos que acompañan la petición o la respuesta:

  * `Content-Type`: tipo de contenido (`application/json`, `text/html`, etc.).
  * `Authorization`: datos de autenticación (por ejemplo `Bearer <token>`).
  * Otros específicos de la API (versionado, paginación, etc.).

Con esto en mente, pasamos a Python.

---

## 26.2 Primera petición HTTP con `requests`

La librería más usada para consumir APIs en Python es `requests` (no forma parte de la biblioteca estándar, pero es casi un estándar de facto).

Instalación:

```bash
pip install requests
```

Ejemplo básico: consultar un API pública de clima (URL ficticia o de ejemplo):

```python
import requests

def obtener_clima(ciudad: str) -> dict:
    url = "https://api.ejemplo-clima.com/v1/weather"
    params = {
        "q": ciudad,
        "units": "metric",
        "lang": "es",
    }

    # Siempre conviene usar timeout
    respuesta = requests.get(url, params=params, timeout=10)

    # Verificamos si la respuesta es exitosa
    if respuesta.status_code != 200:
        raise RuntimeError(
            f"Error en API de clima: {respuesta.status_code} - {respuesta.text}"
        )

    # Convertimos JSON a dict de Python
    datos = respuesta.json()
    return datos


if __name__ == "__main__":
    clima = obtener_clima("Buenos Aires")
    print(clima)
```

Puntos clave:

* `params` se traduce automáticamente a parámetros de consulta (`?q=Buenos+...&units=metric`).
* `timeout` evita que tu programa quede colgado indefinidamente.
* `respuesta.json()` parsea el cuerpo JSON a estructuras Python (dicts, listas).

En producción, conviene envolver esto en `try/except` para manejar fallos de red.

---

## 26.3 Manejo robusto de errores y timeouts

Las peticiones pueden fallar por muchas razones: red caída, API fuera de servicio, errores de autenticación, etc. Es fundamental tratar estos casos.

Ejemplo mejorado:

```python
import requests

class APIError(Exception):
    """Excepción personalizada para errores de API."""
    pass


def get_json(url: str, params: dict | None = None, headers: dict | None = None) -> dict:
    try:
        resp = requests.get(url, params=params, headers=headers, timeout=10)
    except requests.exceptions.Timeout:
        raise APIError("La petición excedió el tiempo de espera.")
    except requests.exceptions.ConnectionError:
        raise APIError("No se pudo conectar al servidor remoto.")
    except requests.exceptions.RequestException as e:
        raise APIError(f"Error de red inesperado: {e}")

    if not (200 <= resp.status_code < 300):
        raise APIError(f"API devolvió {resp.status_code}: {resp.text[:200]}")

    try:
        return resp.json()
    except ValueError:
        raise APIError("La respuesta no contiene JSON válido.")
```

Ventajas:

* Centralizas el patrón de petición y validación.
* Lanzas una excepción propia (`APIError`) que tu código puede capturar.
* Cualquier error de red se canaliza por un solo punto.

Uso:

```python
if __name__ == "__main__":
    URL = "https://api.ejemplo-crypto.com/v1/prices"
    try:
        data = get_json(URL, params={"symbol": "BTC"})
        print("Datos:", data)
    except APIError as e:
        print("Fallo al consultar API:", e)
```

---

## 26.4 JSON: lectura y acceso a datos

Casi todas las APIs modernas devuelven JSON. Una respuesta típica puede ser:

```json
{
  "city": "Buenos Aires",
  "temperature": {
    "current": 22.5,
    "min": 18.0,
    "max": 25.0
  },
  "conditions": "clear"
}
```

En Python, `respuesta.json()` lo convierte en:

```python
{
    "city": "Buenos Aires",
    "temperature": {
        "current": 22.5,
        "min": 18.0,
        "max": 25.0,
    },
    "conditions": "clear",
}
```

Acceder:

```python
datos = get_json("https://api.ejemplo-clima.com/v1/weather", params={"q": "Buenos Aires"})

ciudad = datos["city"]
temp_actual = datos["temperature"]["current"]
condicion = datos.get("conditions", "desconocido")

print(f"{ciudad}: {temp_actual}°C, {condicion}")
```

Notas:

* Usa `[]` cuando esperas que la clave exista; si no, obtendrás `KeyError`.
* Usa `.get("key", valor_por_defecto)` si la clave podría faltar.

Si quieres guardar estos datos localmente, puedes usar el módulo estándar `json`:

```python
import json

with open("clima.json", "w", encoding="utf-8") as f:
    json.dump(datos, f, ensure_ascii=False, indent=2)
```

---

## 26.5 Enviar datos: `POST` con JSON

No solo se consumen datos; también se envían. Por ejemplo, registrar un nuevo recurso:

```python
import requests

def crear_usuario(api_url: str, nombre: str, email: str) -> dict:
    payload = {
        "name": nombre,
        "email": email,
    }

    resp = requests.post(
        api_url,
        json=payload,          # requests se encarga de serializar a JSON
        timeout=10,
    )

    if resp.status_code != 201:
        raise RuntimeError(
            f"Error al crear usuario ({resp.status_code}): {resp.text}"
        )

    return resp.json()


if __name__ == "__main__":
    URL = "https://api.ejemplo.com/v1/users"
    usuario = crear_usuario(URL, "Ana", "ana@example.com")
    print(usuario)
```

Al usar `json=payload`:

* `requests` agrega automáticamente `Content-Type: application/json`.
* Serializa el diccionario a cadena JSON.

Si la API exige otro formato, podrías usar `data=...` o `files=...` (para multipart/form-data, subida de archivos, etc.).

---

## 26.6 Autenticación: API keys y tokens

Muchas APIs requieren algún tipo de autenticación. Los mecanismos más frecuentes:

1. **API key** en cabeceras o parámetros.
2. **Token Bearer** en la cabecera `Authorization`.
3. OAuth 2.0 y otros más avanzados (no entraremos en detalle aquí).

### 26.6.1 API key en cabecera

Supongamos que tienes una clave:

```text
API_KEY = "tu_api_key_super_secreta"
```

Es recomendable mantenerla fuera del código duro, por ejemplo en variables de entorno.

Ejemplo:

```python
import os
import requests

API_KEY = os.environ.get("MI_API_KEY")


def get_protegido(url: str, params: dict | None = None) -> dict:
    headers = {
        "X-API-Key": API_KEY,
    }
    resp = requests.get(url, params=params, headers=headers, timeout=10)
    if resp.status_code == 401:
        raise RuntimeError("No autorizado: clave inválida o ausente.")
    if not resp.ok:
        raise RuntimeError(f"Error API: {resp.status_code} - {resp.text[:200]}")
    return resp.json()
```

Uso:

```python
datos = get_protegido("https://api.ejemplo.com/v1/account")
print(datos)
```

### 26.6.2 Token Bearer

Otra forma muy frecuente:

```python
import os
import requests

TOKEN = os.environ.get("MI_TOKEN_API")


def get_con_token(url: str, params: dict | None = None) -> dict:
    headers = {
        "Authorization": f"Bearer {TOKEN}",
    }
    resp = requests.get(url, params=params, headers=headers, timeout=10)
    if resp.status_code == 401:
        raise RuntimeError("Token inválido o expirado.")
    if not resp.ok:
        raise RuntimeError(f"Error API: {resp.status_code} - {resp.text[:200]}")
    return resp.json()
```

Idea clave: **nunca** dejes claves, tokens ni credenciales reales en repositorios públicos. Usa variables de entorno, archivos de configuración ignorados por el control de versiones o gestores de secretos.

---

## 26.7 Paginación: recorrer muchos resultados

Muchas APIs no devuelven “todo” de una vez, sino resultados **paginados**: por ejemplo, 100 registros por página, con mecanismos para pedir la siguiente.

Patrones comunes:

* Parámetros tipo `page` y `per_page`.
* Parámetro `offset` y `limit`.
* Uso de un token o cursor `next` devuelto por la respuesta.

### 26.7.1 Paginación por página/limit

Supongamos:

* Endpoint: `https://api.ejemplo.com/v1/transactions`.
* Parámetros: `page` (1, 2, 3) y `per_page`.
* El JSON incluye una lista `data` y un `total_pages`.

Ejemplo:

```python
import requests

def obtener_todas_las_transacciones(base_url: str, per_page: int = 100, max_paginas: int = 50):
    pagina = 1
    transacciones = []

    while pagina <= max_paginas:
        params = {
            "page": pagina,
            "per_page": per_page,
        }
        resp = requests.get(base_url, params=params, timeout=10)
        if not resp.ok:
            raise RuntimeError(f"Error en página {pagina}: {resp.status_code}")

        datos = resp.json()
        lote = datos.get("data", [])
        if not lote:
            break

        transacciones.extend(lote)

        total_pages = datos.get("total_pages")
        if total_pages is not None and pagina >= total_pages:
            break

        pagina += 1

    return transacciones


if __name__ == "__main__":
    URL = "https://api.ejemplo.com/v1/transactions"
    todas = obtener_todas_las_transacciones(URL)
    print(f"Total transacciones obtenidas: {len(todas)}")
```

Detalles importantes:

* `max_paginas` actúa como protección por si la API está mal configurada.
* Se detiene si la API indica `total_pages` y se alcanza.
* También se detiene si `data` viene vacío.

### 26.7.2 Paginación por cursor (next/prev)

Otro patrón: en lugar de páginas numéricas, la API devuelve un campo `next` con la URL o el cursor para la siguiente llamada.

Formato típico:

```json
{
  "data": [...],
  "next": "https://api.ejemplo.com/v1/resource?cursor=abc123"
}
```

Código:

```python
import requests

def iterar_con_cursor(url_inicial: str, max_iteraciones: int = 1000):
    url = url_inicial
    iteraciones = 0

    while url and iteraciones < max_iteraciones:
        resp = requests.get(url, timeout=10)
        if not resp.ok:
            raise RuntimeError(f"Error al consultar {url}: {resp.status_code}")

        datos = resp.json()
        for item in datos.get("data", []):
            yield item

        url = datos.get("next")
        iteraciones += 1
```

Uso:

```python
if __name__ == "__main__":
    URL_INICIAL = "https://api.ejemplo.com/v1/resource?cursor=initial"
    items = list(iterar_con_cursor(URL_INICIAL))
    print("Items obtenidos:", len(items))
```

Este enfoque con generador (`yield`) es muy útil para no cargar todo en memoria de golpe.

---

## 26.8 Patrones de diseño para scripts que consumen APIs

Algunas recomendaciones prácticas para que tus scripts sean robustos:

1. **Centraliza el acceso HTTP**
   Define funciones genéricas como `get_json`, `post_json`, etc., que se encarguen de:

   * Timeouts.
   * Manejo de errores de red.
   * Verificar códigos de estado.
   * Parsear JSON.

2. **Separa la lógica de dominio de la lógica de red**
   Ejemplo: una función `obtener_precio_bitcoin` que internamente llame a `get_json`, pero el resto del código no necesita saber detalles de URLs ni cabeceras.

3. **Respeta los límites de la API (rate limits)**
   Algunas APIs traen cabeceras indicando cuántas peticiones te quedan. Si el proveedor lo documenta, implementa pequeñas esperas (`time.sleep`) o estrategias de backoff cuando sea necesario.

4. **Registra lo que hace tu script**
   Usa `print` o el módulo `logging` para registrar:

   * URLs consultadas.
   * Errores de red.
   * Códigos de estado inesperados.

5. **Añade tests simples con respuestas simuladas**
   Puedes guardar en archivos JSON ejemplos de respuestas de la API y probar tus funciones de parseo sin necesidad de llamar a Internet cada vez.

---

## 26.9 Resumen del capítulo

En este capítulo:

* Repasaste los conceptos básicos de HTTP relevantes para consumir APIs: métodos, códigos de estado y cabeceras.
* Aprendiste a usar la librería `requests` para hacer peticiones `GET` y `POST`, incluyendo parámetros de consulta, timeouts y validación de la respuesta.
* Trabajaste con JSON como formato principal de intercambio de datos: parseo de respuestas, acceso a campos anidados, y guardado en archivos con el módulo `json`.
* Viste patrones de **autenticación** habituales: API keys en cabeceras y tokens Bearer en la cabecera `Authorization`, junto con la recomendación de mantener credenciales fuera del código fuente.
* Implementaste estrategias de **paginación**, tanto basadas en página/limit como basadas en cursores, con protecciones para evitar bucles infinitos y asegurando que las respuestas sean válidas antes de continuar.
* Incorporaste prácticas de robustez: centralizar la lógica HTTP, manejar excepciones específicas (`Timeout`, `ConnectionError`), usar timeouts y registrar lo que hace el script.
* Entendiste cómo construir scripts que consultan servicios externos (clima, criptomonedas, redes sociales, etc.) de manera estructurada, clara y mantenible.

---

# Capítulo 27

## Web scraping responsable

Muchas veces necesitas datos que todavía no están expuestos como API: precios de productos, noticias, rankings, resultados deportivos, información académica, etc. Cuando esa información aparece en páginas HTML, una opción técnica es el **web scraping**: escribir scripts que descargan páginas y extraen automáticamente los datos que te interesan.

Pero ojo: que sea técnicamente posible no significa que siempre sea correcto ni legal. Este capítulo se centra en:

* Cómo obtener HTML con `requests`.
* Cómo parsearlo y seleccionarlo con `BeautifulSoup`.
* Cómo guardar los datos en CSV para analizarlos luego.
* Normas éticas y legales para hacer scraping de manera responsable y respetuosa.

La idea no es convertirse en “aspiradora de la web”, sino en un profesional que sabe cuándo y cómo automatizar la extracción de información sin perjudicar a otros.

---

## 27.1 Qué es web scraping (y qué no es)

**Web scraping** es el proceso de:

1. Descargar una página web (o varias).
2. Analizar su HTML.
3. Extraer campos concretos (títulos, precios, enlaces, fechas, etc.).
4. Guardar esa información en un formato útil (CSV, JSON, base de datos).

No es:

* Una vía para saltarse términos legales o de uso.
* Una excusa para bombardear un sitio con miles de peticiones por segundo.
* Una forma de apropiarse de contenido ajeno para revenderlo como propio.

A nivel técnico, scraping y consumo de APIs comparten la misma base HTTP; la diferencia es que, en lugar de recibir JSON “limpio”, recibes HTML pensado para humanos y tú debes interpretarlo.

---

## 27.2 Herramientas: `requests` + `BeautifulSoup`

El combo clásico en Python para scraping es:

* `requests` → descargar páginas web.
* `BeautifulSoup` (del paquete `beautifulsoup4`) → parsear y navegar el HTML.

Instalación:

```bash
pip install requests beautifulsoup4
```

Importación básica:

```python
import requests
from bs4 import BeautifulSoup
```

---

## 27.3 Obtener una página con `requests`

El primer paso es descargar el HTML.

```python
import requests

def descargar_html(url: str) -> str:
    headers = {
        "User-Agent": "ElMundoSegunPython/1.0 (contacto@example.com)"
    }
    resp = requests.get(url, headers=headers, timeout=10)
    resp.raise_for_status()  # lanza excepción si el status no es 2xx
    return resp.text


if __name__ == "__main__":
    url = "https://example.org"
    html = descargar_html(url)
    print(html[:500])  # mostramos solo los primeros caracteres
```

Buenas prácticas aquí:

* Usar `timeout` para evitar bloqueos indefinidos.
* Poner un `User-Agent` identificable (no dejes el que viene por defecto).
* Usar `raise_for_status()` para detectar errores HTTP (404, 500, etc.).

---

## 27.4 Analizar HTML con `BeautifulSoup`

Una vez que tienes el HTML, lo conviertes en un árbol manipulable.

```python
from bs4 import BeautifulSoup

html = """<html><head><title>Ejemplo</title></head>
<body><h1>Hola</h1><p>Un párrafo.</p></body></html>"""

soup = BeautifulSoup(html, "html.parser")

titulo = soup.title.string
encabezado = soup.h1.text
parrafo = soup.p.text

print("Título:", titulo)
print("H1:", encabezado)
print("P:", parrafo)
```

Conceptos:

* `BeautifulSoup(html, "html.parser")` crea un objeto “sopa” a partir del HTML.
* Puedes acceder directamente a tags (`soup.title`, `soup.h1`), pero para cosas reales usarás métodos de búsqueda.

---

## 27.5 Seleccionar elementos con `find`, `find_all` y selectores CSS

### 27.5.1 Buscar por etiqueta, clase e id

Supongamos una página simplificada de noticias:

```html
<div class="noticia">
  <h2 class="titulo">Título 1</h2>
  <span class="fecha">2025-11-29</span>
</div>
<div class="noticia">
  <h2 class="titulo">Título 2</h2>
  <span class="fecha">2025-11-28</span>
</div>
```

Puedes seleccionar las noticias así:

```python
from bs4 import BeautifulSoup

html = """..."""  # el HTML anterior
soup = BeautifulSoup(html, "html.parser")

noticias = soup.find_all("div", class_="noticia")
for n in noticias:
    titulo = n.find("h2", class_="titulo").get_text(strip=True)
    fecha = n.find("span", class_="fecha").get_text(strip=True)
    print(titulo, "-", fecha)
```

Detalles:

* `find_all("div", class_="noticia")` devuelve una lista de tags que cumplen ese criterio.
* `get_text(strip=True)` devuelve el texto del tag sin espacios de más.

### 27.5.2 Selectores CSS con `select`

Si conoces CSS, puedes usar selectores mucho más expresivos:

```python
noticias = soup.select("div.noticia")
for n in noticias:
    titulo = n.select_one("h2.titulo").get_text(strip=True)
    fecha = n.select_one("span.fecha").get_text(strip=True)
    print(titulo, "-", fecha)
```

* `select("div.noticia")` → todos los `<div>` con clase `noticia`.
* `select_one("h2.titulo")` → el primer `<h2>` con clase `titulo` dentro de ese bloque.
* Puedes usar selectores más complejos: `ul#menu li a`, `table tr td:nth-child(2)`, etc.

---

## 27.6 Caso práctico: scraping sencillo de “noticias” a CSV

Vamos a construir un pequeño flujo completo:

1. Descargar HTML de una URL.
2. Extraer título, fecha y enlace de cada noticia.
3. Guardar los datos en un archivo CSV.

Supondremos una estructura típica:

```html
<div class="noticia">
  <h2 class="titulo">
    <a href="/noticias/123">Título 1</a>
  </h2>
  <span class="fecha">2025-11-29</span>
</div>
```

Código:

```python
import csv
from pathlib import Path

import requests
from bs4 import BeautifulSoup


def descargar_html(url: str) -> str:
    headers = {
        "User-Agent": "ElMundoSegunPython/1.0 (contacto@example.com)"
    }
    resp = requests.get(url, headers=headers, timeout=10)
    resp.raise_for_status()
    return resp.text


def extraer_noticias(html: str, base_url: str) -> list[dict]:
    soup = BeautifulSoup(html, "html.parser")
    resultado = []

    for bloque in soup.select("div.noticia"):
        titulo_tag = bloque.select_one("h2.titulo a")
        fecha_tag = bloque.select_one("span.fecha")

        if not titulo_tag or not fecha_tag:
            continue  # noticia incompleta

        titulo = titulo_tag.get_text(strip=True)
        fecha = fecha_tag.get_text(strip=True)
        href = titulo_tag.get("href", "")
        # Normalizar el enlace absoluto
        if href.startswith("http"):
            url = href
        else:
            url = base_url.rstrip("/") + "/" + href.lstrip("/")

        resultado.append(
            {
                "titulo": titulo,
                "fecha": fecha,
                "url": url,
            }
        )

    return resultado


def guardar_csv(noticias: list[dict], ruta_csv: str) -> None:
    ruta = Path(ruta_csv)
    campos = ["titulo", "fecha", "url"]

    with ruta.open("w", encoding="utf-8", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=campos)
        writer.writeheader()
        for n in noticias:
            writer.writerow(n)


if __name__ == "__main__":
    BASE_URL = "https://example.org"
    LISTADO_URL = BASE_URL + "/noticias"

    html = descargar_html(LISTADO_URL)
    noticias = extraer_noticias(html, BASE_URL)
    guardar_csv(noticias, "noticias.csv")

    print(f"Noticias guardadas: {len(noticias)}")
```

Con este script:

* `descargar_html` se encarga de la parte HTTP.
* `extraer_noticias` se concentra en el HTML.
* `guardar_csv` se ocupa de la salida a archivo.

Separar responsabilidades te permite adaptar el código con facilidad si cambia el HTML, la URL o el formato de salida.

---

## 27.7 Scraping de múltiples páginas (paginación simple)

Muchos listados tienen paginación: `/noticias?page=1`, `/noticias?page=2`, etc. El patrón general es:

1. Empezar en la página 1.
2. Extraer elementos.
3. Averiguar si hay “siguiente página”.
4. Repetir hasta que no haya más.

Ejemplo sencillo (paginación numérica conocida):

```python
def scrapear_varias_paginas(base_url: str, paginas: int = 5) -> list[dict]:
    todas = []
    for page in range(1, paginas + 1):
        url = f"{base_url}?page={page}"
        print(f"Descargando: {url}")
        html = descargar_html(url)
        noticias = extraer_noticias(html, base_url)
        if not noticias:
            break  # no hay más resultados
        todas.extend(noticias)
    return todas


if __name__ == "__main__":
    BASE_URL = "https://example.org/noticias"
    noticias = scrapear_varias_paginas(BASE_URL, paginas=10)
    guardar_csv(noticias, "noticias_paginadas.csv")
    print("Total noticias:", len(noticias))
```

En casos más complejos:

* La “siguiente página” puede ser un enlace `<a rel="next" href="...">`.
* Debes leer el `href` de ese enlace hasta que ya no exista.

La lógica es similar a la paginación de APIs, pero aplicada a HTML.

---

## 27.8 Normas éticas y legales del scraping

Hasta aquí lo técnico. Ahora, lo importante: **responsabilidad**.

### 27.8.1 Respeta `robots.txt` y los términos de uso

La mayoría de sitios expone un archivo `robots.txt` en la raíz, por ejemplo:

```text
https://example.org/robots.txt
```

Este archivo indica qué rutas se recomienda que los robots (incluyendo scrapers) no visiten. No es una ley, pero es una convención fuerte. Siempre deberías:

* Consultar `robots.txt` antes de planear scraping intensivo.
* Leer las condiciones de uso del sitio.
* Evitar secciones explícitamente prohibidas.

Si los términos dicen que no se permite scraping, o limitan su uso, respétalo.

### 27.8.2 No satures el servidor

Aunque sea técnicamente posible hacer miles de peticiones por minuto, eso puede:

* Degradar el servicio para otros usuarios.
* Activar mecanismos de defensa (bloqueos, captchas, listas negras).
* Interpretarse como un ataque.

Buenas prácticas:

* Introduce pausas aleatorias entre peticiones (`time.sleep`).
* Limita el número total de peticiones por minuto/hora.
* Si necesitas grandes volúmenes de datos, intenta contactar al proveedor y pedir acceso a una API o un dump oficial.

### 27.8.3 Respeta la privacidad y los datos personales

No hagas scraping de:

* Datos sensibles de personas sin su consentimiento explícito.
* Información claramente privada o protegida por contraseña.
* Plataformas donde el contenido está pensado para círculos cerrados, aunque sea técnicamente visible.

Incluso si los datos son visibles, su recolección sistemática puede violar leyes de protección de datos.

### 27.8.4 No copies contenido para revenderlo como propio

Scraping no te da derechos de autor sobre el contenido. Evita:

* Clonar sitios completos para redistribuirlos.
* Re-publicar contenido ajeno como si fuera tuyo.
* Construir servicios que compitan deslealmente con el propietario original usando su contenido sin acuerdo.

### 27.8.5 Prefiere APIs oficiales

Si el sitio ofrece una API oficial:

* Úsala antes que hacer scraping.
* Es más estable, más eficiente y legalmente más claro.
* Suele venir con documentación, límites de uso y mecanismos de autenticación.

El scraping debería ser la última opción cuando no hay alternativas formales, y siempre con moderación.

---

## 27.9 Buenas prácticas técnicas en proyectos de scraping

Además de lo ético/legal, algunas reglas de diseño:

1. **Desacopla descarga y parseo**
   Facilita pruebas: puedes guardar HTML de ejemplo y probar el parser sin llamar a la web.

2. **Haz que el scraper falle de forma limpia**
   Maneja `requests.exceptions`, errores de parsing y páginas vacías sin que el script se caiga de forma abrupta.

3. **Registra lo que hace**
   Usa `print` o `logging` para llevar un registro de:

   * URLs visitadas.
   * Número de elementos extraídos.
   * Errores encontrados.

4. **Escribe tests pequeños para tus funciones de extracción**
   Ojear un HTML guardado localmente y verificar que cambian correctamente los selectores cuando la página se modifica.

5. **Evita hardcodear credenciales o datos sensibles**
   Aunque aquí no hablamos de sitios que requieran login, si alguna vez lo necesitas, usa variables de entorno y mecanismos seguros.

---

## 27.10 Resumen del capítulo

En este capítulo:

* Entendiste qué es el web scraping: descargar HTML, analizarlo y extraer datos específicos, pero también sus límites éticos y legales.
* Aprendiste a usar `requests` para obtener páginas web con control de `User-Agent`, `timeout` y manejo de errores HTTP.
* Usaste `BeautifulSoup` para convertir el HTML en un árbol navegable, seleccionar elementos con `find`, `find_all` y selectores CSS (`select`, `select_one`).
* Construiste un flujo completo de scraping: descargar una página de noticias, extraer título, fecha y URL de cada noticia y guardar todo en un archivo CSV con el módulo `csv`.
* Extendiste el ejemplo a múltiples páginas con paginación simple, mostrando cómo recorrer listados sin cargar todo en un único paso.
* Revisaste normas éticas y legales: respeto a `robots.txt`, términos de uso, privacidad, límites de carga al servidor y preferencia por APIs oficiales cuando existan.
* Incorporaste buenas prácticas de ingeniería para proyectos de scraping: separar descarga y parseo, registrar acciones, controlar errores y testear la lógica de extracción con HTML de ejemplo.

---

# Capítulo 28

## Bases de datos I: SQLite desde cero

A medida que tus scripts crecen, guardar datos en archivos de texto o CSV empieza a quedarse corto: buscas, filtrados, ordenamiento, relaciones entre datos… todo se vuelve más complicado y lento. Ahí entran las **bases de datos relacionales**, que ofrecen una forma estructurada y eficiente de almacenar y consultar información.

En este capítulo veremos:

* Conceptos básicos: tablas, filas, columnas y tipos.
* Qué es SQLite y por qué es ideal para empezar.
* Cómo crear una base local con el módulo `sqlite3`.
* Consultas básicas: crear tablas, insertar, seleccionar, actualizar y borrar.
* Buenas prácticas para usar SQLite desde scripts Python sencillos.

El objetivo es que termines el capítulo con la capacidad de construir un pequeño “mini-CRM” o sistema de registros persistente sin salir de tu proyecto.

---

## 28.1 Conceptos básicos: tablas, filas y columnas

Una base de datos relacional organiza los datos en **tablas**. Cada tabla:

* Representa un tipo de entidad (por ejemplo, `usuarios`, `productos`, `pedidos`).
* Tiene **columnas** (campos): nombre, tipo de dato, restricciones.
* Contiene **filas** (registros): cada fila es una instancia concreta de la entidad.

Ejemplo mental de tabla `usuarios`:

| id | nombre | email                                         | activo |
| -- | ------ | --------------------------------------------- | ------ |
| 1  | Ana    | [ana@example.com](mailto:ana@example.com)     | 1      |
| 2  | Bruno  | [bruno@example.com](mailto:bruno@example.com) | 0      |

Ideas clave:

* `id` suele ser una clave primaria (PRIMARY KEY), un identificador único.
* `nombre` y `email` son columnas de texto.
* `activo` puede representarse como entero 0/1 (falso/verdadero).

SQLite es un motor de base de datos que guarda todo en **un solo archivo** (por ejemplo, `datos.db`). No necesitas instalar un servidor; basta con la biblioteca `sqlite3` que viene en la biblioteca estándar de Python.

---

## 28.2 Primer contacto con SQLite desde Python

El módulo `sqlite3` está incluido en Python, así que puedes empezar sin instalaciones adicionales.

Estructura básica:

```python
import sqlite3

# 1. Conectarse (crea el archivo si no existe)
conn = sqlite3.connect("ejemplo.db")

# 2. Crear un cursor para ejecutar consultas
cur = conn.cursor()

# 3. Ejecutar sentencias SQL
cur.execute("CREATE TABLE IF NOT EXISTS usuarios (id INTEGER PRIMARY KEY, nombre TEXT)")

# 4. Confirmar cambios (commit)
conn.commit()

# 5. Cerrar la conexión
conn.close()
```

Pasos:

1. `connect("archivo.db")` abre (o crea) la base de datos.
2. `cursor()` devuelve un objeto que sabe ejecutar sentencias SQL.
3. `execute(...)` envía el comando SQL al motor.
4. `commit()` guarda cambios (creación de tablas, inserciones, actualizaciones, borrados).
5. `close()` libera recursos.

---

## 28.3 Creación de tablas: `CREATE TABLE`

Vamos a crear una pequeña base de datos de contactos con las columnas:

* `id INTEGER PRIMARY KEY AUTOINCREMENT`
* `nombre TEXT NOT NULL`
* `email TEXT NOT NULL UNIQUE`
* `activo INTEGER NOT NULL DEFAULT 1`

Código:

```python
import sqlite3

def crear_tabla():
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute("""
        CREATE TABLE IF NOT EXISTS contactos (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nombre TEXT NOT NULL,
            email TEXT NOT NULL UNIQUE,
            activo INTEGER NOT NULL DEFAULT 1
        )
    """)

    conn.commit()
    conn.close()


if __name__ == "__main__":
    crear_tabla()
    print("Tabla 'contactos' creada (si no existía).")
```

Comentarios:

* `IF NOT EXISTS` evita error si ejecutas el script varias veces.
* `AUTOINCREMENT` hace que `id` se asigne solo, incrementalmente.
* `UNIQUE` en `email` impide que dos filas tengan el mismo correo.
* `DEFAULT 1` significa que, si no indicas `activo`, se guardará 1.

---

## 28.4 Insertar registros: `INSERT`

Nunca construyas SQL concatenando strings con datos del usuario; usa **parámetros** para evitar errores y posibles inyecciones SQL.

### 28.4.1 Insert simple con parámetros

```python
import sqlite3

def agregar_contacto(nombre: str, email: str, activo: int = 1):
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute(
        "INSERT INTO contactos (nombre, email, activo) VALUES (?, ?, ?)",
        (nombre, email, activo)
    )

    conn.commit()
    conn.close()


if __name__ == "__main__":
    agregar_contacto("Ana", "ana@example.com")
    agregar_contacto("Bruno", "bruno@example.com", activo=0)
    print("Contactos insertados.")
```

Detalles:

* Los signos de interrogación `?` son marcadores de posición.
* Los valores reales se pasan como tupla en el segundo argumento de `execute`.
* SQLite convierte tipos básicos de Python (str, int, float) a los tipos de la base.

### 28.4.2 Obtener el ID generado

Si quieres saber el ID de la fila recién insertada:

```python
cur.execute(
    "INSERT INTO contactos (nombre, email, activo) VALUES (?, ?, ?)",
    (nombre, email, activo)
)
nuevo_id = cur.lastrowid
print("Nuevo contacto con id:", nuevo_id)
```

Esto es útil cuando, por ejemplo, insertas un usuario y luego quieres crear registros relacionados en otras tablas.

---

## 28.5 Consultar registros: `SELECT`

Para leer datos se usa `SELECT`. Puedes recuperar:

* Una fila (`fetchone`)
* Varias filas (`fetchmany`)
* Todas las filas (`fetchall`)

### 28.5.1 Leer todos los contactos

```python
import sqlite3

def listar_contactos():
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute("SELECT id, nombre, email, activo FROM contactos")
    filas = cur.fetchall()

    conn.close()
    return filas


if __name__ == "__main__":
    contactos = listar_contactos()
    for fila in contactos:
        id_, nombre, email, activo = fila
        estado = "activo" if activo else "inactivo"
        print(f"[{id_}] {nombre} <{email}> ({estado})")
```

`fetchall()` devuelve una lista de tuplas. Cada tupla representa una fila.

### 28.5.2 Filtros con `WHERE`

Por ejemplo, listar solo contactos activos:

```python
def listar_activos():
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute(
        "SELECT id, nombre, email FROM contactos WHERE activo = ?",
        (1,)
    )
    filas = cur.fetchall()
    conn.close()
    return filas
```

Si quieres recuperar un único contacto por email:

```python
def buscar_por_email(email: str):
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute(
        "SELECT id, nombre, email, activo FROM contactos WHERE email = ?",
        (email,)
    )
    fila = cur.fetchone()
    conn.close()
    return fila  # puede ser None si no existe
```

Uso:

```python
resultado = buscar_por_email("ana@example.com")
if resultado is None:
    print("No encontrado")
else:
    id_, nombre, email, activo = resultado
    print("Encontrado:", nombre, email)
```

---

## 28.6 Actualizar registros: `UPDATE`

Para modificar datos existentes:

```python
def actualizar_email(id_contacto: int, nuevo_email: str):
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute(
        "UPDATE contactos SET email = ? WHERE id = ?",
        (nuevo_email, id_contacto)
    )

    conn.commit()
    filas_afectadas = cur.rowcount
    conn.close()
    return filas_afectadas
```

Uso:

```python
modificados = actualizar_email(1, "ana.nuevo@example.com")
if modificados:
    print("Email actualizado.")
else:
    print("No se encontró contacto con ese id.")
```

`rowcount` te indica cuántas filas fueron modificadas.

---

## 28.7 Borrar registros: `DELETE`

Para eliminar datos:

```python
def borrar_contacto(id_contacto: int):
    conn = sqlite3.connect("contactos.db")
    cur = conn.cursor()

    cur.execute(
        "DELETE FROM contactos WHERE id = ?",
        (id_contacto,)
    )

    conn.commit()
    filas_afectadas = cur.rowcount
    conn.close()
    return filas_afectadas
```

Es importante ser cuidadoso con `DELETE`; una condición mal escrita puede vaciar la tabla entera. En desarrollo, prueba primero con un `SELECT` que use la misma cláusula `WHERE` para comprobar qué filas afectaría.

---

## 28.8 Uso de context managers (`with`) y manejo de errores

Para simplificar y garantizar que las conexiones se cierran, puedes usar `with`:

```python
import sqlite3

def agregar_contacto(nombre: str, email: str, activo: int = 1):
    try:
        with sqlite3.connect("contactos.db") as conn:
            cur = conn.cursor()
            cur.execute(
                "INSERT INTO contactos (nombre, email, activo) VALUES (?, ?, ?)",
                (nombre, email, activo)
            )
            # con 'with', commit se hace automáticamente al salir del bloque,
            # a menos que ocurra una excepción
            nuevo_id = cur.lastrowid
            return nuevo_id
    except sqlite3.IntegrityError as e:
        print("Error de integridad (¿email duplicado?):", e)
        return None
```

Ventajas de `with`:

* Se encarga de llamar a `commit` si no hubo errores.
* Llama a `rollback` si ocurre una excepción.
* Cierra la conexión automáticamente al salir del bloque.

Capturar `sqlite3.IntegrityError` te permite manejar violaciones de `UNIQUE`, `NOT NULL` o claves foráneas (cuando las uses).

---

## 28.9 Mejorando la lectura: `row_factory` y diccionarios

Por defecto, `fetchall` devuelve tuplas. A veces es más cómodo trabajar con diccionarios:

```python
import sqlite3

def obtener_contactos_como_dict():
    conn = sqlite3.connect("contactos.db")
    conn.row_factory = sqlite3.Row  # cambia la forma de entregar las filas
    cur = conn.cursor()

    cur.execute("SELECT id, nombre, email, activo FROM contactos")
    filas = cur.fetchall()
    conn.close()

    resultado = []
    for fila in filas:
        # fila["nombre"] accede por nombre de columna
        resultado.append(
            {
                "id": fila["id"],
                "nombre": fila["nombre"],
                "email": fila["email"],
                "activo": bool(fila["activo"]),
            }
        )
    return resultado
```

Ahora obtienes una lista de diccionarios, más legible para ciertos usos.

---

## 28.10 Ejemplo completo: pequeño gestor de contactos

Para unir todo, una versión muy simplificada de un script de línea de comandos:

```python
import sqlite3

DB_FILE = "contactos.db"


def init_db():
    with sqlite3.connect(DB_FILE) as conn:
        cur = conn.cursor()
        cur.execute("""
            CREATE TABLE IF NOT EXISTS contactos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                nombre TEXT NOT NULL,
                email TEXT NOT NULL UNIQUE,
                activo INTEGER NOT NULL DEFAULT 1
            )
        """)


def agregar(nombre: str, email: str):
    try:
        with sqlite3.connect(DB_FILE) as conn:
            cur = conn.cursor()
            cur.execute(
                "INSERT INTO contactos (nombre, email) VALUES (?, ?)",
                (nombre, email)
            )
            print("Contacto agregado con id:", cur.lastrowid)
    except sqlite3.IntegrityError:
        print("Error: ya existe un contacto con ese email.")


def listar():
    with sqlite3.connect(DB_FILE) as conn:
        cur = conn.cursor()
        cur.execute("SELECT id, nombre, email, activo FROM contactos")
        for id_, nombre, email, activo in cur.fetchall():
            estado = "activo" if activo else "inactivo"
            print(f"[{id_}] {nombre} <{email}> ({estado})")


def desactivar(id_contacto: int):
    with sqlite3.connect(DB_FILE) as conn:
        cur = conn.cursor()
        cur.execute(
            "UPDATE contactos SET activo = 0 WHERE id = ?",
            (id_contacto,)
        )
        if cur.rowcount:
            print("Contacto desactivado.")
        else:
            print("No se encontró contacto con ese id.")


if __name__ == "__main__":
    init_db()
    # Ejemplos de uso directo:
    agregar("Ana", "ana@example.com")
    agregar("Bruno", "bruno@example.com")
    listar()
    desactivar(1)
    listar()
```

Este script:

* Crea la tabla al inicio si no existe.
* Permite agregar contactos, listarlos y desactivar uno.
* Usa buenas prácticas: parámetros, `with`, manejo básico de errores.

A partir de aquí podrías:

* Añadir un menú interactivo con `input`.
* Persistir información de tus scripts (tareas, configuraciones, logs) en tablas.
* Conectar esta base de datos con una interfaz web o gráfica en capítulos posteriores.

---

## 28.11 Resumen del capítulo

En este capítulo:

* Entendiste los conceptos básicos de bases de datos relacionales: tablas, filas, columnas, claves primarias y restricciones.
* Conociste SQLite como solución ligera y embebida, ideal para proyectos pequeños y medianos que no requieren un servidor de base de datos independiente.
* Aprendiste a conectarte a una base SQLite desde Python con `sqlite3`, crear tablas con `CREATE TABLE` y definir columnas con tipos y restricciones (`NOT NULL`, `UNIQUE`, `DEFAULT`).
* Practicaste operaciones CRUD básicas:

  * Insertar registros con `INSERT` usando parámetros.
  * Consultar datos con `SELECT`, `WHERE` y `fetchone`/`fetchall`.
  * Actualizar filas con `UPDATE` y comprobar cuántas se modificaron.
  * Borrar registros con `DELETE` de forma controlada.
* Viste cómo usar context managers (`with`) para gestionar conexiones y commits/rollbacks automáticamente, y cómo capturar errores como `sqlite3.IntegrityError`.
* Descubriste `row_factory = sqlite3.Row` para trabajar con filas como diccionarios, lo que mejora la legibilidad en ciertos casos.
* Integraste todo en un ejemplo de gestor de contactos sencillo, que puede servir como base para aplicaciones más avanzadas.

---

# Capítulo 29

## Bases de datos II: ORM y modelos de datos

En el capítulo anterior trabajaste directamente con SQL usando `sqlite3`. Eso está muy bien para scripts pequeños y para entender qué ocurre “debajo del capó”. Sin embargo, cuando las aplicaciones crecen, escribir SQL a mano para todo se vuelve repetitivo, frágil y difícil de mantener.

Aquí entra en juego el concepto de **ORM (Object-Relational Mapper)**: una capa que traduce entre:

* Objetos de tu código (clases, instancias)
* Tablas, filas y columnas de la base de datos relacional

En este capítulo verás:

* Qué es un ORM y qué problemas intenta resolver.
* Ventajas y límites frente a escribir SQL a mano.
* Una introducción práctica a SQLAlchemy (modo ORM).
* Definición de modelos, relaciones uno-a-muchos.
* Idea general de migraciones con herramientas como Alembic.

No se trata de abandonar por completo el SQL, sino de trabajar a un nivel de abstracción más alto para la mayor parte de los casos.

---

## 29.1 Qué es un ORM y por qué usarlo

Un ORM (Object-Relational Mapper):

* Te permite definir las tablas como **clases Python**.
* Cada fila de la tabla se representa como **instancia** de esa clase.
* Las columnas son **atributos** de la clase.
* Las relaciones entre tablas se expresan como atributos que apuntan a otras clases o listas de objetos.

En vez de escribir:

```sql
SELECT id, nombre, email FROM usuarios WHERE id = 1;
```

Escribes algo como:

```python
usuario = session.get(Usuario, 1)
print(usuario.nombre, usuario.email)
```

Ventajas principales:

1. Evitas gran parte del SQL repetitivo.
2. Reutilizas lógica de negocio en métodos de las clases.
3. Tienes validaciones y relaciones declaradas en un solo lugar (el modelo).
4. Cambiar de base de datos (SQLite, PostgreSQL, MySQL…) es más sencillo.
5. Puedes aprovechar herramientas de migración integradas con el ORM.

Desventajas o límites:

* Aprendes otra capa de abstracción.
* Para consultas muy complejas, a veces el SQL explícito sigue siendo más claro.
* No es magia: entender fundamentos de SQL sigue siendo importante.

En este capítulo usaremos **SQLAlchemy ORM**, uno de los más populares y potentes en el ecosistema Python.

---

## 29.2 Instalación básica de SQLAlchemy

Instala SQLAlchemy con `pip`:

```bash
pip install sqlalchemy
```

Si trabajas con SQLite (como en el capítulo anterior), no necesitas nada más. Para otros motores (PostgreSQL, MySQL, etc.) necesitarás además el driver correspondiente, pero aquí nos quedaremos con SQLite.

---

## 29.3 Crear un motor y una sesión

SQLAlchemy separa tres ideas:

* **Engine**: conexión a la base de datos (URL de conexión).
* **MetaData**: descripción de tablas y esquemas.
* **Session**: unidad de trabajo que gestiona objetos y operaciones de lectura/escritura.

Ejemplo de configuración mínima:

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# Base de datos SQLite en archivo local
DATABASE_URL = "sqlite:///mibasedatos.db"

engine = create_engine(
    DATABASE_URL,
    echo=False,  # pon True para ver el SQL generado
    future=True
)

SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False, future=True)
```

Cuando quieras hablar con la base:

```python
def get_session():
    return SessionLocal()
```

Usaremos `get_session()` en los ejemplos para crear sesiones de manera controlada.

---

## 29.4 Definición de modelos con la API declarativa

La forma más cómoda de definir modelos en SQLAlchemy es usar la **API declarativa**:

1. Definir una clase base de la que heredarán tus modelos.
2. Definir cada tabla como una clase que hereda de esa base.
3. Indicar el nombre de la tabla y las columnas con tipos.

```python
from sqlalchemy import Column, Integer, String, Boolean
from sqlalchemy.orm import declarative_base

Base = declarative_base()

class Usuario(Base):
    __tablename__ = "usuarios"

    id = Column(Integer, primary_key=True, index=True)
    nombre = Column(String, nullable=False)
    email = Column(String, nullable=False, unique=True)
    activo = Column(Boolean, default=True)

    def __repr__(self):
        return f"Usuario(id={self.id}, nombre={self.nombre!r}, email={self.email!r})"
```

Explicación:

* `Base = declarative_base()` crea una clase base común para todos tus modelos.
* `__tablename__` indica el nombre de la tabla.
* Cada atributo `Column(...)` define una columna.
* `primary_key=True` marca la clave primaria.
* `unique=True` crea un índice único para el email.
* `index=True` crea un índice (no exclusivo) útil para búsquedas rápidas.

Para crear las tablas en la base de datos a partir de estos modelos:

```python
def crear_tablas():
    Base.metadata.create_all(bind=engine)
```

Esto genera las tablas según los modelos declarados, similar a escribir `CREATE TABLE` a mano.

---

## 29.5 Operaciones básicas con el ORM: CRUD

Veamos cómo hacer lo esencial: crear, leer, actualizar y borrar usando SQLAlchemy ORM.

### 29.5.1 Crear (insertar)

```python
def crear_usuario(nombre: str, email: str, activo: bool = True) -> Usuario:
    with get_session() as session:
        usuario = Usuario(nombre=nombre, email=email, activo=activo)
        session.add(usuario)
        session.commit()
        session.refresh(usuario)  # recarga desde la BD (id generado, etc.)
        return usuario
```

Comentarios:

* Creamos una instancia de `Usuario` como cualquier objeto Python.
* `session.add(usuario)` marca el objeto para inserción.
* `session.commit()` ejecuta el `INSERT`.
* `session.refresh(usuario)` actualiza el objeto con datos definitivos de la base (id autogenerado, etc.).
* Usamos `with` para asegurar que la sesión se cierra correctamente.

### 29.5.2 Leer (select)

Obtener un usuario por id:

```python
def obtener_usuario(id_usuario: int) -> Usuario | None:
    with get_session() as session:
        usuario = session.get(Usuario, id_usuario)
        return usuario
```

Obtener todos los activos:

```python
from sqlalchemy import select

def listar_usuarios_activos() -> list[Usuario]:
    with get_session() as session:
        stmt = select(Usuario).where(Usuario.activo == True)
        resultados = session.execute(stmt).scalars().all()
        return resultados
```

Notas:

* `select(Usuario)` construye una consulta.
* `where(...)` añade la condición.
* `session.execute(stmt)` devuelve un objeto result set.
* `.scalars().all()` obtendrá directamente las instancias de `Usuario` (no tuplas).

### 29.5.3 Actualizar

```python
def desactivar_usuario(id_usuario: int) -> bool:
    with get_session() as session:
        usuario = session.get(Usuario, id_usuario)
        if not usuario:
            return False
        usuario.activo = False
        session.commit()
        return True
```

No escribes `UPDATE` manualmente; basta con modificar el atributo y hacer `commit`. SQLAlchemy detecta los cambios y genera el `UPDATE` apropiado.

### 29.5.4 Borrar

```python
def borrar_usuario(id_usuario: int) -> bool:
    with get_session() as session:
        usuario = session.get(Usuario, id_usuario)
        if not usuario:
            return False
        session.delete(usuario)
        session.commit()
        return True
```

`session.delete(obj)` marca el objeto para eliminación; el `commit` provoca el `DELETE` en la tabla.

---

## 29.6 Relaciones entre modelos: uno-a-muchos

La potencia real de un ORM se ve cuando defines relaciones. Imagina que quieres modelar:

* Un `Usuario`
* Sus `Post` (publicaciones, artículos, entradas de blog)

Relación: un usuario puede tener muchos posts (uno-a-muchos).

### 29.6.1 Definir los modelos relacionados

```python
from sqlalchemy import Column, Integer, String, Boolean, ForeignKey, Text
from sqlalchemy.orm import declarative_base, relationship

Base = declarative_base()

class Usuario(Base):
    __tablename__ = "usuarios"

    id = Column(Integer, primary_key=True)
    nombre = Column(String, nullable=False)
    email = Column(String, nullable=False, unique=True)
    activo = Column(Boolean, default=True)

    posts = relationship("Post", back_populates="autor")

class Post(Base):
    __tablename__ = "posts"

    id = Column(Integer, primary_key=True)
    titulo = Column(String, nullable=False)
    contenido = Column(Text, nullable=False)
    usuario_id = Column(Integer, ForeignKey("usuarios.id"), nullable=False)

    autor = relationship("Usuario", back_populates="posts")
```

Puntos clave:

* `usuario_id` es una clave foránea (`ForeignKey("usuarios.id")`).
* En `Usuario` definimos `posts = relationship("Post", ...)`, que será una lista de posts.
* En `Post` definimos `autor = relationship("Usuario", ...)`, que apunta al usuario.
* `back_populates` indica la otra cara de la relación, para mantener sincronía.

Crear las tablas:

```python
Base.metadata.create_all(bind=engine)
```

### 29.6.2 Crear un post asociado a un usuario

```python
def crear_post(id_usuario: int, titulo: str, contenido: str) -> Post | None:
    with get_session() as session:
        usuario = session.get(Usuario, id_usuario)
        if not usuario:
            return None

        post = Post(titulo=titulo, contenido=contenido, autor=usuario)
        session.add(post)
        session.commit()
        session.refresh(post)
        return post
```

Observa que no necesitamos asignar `usuario_id` directamente; basta con `autor=usuario` y SQLAlchemy rellena la clave foránea.

### 29.6.3 Navegar la relación

Obtener todos los posts de un usuario:

```python
def posts_de_usuario(id_usuario: int) -> list[Post]:
    with get_session() as session:
        usuario = session.get(Usuario, id_usuario)
        if not usuario:
            return []
        # posts es una lista de objetos Post
        return list(usuario.posts)
```

Obtener el autor de un post:

```python
def autor_de_post(id_post: int) -> Usuario | None:
    with get_session() as session:
        post = session.get(Post, id_post)
        if not post:
            return None
        return post.autor
```

La relación permite navegar en ambas direcciones sin escribir `JOIN` a mano.

---

## 29.7 Migraciones de esquema: idea general con Alembic

Cuando tu aplicación crece, el esquema de la base de datos va cambiando:

* Nuevas columnas.
* Nuevas tablas.
* Modificación de tipos o restricciones.

Hacer estos cambios a mano con `ALTER TABLE` y recordarlos para cada entorno puede ser un caos. Para eso existen las **migraciones**: scripts versionados que describen cambios incrementales en el esquema.

En el ecosistema SQLAlchemy, la herramienta más usada es **Alembic**.

Instalación básica:

```bash
pip install alembic
```

Flujo general (alto nivel; no entraremos en todos los detalles):

1. Inicializar Alembic en el proyecto (crea una carpeta `alembic/` y archivos de configuración).
2. Configurar la URL de la base de datos y la referencia a `Base.metadata`.
3. Generar migraciones cuando cambias tus modelos (puede ser autogenerado en muchos casos).
4. Aplicar migraciones (`upgrade`) o revertirlas (`downgrade`) según necesites.

Ejemplo de comando (esquema general):

```bash
alembic init migrations
alembic revision --autogenerate -m "crear tablas iniciales"
alembic upgrade head
```

La idea clave:

* Tus modelos en Python son la “fuente de verdad” del esquema.
* Alembic detecta diferencias entre `Base.metadata` y la base real y genera scripts de migración.
* Al desplegar tu aplicación en otro entorno, aplicas esas migraciones para reproducir el mismo esquema.

Aunque en este libro no desarrollaremos un flujo completo de migraciones, es importante que conozcas el concepto, porque es estándar en proyectos de tamaño medio o grande.

---

## 29.8 Cuándo usar ORM y cuándo SQL directo

Pautas generales:

Usa un ORM cuando:

* La aplicación tiene múltiples tablas y relaciones complejas.
* Necesitas mapear datos a objetos con lógica de negocio propia.
* Quieres independencia relativa del motor de base de datos.
* Te interesa usar migraciones, validaciones y un modelo centralizado.

Usa SQL directo (o combinado con ORM) cuando:

* Necesitas consultas muy específicas o altamente optimizadas.
* Debes aprovechar funciones específicas del motor que el ORM no cubre bien.
* Estás haciendo scripts muy pequeños donde un par de `SELECT` y `INSERT` basta.

Lo habitual en proyectos profesionales es combinar ambos enfoques: el ORM para el 90 % de los casos y SQL explícito para consultas especiales.

---

## 29.9 Resumen del capítulo

En este capítulo:

* Comprendiste qué es un **ORM** y cómo ayuda a mapear tablas y filas de la base de datos a clases e instancias de Python, reduciendo la cantidad de SQL repetitivo y disperso en el código.
* Viste las ventajas (abstracción, coherencia del modelo, migraciones más sencillas) y también sus límites (curva de aprendizaje, necesidad de seguir entendiendo SQL).
* Te familiarizaste con la configuración básica de **SQLAlchemy ORM**: creación del `engine`, factoría de sesiones (`sessionmaker`) y clase base declarativa (`declarative_base`).
* Definiste modelos de datos como clases, indicando `__tablename__`, columnas, tipos y restricciones, y creaste las tablas con `Base.metadata.create_all`.
* Practicaste operaciones CRUD con el ORM: crear objetos, guardarlos con `session.add` y `commit`, consultarlos con `session.get` y `select`, modificar atributos y borrarlos con `session.delete`.
* Aprendiste a modelar una relación uno-a-muchos entre `Usuario` y `Post`, usando claves foráneas y `relationship` con `back_populates`, y a navegar en ambos sentidos sin escribir `JOIN` manualmente.
* Conociste el concepto de **migraciones de esquema** y la herramienta Alembic como complemento natural de SQLAlchemy para gestionar la evolución de la base de datos de forma incremental y versionada.
* Reflexionaste sobre cuándo usar un ORM y cuándo SQL directo, destacando que lo habitual es combinar ambos enfoques según la complejidad y las necesidades concretas.

---

# Capítulo 30

## Testing: que tu código demuestre que funciona

Escribir código que “parece funcionar” no es lo mismo que tener código que **demuestra** que funciona. Cuando los proyectos crecen, hacer pruebas “a mano” (ejecutar el script, mirar la pantalla, probar un par de casos) deja de ser suficiente: es lento, repetitivo y se rompe en cuanto tocas algo.

En este capítulo verás:

* Por qué vale la pena testear, incluso en proyectos pequeños.
* Tipos de pruebas más comunes (unitarias, integración, etc.).
* Cómo usar `unittest` (incluido en la biblioteca estándar) y `pytest` (framework externo muy popular).
* Aserciones y organización de archivos de test.
* Un ejemplo de pequeña suite que te permite modificar el código sin miedo.

La idea es que, al terminar, puedas acompañar el código de este libro (y tus propios proyectos) con pruebas automatizadas que se ejecutan en segundos.

---

## 30.1 Por qué testear: motivos reales, no ideales

Razones prácticas para escribir tests:

1. **Evitar regresiones**
   Hoy arreglas un bug; mañana modificas otra parte del código y sin querer lo reintroduces. Un buen test te avisa que algo se rompió.

2. **Refactorizar con confianza**
   Reorganizar código, renombrar funciones, extraer clases… todo eso es mucho más fácil si tienes una suite de tests que te diga si el comportamiento observable sigue siendo el mismo.

3. **Documentación ejecutable**
   Los tests muestran cómo se espera que se use el código. A veces son más claros que un README: ver un test te dice qué entradas y salidas son razonables.

4. **Diseño mejorado**
   Funciones y clases fáciles de testear tienden a estar mejor diseñadas: menos acoplamiento, menos efectos secundarios ocultos, interfaces más limpias.

No necesitas cubrir el 100 % del código desde el primer día, pero sí es fundamental empezar a escribir pruebas al menos para las partes más críticas.

---

## 30.2 Tipos de pruebas

Un mini mapa de las pruebas más comunes:

* **Pruebas unitarias**
  Verifican pequeñas unidades de código aisladas: una función, un método, una clase. Deben ser rápidas y sin dependencias externas complejas.

* **Pruebas de integración**
  Comprueban que varios componentes funcionen bien juntos: por ejemplo, tu lógica de negocio + base de datos + llamadas a APIs. Son más lentas y frágiles, pero necesarias.

* **Pruebas end-to-end (E2E)**
  Simulan el uso completo de la aplicación: desde la entrada del usuario hasta la salida visible. Son las más costosas, y suelen reservarse para casos clave.

* **Pruebas de regresión**
  Se aseguran de que un bug que ya se corrigió no vuelva a aparecer. En la práctica, muchas pruebas unitarias se convierten en regresión cuando resuelven errores específicos.

En este capítulo nos centraremos sobre todo en **pruebas unitarias**, porque son la base de todo lo demás y las más fáciles de integrar en tu flujo diario.

---

## 30.3 El módulo `unittest`: incluido en la biblioteca estándar

`unittest` viene con Python y está inspirado en el estilo xUnit (JUnit, etc.). La idea básica:

* Definir clases que hereden de `unittest.TestCase`.
* Cada método que comience con `test_` es una prueba.
* Usar métodos de aserción (`assertEqual`, `assertTrue`, etc.) para verificar resultados.
* Ejecutar el archivo con `python -m unittest`.

Supongamos que tienes un módulo `calculadora.py`:

```python
# calculadora.py

def sumar(a: float, b: float) -> float:
    return a + b


def dividir(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("No se puede dividir por cero.")
    return a / b
```

### 30.3.1 Escribir tests con `unittest`

Creamos un archivo `test_calculadora_unittest.py`:

```python
# test_calculadora_unittest.py

import unittest
from calculadora import sumar, dividir


class TestCalculadora(unittest.TestCase):

    def test_sumar_dos_numeros(self):
        self.assertEqual(sumar(2, 3), 5)
        self.assertEqual(sumar(-1, 1), 0)
        self.assertAlmostEqual(sumar(0.1, 0.2), 0.3, places=7)

    def test_dividir_valores_normales(self):
        self.assertEqual(dividir(10, 2), 5)
        self.assertEqual(dividir(-9, 3), -3)

    def test_dividir_por_cero_lanza_error(self):
        with self.assertRaises(ValueError):
            dividir(10, 0)


if __name__ == "__main__":
    unittest.main()
```

Puntos clave:

* `TestCalculadora` hereda de `unittest.TestCase`.
* Métodos `test_...` contienen las pruebas.
* `self.assertEqual` compara valores esperados y reales.
* `self.assertAlmostEqual` es útil para flotantes.
* `with self.assertRaises(...)` verifica que se lance una excepción específica.

Para ejecutar:

```bash
python -m unittest test_calculadora_unittest.py
```

O más genérico (descubre tests automáticamente):

```bash
python -m unittest discover
```

---

## 30.4 `pytest`: un framework más simple y potente

`pytest` es una librería externa, pero se ha vuelto estándar de facto en muchos proyectos por su simplicidad:

* No requiere clases; basta con escribir funciones.
* La salida de errores es muy legible.
* Soporta fixtures, parametrización y plugins.

Instalación:

```bash
pip install pytest
```

### 30.4.1 El mismo ejemplo con `pytest`

Archivo `test_calculadora_pytest.py`:

```python
# test_calculadora_pytest.py

from calculadora import sumar, dividir
import pytest


def test_sumar_dos_numeros():
    assert sumar(2, 3) == 5
    assert sumar(-1, 1) == 0
    assert abs(sumar(0.1, 0.2) - 0.3) < 1e-9


def test_dividir_valores_normales():
    assert dividir(10, 2) == 5
    assert dividir(-9, 3) == -3


def test_dividir_por_cero_lanza_error():
    with pytest.raises(ValueError):
        dividir(10, 0)
```

Diferencias:

* Usamos `assert` plano de Python; `pytest` mejora los mensajes de error automáticamente.
* Para excepciones usamos `pytest.raises`.

Para ejecutar:

```bash
pytest
```

Por defecto, `pytest` busca archivos que se llamen `test_*.py` o `*_test.py` en el directorio actual y subdirectorios.

---

## 30.5 Aserciones: qué queremos probar exactamente

Una **aserción** es una afirmación sobre lo que debería ocurrir. Algunos patrones típicos:

* **Comparación de valores**
  `assert sumar(2, 3) == 5`
  `self.assertEqual(resultado, esperado)`

* **Propiedades lógicas**
  `assert len(lista) > 0`
  `self.assertTrue(condicion)`

* **Contener elementos**
  `assert "error" in mensaje`
  `self.assertIn("error", mensaje)`

* **Tipos**
  `assert isinstance(resultado, dict)`
  `self.assertIsInstance(resultado, dict)`

* **Excepciones**
  `with pytest.raises(ValueError): ...`
  `with self.assertRaises(ValueError): ...`

Lo importante es que el test sea:

* **Claro**: leyendo el test se entiende qué comportamiento se espera.
* **Determinista**: no depende del azar ni del reloj (salvo casos muy controlados).
* **Rápido**: idealmente, cientos de tests deberían ejecutarse en segundos.

---

## 30.6 Organización de archivos de test

Una estructura básica para proyectos pequeños y medianos:

```text
mi_proyecto/
    mi_modulo/
        __init__.py
        calculadora.py
        utils.py
    tests/
        __init__.py        (opcional con pytest)
        test_calculadora.py
        test_utils.py
```

Recomendaciones:

* Mantener los tests en un directorio `tests`.
* Un archivo de test por módulo principal (`test_calculadora.py` para `calculadora.py`).
* Nombres de funciones/métodos de test descriptivos (`test_sumar_numeros_negativos`, `test_dividir_por_cero`).

Con `pytest`, basta con situarse en la raíz del proyecto y ejecutar:

```bash
pytest
```

Con `unittest`, puedes usar:

```bash
python -m unittest discover -s tests
```

---

## 30.7 Pequeña suite de tests para tocar código sin miedo

Vamos a montar un ejemplo algo más completo que combine varias ideas: funciones de negocio, pequeñas utilidades y pruebas unitarias.

Imagina un módulo `estadisticas.py`:

```python
# estadisticas.py

from typing import Iterable


def promedio(numeros: Iterable[float]) -> float:
    numeros = list(numeros)
    if not numeros:
        raise ValueError("No se puede calcular el promedio de una lista vacía.")
    return sum(numeros) / len(numeros)


def maximo(numeros: Iterable[float]) -> float:
    numeros = list(numeros)
    if not numeros:
        raise ValueError("Lista vacía.")
    return max(numeros)


def normalizar(numeros: Iterable[float]) -> list[float]:
    """
    Devuelve una lista con los números escalados al rango [0, 1].

    Si todos los valores son iguales, devuelve una lista de ceros.
    """
    numeros = list(numeros)
    if not numeros:
        return []

    minimo = min(numeros)
    maximo = max(numeros)
    rango = maximo - minimo

    if rango == 0:
        return [0.0 for _ in numeros]

    return [(x - minimo) / rango for x in numeros]
```

### 30.7.1 Tests con `pytest`

Archivo `tests/test_estadisticas.py`:

```python
# tests/test_estadisticas.py

import pytest
from estadisticas import promedio, maximo, normalizar


def test_promedio_lista_simple():
    assert promedio([1, 2, 3, 4]) == 2.5


def test_promedio_lanza_error_lista_vacia():
    with pytest.raises(ValueError):
        promedio([])


def test_maximo_lista_simple():
    assert maximo([1, 5, 3]) == 5


def test_maximo_lanza_error_lista_vacia():
    with pytest.raises(ValueError):
        maximo([])


def test_normalizar_lista_vacia_da_lista_vacia():
    assert normalizar([]) == []


def test_normalizar_valores_distintos():
    datos = [10, 20, 30]
    resultado = normalizar(datos)
    assert resultado[0] == 0.0
    assert resultado[-1] == 1.0
    # El del medio debería estar en 0.5
    assert abs(resultado[1] - 0.5) < 1e-9


def test_normalizar_valores_constantes():
    datos = [5, 5, 5]
    resultado = normalizar(datos)
    assert resultado == [0.0, 0.0, 0.0]
```

Si ahora quieres refactorizar `normalizar` para que use otra implementación interna, estos tests te dirán inmediatamente si el resultado observable cambió.

Por ejemplo, si un día decides ignorar valores negativos sin pensarlo bien, uno de estos tests probablemente fallará, avisándote de que modificaste la semántica esperada.

---

## 30.8 Pequeños pasos para integrar testing en tu rutina

No hace falta que adoptes un enfoque purista (como TDD completo) desde el primer día. Algunas prácticas razonables:

1. **Cada vez que corrige un bug, añade un test**
   Asegúrate de que el bug no pueda regresar silenciosamente.

2. **Para cada módulo importante, crea al menos un archivo de test**
   Empieza por casos sencillos, y ve agregando más con el tiempo.

3. **Ejecuta los tests regularmente**
   Antes de hacer cambios grandes o de publicar una versión, corre `pytest` o `unittest`. Si puedes, intégralo en un script o tarea repetible.

4. **No apuntes a la perfección de cobertura desde el día uno**
   Es mejor tener un 30 % de código crítico bien cubierto que obsesionarse con el 100 % y nunca empezar.

---

## 30.9 Resumen del capítulo

En este capítulo:

* Entendiste por qué las pruebas automatizadas son esenciales para escribir código mantenible: evitan regresiones, facilitan refactorizaciones y funcionan como documentación ejecutable.
* Conociste varios tipos de pruebas: unitarias (la base de este capítulo), de integración, end-to-end y de regresión.
* Aprendiste a usar el módulo `unittest` de la biblioteca estándar: definir clases que heredan de `TestCase`, escribir métodos `test_...`, usar aserciones (`assertEqual`, `assertTrue`, `assertRaises`) y ejecutar tests con `python -m unittest`.
* Descubriste `pytest` como alternativa moderna y sencilla: tests basados en funciones, uso de `assert` plano, manejo de excepciones con `pytest.raises` y ejecución de suites con un simple `pytest`.
* Viste cómo organizar tus archivos de pruebas en un directorio `tests`, con nombres consistentes que facilitan el descubrimiento automático.
* Construiste una pequeña suite de tests para un módulo `estadisticas.py`, capaz de verificar casos normales, casos límite (listas vacías) y comportamientos numéricos (normalización), sirviendo como red de seguridad ante futuras modificaciones.
* Incorporaste recomendaciones prácticas para integrar los tests en tu flujo de trabajo: añadir pruebas cuando corriges bugs, cubrir módulos importantes, ejecutar las suites con frecuencia y evitar la parálisis por perfeccionismo.

---

# Capítulo 31

## Logging y configuración profesional

Cuando un programa crece, los `print()` dejan de ser suficientes. Necesitas saber qué pasó, cuándo pasó y en qué entorno, sin saturar la consola ni perder información crítica. Ahí entra el **logging**: registro estructurado y configurable de eventos.

En este capítulo verás:

* Cómo usar el módulo `logging` en lugar de `print`.
* Niveles de severidad (DEBUG, INFO, WARNING, ERROR, CRITICAL) y cuándo usar cada uno.
* Loggers, handlers y formatters: la arquitectura del sistema de logging.
* Configuración por archivo (YAML/dict) para no mezclar código con configuración.
* Uso de archivos `.env` o YAML para separar credenciales y parámetros del código.

El objetivo es que puedas dejar tu código “en producción” con un registro profesional y fácilmente configurable.

---

## 31.1 Por qué logging y no `print()`

`print()`:

* No tiene niveles (todo “pesa lo mismo”).
* No es fácil de desactivar o redirigir (a archivo, a syslog, etc.).
* No incluye timestamp ni información de contexto por defecto.
* Contamina la salida de procesos que deberían devolver solo datos.

`logging`:

* Tiene **niveles** (debug, info, warning, error, crítico).
* Permite redirigir la salida a múltiples destinos (consola, archivo, rotación de archivos).
* Usa formatos configurables (timestamp, módulo, línea, etc.).
* Se configura una vez y el resto del código solo “emite eventos”.

---

## 31.2 Primeros pasos con `logging`

Ejemplo mínimo:

```python
# logging_basico.py

import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)

logging.info("Aplicación iniciada")
logging.warning("Esto es una advertencia")
logging.error("Algo salió mal")
```

* `basicConfig` configura el **logger raíz** (root logger).
* `level=logging.INFO` indica que se mostrarán INFO y superiores (INFO, WARNING, ERROR, CRITICAL).
* `format` define la plantilla de cada línea.

Salida típica:

```text
2025-11-29 10:00:01,234 [INFO] Aplicación iniciada
2025-11-29 10:00:01,235 [WARNING] Esto es una advertencia
2025-11-29 10:00:01,236 [ERROR] Algo salió mal
```

Para código más organizado, usaremos **loggers nombrados** en cada módulo.

---

## 31.3 Niveles de severidad: cuándo usar cada uno

`logging` define cinco niveles principales:

| Nivel    | Constante          | Uso típico                                                            |
| -------- | ------------------ | --------------------------------------------------------------------- |
| DEBUG    | `logging.DEBUG`    | Detalles de desarrollo, variables internas, trazas finas.             |
| INFO     | `logging.INFO`     | Eventos normales: inicio, fin, acciones importantes.                  |
| WARNING  | `logging.WARNING`  | Situaciones inesperadas pero no fatales.                              |
| ERROR    | `logging.ERROR`    | Errores que impiden completar una operación concreta.                 |
| CRITICAL | `logging.CRITICAL` | Problemas graves que ponen en riesgo toda la aplicación o el sistema. |

Pautas:

* En desarrollo, suele configurarse `DEBUG` para verlo todo.
* En producción, normalmente `INFO` o `WARNING` para evitar ruido excesivo.
* No uses `ERROR` para cosas esperadas; resérvalo para fallos reales.

Ejemplo:

```python
import logging

logger = logging.getLogger(__name__)

def procesar_pedido(pedido_id: int):
    logger.info("Procesando pedido %s", pedido_id)
    if pedido_id <= 0:
        logger.warning("Pedido con id no válido: %s", pedido_id)
        return

    try:
        # lógica ficticia
        raise RuntimeError("Fallo al conectar con el servicio externo")
    except RuntimeError as e:
        logger.error("Error procesando pedido %s: %s", pedido_id, e)
```

---

## 31.4 Loggers por módulo: patrón estándar

En lugar de usar el logger raíz en todos lados, lo habitual es:

```python
# en cada módulo
import logging

logger = logging.getLogger(__name__)
```

Ventajas:

* `__name__` se convierte en el nombre del logger (`mi_proyecto.modulo`), útil para filtrar logs por módulo.
* La jerarquía de loggers permite ajustar niveles por paquete.

Ejemplo de uso:

```python
# modulo_a.py
import logging
logger = logging.getLogger(__name__)

def funcion_a():
    logger.debug("Entrando en funcion_a")
    logger.info("Haciendo algo importante en funcion_a")
```

```python
# modulo_b.py
import logging
logger = logging.getLogger(__name__)

def funcion_b():
    logger.warning("Algo raro está pasando en funcion_b")
```

La configuración de logging la harás en un solo lugar (por ejemplo, en `main.py`), y estos módulos solo “emiten” eventos.

---

## 31.5 Handlers y formatters: a dónde y cómo se escribe

Un logger puede tener uno o varios **handlers**, que definen el destino del log:

* `StreamHandler` → consola (stdout/stderr).
* `FileHandler` → archivo de texto.
* `RotatingFileHandler` → archivos con rotación (limita tamaño o cantidad).
* Otros (SMTPHandler, SysLogHandler, etc.).

Los **formatters** definen el formato de las líneas.

Ejemplo manual:

```python
# logging_avanzado.py

import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("mi_app")
logger.setLevel(logging.DEBUG)

# Handler para consola
consola = logging.StreamHandler()
consola.setLevel(logging.INFO)
fmt_consola = logging.Formatter(
    "%(asctime)s [%(levelname)s] %(name)s: %(message)s"
)
consola.setFormatter(fmt_consola)

# Handler para archivo con rotación
archivo = RotatingFileHandler(
    "mi_app.log",
    maxBytes=1_000_000,  # 1 MB
    backupCount=3,
    encoding="utf-8",
)
archivo.setLevel(logging.DEBUG)
fmt_archivo = logging.Formatter(
    "%(asctime)s [%(levelname)s] %(name)s (%(filename)s:%(lineno)d): %(message)s"
)
archivo.setFormatter(fmt_archivo)

# Asociar handlers al logger
logger.addHandler(consola)
logger.addHandler(archivo)

if __name__ == "__main__":
    logger.debug("Mensaje de depuración")
    logger.info("Inicio de la aplicación")
    logger.error("Error de ejemplo")
```

Separamos:

* En la **consola**, solo INFO+ (para el usuario).
* En el **archivo**, DEBUG+ (para diagnósticos posteriores).

---

## 31.6 Configuración por archivo: `dictConfig` y YAML

No quieres tener todo el wiring de logging mezclado con la lógica de negocio. Lo habitual es:

* Definir la configuración de logging en un **diccionario** o archivo (JSON/YAML).
* Cargarla al inicio.
* Dejar que el resto del código use `logging.getLogger(__name__)`.

Ejemplo con `dictConfig` en Python:

```python
# logging_config.py

import logging.config

LOGGING_CONFIG = {
    "version": 1,
    "disable_existing_loggers": False,

    "formatters": {
        "simple": {
            "format": "%(asctime)s [%(levelname)s] %(name)s: %(message)s"
        },
        "detallado": {
            "format": "%(asctime)s [%(levelname)s] %(name)s "
                      "(%(filename)s:%(lineno)d): %(message)s"
        },
    },

    "handlers": {
        "consola": {
            "class": "logging.StreamHandler",
            "level": "INFO",
            "formatter": "simple",
        },
        "archivo": {
            "class": "logging.FileHandler",
            "level": "DEBUG",
            "formatter": "detallado",
            "filename": "app.log",
            "encoding": "utf-8",
        },
    },

    "loggers": {
        "mi_app": {
            "level": "DEBUG",
            "handlers": ["consola", "archivo"],
            "propagate": False,
        },
    },

    "root": {
        "level": "WARNING",
        "handlers": ["consola"],
    },
}


def configurar_logging():
    logging.config.dictConfig(LOGGING_CONFIG)
```

Uso:

```python
# main.py
import logging
from logging_config import configurar_logging

configurar_logging()
logger = logging.getLogger("mi_app")

if __name__ == "__main__":
    logger.info("Aplicación iniciada")
```

### 31.6.1 Configuración en YAML

Muchas aplicaciones prefieren configurar logging en YAML y cargarlo:

`logging.yaml`:

```yaml
version: 1
disable_existing_loggers: false

formatters:
  simple:
    format: "%(asctime)s [%(levelname)s] %(name)s: %(message)s"

handlers:
  consola:
    class: logging.StreamHandler
    level: INFO
    formatter: simple

loggers:
  mi_app:
    level: DEBUG
    handlers: [consola]
    propagate: false

root:
  level: WARNING
  handlers: [consola]
```

Cargarlo:

```python
# logging_desde_yaml.py

import logging.config
import yaml
from pathlib import Path

def configurar_logging_desde_yaml(ruta_yaml: str = "logging.yaml"):
    with open(ruta_yaml, "r", encoding="utf-8") as f:
        config = yaml.safe_load(f)
    logging.config.dictConfig(config)
```

Necesitas instalar `PyYAML`:

```bash
pip install pyyaml
```

---

## 31.7 Separar configuración de código: `.env` y YAML

Además de logging, es buena práctica sacar **parámetros de configuración** fuera del código:

* Rutas de base de datos.
* Claves de API.
* Niveles de logging según entorno (desarrollo, producción).

### 31.7.1 Archivos `.env`

Un `.env` suele contener pares `CLAVE=VALOR`:

`.env`:

```text
DEBUG=True
LOG_LEVEL=DEBUG
DATABASE_URL=sqlite:///mibasedatos.db
API_KEY=super_secreta
```

Puedes leerlo con `os.getenv` (y opcionalmente `python-dotenv`):

```python
# config.py

import os
from dotenv import load_dotenv

load_dotenv()  # carga variables desde .env

DEBUG = os.getenv("DEBUG", "False") == "True"
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO")
DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///mibasedatos.db")
API_KEY = os.getenv("API_KEY", "")
```

Luego, en tu configuración de logging:

```python
# logging_config_env.py

import logging.config
from config import LOG_LEVEL

def crear_config():
    return {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "simple": {
                "format": "%(asctime)s [%(levelname)s] %(name)s: %(message)s"
            },
        },
        "handlers": {
            "consola": {
                "class": "logging.StreamHandler",
                "level": LOG_LEVEL,  # configurable por .env
                "formatter": "simple",
            },
        },
        "root": {
            "level": LOG_LEVEL,
            "handlers": ["consola"],
        },
    }

def configurar_logging():
    logging.config.dictConfig(crear_config())
```

Así puedes cambiar el nivel de logs sin tocar una sola línea de código: basta con modificar `.env`.

### 31.7.2 Configuración completa en YAML

Otra alternativa: tener un `config.yaml` general.

`config.yaml`:

```yaml
debug: true
log_level: DEBUG
database_url: "sqlite:///mibasedatos.db"
api_key: "super_secreta"
```

Cargarlo:

```python
# config_yaml.py

import yaml
from pathlib import Path

def cargar_config(ruta: str = "config.yaml") -> dict:
    ruta_cfg = Path(ruta)
    with ruta_cfg.open("r", encoding="utf-8") as f:
        return yaml.safe_load(f)

CONFIG = cargar_config()
```

Luego puedes combinar `CONFIG["log_level"]` con tu `logging.yaml` o dictConfig.

---

## 31.8 Buenas prácticas de logging y configuración

Algunas recomendaciones generales:

1. **Usa `logging.getLogger(__name__)` en cada módulo**
   No uses el root logger directamente en todas partes.

2. **Define la configuración en un solo lugar**
   Idealmente, un archivo de configuración (dict, YAML). El resto del código solo emite logs.

3. **Diferencia entre desarrollo y producción**

   * Desarrollo: `level=DEBUG`, logging a consola, más detalles.
   * Producción: `level=INFO` o `WARNING`, logging a archivos con rotación.

4. **No loguees datos sensibles**
   Evita poner claves de API, contraseñas, tokens o datos personales en los logs.

5. **Usa mensajes estructurados y consistentes**
   Indica siempre qué operación se está realizando y sobre qué recurso (`pedido_id`, `usuario_id`, etc.).

6. **Separa código y configuración**
   Usa `.env`, YAML u otros mecanismos. El código no debería contener valores específicos de un entorno.

7. **Documenta cómo activar el logging**
   En el README del proyecto, explica cómo configurar niveles y archivos de log para que otros desarrolladores puedan entender y ajustar el sistema.

---

## 31.9 Resumen del capítulo

En este capítulo:

* Viste por qué `logging` es superior a `print` para aplicaciones serias: niveles, múltiples destinos, formatos, control centralizado.
* Conociste los niveles de severidad (DEBUG, INFO, WARNING, ERROR, CRITICAL) y cuándo usar cada uno.
* Aprendiste a usar loggers por módulo (`logging.getLogger(__name__)`), handlers (consola, archivo, rotación) y formatters para dar contexto a cada evento (timestamp, módulo, línea).
* Configuraste logging tanto con `basicConfig` como con configuraciones avanzadas vía `dictConfig`, incluida la carga desde YAML.
* Separaste la configuración del código usando archivos `.env` (combinados con `os.getenv` o `python-dotenv`) y archivos YAML generales para parámetros como `LOG_LEVEL`, `DATABASE_URL` y claves de API.
* Incorporaste buenas prácticas: una única fuente de configuración, diferenciación entre entornos, cuidado con datos sensibles en logs y documentación clara para que otros puedan ajustar el sistema.

---

# Capítulo 32

## Construcción de herramientas de línea de comandos (CLI)

Hasta ahora has escrito scripts que se ejecutan “a pelo”: `python script.py` y listo. Pero cuando quieres compartir tus herramientas con otras personas (compañeros de trabajo, estudiantes, clientes) necesitas algo más cómodo y profesional: **comandos de línea** con opciones claras, mensajes de ayuda legibles y subcomandos organizados.

En este capítulo verás:

* Qué es una CLI y por qué merece la pena diseñarla bien.
* Uso de `argparse` (biblioteca estándar) para procesar argumentos.
* Posicionales, opciones, flags y mensajes de ayuda automáticos.
* Subcomandos con `argparse` (estilo `git commit`, `git push`).
* Introducción a `click`, una librería externa orientada a CLIs elegantes.

La idea es que puedas convertir tus scripts sueltos en herramientas que cualquier persona pueda usar sin leer tu código.

---

## 32.1 Qué es una CLI y cómo se invoca

Una **CLI (Command Line Interface)** es un programa que se ejecuta desde la terminal, por ejemplo:

```bash
python convertidor.py entrada.txt salida.csv --encoding utf-8
```

Los argumentos que se pasan (`entrada.txt`, `salida.csv`, `--encoding utf-8`) llegan a tu programa a través de `sys.argv`, pero leerlos a mano es tedioso y error-prone. Para eso existen herramientas como `argparse` y `click`, que:

* Interpretan argumentos y opciones.
* Generan automáticamente mensajes de ayuda (`-h` / `--help`).
* Validan tipos y valores.
* Ofrecen una estructura clara (subcomandos, flags, etc.).

---

## 32.2 Primeros pasos con `argparse`

`argparse` forma parte de la biblioteca estándar, así que no necesitas instalar nada. Flujo básico:

1. Crear un parser.
2. Definir argumentos.
3. Analizar la línea de comandos.
4. Usar los valores parseados.

Ejemplo mínimo: una calculadora de suma.

```python
# cli_suma.py

import argparse

def main():
    parser = argparse.ArgumentParser(
        description="Suma dos números y muestra el resultado."
    )

    # Argumentos posicionales (obligatorios)
    parser.add_argument("a", type=float, help="Primer número")
    parser.add_argument("b", type=float, help="Segundo número")

    # Parsear argumentos
    args = parser.parse_args()

    resultado = args.a + args.b
    print(f"{args.a} + {args.b} = {resultado}")


if __name__ == "__main__":
    main()
```

Uso:

```bash
python cli_suma.py 2 3
# 2.0 + 3.0 = 5.0
```

Si ejecutas:

```bash
python cli_suma.py --help
```

obtendrás un mensaje de ayuda generado automáticamente indicando uso, descripción y parámetros.

---

## 32.3 Argumentos posicionales y opciones

En `argparse` hay dos grandes tipos de argumentos:

* **Posicionales**: su posición en la línea importa (`archivo_entrada archivo_salida`).
* **Opciones (flags)**: empiezan con `-` o `--` (`--verbose`, `-o salida.txt`).

### 32.3.1 Argumentos posicionales

Ya los viste en el ejemplo de la suma. Son ideales para parámetros obligatorios y obvios, como “archivo de entrada” y “archivo de salida”.

```python
parser.add_argument("entrada", help="Archivo de entrada")
parser.add_argument("salida", help="Archivo de salida")
```

### 32.3.2 Opciones y flags

Para parámetros opcionales, se usan nombres con guiones:

```python
parser.add_argument(
    "-v", "--verbose",
    action="store_true",
    help="Muestra información detallada de lo que hace el programa."
)
```

Si el usuario ejecuta:

```bash
python herramienta.py entrada.txt salida.txt --verbose
```

entonces `args.verbose` será `True`. Si no indica `--verbose`, será `False`.

Otro ejemplo con opciones que aceptan valores:

```python
parser.add_argument(
    "-e", "--encoding",
    default="utf-8",
    help="Codificación del archivo de entrada (por defecto: utf-8)."
)
```

Uso:

```bash
python herramienta.py in.txt out.txt --encoding latin-1
```

Y en el código:

```python
print("Usando encoding:", args.encoding)
```

### 32.3.3 Validación de tipos y choices

Puedes forzar que un argumento sea int, float, etc., y limitar las opciones válidas:

```python
parser.add_argument(
    "--nivel",
    type=int,
    choices=[1, 2, 3],
    default=1,
    help="Nivel de detalle (1, 2 o 3)."
)
```

Si el usuario pasa un valor fuera de `choices`, `argparse` mostrará un error y el mensaje de uso.

---

## 32.4 Subcomandos con `argparse`: estilo `git`

Muchas herramientas modernas tienen **subcomandos**:

* `git commit`, `git push`, `git status`
* `docker run`, `docker build`

Podemos imitar este patrón con **subparsers**.

Ejemplo: una herramienta de ejemplo llamada `gestor` con dos subcomandos: `sumar` y `multiplicar`.

```python
# gestor_cli.py

import argparse

def cmd_sumar(args):
    resultado = args.a + args.b
    print(f"{args.a} + {args.b} = {resultado}")

def cmd_multiplicar(args):
    resultado = args.a * args.b
    print(f"{args.a} * {args.b} = {resultado}")

def main():
    parser = argparse.ArgumentParser(
        prog="gestor",
        description="Herramienta de ejemplo con subcomandos."
    )

    subparsers = parser.add_subparsers(
        title="subcomandos",
        dest="comando",
        required=True,
        help="Acción a realizar"
    )

    # Subcomando: sumar
    parser_sumar = subparsers.add_parser(
        "sumar",
        help="Suma dos números."
    )
    parser_sumar.add_argument("a", type=float, help="Primer número")
    parser_sumar.add_argument("b", type=float, help="Segundo número")
    parser_sumar.set_defaults(func=cmd_sumar)

    # Subcomando: multiplicar
    parser_multiplicar = subparsers.add_parser(
        "multiplicar",
        help="Multiplica dos números."
    )
    parser_multiplicar.add_argument("a", type=float, help="Primer número")
    parser_multiplicar.add_argument("b", type=float, help="Segundo número")
    parser_multiplicar.set_defaults(func=cmd_multiplicar)

    args = parser.parse_args()
    args.func(args)


if __name__ == "__main__":
    main()
```

Uso:

```bash
python gestor_cli.py sumar 2 5
# 2.0 + 5.0 = 7.0

python gestor_cli.py multiplicar 3 4
# 3.0 * 4.0 = 12.0
```

Si ejecutas:

```bash
python gestor_cli.py --help
```

verás una descripción general y la lista de subcomandos.
Si ejecutas:

```bash
python gestor_cli.py sumar --help
```

verás ayuda específica para el subcomando `sumar`.

Este patrón escala muy bien a herramientas grandes, donde cada subcomando puede tener su propia lógica y conjunto de opciones.

---

## 32.5 Introducción a `click`: CLIs más declarativas

`argparse` es muy potente, pero a veces resulta verboso, especialmente con muchos subcomandos. **`click`** es una librería externa que simplifica la construcción de CLIs basadas en decoradores.

Instalación:

```bash
pip install click
```

### 32.5.1 Primer ejemplo con `click`

```python
# cli_click_basico.py

import click

@click.command()
@click.option("--nombre", "-n", default="Mundo", help="Nombre a saludar.")
def hola(nombre):
    """Programa de ejemplo que saluda a alguien."""
    click.echo(f"Hola, {nombre}!")


if __name__ == "__main__":
    hola()
```

Uso:

```bash
python cli_click_basico.py
# Hola, Mundo!

python cli_click_basico.py --nombre Ana
# Hola, Ana!

python cli_click_basico.py -n Bruno
# Hola, Bruno!
```

`click`:

* Genera automáticamente `--help`.
* Gestiona tipos, valores por defecto y validaciones.
* Usa `click.echo` en lugar de `print` (funciona mejor con codificaciones y redirecciones).

### 32.5.2 Argumentos vs opciones en `click`

* `@click.argument` → posicional obligatorio.
* `@click.option` → opción con `--nombre` / `-n`.

Ejemplo: calculadora con suma y multiplicación como **subcomandos**.

---

## 32.6 Subcomandos con `click`: grupos de comandos

`click` facilita muchísimo la definición de grupos y subcomandos.

```python
# gestor_click.py

import click

@click.group()
def cli():
    """Gestor de operaciones matemáticas."""
    pass


@cli.command()
@click.argument("a", type=float)
@click.argument("b", type=float)
def sumar(a, b):
    """Suma dos números."""
    click.echo(f"{a} + {b} = {a + b}")


@cli.command()
@click.argument("a", type=float)
@click.argument("b", type=float)
def multiplicar(a, b):
    """Multiplica dos números."""
    click.echo(f"{a} * {b} = {a * b}")


if __name__ == "__main__":
    cli()
```

Uso:

```bash
python gestor_click.py sumar 2 5
python gestor_click.py multiplicar 3 4
python gestor_click.py --help
python gestor_click.py sumar --help
```

`click.group()` define el “comando raíz”; `@cli.command()` agrega subcomandos.

---

## 32.7 Opciones avanzadas con `click`

Algunas características útiles:

* Tipos (`type=int`, `type=click.Choice([...])`).
* Valores por defecto.
* Flags booleanos.

Ejemplo con opciones:

```python
# procesador_click.py

import click

@click.command()
@click.argument("entrada", type=click.Path(exists=True))
@click.option(
    "--salida", "-o",
    type=click.Path(),
    default="salida.txt",
    show_default=True,
    help="Archivo de salida."
)
@click.option(
    "--mayusculas/--no-mayusculas",
    default=True,
    show_default=True,
    help="Convierte el texto a mayúsculas o no."
)
def procesar(entrada, salida, mayusculas):
    """Procesa un archivo de texto y lo guarda modificado."""
    with open(entrada, "r", encoding="utf-8") as f:
        contenido = f.read()

    if mayusculas:
        contenido = contenido.upper()

    with open(salida, "w", encoding="utf-8") as f:
        f.write(contenido)

    click.echo(f"Archivo procesado y guardado en {salida}")


if __name__ == "__main__":
    procesar()
```

Uso:

```bash
python procesador_click.py entrada.txt
python procesador_click.py entrada.txt -o resultado.txt --no-mayusculas
```

`click.Path(exists=True)` valida que el archivo exista antes de ejecutar la lógica.

---

## 32.8 Empaquetar tus CLIs para distribución

Aunque este tema se verá más adelante con más detalle, es útil conocer la idea: puedes hacer que tu CLI se instale como **comando del sistema**, sin necesidad de escribir `python archivo.py`.

Con `setuptools` o `poetry`, se definen **entry points**. Esquema básico con `setuptools` en un `pyproject.toml` podría exponer, por ejemplo, el comando `elmundosegunpython` que ejecuta tu función `main`. Una vez instalado, el usuario escribiría:

```bash
elmundosegunpython sumar 2 3
```

y no tendría por qué saber que internamente se trata de un script Python.

---

## 32.9 Buenas prácticas para CLIs profesionales

Algunos consejos para que tus herramientas sean realmente usables:

1. **Siempre ofrece `--help` útil**
   Describe claramente qué hace el comando, los parámetros y ejemplos de uso.

2. **Diferencia argumentos posicionales y opciones**

   * Posicionales para lo obvio (archivo de entrada, acción principal).
   * Opciones para comportamientos extra, flags y parámetros no esenciales.

3. **Mantén los comandos rápidos y con mensajes claros**
   Evita salidas confusas; si algo falla, muestra un mensaje con contexto y, si es posible, una sugerencia.

4. **Piensa en subcomandos desde el principio**
   Si tu herramienta empieza a crecer, dividirla en subcomandos (`analizar`, `convertir`, `exportar`) mantiene la interfaz limpia.

5. **Loggea internamente, pero no inundes la consola**
   Usa `logging` para registrar detalles internos y deja la salida estándar para el usuario.

6. **Ofrece códigos de salida significativos**
   Usa `sys.exit(0)` en éxito y distintos valores no cero en errores. Muchas herramientas automatizadas dependen de eso.

---

## 32.10 Resumen del capítulo

En este capítulo:

* Entendiste qué es una interfaz de línea de comandos (CLI) y por qué convertir tus scripts en herramientas bien diseñadas mejora la experiencia de uso y la distribución.
* Aprendiste a usar `argparse` para procesar argumentos: posicionales, opciones (`--flag`), tipos, valores por defecto, `choices` y mensajes de ayuda automáticos.
* Implementaste subcomandos con `argparse` usando `subparsers`, imitando el paradigma de herramientas como `git` o `docker`.
* Te familiarizaste con `click`, una librería externa que permite definir CLIs de forma declarativa mediante decoradores, con soporte cómodo para argumentos, opciones, grupos y subcomandos.
* Viste cómo manejar rutas, flags booleanos y tipos específicos en `click`, así como cómo construir herramientas más elaboradas.
* Conociste la idea de empaquetar tus CLIs para que se instalen como comandos del sistema usando entry points, allanando el camino para compartir tus utilidades con otras personas.
* Incorporaste buenas prácticas: mensajes de ayuda claros, separación entre argumentos posicionales y opciones, uso de subcomandos, codificación de errores y logging detrás de escena.

---

# Capítulo 33

## Concurrencia I: hilos y procesos

A medida que tus programas crecen, aparece una pregunta inevitable:
¿puedo hacer cosas “a la vez” para que todo vaya más rápido?

Python ofrece varias formas de **concurrencia**: hilos, procesos, e incluso modelos basados en eventos (como `asyncio`, que veremos más adelante). En este capítulo nos centraremos en:

* La diferencia entre tareas **CPU-bound** e **IO-bound**.
* Uso básico de los módulos `threading` y `multiprocessing`.
* Ejemplos de descarga concurrente de archivos y de procesamiento en paralelo.
* Riesgos, limitaciones y cuándo realmente conviene usar estas técnicas.

La idea no es convertirte en experto en programación concurrente de un día para el otro, sino que sepas **cuándo tiene sentido** y cómo empezar sin romper todo.

---

## 33.1 CPU-bound vs IO-bound: no todo se acelera igual

Antes de hablar de hilos y procesos, necesitas distinguir dos grandes tipos de tareas:

* **CPU-bound**:
  El cuello de botella es el **cálculo puro**. Por ejemplo:

  * Criptografía pesada.
  * Procesamiento de imágenes o audio.
  * Simulaciones numéricas.
  * Cálculos matemáticos intensivos.

  El tiempo se va en hacer cuentas; casi no se espera nada del exterior.

* **IO-bound**:
  El cuello de botella es la **entrada/salida** (I/O):

  * Leer/escribir archivos en disco.
  * Llamar a APIs web.
  * Consultar bases de datos remotas.
  * Esperar respuestas de sockets, colas, etc.

  Aquí el programa pasa mucho tiempo “esperando” al disco, a la red, etc.

Por qué importa:

* En Python, **los hilos** (`threading`) ayudan sobre todo en tareas IO-bound (porque mientras uno espera, otro puede avanzar).
* Para tareas CPU-bound, los hilos sufren el efecto del **GIL** (Global Interpreter Lock) y no aprovechan todos los núcleos; ahí suelen convenir **procesos** (`multiprocessing`) o soluciones externas (C, Cython, librerías vectorizadas).

---

## 33.2 Hilos (`threading`): concurrencia para tareas IO-bound

Un **hilo** es una “línea de ejecución” dentro de un mismo proceso. Todos los hilos:

* Comparten la misma memoria (mismas variables globales, mismos objetos).
* Pueden correr “en paralelo” respecto a operaciones de I/O.
* En Python, compiten por el GIL para ejecutar bytecode, lo que limita el paralelismo real en CPU, pero no impide solapamiento de operaciones de entrada/salida.

### 33.2.1 Ejemplo básico con `threading`

Simulemos la descarga de varios “archivos” (con `time.sleep` en lugar de red real):

```python
# descarga_con_hilos.py

import threading
import time

def descargar_archivo(nombre: str, segundos: int):
    print(f"[{nombre}] Inicio de descarga...")
    time.sleep(segundos)  # Simula tiempo de descarga
    print(f"[{nombre}] Descarga completada en {segundos} s")


def main():
    archivos = [
        ("archivo1", 3),
        ("archivo2", 2),
        ("archivo3", 5),
    ]

    hilos = []

    for nombre, seg in archivos:
        t = threading.Thread(
            target=descargar_archivo,
            args=(nombre, seg),
            daemon=False,
        )
        t.start()
        hilos.append(t)

    # Esperar a que todos terminen
    for t in hilos:
        t.join()

    print("Todas las descargas han terminado.")


if __name__ == "__main__":
    main()
```

Sin hilos, las descargas se ejecutarían una detrás de otra (3 + 2 + 5 segundos).
Con hilos, se solapan, y el tiempo total se acerca al de la descarga más lenta (unos 5 segundos).

Puntos clave:

* `threading.Thread(target=..., args=...)` crea un hilo que ejecuta esa función.
* `start()` lanza el hilo.
* `join()` espera a que termine.
* `daemon=False` indica que el hilo es “normal”; si fuera daemon, el programa podría terminar aunque el hilo aún esté corriendo (no queremos eso en este ejemplo).

---

## 33.2.2 Compartir datos entre hilos y Locks

Como todos los hilos comparten memoria, puedes tener **condiciones de carrera** si varios hilos modifican datos a la vez.

Ejemplo problemático:

```python
# contador_sin_lock.py

import threading

contador = 0

def incrementar(n_veces: int):
    global contador
    for _ in range(n_veces):
        contador += 1  # operación no atómica

def main():
    global contador
    contador = 0
    hilos = []

    for _ in range(10):
        t = threading.Thread(target=incrementar, args=(100_000,))
        t.start()
        hilos.append(t)

    for t in hilos:
        t.join()

    print("Valor final de contador:", contador)


if __name__ == "__main__":
    main()
```

En teoría, 10 hilos x 100 000 incrementos = 1 000 000.
En la práctica, puede salir cualquier cosa menor que eso. ¿Por qué?

* `contador += 1` no es una operación atómica; se traduce a varias operaciones (leer, sumar, escribir).
* Dos hilos pueden leer el mismo valor a la vez y sobrescribirse.

Solución: usar un **lock**:

```python
# contador_con_lock.py

import threading

contador = 0
lock = threading.Lock()

def incrementar(n_veces: int):
    global contador
    for _ in range(n_veces):
        with lock:
            contador += 1

def main():
    global contador
    contador = 0
    hilos = []

    for _ in range(10):
        t = threading.Thread(target=incrementar, args=(100_000,))
        t.start()
        hilos.append(t)

    for t in hilos:
        t.join()

    print("Valor final de contador:", contador)


if __name__ == "__main__":
    main()
```

Con el `lock`, solo un hilo a la vez ejecuta la sección `with lock:`.
Esto garantiza consistencia, pero también reduce el paralelismo efectivo y puede convertirse en cuello de botella si se abusa.

---

## 33.2.3 El GIL: por qué hilos no aceleran CPU-bound en Python

Python (CPython) tiene el **Global Interpreter Lock (GIL)**, un candado global que hace que, en un proceso dado, solo un hilo ejecute bytecode Python a la vez.

Consecuencia práctica:

* Para tareas **IO-bound**, los hilos funcionan muy bien: cuando un hilo está esperando I/O, el GIL se libera y otro puede avanzar.
* Para tareas **CPU-bound**, varios hilos en el mismo proceso **no aprovechan varios núcleos** de forma real: el GIL los serializa.

Por eso, para cargas de cálculo pesado se suele recurrir a:

* Módulo `multiprocessing` (varios procesos).
* Librerías nativas optimizadas (NumPy, etc.), que liberan el GIL internamente.
* Otros intérpretes (p. ej., Jython, IronPython) en ciertos contextos.

---

## 33.3 Procesos (`multiprocessing`): paralelismo real para CPU-bound

Un **proceso** tiene su propio intérprete de Python y su propia memoria. Entre procesos no hay GIL compartido, así que el sistema operativo puede ejecutarlos en verdaderos núcleos en paralelo.

Ventajas:

* Permite paralelismo real para tareas CPU-bound.
* Aísla fallos: si un proceso se cae, el proceso padre puede manejarlo.

Desventajas:

* Crear procesos es más costoso que crear hilos.
* Compartir datos requiere mecanismos explícitos (pipes, colas, memoria compartida, etc.).
* Los objetos que se pasan entre procesos deben ser **pickleables**.

### 33.3.1 Ejemplo básico con `multiprocessing.Process`

Supongamos una función “pesada”:

```python
# procesos_basicos.py

import multiprocessing as mp
import time

def tarea_pesada(n: int):
    print(f"[PID {mp.current_process().pid}] Inicio tarea con n={n}")
    total = 0
    for i in range(10_000_000):
        total += (i * n) % 7
    print(f"[PID {mp.current_process().pid}] Fin tarea n={n}, total={total}")


def main():
    procesos = []
    for n in [1, 2]:
        p = mp.Process(target=tarea_pesada, args=(n,))
        p.start()
        procesos.append(p)

    for p in procesos:
        p.join()

    print("Todas las tareas pesadas finalizaron.")


if __name__ == "__main__":
    inicio = time.time()
    main()
    fin = time.time()
    print(f"Tiempo total: {fin - inicio:.2f} s")
```

En una máquina con varios núcleos, verás que ambas tareas se ejecutan realmente en paralelo y el tiempo total es menor que si las ejecutaras una tras otra en un solo proceso.

---

### 33.3.2 Uso de `multiprocessing.Pool` para mapear funciones

Para muchos casos de “aplica esta función a una lista de datos”, `Pool` simplifica el patrón:

```python
# pool_ejemplo.py

import multiprocessing as mp
import time

def cuadrado_lento(x: int) -> int:
    # Simula una función pesada
    total = 0
    for i in range(1_000_000):
        total += (x * i) % 11
    return total


def main():
    numeros = [1, 2, 3, 4, 5, 6, 7, 8]
    inicio = time.time()

    with mp.Pool(processes=4) as pool:
        resultados = pool.map(cuadrado_lento, numeros)

    fin = time.time()

    for n, r in zip(numeros, resultados):
        print(f"{n} -> {r}")

    print(f"Tiempo total con Pool: {fin - inicio:.2f} s")


if __name__ == "__main__":
    main()
```

Características:

* `Pool(processes=4)` crea 4 procesos trabajadores.
* `pool.map(func, iterable)` reparte el trabajo entre procesos.
* Ideal para tareas independientes sobre elementos de una colección (no necesitan compartir estado mutable).

---

## 33.4 Ejemplo mixto: IO-bound vs CPU-bound

Para fijar ideas, compara:

* Descargar varios archivos (IO-bound):

  * Ganas mucho con hilos (`threading`).
  * El tiempo total se aproxima a la descarga más lenta.

* Procesar imágenes pesadas (CPU-bound):

  * Hilos no escalan bien por el GIL.
  * Procesos (`multiprocessing`) o librerías nativas sí aprovechan los múltiples núcleos.

Regla intuitiva:

* Si lo que más consume tiempo es **esperar** a disco/red: piensa en **hilos** o en modelos asíncronos.
* Si lo que más consume tiempo es **calcular**: piensa en **procesos** o en librerías optimizadas.

---

## 33.5 Riesgos y coste de la concurrencia

La concurrencia **no es gratis**. Antes de lanzarte a usar hilos y procesos, ten en cuenta:

1. **Complejidad y bugs difíciles**

   * Condiciones de carrera.
   * Deadlocks (hilos/procesos esperando unos por otros).
   * Errores que se manifiestan solo bajo cierta carga o en producción.

2. **Sobrecostes de creación y comunicación**

   * Crear muchos hilos/procesos muy pequeños puede ser más lento que hacer todo secuencialmente.
   * En `multiprocessing`, cada envío de datos entre procesos implica serialización (pickle).

3. **Debugging más difícil**

   * Stack traces menos claros.
   * Errores que desaparecen al agregar prints o logs.

4. **No siempre acelera**

   * Hay scripts donde el cuello de botella es la base de datos, la red o algún servicio externo que ya está saturado; más concurrencia solo empeora las cosas.
   * Para scripts pequeños, el coste de coordinar hilos/procesos puede superar las ganancias.

Por eso, es clave **medir antes y después** (con `time`, `timeit`, perfiles simples) en lugar de asumir que la concurrencia siempre ayuda.

---

## 33.6 Cuándo realmente conviene usar hilos o procesos

Resumiendo:

### Usa hilos (`threading`) cuando:

* Tus tareas son principalmente IO-bound (descargas HTTP, lectura/escritura de archivos, llamadas a APIs remotas).
* Quieres mantener una interfaz reactiva (por ejemplo, una GUI) mientras se hacen operaciones de I/O.
* La lógica compartida no requiere demasiada sincronización compleja (o puedes aislar bien los datos de cada hilo).

### Usa procesos (`multiprocessing`) cuando:

* Tus tareas son claramente CPU-bound y quieres usar todos los núcleos.
* Cada unidad de trabajo puede definirse como “toma estos datos y devuelve un resultado” sin compartir mucho estado.
* Estás dispuesto a asumir el coste de serialización de datos entre procesos.

### No uses concurrencia cuando:

* El script es pequeño y se ejecuta rápido: la complejidad no compensa.
* El cuello de botella está en un recurso externo que no puedes acelerar (por ejemplo, una API con límites estrictos).
* No puedes testear ni monitorear bien el comportamiento bajo carga.

---

## 33.7 Resumen del capítulo

En este capítulo:

* Aprendiste a distinguir entre tareas **CPU-bound** (cálculo intenso) e **IO-bound** (espera de I/O), clave para elegir la herramienta de concurrencia adecuada.
* Conociste el módulo `threading` y cómo crear hilos para solapar operaciones de entrada/salida, incluyendo el uso de `Thread.start`, `join` y el patrón habitual `getLogger(__name__)` + logging si lo combinas con capítulos anteriores.
* Viste que los hilos comparten memoria y cómo esto puede provocar condiciones de carrera, para lo cual introdujimos `threading.Lock` y el patrón `with lock:`.
* Entendiste el papel del **GIL**: limita el paralelismo real de CPU en hilos dentro de un mismo proceso, por lo que son más adecuados para IO-bound.
* Exploraste el módulo `multiprocessing`: creación de procesos (`Process`), paralelismo real en CPU y uso de `Pool.map` para distribuir trabajo pesado entre varios núcleos.
* Analizaste los riesgos: complejidad, errores difíciles de depurar, overhead de creación/comunicación y situaciones donde la concurrencia no solo no ayuda, sino que empeora el rendimiento.
* Terminaste con criterios prácticos para decidir cuándo usar hilos, cuándo procesos y cuándo mantener el código secuencial.

---

# Capítulo 34

## Concurrencia II: programación asíncrona

En el capítulo anterior viste hilos y procesos: distintas formas de ejecutar tareas de forma concurrente. En este capítulo entraremos en otro modelo muy importante en Python moderno: la **programación asíncrona** con `async`/`await` y `asyncio`.

El objetivo es que entiendas:

* Qué significa que una función sea asíncrona.
* Qué es el **bucle de eventos** y cómo coordina muchas tareas a la vez.
* Cómo usar `asyncio` para lanzar y coordinar coroutines.
* En qué se diferencia este modelo de los hilos tradicionales.
* Cómo escribir un pequeño servidor asíncrono que atiende múltiples conexiones sin bloquearse.

No se trata solo de “otra manera de hacer concurrencia”, sino de un patrón muy eficaz para aplicaciones de red, APIs, bots, scrapers y servicios que manejan muchas conexiones simultáneas.

---

## 34.1 ¿Qué es `async`/`await` y qué problema resuelve?

La programación asíncrona en Python gira alrededor de las **coroutines**: funciones que pueden pausarse mientras esperan I/O y ceder el control a otras tareas, sin bloquear el hilo.

Una función asíncrona se define así:

```python
async def mi_funcion():
    return 42
```

Y se llama con `await`:

```python
resultado = await mi_funcion()
```

Puntos clave:

* `async def` define una **coroutine**: no se ejecuta inmediatamente, sino que devuelve un objeto coroutine.
* `await` indica un punto donde la ejecución puede “ceder” el control al bucle de eventos mientras espera la finalización de otra coroutine o tarea asíncrona.
* Todo esto ocurre dentro de un hilo, coordinado por un **event loop** (bucle de eventos) que decide qué coroutine corre en cada momento.

Este modelo es especialmente bueno para tareas **IO-bound** con muchas conexiones simultáneas (servidores web, clientes de APIs, sockets, etc.), porque evita tener cientos o miles de hilos bloqueados esperando respuestas.

---

## 34.2 El bucle de eventos (`event loop`)

El **bucle de eventos** es el “orquestador” de la programación asíncrona:

* Mantiene una cola de tareas pendientes.
* Ejecuta partes de cada coroutine hasta que llegan a un `await`.
* Cuando una coroutine hace `await` sobre una operación de I/O asíncrona, el bucle registra el “evento” (por ejemplo, socket listo para lectura) y mientras tanto da tiempo a otras coroutines.
* Cuando el evento se completa, la coroutine se reanuda justo después del `await`.

La idea es similar a un “gestor de tareas” que va alternando entre muchas unidades de trabajo, pero todo dentro de un único hilo de ejecución (salvo casos especiales).

En Python, el módulo central para esto es **`asyncio`**.

---

## 34.3 Primer ejemplo con `asyncio`: tareas concurrentes

Veamos un ejemplo simple de tareas que “duermen” de forma asíncrona. Usaremos `asyncio.sleep`, que simula una espera no bloqueante.

```python
# async_basico.py

import asyncio

async def tarea(nombre: str, segundos: int):
    print(f"[{nombre}] Inicio, durmiendo {segundos} s...")
    await asyncio.sleep(segundos)
    print(f"[{nombre}] Fin tras {segundos} s.")


async def main():
    # Crear tres tareas concurrentes
    t1 = asyncio.create_task(tarea("Tarea 1", 3))
    t2 = asyncio.create_task(tarea("Tarea 2", 1))
    t3 = asyncio.create_task(tarea("Tarea 3", 2))

    print("Tareas lanzadas, esperando a que terminen...")
    await t1
    await t2
    await t3
    print("Todas las tareas terminaron.")


if __name__ == "__main__":
    asyncio.run(main())
```

Observa:

* `async def tarea(...)` define una coroutine.
* Dentro, `await asyncio.sleep(segundos)` marca un punto en el que la coroutine se suspende sin bloquear el hilo.
* `asyncio.create_task(...)` registra la coroutine en el bucle de eventos como una tarea programada.
* `await t1` (y las demás) esperan a que la tarea finalice.

El tiempo total será aproximadamente el de la tarea más lenta (3 segundos), no la suma (3 + 1 + 2), porque el bucle de eventos solapa las esperas.

---

## 34.4 Comparación con hilos tradicionales

Hilos (`threading`):

* Varios hilos dentro de un proceso.
* Cada hilo puede bloquearse en I/O, mientras otros avanzan.
* Comparten memoria, con riesgo de condiciones de carrera.
* En Python, el GIL limita el paralelismo real de CPU.

Programación asíncrona (`asyncio`):

* Típicamente un solo hilo con un bucle de eventos.
* No bloquea el hilo cuando espera I/O; en su lugar, “cede” con `await`.
* Menos problemas de sincronización, porque todo se ejecuta en un único hilo (aunque hay que cuidar recursos compartidos lógicamente).
* Ideal para muchos sockets/conexiones abiertas con latencias.

Desventajas de `asyncio`:

* Requiere que toda la “cadena” de código sea asíncrona (cualquier llamada lenta debe ser `await`able).
* No acelera tareas CPU-bound (al igual que los hilos, necesitas procesos o librerías nativas para eso).
* Cambia el estilo de programación: necesitas pensar en términos de coroutines y `await`.

---

## 34.5 Ejecutar varias coroutines con `asyncio.gather`

Cuando quieres esperar a varias coroutines en paralelo, `asyncio.gather` simplifica el patrón:

```python
# async_gather.py

import asyncio

async def tarea(nombre: str, segundos: int):
    print(f"[{nombre}] Inicio")
    await asyncio.sleep(segundos)
    print(f"[{nombre}] Fin")
    return nombre, segundos

async def main():
    resultados = await asyncio.gather(
        tarea("A", 2),
        tarea("B", 1),
        tarea("C", 3),
    )
    print("Resultados:", resultados)


if __name__ == "__main__":
    asyncio.run(main())
```

`asyncio.gather(...)`:

* Lanza todas las coroutines en paralelo.
* Espera a que todas terminen.
* Devuelve una lista con los resultados en el mismo orden en que se pasaron.

Este patrón es muy común para descargar múltiples URLs, hacer varias consultas a APIs, etc.

---

## 34.6 Servidor TCP asíncrono con `asyncio`

Veamos ahora un ejemplo más interesante: un **servidor asíncrono** TCP que maneja múltiples conexiones sin bloquearse.

Usaremos `asyncio.start_server`, que nos permite definir una coroutine para manejar cada cliente.

La idea:

* El servidor escucha en un puerto.
* Cada vez que un cliente se conecta, el bucle de eventos crea una nueva tarea para manejar esa conexión.
* Cada handler lee datos, responde y puede seguir atendiendo mientras otras conexiones también se procesan.

### 34.6.1 Servidor “eco” asíncrono

Este servidor devolverá al cliente lo que reciba, en mayúsculas, hasta que el cliente se desconecte.

```python
# servidor_async.py

import asyncio

async def manejar_cliente(reader: asyncio.StreamReader, writer: asyncio.StreamWriter):
    addr = writer.get_extra_info("peername")
    print(f"[+] Nueva conexión desde {addr}")

    try:
        while True:
            data = await reader.readline()
            if not data:
                # Cliente cerró la conexión
                print(f"[-] Conexión cerrada por {addr}")
                break

            mensaje = data.decode().rstrip("\n")
            print(f"[{addr}] Mensaje recibido: {mensaje!r}")

            respuesta = mensaje.upper() + "\n"
            writer.write(respuesta.encode())
            await writer.drain()  # asegura que la data se envió

    except asyncio.CancelledError:
        print(f"[!] Handler cancelado para {addr}")
        raise
    finally:
        writer.close()
        await writer.wait_closed()
        print(f"[=] Conexión finalizada con {addr}")


async def main():
    servidor = await asyncio.start_server(
        manejar_cliente,
        host="127.0.0.1",
        port=8888,
    )

    direcciones = ", ".join(str(sock.getsockname()) for sock in servidor.sockets)
    print(f"Servidor escuchando en {direcciones}")

    async with servidor:
        await servidor.serve_forever()


if __name__ == "__main__":
    asyncio.run(main())
```

Puntos importantes:

* `start_server` recibe la coroutine `manejar_cliente` como callback.
* Esta coroutine recibe dos objetos:

  * `reader`: para leer bytes desde el cliente (corrutina `reader.readline`, `reader.read`, etc.).
  * `writer`: para enviar bytes a ese cliente (`writer.write`, `writer.drain`).
* Cada cliente se maneja en su propia tarea asíncrona, pero todas comparten el mismo bucle de eventos y el mismo hilo, sin bloquearse mutuamente cuando hacen `await`.

Puedes probarlo con `telnet` o `nc`:

```bash
python servidor_async.py
# En otra terminal:
nc 127.0.0.1 8888
hola mundo
HOLA MUNDO
adios
ADIOS
```

Abre varias terminales y conecta varias sesiones; verás cómo el servidor responde a todas sin bloquearse.

---

## 34.7 Uso combinado con código síncrono

En una aplicación real, tendrás mezclas de:

* Código síncrono “normal” (funciones que hacen cálculos rápidos).
* Llamadas asíncronas (I/O de red, por ejemplo).

Reglas prácticas:

1. Las funciones asíncronas se definen con `async def` y se llaman con `await`.
2. Solo puedes usar `await` dentro de otras funciones `async`.
3. El punto de entrada principal suele ser `asyncio.run(main())`.
4. Si tienes una función lenta que es puramente CPU-bound y no hay versión asíncrona, puedes:

   * Aceptar que bloquea el bucle (si es algo rápido).
   * O ejecutarla en un pool de hilos/procesos con `run_in_executor` o similares, delegando la carga.

Ejemplo de integración mínima:

```python
import asyncio
import time

def tarea_bloqueante():
    print("Inicio tarea bloqueante")
    time.sleep(2)  # bloquea el hilo
    print("Fin tarea bloqueante")
    return 42

async def main():
    loop = asyncio.get_running_loop()
    # Ejecutar tarea_bloqueante en un hilo aparte
    resultado = await loop.run_in_executor(None, tarea_bloqueante)
    print("Resultado:", resultado)

if __name__ == "__main__":
    asyncio.run(main())
```

Aquí usamos un **executor** (pool de hilos por defecto) para que la función bloqueante no detenga el bucle de eventos principal.

---

## 34.8 Ventajas y límites del modelo asíncrono

Ventajas principales:

* Excelente para aplicaciones de red con muchas conexiones concurrentes (servidores HTTP, websockets, bots, proxies, scrapers masivos).
* Permite escribir código “lineal” (con `await`) en lugar de callbacks anidados.
* Generalmente consume menos memoria y recursos que lanzar cientos de hilos.

Límites y precauciones:

* No acelera cálculos CPU-bound por sí mismo (sigues en un solo hilo).
* Necesitas que las librerías que usas sean compatibles con `asyncio` (por ejemplo, usar clientes HTTP asíncronos como `aiohttp` en lugar de `requests`).
* El cambio de mentalidad puede ser importante: necesitas entender bien qué operaciones son bloqueantes y cuáles son asíncronas.

---

## 34.9 Resumen del capítulo

En este capítulo:

* Comprendiste el modelo de **programación asíncrona** basado en `async`/`await`: funciones que pueden suspenderse en puntos de espera de I/O y ceder el control al bucle de eventos.
* Conociste el rol del **event loop** de `asyncio`, que coordina múltiples coroutines dentro de un único hilo, permitiendo manejar muchas tareas IO-bound sin bloquearse.
* Practicaste ejemplos básicos con coroutines, `asyncio.sleep`, `asyncio.create_task` y `asyncio.gather`, viendo cómo se ejecutan varias tareas en paralelo lógico.
* Comparaste este modelo con los hilos clásicos: menos problemas de sincronización, mejor adaptación a cargas de red masivas, pero sin paralelismo real de CPU.
* Implementaste un **servidor TCP asíncrono** usando `asyncio.start_server`, capaz de atender múltiples conexiones a la vez sin necesidad de lanzar un hilo por cliente.
* Viste cómo combinar código síncrono y asíncrono, incluyendo el uso de `run_in_executor` para delegar tareas bloqueantes a hilos sin detener el bucle de eventos.
* Identificaste las fortalezas y límites del modelo asíncrono: ideal para I/O de alto volumen, no suficiente por sí mismo para cargas puramente CPU-bound, y dependiente de librerías compatibles.

---

# Capítulo 35

## Redes: sockets y protocolos básicos

Hasta ahora has trabajado con archivos, bases de datos y procesos locales. Pero casi todo el software real hoy habla con **otros programas** a través de una red: APIs, servicios internos, microservicios, bases de datos remotas, etc. Para entender qué hay “debajo” de HTTP, REST, websockets y compañía, necesitas conocer los **sockets**.

En este capítulo veremos:

* Modelo cliente-servidor, IP y puertos.
* Sockets TCP y UDP en Python.
* Envío y recepción de mensajes.
* Construcción de un chat mínimo en consola para visualizar cómo viajan los datos.

No vamos a cubrir todo el stack de red, pero sí lo suficiente para que entiendas qué ocurre cuando tu script se conecta a “otro lado”.

---

## 35.1 Modelo cliente-servidor, IP y puertos

En la mayoría de las aplicaciones de red se sigue el modelo **cliente-servidor**:

* El **servidor**:

  * Está “escuchando” en una IP y un puerto concretos.
  * Acepta conexiones entrantes.
  * Responde a peticiones (por ejemplo, una API HTTP, un servidor de juego, un chat).

* El **cliente**:

  * Inicia la conexión hacia la IP y el puerto del servidor.
  * Envía peticiones y recibe respuestas.

Conceptos básicos:

* **IP**: dirección del host (física o virtual). Ejemplos:

  * `127.0.0.1` → loopback (tu propia máquina).
  * `192.168.0.10` → red local.
* **Puerto**: número que identifica un servicio específico en esa IP (0–65535). Ejemplos:

  * 80 → HTTP clásico.
  * 443 → HTTPS.
  * 22 → SSH.
  * Tú puedes usar, por ejemplo, 5000, 8000, 8888 para pruebas.

Al final, cliente y servidor se comunican mediante **paquetes** que contienen datos binarios. Los sockets en Python son la abstracción para abrir, leer y escribir esos canales.

---

## 35.2 Sockets en Python: TCP vs UDP

En Python trabajas con el módulo `socket`.

Tipos principales:

* **TCP (SOCK_STREAM)**:

  * Orientado a conexión.
  * Garantiza entrega en orden y sin duplicados.
  * Útil para la mayoría de protocolos de alto nivel (HTTP, chat, etc.).

* **UDP (SOCK_DGRAM)**:

  * No orientado a conexión.
  * No garantiza entrega ni orden (pueden perderse paquetes).
  * Muy ligero; útil para streaming, juegos en tiempo real, DNS, etc.

Creación básica:

```python
import socket

# Socket TCP
sock_tcp = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Socket UDP
sock_udp = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
```

`AF_INET` indica IPv4. Para IPv6 existe `AF_INET6`.

---

## 35.3 Sockets TCP: ejemplo eco (servidor y cliente)

Empezaremos con un servidor **eco**: lo que el cliente envía, el servidor lo devuelve.

### 35.3.1 Servidor TCP eco

```python
# servidor_tcp_eco.py

import socket

HOST = "127.0.0.1"  # Dirección local
PORT = 5000         # Puerto de escucha

def main():
    # Crear socket TCP
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        # Permitir reusar el puerto rápidamente
        s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

        # Asociar a IP y puerto
        s.bind((HOST, PORT))

        # Poner el socket a escuchar conexiones entrantes
        s.listen()
        print(f"Servidor escuchando en {HOST}:{PORT}")

        while True:
            # Aceptar una nueva conexión
            conn, addr = s.accept()
            print(f"Conexión establecida desde {addr}")

            with conn:
                while True:
                    data = conn.recv(1024)  # recibir hasta 1024 bytes
                    if not data:
                        print("Cliente cerró la conexión.")
                        break
                    mensaje = data.decode("utf-8").rstrip("\n")
                    print(f"Recibido: {mensaje!r}")
                    respuesta = (mensaje.upper() + "\n").encode("utf-8")
                    conn.sendall(respuesta)

if __name__ == "__main__":
    main()
```

Puntos clave:

* `bind((HOST, PORT))` asocia el socket a esa dirección.
* `listen()` lo convierte en servidor.
* `accept()` bloquea hasta que un cliente se conecta.
* `recv(1024)` lee bytes; `sendall` envía todos los bytes.

### 35.3.2 Cliente TCP eco

```python
# cliente_tcp_eco.py

import socket

HOST = "127.0.0.1"
PORT = 5000

def main():
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        # Conexión al servidor
        s.connect((HOST, PORT))
        print(f"Conectado a {HOST}:{PORT}")

        while True:
            mensaje = input("Mensaje (enter vacío para salir): ")
            if not mensaje:
                break

            s.sendall((mensaje + "\n").encode("utf-8"))
            data = s.recv(1024)
            if not data:
                print("Servidor cerró la conexión.")
                break

            print("Respuesta:", data.decode("utf-8").rstrip("\n"))

if __name__ == "__main__":
    main()
```

Prueba:

1. Ejecuta `servidor_tcp_eco.py`.
2. En otra terminal, ejecuta `cliente_tcp_eco.py`.
3. Escribe mensajes y observa cómo el servidor los devuelve en mayúsculas.

---

## 35.4 Sockets UDP: envío y recepción sin conexión

Con UDP no hay `connect` ni `accept` en el mismo sentido. Cada datagrama incluye la dirección de origen/destino.

### 35.4.1 Servidor UDP eco

```python
# servidor_udp_eco.py

import socket

HOST = "127.0.0.1"
PORT = 6000

def main():
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
        s.bind((HOST, PORT))
        print(f"Servidor UDP en {HOST}:{PORT}")

        while True:
            data, addr = s.recvfrom(1024)
            mensaje = data.decode("utf-8")
            print(f"Recibido de {addr}: {mensaje!r}")
            s.sendto(data.upper(), addr)

if __name__ == "__main__":
    main()
```

### 35.4.2 Cliente UDP eco

```python
# cliente_udp_eco.py

import socket

HOST = "127.0.0.1"
PORT = 6000

def main():
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
        while True:
            mensaje = input("Mensaje (enter vacío para salir): ")
            if not mensaje:
                break
            s.sendto(mensaje.encode("utf-8"), (HOST, PORT))
            data, addr = s.recvfrom(1024)
            print(f"Respuesta desde {addr}: {data.decode('utf-8')}")

if __name__ == "__main__":
    main()
```

Diferencias:

* No existe `listen` ni `accept`; `bind` y luego `recvfrom`.
* No hay “sesión” establecida: cada mensaje es independiente.
* Si se pierde un datagrama, UDP no lo reenvía; la aplicación debería manejarlo.

---

## 35.5 Construcción de un chat mínimo en consola

Ahora que ya conoces TCP, vamos a construir un **chat muy simple**:

* Un servidor central que acepta múltiples clientes.
* Cada vez que un cliente envía un mensaje, el servidor lo reenvía a todos los demás.
* Se usa texto plano sobre TCP y threads para gestionar varios clientes.

No es un sistema de producción: solo es un laboratorio para entender cómo viajan los datos.

### 35.5.1 Diseño básico

Servidor:

1. Escucha en un puerto.
2. Por cada cliente que se conecta, crea un hilo que:

   * Lee mensajes del cliente.
   * Los reenvía al resto de clientes conectados.
3. Mantiene una lista (o conjunto) de sockets activos.

Cliente:

1. Se conecta al servidor.
2. Un hilo se encarga de leer mensajes del servidor y mostrarlos en consola.
3. El hilo principal se queda leyendo `input()` y enviando lo que el usuario escribe.

### 35.5.2 Servidor de chat (TCP + threads)

```python
# chat_servidor.py

import socket
import threading

HOST = "127.0.0.1"
PORT = 7000

clientes = set()
lock_clientes = threading.Lock()

def broadcast(mensaje: str, origen: socket.socket):
    """Enviar mensaje a todos los clientes menos al origen."""
    with lock_clientes:
        for c in list(clientes):
            if c is origen:
                continue
            try:
                c.sendall(mensaje.encode("utf-8"))
            except OSError:
                # Socket roto, lo eliminamos
                clientes.remove(c)

def manejar_cliente(conn: socket.socket, addr):
    print(f"[+] Cliente conectado desde {addr}")
    with lock_clientes:
        clientes.add(conn)

    try:
        while True:
            data = conn.recv(1024)
            if not data:
                print(f"[-] Cliente desconectado: {addr}")
                break
            texto = data.decode("utf-8").rstrip("\n")
            print(f"[{addr}] {texto}")
            broadcast(f"[{addr}] {texto}\n", conn)
    finally:
        with lock_clientes:
            if conn in clientes:
                clientes.remove(conn)
        conn.close()

def main():
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        s.bind((HOST, PORT))
        s.listen()
        print(f"Servidor de chat escuchando en {HOST}:{PORT}")

        while True:
            conn, addr = s.accept()
            hilo = threading.Thread(
                target=manejar_cliente,
                args=(conn, addr),
                daemon=True,
            )
            hilo.start()

if __name__ == "__main__":
    main()
```

Notas:

* `clientes` es un conjunto global de sockets.
* `lock_clientes` evita condiciones de carrera al modificar el conjunto desde varios hilos.
* `broadcast` envía el mensaje a todos menos al que lo originó.
* Cada cliente se maneja en un hilo separado con `manejar_cliente`.

### 35.5.3 Cliente de chat (TCP + threads)

```python
# chat_cliente.py

import socket
import threading
import sys

HOST = "127.0.0.1"
PORT = 7000

def recibir_mensajes(sock: socket.socket):
    """Hilo que recibe mensajes del servidor y los muestra."""
    try:
        while True:
            data = sock.recv(1024)
            if not data:
                print("\n[Servidor desconectado]")
                break
            sys.stdout.write("\n" + data.decode("utf-8"))
            sys.stdout.flush()
            # Reimprimir el prompt
            sys.stdout.write("> ")
            sys.stdout.flush()
    except OSError:
        pass

def main():
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.connect((HOST, PORT))
        print(f"Conectado al chat en {HOST}:{PORT}")
        print("Escribe mensajes y presiona Enter. Ctrl+C para salir.")

        hilo_receptor = threading.Thread(
            target=recibir_mensajes,
            args=(s,),
            daemon=True,
        )
        hilo_receptor.start()

        try:
            while True:
                mensaje = input("> ")
                if not mensaje:
                    continue
                s.sendall((mensaje + "\n").encode("utf-8"))
        except (KeyboardInterrupt, EOFError):
            print("\nSaliendo del chat...")

if __name__ == "__main__":
    main()
```

Prueba:

1. Ejecuta `chat_servidor.py`.
2. Abre dos o más terminales y ejecuta `chat_cliente.py` en cada una.
3. Escribe mensajes; verás cómo el servidor los reenvía entre clientes.

Esto es una versión mínima: sin autenticación, sin alias de usuario, sin manejo de errores sofisticado. Pero te permite **ver el flujo de datos**:

* Cliente envía texto.
* Servidor recibe, imprime y reenvía.
* Otros clientes reciben y muestran.

---

## 35.6 Buenas prácticas y riesgos

Trabajar a bajo nivel con sockets implica ciertas responsabilidades:

1. **Siempre valida datos**
   No asumas que el otro lado se comporta bien. Podría enviar mensajes corruptos, demasiado largos o mal formados.

2. **Controla el tamaño de los buffers**
   `recv(1024)` es razonable para pruebas, pero en producción conviene protocolos bien definidos (longitud + payload, delimitadores claros, etc.).

3. **Cierra sockets correctamente**
   Usa `with` o `try/finally` para garantizar que se cierran conexiones.

4. **Evita bloquear la interfaz de usuario**
   Si alguna vez haces GUIs, nunca llames a `recv` directamente en el hilo principal; usa hilos, procesos o programación asíncrona (`asyncio`), como viste en capítulos anteriores.

5. **Usa protocolos de más alto nivel cuando sea posible**
   Por ejemplo, HTTP con `requests` o `aiohttp`, websockets, gRPC, etc. Los sockets crudos son ideales para aprender y para casos muy específicos, pero la mayoría de las aplicaciones reales se construyen sobre protocolos ya definidos.

---

## 35.7 Resumen del capítulo

En este capítulo:

* Comprendiste el modelo **cliente-servidor**, el papel de las direcciones IP y los puertos como “coordenadas” de servicios en la red.
* Viste la diferencia entre sockets **TCP** (orientados a conexión, fiables) y **UDP** (no orientados a conexión, sin garantía de entrega), y cuándo conviene cada uno.
* Implementaste un servidor y cliente TCP de eco, usando `socket`, `bind`, `listen`, `accept`, `connect`, `recv` y `sendall`.
* Practicaste con un servidor y cliente UDP de eco, usando `recvfrom` y `sendto`, viendo que no se establece una sesión persistente.
* Construiste un **chat mínimo en consola** usando sockets TCP y hilos, donde un servidor central reenvía mensajes entre múltiples clientes.
* Revisaste buenas prácticas y riesgos al trabajar directamente con sockets: validación de datos, cierre de conexiones, manejo de buffers y preferencia por protocolos de nivel superior cuando el problema lo permite.

---

# Capítulo 36

## Interfaces gráficas I: Tkinter esencial

Hasta ahora tus programas han vivido en la consola: texto que entra, texto que sale. Sin embargo, muchos usuarios no técnicos esperan ventanas, botones y campos de texto. En este capítulo vas a dar el salto a las **interfaces gráficas** usando **Tkinter**, que viene incluido en la biblioteca estándar de Python.

Verás:

* Cómo crear una ventana básica.
* Widgets esenciales: `Label`, `Button`, `Entry`.
* Layout con `pack` y una introducción a `grid`.
* Eventos y callbacks: qué pasa cuando se hace clic en un botón.
* Un mini-proyecto completo: una calculadora gráfica sencilla.

El objetivo es que puedas construir pequeñas herramientas visuales para usar tú mismo o compartir con otras personas.

---

## 36.1 ¿Qué es Tkinter y cómo empezar?

**Tkinter** es el binding de Python a la biblioteca gráfica Tk. Ventajas:

* Viene con Python (no hay que instalar nada adicional en la mayoría de los casos).
* Es suficiente para utilidades sencillas y didácticas.
* Funciona en Windows, Linux y macOS.

Para empezar, en casi todos los ejemplos verás la misma estructura básica:

1. Crear la “aplicación” raíz (`Tk`).
2. Crear y configurar widgets (botones, etiquetas, etc.).
3. Decirle a Tkinter que entre en su bucle principal (`mainloop`).

Ejemplo mínimo:

```python
# hola_tkinter.py

import tkinter as tk

def main():
    ventana = tk.Tk()
    ventana.title("Hola Tkinter")
    ventana.geometry("300x200")  # ancho x alto en píxeles

    etiqueta = tk.Label(ventana, text="Hola, mundo gráfico con Tkinter")
    etiqueta.pack(pady=20)

    ventana.mainloop()

if __name__ == "__main__":
    main()
```

Explicación:

* `tk.Tk()` crea la ventana principal.
* `title` establece el título.
* `geometry` define el tamaño inicial.
* `Label` muestra texto.
* `pack()` indica a Tkinter que coloque el widget en la ventana (usaremos más sobre layout a continuación).
* `mainloop()` inicia el bucle de eventos; el programa espera clicks, teclas, etc.

---

## 36.2 Widgets básicos: Label, Button, Entry

### 36.2.1 Label (etiquetas de texto)

`Label` muestra texto estático o dinámico:

```python
etiqueta = tk.Label(ventana, text="Introduce tu nombre:")
etiqueta.pack()
```

Parámetros habituales:

* `text`: texto a mostrar.
* `font`: fuente (por ejemplo, `("Arial", 12)` ).
* `fg` / `bg`: colores de texto y fondo.
* `padx`, `pady`: padding interno.

Puedes actualizar su texto en tiempo de ejecución:

```python
etiqueta.config(text="Texto cambiado")
```

---

### 36.2.2 Entry (campos de texto de una línea)

`Entry` es un campo de entrada de texto:

```python
entrada = tk.Entry(ventana)
entrada.pack()

# Obtener el contenido:
valor = entrada.get()

# Establecer contenido:
entrada.delete(0, tk.END)
entrada.insert(0, "nuevo texto")
```

* `get()` devuelve el texto actual.
* `delete(0, tk.END)` borra todo.
* `insert(posición, texto)` inserta texto en una posición dada (0 = inicio).

---

### 36.2.3 Button (botones)

`Button` dispara una función cuando se hace clic:

```python
def saludar():
    nombre = entrada.get()
    etiqueta_resultado.config(text=f"Hola, {nombre}")

boton = tk.Button(ventana, text="Saludar", command=saludar)
boton.pack()
```

* `command` recibe una **función sin paréntesis** (la callback).
* Cuando el usuario hace clic, Tkinter llama a esa función.

Ejemplo sencillo combinando los tres widgets:

```python
# saludo_gui.py

import tkinter as tk

def main():
    ventana = tk.Tk()
    ventana.title("Saludo")

    tk.Label(ventana, text="Tu nombre:").pack(pady=5)

    entrada = tk.Entry(ventana)
    entrada.pack(pady=5)

    etiqueta_resultado = tk.Label(ventana, text="")
    etiqueta_resultado.pack(pady=10)

    def saludar():
        nombre = entrada.get().strip()
        if nombre:
            etiqueta_resultado.config(text=f"Hola, {nombre}")
        else:
            etiqueta_resultado.config(text="Escribe un nombre primero.")

    tk.Button(ventana, text="Saludar", command=saludar).pack(pady=5)

    ventana.mainloop()

if __name__ == "__main__":
    main()
```

---

## 36.3 Layout: `pack` y una introducción a `grid`

Tkinter tiene varios “managers” de layout. Los más usados:

* `pack`: coloca widgets uno debajo de otro (por defecto) o uno al lado de otro.
* `grid`: organiza widgets en filas y columnas.
* `place`: posicionamiento absoluto (menos recomendable en general).

### 36.3.1 `pack`: apilar y alinear

Con `pack` puedes apilar y alinear:

```python
tk.Label(ventana, text="Arriba").pack(side="top")
tk.Label(ventana, text="Abajo").pack(side="bottom")
tk.Label(ventana, text="Izquierda").pack(side="left")
tk.Label(ventana, text="Derecha").pack(side="right")
```

Opciones útiles:

* `side="top" | "bottom" | "left" | "right"`
* `fill="x" | "y" | "both"` para expandirse.
* `expand=True` para ocupar espacio extra.

---

### 36.3.2 `grid`: filas y columnas (ideal para formularios)

Para formularios y calculadoras, `grid` suele ser más cómodo:

```python
# grid_basico.py

import tkinter as tk

def main():
    ventana = tk.Tk()
    ventana.title("Ejemplo grid")

    tk.Label(ventana, text="Usuario:").grid(row=0, column=0, sticky="e", padx=5, pady=5)
    entrada_usuario = tk.Entry(ventana)
    entrada_usuario.grid(row=0, column=1, padx=5, pady=5)

    tk.Label(ventana, text="Contraseña:").grid(row=1, column=0, sticky="e", padx=5, pady=5)
    entrada_password = tk.Entry(ventana, show="*")
    entrada_password.grid(row=1, column=1, padx=5, pady=5)

    tk.Button(ventana, text="Entrar").grid(row=2, column=0, columnspan=2, pady=10)

    ventana.mainloop()

if __name__ == "__main__":
    main()
```

Puntos clave:

* `row` / `column`: posición en la rejilla.
* `sticky`: alineación dentro de la celda (`"n"`, `"s"`, `"e"`, `"w"` o combinaciones).
* `columnspan`: cuántas columnas abarca un widget.

Importante: **no mezcles `pack` y `grid` en el mismo contenedor** (la misma ventana o `Frame`), porque genera errores. Puedes combinarlos en distintos `Frame` si lo necesitas.

---

## 36.4 Eventos y callbacks

Tkinter se basa en **eventos**: clicks, teclas, cambios, etc. Ya viste un tipo de evento:

* Click en botón → `command=...`.

Pero también puedes enlazar eventos a widgets usando `bind`:

```python
def al_presionar_enter(evento):
    print("Se presionó Enter en el campo")

entrada.bind("<Return>", al_presionar_enter)
```

Algunos eventos comunes:

* `<Button-1>`: click izquierdo de ratón.
* `<Button-3>`: click derecho.
* `<KeyPress>`: cualquier tecla.
* `<Return>`: tecla Enter.
* `<Escape>`: tecla Esc.

El callback recibe un objeto `event` con información (tecla, posición del ratón, etc.), aunque no siempre lo uses.

Ejemplo:

```python
def mostrar_tecla(event):
    print(f"Tecla: {event.keysym}")

ventana.bind("<KeyPress>", mostrar_tecla)
```

Mientras la ventana tenga el foco, cada tecla mostrará su nombre en la consola.

---

## 36.5 Mini-proyecto: calculadora gráfica sencilla

Vamos a construir una calculadora básica de suma, resta, multiplicación y división. Objetivos:

* Entradas para operandos.
* Botones para las operaciones.
* Label para mostrar el resultado o errores.
* Layout con `grid`.

### 36.5.1 Diseño

Interfaz:

* Fila 0:

  * Label “Número 1” | Entry para número 1
* Fila 1:

  * Label “Número 2” | Entry para número 2
* Fila 2:

  * Botones: `+`, `-`, `*`, `/`
* Fila 3:

  * Label de resultado

### 36.5.2 Implementación completa

```python
# calculadora_gui.py

import tkinter as tk

def main():
    ventana = tk.Tk()
    ventana.title("Calculadora sencilla")

    # --- Fila 0: Número 1 ---
    tk.Label(ventana, text="Número 1:").grid(row=0, column=0, padx=5, pady=5, sticky="e")
    entrada_num1 = tk.Entry(ventana)
    entrada_num1.grid(row=0, column=1, padx=5, pady=5)

    # --- Fila 1: Número 2 ---
    tk.Label(ventana, text="Número 2:").grid(row=1, column=0, padx=5, pady=5, sticky="e")
    entrada_num2 = tk.Entry(ventana)
    entrada_num2.grid(row=1, column=1, padx=5, pady=5)

    # --- Fila 3: Resultado ---
    etiqueta_resultado = tk.Label(ventana, text="Resultado: ")
    etiqueta_resultado.grid(row=3, column=0, columnspan=2, padx=5, pady=10)

    def obtener_operandos():
        """Lee los operandos de las entradas y devuelve dos floats."""
        try:
            a = float(entrada_num1.get())
            b = float(entrada_num2.get())
            return a, b
        except ValueError:
            etiqueta_resultado.config(text="Error: ingresa números válidos.")
            return None, None

    def operar(operador: str):
        a, b = obtener_operandos()
        if a is None or b is None:
            return

        try:
            if operador == "+":
                res = a + b
            elif operador == "-":
                res = a - b
            elif operador == "*":
                res = a * b
            elif operador == "/":
                if b == 0:
                    etiqueta_resultado.config(text="Error: división por cero.")
                    return
                res = a / b
            else:
                etiqueta_resultado.config(text="Operación desconocida.")
                return

            etiqueta_resultado.config(text=f"Resultado: {res}")
        except Exception as e:
            etiqueta_resultado.config(text=f"Error inesperado: {e}")

    # --- Fila 2: Botones de operaciones ---
    botones = [
        ("+", 0),
        ("-", 1),
        ("*", 2),
        ("/", 3),
    ]

    for texto, col in botones:
        tk.Button(
            ventana,
            text=texto,
            width=5,
            command=lambda op=texto: operar(op),
        ).grid(row=2, column=col, padx=3, pady=5)

    # Enfocar la primera entrada por comodidad
    entrada_num1.focus()

    ventana.mainloop()

if __name__ == "__main__":
    main()
```

Aspectos importantes:

* `obtener_operandos` se encarga de leer y validar los números.
* `operar` recibe un símbolo (`+`, `-`, `*`, `/`) y ejecuta la operación correspondiente.
* Manejo básico de errores:

  * Entrada no numérica → mensaje de error.
  * División por cero → mensaje específico.
* Al crear los botones, usamos `lambda op=texto: operar(op)` para capturar el valor correcto de `texto` en cada iteración (truco muy común con lambdas en bucles).

Puedes extender esta calculadora con:

* Teclado numérico de botones.
* Historial de operaciones.
* Atajos de teclado (por ejemplo, Enter para repetir la última operación).

---

## 36.6 Buenas prácticas iniciales con Tkinter

Para que tus GUIs sean mantenibles:

1. **Separa lógica y presentación**

   * No mezcles grandes cálculos dentro de callbacks.
   * Idealmente, la lógica de negocio (por ejemplo, funciones que calculan resultados) vive fuera de las funciones puramente gráficas.

2. **Usa nombres claros de widgets**

   * `entrada_usuario`, `btn_calcular`, `lbl_resultado` son mejores que `e1`, `b2`, etc.

3. **Agrupa con `Frame` cuando la interfaz crezca**

   * Puedes usar `tk.Frame` como contenedores lógicos y aplicar `pack` o `grid` dentro de cada uno.

4. **Evita congelar la interfaz**

   * Operaciones muy largas deben ejecutarse en hilos o procesos separados, o con técnicas asíncronas (como viste en capítulos de concurrencia).
   * Una llamada larga en un callback bloqueará toda la GUI.

5. **Prueba en varias resoluciones**

   * Las GUIs demasiado rígidas se ven mal en pantallas diferentes; utiliza layouts flexibles (`pack` con `expand`, `fill` o `grid` con `sticky`) cuando tenga sentido.

---

## 36.7 Resumen del capítulo

En este capítulo:

* Conociste **Tkinter**, la biblioteca de interfaces gráficas incluida en Python, y aprendiste la estructura básica de una aplicación: crear la ventana raíz, añadir widgets y entrar en el bucle principal (`mainloop`).
* Trabajaste con los widgets esenciales: `Label` (texto), `Entry` (entrada de texto de una línea) y `Button` (acciones con callbacks), además de ver cómo actualizar el contenido de un widget en tiempo de ejecución.
* Aprendiste a usar los gestores de layout `pack` (apilar y alinear widgets) y `grid` (organizar en filas y columnas), con sus opciones más importantes (`side`, `padx`, `pady`, `sticky`, `columnspan`), y la regla de no mezclar ambos en el mismo contenedor.
* Entendiste el modelo basado en eventos de Tkinter: callbacks asociadas a botones (`command=...`) y a eventos de teclado o ratón mediante `bind`, con ejemplos de uso de `<Return>` y `<KeyPress>`.
* Construiste una **calculadora gráfica sencilla** usando `grid`, con entradas para los operandos, botones de operación y una etiqueta de resultado, incluyendo validación de errores (entradas no numéricas, división por cero).
* Incorporaste buenas prácticas iniciales: separar lógica de negocio de la lógica gráfica, nombrar los widgets de forma clara, usar `Frame` para organizar interfaces más complejas y evitar bloquear la interfaz con operaciones largas.

---

# Capítulo 37

## Interfaces gráficas II: GUIs modernas con Qt o similares

Tkinter es perfecto para aprender los fundamentos de las interfaces gráficas, pero sus widgets y estilos se ven algo “clásicos”. Si quieres construir aplicaciones de escritorio modernas, con menús, barras de herramientas, pestañas y cientos de widgets listos, **Qt** es una de las opciones más potentes.

En este capítulo verás:

* Qué son PyQt y PySide, y cómo se relacionan con Qt.
* Cómo crear una ventana principal con menús y área central de texto.
* El concepto de **señales y slots**, núcleo del modelo de eventos en Qt.
* Uso de herramientas visuales de diseño (Qt Designer) con arrastrar y soltar.
* Construcción de una pequeña app de notas con menús, iconos y guardado en disco.

La idea es que termines el capítulo con una aplicación de notas funcional y una idea clara de cómo escalar a proyectos más grandes.

---

## 37.1 PyQt, PySide y Qt: qué es cada cosa

**Qt** es un framework gráfico en C++ que incluye:

* Widgets clásicos (botones, listas, cajas de texto, diálogos estándar).
* Componentes avanzados (árboles, tablas, dock widgets, etc.).
* Soporte multiplataforma (Windows, Linux, macOS).

Para usar Qt desde Python existen fundamentalmente dos bindings:

* **PyQt** (PyQt5, PyQt6): desarrollado por Riverbank.
* **PySide** (PySide2, PySide6): desarrollado por Qt Company.

A efectos prácticos:

* La API es muy similar; muchos ejemplos funcionan casi igual cambiando solo el import.
* PySide6 suele ser una buena opción por su licencia más sencilla para muchos proyectos.

En este capítulo usaremos **PySide6** para los ejemplos, pero casi todo aplica igual a PyQt6; típicamente basta con cambiar:

```python
from PySide6 import QtWidgets
# por
from PyQt6 import QtWidgets
```

---

## 37.2 Instalación básica

Para instalar PySide6:

```bash
pip install PySide6
```

Opcionalmente, podrás instalar herramientas como **Qt Designer** según tu sistema. En muchas instalaciones de Qt viene incluido, o puedes instalar un paquete adicional; el flujo general de trabajo será:

1. Diseñas la interfaz visualmente en Designer.
2. Guardas un archivo `.ui`.
3. Lo cargas desde Python con utilidades que ofrece el binding.

Más adelante comentaremos esa parte; primero, vamos al código.

---

## 37.3 Primera ventana con PySide6

La estructura de una aplicación Qt es parecida a la de Tkinter: creas una **aplicación**, una **ventana** y entras en un **bucle de eventos**.

Ejemplo mínimo:

```python
# ventana_simple.py

import sys
from PySide6.QtWidgets import QApplication, QLabel, QMainWindow


class VentanaPrincipal(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Hola Qt")

        etiqueta = QLabel("Hola desde Qt")
        etiqueta.setMargin(20)

        # En QMainWindow, el widget "central" se pone así:
        self.setCentralWidget(etiqueta)


def main():
    app = QApplication(sys.argv)
    ventana = VentanaPrincipal()
    ventana.resize(400, 200)
    ventana.show()
    sys.exit(app.exec())


if __name__ == "__main__":
    main()
```

Puntos clave:

* `QApplication` gestiona el ciclo de vida de la app.
* `QMainWindow` es una ventana típica de escritorio con:

  * Barra de menú.
  * Barras de herramientas.
  * Barra de estado.
  * Un widget central.
* `setCentralWidget` coloca el contenido principal.
* `app.exec()` entra en el bucle de eventos.

---

## 37.4 Señales y slots: el modelo de eventos de Qt

Qt usa el modelo de **señales y slots**:

* Un widget **emite señales** cuando ocurre algo (por ejemplo, un botón emite `clicked`).
* Tú conectas esa señal con una función (slot) que se ejecuta cuando el evento ocurre.

En Python se ve así:

```python
from PySide6.QtWidgets import QPushButton

boton = QPushButton("Haz clic")

def al_hacer_click():
    print("Botón pulsado")

boton.clicked.connect(al_hacer_click)
```

Aquí:

* `clicked` es una señal que no lleva parámetros.
* `connect` enlaza la señal con el slot `al_hacer_click`.

Si la señal lleva parámetros, tu función debe aceptarlos. Por ejemplo, en algunos casos la señal pasa `checked: bool` si el botón es de tipo “toggle”.

Este modelo es muy flexible: puedes conectar múltiples señales a un mismo slot, o una señal a varios slots.

---

## 37.5 Diseño visual con Qt Designer y archivos `.ui`

Crear interfaces complejas a mano es tedioso. Por eso Qt incluye **Qt Designer**, una herramienta visual de arrastrar y soltar:

1. Abres Designer y eliges una plantilla (por ejemplo, “Main Window”).
2. Arrastras widgets desde la paleta (botones, campos de texto, menús, layouts).
3. Configuras propiedades (texto, fuentes, iconos, nombres de objeto).
4. Guardas el diseño como `mi_ventana.ui`.

Desde Python, tienes dos enfoques:

* **Cargar el `.ui` en tiempo de ejecución**:

  ```python
  from PySide6 import QtWidgets, QtUiTools

  class Ventana(QtWidgets.QMainWindow):
      def __init__(self):
          super().__init__()
          loader = QtUiTools.QUiLoader()
          ui_file = QtCore.QFile("mi_ventana.ui")
          ui_file.open(QtCore.QFile.ReadOnly)
          self.ui = loader.load(ui_file, self)
          ui_file.close()
          # self.ui es el widget raíz diseñado en Qt Designer
  ```

* **Convertir el `.ui` a código Python** con una herramienta de línea de comandos (p. ej. `pyside6-uic`), y luego importar la clase generada.

En este libro no entraremos en todos los detalles de Designer, pero quédate con la idea: puedes diseñar visualmente y luego conectar señales, slots y lógica desde tu código.

Para nuestro mini-proyecto de notas, construiremos la interfaz directamente en código para mantener el ejemplo autocontenido, pero podrías replicarla en Designer fácilmente.

---

## 37.6 Mini-proyecto: app de notas con menús e iconos

Vamos a construir una aplicación sencilla de notas:

* Área central de texto (como un bloc de notas básico).
* Menú “Archivo” con acciones:

  * Nuevo
  * Abrir
  * Guardar como…
  * Salir
* Uso de iconos (si los tienes disponibles) para las acciones.
* Diálogos estándar para abrir y guardar archivos.
* Barra de estado con mensajes contextuales.

### 37.6.1 Diseño general

Usaremos:

* `QMainWindow` como ventana principal.
* `QTextEdit` como widget central de edición.
* `QAction` para las opciones del menú (y opcionalmente toolbar).
* `QFileDialog` para abrir/guardar.
* `QMessageBox` para avisos.

Estructura de la clase principal:

* Atributos:

  * `self.editor`: el `QTextEdit`.
  * `self.ruta_actual`: ruta del archivo abierto/guardado (o `None` si es nuevo).
* Métodos:

  * `nuevo_archivo()`: limpia el texto y olvida la ruta actual.
  * `abrir_archivo()`: pide un archivo al usuario y carga el contenido.
  * `guardar_como()`: pide ruta y guarda.
  * Opción: `guardar()` que guarde en la ruta existente o llame a `guardar_como`.

---

## 37.7 Código completo de la app de notas

```python
# notas_qt.py

import sys
from pathlib import Path

from PySide6.QtWidgets import (
    QApplication,
    QMainWindow,
    QTextEdit,
    QFileDialog,
    QMessageBox,
)
from PySide6.QtGui import QAction, QIcon
from PySide6.QtCore import Qt


class BlocDeNotas(QMainWindow):
    def __init__(self):
        super().__init__()

        self.setWindowTitle("Bloc de notas simple")
        self.resize(600, 400)

        # Área central de texto
        self.editor = QTextEdit()
        self.setCentralWidget(self.editor)

        # Ruta actual del archivo (None = documento nuevo)
        self.ruta_actual: Path | None = None

        # Crear menús y acciones
        self._crear_acciones()
        self._crear_menus()
        self._crear_barra_estado()

    def _crear_acciones(self):
        # Nota: los iconos son opcionales; puedes omitir QIcon(...)
        self.act_nuevo = QAction(QIcon("icons/new.png"), "Nuevo", self)
        self.act_nuevo.setShortcut("Ctrl+N")
        self.act_nuevo.setStatusTip("Crear un documento nuevo")
        self.act_nuevo.triggered.connect(self.nuevo_archivo)

        self.act_abrir = QAction(QIcon("icons/open.png"), "Abrir...", self)
        self.act_abrir.setShortcut("Ctrl+O")
        self.act_abrir.setStatusTip("Abrir archivo existente")
        self.act_abrir.triggered.connect(self.abrir_archivo)

        self.act_guardar = QAction(QIcon("icons/save.png"), "Guardar", self)
        self.act_guardar.setShortcut("Ctrl+S")
        self.act_guardar.setStatusTip("Guardar el documento actual")
        self.act_guardar.triggered.connect(self.guardar)

        self.act_guardar_como = QAction("Guardar como...", self)
        self.act_guardar_como.setStatusTip("Guardar el documento con otro nombre")
        self.act_guardar_como.triggered.connect(self.guardar_como)

        self.act_salir = QAction("Salir", self)
        self.act_salir.setShortcut("Ctrl+Q")
        self.act_salir.setStatusTip("Salir de la aplicación")
        self.act_salir.triggered.connect(self.close)

    def _crear_menus(self):
        barra_menu = self.menuBar()

        menu_archivo = barra_menu.addMenu("&Archivo")
        menu_archivo.addAction(self.act_nuevo)
        menu_archivo.addAction(self.act_abrir)
        menu_archivo.addSeparator()
        menu_archivo.addAction(self.act_guardar)
        menu_archivo.addAction(self.act_guardar_como)
        menu_archivo.addSeparator()
        menu_archivo.addAction(self.act_salir)

    def _crear_barra_estado(self):
        self.statusBar().showMessage("Listo")

    # --- Lógica de acciones ---

    def nuevo_archivo(self):
        if self._confirmar_descartar_cambios():
            self.editor.clear()
            self.ruta_actual = None
            self.statusBar().showMessage("Nuevo documento")
            self._actualizar_titulo()

    def abrir_archivo(self):
        if not self._confirmar_descartar_cambios():
            return

        ruta, _ = QFileDialog.getOpenFileName(
            self,
            "Abrir archivo",
            "",
            "Archivos de texto (*.txt);;Todos los archivos (*)",
        )
        if not ruta:
            return

        try:
            texto = Path(ruta).read_text(encoding="utf-8")
        except Exception as e:
            QMessageBox.critical(self, "Error", f"No se pudo abrir el archivo:\n{e}")
            return

        self.editor.setPlainText(texto)
        self.ruta_actual = Path(ruta)
        self.statusBar().showMessage(f"Archivo abierto: {self.ruta_actual.name}")
        self._actualizar_titulo()

    def guardar(self):
        if self.ruta_actual is None:
            self.guardar_como()
        else:
            self._guardar_en_ruta(self.ruta_actual)

    def guardar_como(self):
        ruta, _ = QFileDialog.getSaveFileName(
            self,
            "Guardar archivo como",
            "",
            "Archivos de texto (*.txt);;Todos los archivos (*)",
        )
        if not ruta:
            return

        self.ruta_actual = Path(ruta)
        self._guardar_en_ruta(self.ruta_actual)

    def _guardar_en_ruta(self, ruta: Path):
        try:
            texto = self.editor.toPlainText()
            ruta.write_text(texto, encoding="utf-8")
        except Exception as e:
            QMessageBox.critical(self, "Error", f"No se pudo guardar el archivo:\n{e}")
            return

        self.statusBar().showMessage(f"Archivo guardado: {ruta.name}")
        self._actualizar_titulo()

    def _actualizar_titulo(self):
        nombre = self.ruta_actual.name if self.ruta_actual else "Sin título"
        self.setWindowTitle(f"{nombre} - Bloc de notas simple")

    def _confirmar_descartar_cambios(self) -> bool:
        # Esta versión simple no detecta cambios; siempre pregunta.
        # Podrías mejorarla rastreando si el texto se modificó.
        respuesta = QMessageBox.question(
            self,
            "Confirmar",
            "Esta acción descartará el contenido actual.\n"
            "¿Deseas continuar?",
            QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No,
        )
        return respuesta == QMessageBox.StandardButton.Yes


def main():
    app = QApplication(sys.argv)
    ventana = BlocDeNotas()
    ventana.show()
    sys.exit(app.exec())


if __name__ == "__main__":
    main()
```

Algunos detalles a notar:

* `QAction` representa una acción reutilizable; puedes colocarla en menús y barras de herramientas.
* `QFileDialog.getOpenFileName` y `getSaveFileName` muestran diálogos estándar de abrir/guardar.
* `QMessageBox.critical` y `question` muestran diálogos de error y confirmación.
* `statusBar()` te permite mostrar mensajes transitorios al usuario.
* Para los iconos, puedes omitir `QIcon("...")` si no tienes archivos de icono; la acción funcionará igual, solo sin icono.

Este bloc de notas es intencionalmente sencillo, pero ya incluye los elementos típicos de una aplicación real: ventana principal, menús, acciones, área central de trabajo, diálogos de archivos, mensajes de error y barra de estado.

---

## 37.8 Próximos pasos y mejoras posibles

A partir de aquí, puedes:

* Integrar Qt Designer para diseñar la ventana (barra de menús, toolbar, editor) visualmente y luego conectar las señales.
* Añadir detección real de cambios, marcando el documento como “modificado” y preguntando antes de cerrar.
* Incluir soporte para varias pestañas con `QTabWidget` (varios documentos abiertos a la vez).
* Usar más widgets: barras de herramientas (`QToolBar`), diálogos de configuración, temas, etc.
* Empaquetar tu aplicación para distribución (por ejemplo, con herramientas como `PyInstaller`).

---

# Capítulo 38

## Python y la web: introducción a frameworks

Hasta ahora Python ha vivido en tu máquina: scripts, CLIs, GUIs, sockets. El siguiente paso natural es exponer tus programas al mundo a través de **aplicaciones web**: sitios, paneles internos, APIs, servicios para otros sistemas. Para eso no vas a reinventar HTTP desde cero: usarás **frameworks web**.

En este capítulo verás:

* Qué es una aplicación web y el modelo petición–respuesta.
* Qué significa separación de responsabilidades (patrones tipo MVC).
* Una introducción a frameworks ligeros como **Flask** y **FastAPI**.
* Rutas, plantillas HTML básicas y APIs REST.
* Cómo levantar un pequeño servicio local que responde JSON.

El objetivo es que al final puedas montar un servicio web mínimo, verlo en el navegador y probar un endpoint REST con JSON.

---

## 38.1 Qué es una aplicación web (y cómo encaja Python)

Una **aplicación web** es un programa que:

1. Recibe una **petición HTTP** (GET, POST, etc.) desde un cliente (normalmente un navegador o algún otro servicio).
2. Procesa esa petición (lee parámetros, consulta una base de datos, aplica reglas de negocio).
3. Devuelve una **respuesta HTTP** (HTML, JSON, un archivo, un código de estado, etc.).

Desde la perspectiva de Python:

* El navegador habla HTTP sobre TCP/IP.
* El sistema operativo entrega esas peticiones a tu servidor web (Nginx, Apache, Uvicorn, Gunicorn, etc.).
* Ese servidor, a su vez, invoca a tu aplicación Python a través de un protocolo estándar (WSGI, ASGI, etc.).
* Tu código decide qué devolver.

Hacer esto “a mano” con sockets y parseando HTTP es posible, pero poco práctico. Por eso existen los **frameworks web**: librerías que se encargan del “cemento” (recibir peticiones, mapear URLs a funciones, serializar JSON, etc.) y te dejan centrarte en la lógica.

---

## 38.2 Frameworks web y patrón MVC (o parecido)

En el mundo web se habla mucho de patrón **MVC**:

* **Model**: acceso a datos y reglas de negocio (bases de datos, entidades, validaciones).
* **View**: lo que ve el usuario (HTML, JSON).
* **Controller**: recibe la petición, llama a los modelos y decide qué vista devolver.

En Python, frameworks como Flask o FastAPI no imponen un MVC rígido, pero la idea es la misma:

* Separar **lógica de negocio** de **presentación**.
* Evitar meter consultas a base de datos, HTML y reglas de negocio mezcladas en una misma función enorme.
* Mantener el código modular: archivos para rutas, modelos, templates, etc.

Flask y FastAPI son microframeworks:

* Te dan lo esencial (rutas, petición, respuesta, plantillas, JSON).
* Tú decides qué librerías usar para bases de datos, autenticación, etc.
* Son ligeros, sencillos y muy populares para APIs, microservicios y prototipos.

---

## 38.3 Primer ejemplo con Flask: “hola web”

Instalación:

```bash
pip install Flask
```

Crea un archivo `app_flask.py`:

```python
# app_flask.py

from flask import Flask

app = Flask(__name__)

@app.route("/")
def inicio():
    return "Hola desde Flask"


if __name__ == "__main__":
    # Modo desarrollo, no usar en producción
    app.run(debug=True)
```

Explicación:

* `Flask(__name__)` crea la aplicación.
* `@app.route("/")` define una **ruta** para la URL `/`.
* La función `inicio` es el **controller**: se ejecuta cuando alguien visita `/`.
* Devuelve un string, que Flask envía como cuerpo HTML simple.

Ejecuta:

```bash
python app_flask.py
```

Y abre en el navegador:

```text
http://127.0.0.1:5000/
```

Deberías ver el texto “Hola desde Flask”.

---

## 38.4 Plantillas HTML con Flask (Jinja2)

Devolver strings simples está bien para pruebas, pero querrás construir páginas HTML completas. Flask se integra con el motor de plantillas **Jinja2**, que te permite:

* Tener archivos `.html` separados.
* Insertar variables, bucles, condicionales.
* Reutilizar layouts (cabeceras, pies, etc.).

Estructura típica de proyecto:

```text
mi_app/
    app_flask_templates.py
    templates/
        base.html
        inicio.html
```

Código:

```python
# app_flask_templates.py

from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def inicio():
    nombre = "Mundo"
    tecnologias = ["Python", "Flask", "HTML", "CSS"]
    return render_template("inicio.html", nombre=nombre, tecnologias=tecnologias)


if __name__ == "__main__":
    app.run(debug=True)
```

`templates/inicio.html`:

```html
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>Página de inicio</title>
</head>
<body>
    <h1>Hola, {{ nombre }} desde Flask</h1>

    <h2>Tecnologías:</h2>
    <ul>
        {% for t in tecnologias %}
            <li>{{ t }}</li>
        {% endfor %}
    </ul>
</body>
</html>
```

En el template:

* `{{ nombre }}` inserta el valor de la variable.
* `{% for ... %}` `{% endfor %}` define un bucle.

Flask busca plantillas en la carpeta `templates` por convención.

---

## 38.5 APIs REST y respuestas JSON

Muchos frameworks y servicios ya no devuelven HTML, sino **JSON**, para que otros programas los consuman. A eso nos referimos con una **API REST** (forma de diseñar APIs sobre HTTP).

Conceptos clave de una API REST:

* Recursos (por ejemplo, `/usuarios`, `/tareas`, `/libros`).
* Operaciones típicas:

  * `GET /tareas` → listar tareas.
  * `GET /tareas/1` → ver tarea 1.
  * `POST /tareas` → crear tarea nueva.
  * `PUT/PATCH /tareas/1` → actualizar tarea 1.
  * `DELETE /tareas/1` → eliminar tarea 1.
* Respuestas JSON con:

  * Cuerpo (datos).
  * Código de estado (200, 201, 404, 500, etc.).

Con Flask, devolver JSON es tan sencillo como usar `jsonify`:

```python
# api_flask_simple.py

from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/api/saludo")
def api_saludo():
    datos = {"mensaje": "Hola desde la API", "version": 1}
    return jsonify(datos)


if __name__ == "__main__":
    app.run(debug=True)
```

Si visitas:

```text
http://127.0.0.1:5000/api/saludo
```

Verás un JSON (el navegador puede mostrarlo como texto). También puedes probarlo con `curl`:

```bash
curl http://127.0.0.1:5000/api/saludo
```

---

## 38.6 FastAPI: APIs modernas y tipadas

**FastAPI** es un framework moderno centrado en:

* APIs REST muy rápidas (usa `uvicorn` + `starlette` por debajo).
* Tipado con anotaciones de Python (`pydantic` para validación).
* Documentación automática (OpenAPI/Swagger) generada a partir del código.

Instalación básica:

```bash
pip install fastapi "uvicorn[standard]"
```

Crea un archivo `app_fastapi.py`:

```python
# app_fastapi.py

from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"mensaje": "Hola desde FastAPI"}


@app.get("/saludo/{nombre}")
def saludar(nombre: str):
    return {"saludo": f"Hola, {nombre}"}
```

Para ejecutarlo, usa `uvicorn`:

```bash
uvicorn app_fastapi:app --reload
```

Luego visita:

* `http://127.0.0.1:8000/` → JSON con “Hola desde FastAPI”.
* `http://127.0.0.1:8000/saludo/Alex` → `{"saludo": "Hola, Alex"}`.
* `http://127.0.0.1:8000/docs` → interfaz Swagger interactiva.
* `http://127.0.0.1:8000/redoc` → documentación alternativa.

Observa:

* La ruta `@app.get("/saludo/{nombre}")` captura la parte de la URL como parámetro de la función.
* FastAPI inspecciona las anotaciones de tipo y genera documentación y validación.

---

## 38.7 Un pequeño servicio local con JSON

Construyamos un servicio REST muy simple con FastAPI que gestione una lista de notas en memoria:

* `GET /notas` → devuelve todas las notas.
* `POST /notas` → crea una nota nueva.
* `GET /notas/{id}` → devuelve una nota por id (si existe).

Código:

```python
# servicio_notas_fastapi.py

from typing import List
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Servicio de notas simple")


class Nota(BaseModel):
    id: int
    titulo: str
    contenido: str


class NotaCrear(BaseModel):
    titulo: str
    contenido: str


# "Base de datos" en memoria
notas: List[Nota] = []
contador_id = 1


@app.get("/notas", response_model=List[Nota])
def listar_notas():
    return notas


@app.post("/notas", response_model=Nota, status_code=201)
def crear_nota(datos: NotaCrear):
    global contador_id
    nueva = Nota(id=contador_id, titulo=datos.titulo, contenido=datos.contenido)
    contador_id += 1
    notas.append(nueva)
    return nueva


@app.get("/notas/{nota_id}", response_model=Nota)
def obtener_nota(nota_id: int):
    for n in notas:
        if n.id == nota_id:
            return n
    raise HTTPException(status_code=404, detail="Nota no encontrada")
```

Ejecuta:

```bash
uvicorn servicio_notas_fastapi:app --reload
```

Pruebas:

1. Abrir la documentación interactiva:
   `http://127.0.0.1:8000/docs`
   Podrás probar los endpoints desde ahí.

2. Crear una nota con `curl`:

   ```bash
   curl -X POST "http://127.0.0.1:8000/notas" \
        -H "Content-Type: application/json" \
        -d '{"titulo": "Primera nota", "contenido": "Hola API"}'
   ```

3. Listar notas:

   ```bash
   curl "http://127.0.0.1:8000/notas"
   ```

4. Obtener una nota específica:

   ```bash
   curl "http://127.0.0.1:8000/notas/1"
   ```

Este servicio todavía no guarda nada en disco (la “base de datos” es una lista en memoria), pero ya es una API Real en miniatura: rutas, validación, modelos, respuestas JSON, códigos de estado.

---

## 38.8 Resumen del capítulo

En este capítulo:

* Entendiste qué es una **aplicación web**: un programa que responde peticiones HTTP con respuestas HTTP, normalmente HTML o JSON.
* Viste la importancia de la **separación de responsabilidades** (modelo similar a MVC) para mantener el código limpio: modelos, controladores, vistas/plantillas.
* Conociste **Flask** como microframework web sencillo: creación de rutas con `@app.route`, uso de `render_template` y plantillas Jinja2 para generar HTML dinámico.
* Introdujiste el concepto de **API REST**: recursos, métodos HTTP (`GET`, `POST`, etc.), JSON como formato de intercambio y códigos de estado significativos.
* Probaste respuestas JSON con Flask usando `jsonify`.
* Exploraste **FastAPI**, un framework moderno orientado a APIs, con tipeado, validación mediante modelos Pydantic y documentación automática (Swagger).
* Construiste un pequeño servicio local de notas en FastAPI: rutas `GET` y `POST`, modelos de entrada/salida, manejo de errores con `HTTPException` y pruebas con `curl` o la interfaz `/docs`.

---

# Capítulo 39

## Procesamiento de datos y análisis básico

En muchos trabajos reales Python no se usa solo para “programar programas”, sino para **procesar datos**: CSV exportados de sistemas, logs, informes en Excel, resultados de encuestas, etc. Poder limpiar, transformar y resumir esos datos rápido te convierte en alguien muy valioso.

En este capítulo veremos:

* Qué son `NumPy` y `pandas` y cómo se complementan.
* Carga de datos desde CSV.
* Inspección rápida de un dataset.
* Limpieza básica: valores faltantes, tipos de datos.
* Agregaciones y estadísticas simples.
* Scripts para generar informes rápidos sin depender de herramientas pesadas.

La idea es que termines con la capacidad de tomar un CSV “realista” y convertirlo en un pequeño informe numérico con unas pocas líneas de código.

---

## 39.1 NumPy y pandas: la base del análisis de datos en Python

### 39.1.1 NumPy: arreglos numéricos

**NumPy** es la librería fundamental para trabajar con **arrays** (vectores, matrices) de forma eficiente:

* Los datos están en memoria contigua (como en C), lo que acelera operaciones.
* Las operaciones se aplican de forma vectorizada (a todo el array a la vez).
* Es la base sobre la que se construyen muchas otras librerías (pandas, scikit-learn, etc.).

Ejemplo mínimo:

```python
import numpy as np

a = np.array([1, 2, 3, 4])
print(a * 10)         # [10 20 30 40]
print(a.mean())       # 2.5
print(a.dtype)        # tipo de dato (int64, float64, etc.)
```

### 39.1.2 pandas: tablas de datos (DataFrames)

**pandas** se construye sobre NumPy y aporta una abstracción tipo “hoja de cálculo”:

* `Series`: columna unidimensional con índice.
* `DataFrame`: tabla de filas y columnas con nombres y tipos.

Instalación típica:

```bash
pip install pandas numpy
```

Ejemplo básico:

```python
import pandas as pd

datos = {
    "nombre": ["Ana", "Luis", "Ana", "María"],
    "ventas": [100, 200, 150, 300],
    "region": ["Norte", "Sur", "Norte", "Este"],
}

df = pd.DataFrame(datos)
print(df)
```

Salida:

```
  nombre  ventas region
0    Ana     100  Norte
1   Luis     200    Sur
2    Ana     150  Norte
3  María     300   Este
```

A partir de aquí, pandas te da:

* Acceso por columnas: `df["ventas"]`.
* Filtrado por condiciones: `df[df["region"] == "Norte"]`.
* Agregaciones: `df["ventas"].mean()`, `df.groupby("nombre")["ventas"].sum()`.
* Lectura/escritura simple de CSV, Excel, etc.

---

## 39.2 Cargar datos desde CSV

El formato **CSV** (valores separados por comas o punto y coma) es el más habitual para intercambiar datos. `pandas` lo maneja con `read_csv`.

### 39.2.1 Lectura básica

Supongamos un archivo `ventas.csv` como:

```text
fecha,cliente,region,importe
2024-01-01,Ana,Norte,100
2024-01-01,Luis,Sur,200
2024-01-02,Ana,Norte,150
2024-01-02,María,Este,300
```

Código:

```python
import pandas as pd

df = pd.read_csv("ventas.csv")
print(df.head())
```

`head()` muestra las primeras filas:

```text
         fecha cliente region  importe
0  2024-01-01     Ana  Norte      100
1  2024-01-01    Luis    Sur      200
2  2024-01-02     Ana  Norte      150
3  2024-01-02   María   Este      300
```

Parámetros útiles de `read_csv`:

* `sep=";"` → si están separados por punto y coma.
* `encoding="latin-1"` o `"utf-8"` → según el archivo.
* `parse_dates=["fecha"]` → convertir columnas a tipo fecha automáticamente.

Ejemplo más realista:

```python
df = pd.read_csv(
    "ventas.csv",
    sep=",",
    encoding="utf-8",
    parse_dates=["fecha"],
)
```

---

## 39.3 Inspección rápida del dataset

Antes de hacer análisis, conviene entender qué tienes entre manos.

### 39.3.1 Ver estructura general

```python
print(df.head())      # primeras 5 filas
print(df.tail())      # últimas 5 filas
print(df.shape)       # (filas, columnas)
print(df.columns)     # nombres de columnas
```

### 39.3.2 Tipos de datos y valores nulos

```python
print(df.info())
```

Salida típica:

```text
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 4 entries, 0 to 3
Data columns (total 4 columns):
 #   Column  Non-Null Count  Dtype         
---  ------  --------------  -----         
 0   fecha   4 non-null      datetime64[ns]
 1   cliente 4 non-null      object        
 2   region  4 non-null      object        
 3   importe 4 non-null      int64         
dtypes: datetime64, int64(1), object(2)
memory usage: 256.0+ bytes
```

Te dice:

* Cantidad de filas no nulas por columna.
* Tipo de dato de cada columna (fecha, numérico, texto).

### 39.3.3 Estadísticas rápidas

```python
print(df.describe())
```

Para columnas numéricas, muestra:

* `count` (cantidad).
* `mean` (media).
* `std` (desvío estándar).
* `min`, `max`, cuartiles, etc.

Puedes incluir categorías/texto con:

```python
print(df.describe(include="all"))
```

---

## 39.4 Limpieza básica: nulos y tipos de datos

En datos reales es muy común encontrar:

* Valores faltantes.
* Tipos incorrectos (números como texto, fechas como texto).
* Valores raros o fuera de rango.

### 39.4.1 Detectar valores faltantes

```python
print(df.isna().sum())
```

Devuelve cuántos `NaN` (faltantes) hay por columna.

Filas con cualquier valor faltante:

```python
df[df.isna().any(axis=1)]
```

### 39.4.2 Eliminar o rellenar nulos

Eliminar filas con nulos:

```python
df_sin_nulos = df.dropna()
```

Rellenar nulos con un valor:

```python
df["importe"] = df["importe"].fillna(0)
df["region"] = df["region"].fillna("Desconocida")
```

Rellenar con medias:

```python
df["importe"] = df["importe"].fillna(df["importe"].mean())
```

### 39.4.3 Convertir tipos de datos

Imagina que `importe` vino como texto:

```python
print(df["importe"].dtype)  # object
```

Lo conviertes a numérico:

```python
df["importe"] = pd.to_numeric(df["importe"], errors="coerce")
```

* Los valores que no se puedan convertir se transforman en `NaN` (por `errors="coerce"`).

Fechas:

```python
df["fecha"] = pd.to_datetime(df["fecha"], errors="coerce", dayfirst=False)
```

Una vez convertidas, puedes ordenar o filtrar por fecha con más facilidad.

---

## 39.5 Agregaciones y estadísticas simples

Aquí es donde pandas brilla: resumir información con pocas instrucciones.

### 39.5.1 Estadísticas de una columna

```python
print("Total vendido:", df["importe"].sum())
print("Promedio:", df["importe"].mean())
print("Máximo:", df["importe"].max())
print("Mínimo:", df["importe"].min())
print("Desvío estándar:", df["importe"].std())
```

### 39.5.2 Conteo por categoría

¿Cuántos registros por región?

```python
print(df["region"].value_counts())
```

Cuántos clientes distintos:

```python
print("Clientes únicos:", df["cliente"].nunique())
print(df["cliente"].value_counts())
```

### 39.5.3 groupby: agrupar y resumir

Ejemplo: total de ventas por cliente:

```python
ventas_por_cliente = df.groupby("cliente")["importe"].sum()
print(ventas_por_cliente)
```

Resultado:

```text
cliente
Ana      250
Luis     200
María    300
Name: importe, dtype: int64
```

Puedes convertirlo a DataFrame:

```python
ventas_por_cliente = ventas_por_cliente.reset_index()
print(ventas_por_cliente)
```

Múltiples columnas y múltiples agregaciones:

```python
resumen = (
    df.groupby("region")["importe"]
      .agg(["count", "sum", "mean", "max"])
      .reset_index()
)
print(resumen)
```

Esto te da, por región:

* `count`: cantidad de operaciones.
* `sum`: total vendido.
* `mean`: ticket promedio.
* `max`: venta máxima.

### 39.5.4 Agrupar por múltiples claves

Total por cliente y región:

```python
resumen_cruzado = (
    df.groupby(["region", "cliente"])["importe"]
      .sum()
      .reset_index()
)
print(resumen_cruzado)
```

---

## 39.6 Tablas dinámicas (pivot tables) básicas

Para ver una “tabla cruzada” similar a las de Excel:

```python
tabla = pd.pivot_table(
    df,
    index="cliente",
    columns="region",
    values="importe",
    aggfunc="sum",
    fill_value=0,
)
print(tabla)
```

Esto genera una tabla donde:

* Cada fila es un cliente.
* Cada columna es una región.
* Los valores son la suma de `importe` para esa combinación.

Es una forma muy compacta de ver cómo se distribuyen las ventas.

---

## 39.7 Scripts para informes rápidos

Veamos ahora un ejemplo de script completo que podrías ejecutar a diario para generar un pequeño informe en consola y guardarlo en un CSV “resumen”.

### 39.7.1 Script de informe de ventas

Supón que cada día recibes un `ventas.csv`. Quieres:

* Limpiar tipos de datos.
* Eliminar filas sin importe.
* Calcular totales por región y cliente.
* Guardar un resumen en `resumen_ventas.csv`.

```python
# informe_ventas.py

import pandas as pd
from pathlib import Path


def cargar_datos(ruta_csv: str) -> pd.DataFrame:
    df = pd.read_csv(
        ruta_csv,
        sep=",",
        encoding="utf-8",
        parse_dates=["fecha"],
    )

    # Convertir importe a numérico y eliminar filas con importe nulo
    df["importe"] = pd.to_numeric(df["importe"], errors="coerce")
    df = df.dropna(subset=["importe"])

    return df


def generar_resumen(df: pd.DataFrame) -> pd.DataFrame:
    resumen = (
        df.groupby(["region", "cliente"])["importe"]
          .agg(["count", "sum", "mean"])
          .reset_index()
    )
    resumen = resumen.rename(
        columns={
            "count": "operaciones",
            "sum": "total",
            "mean": "promedio",
        }
    )
    return resumen


def mostrar_estadisticas_generales(df: pd.DataFrame) -> None:
    print("=== Estadísticas generales ===")
    print(f"Filas totales: {len(df)}")
    print(f"Importe total: {df['importe'].sum():.2f}")
    print(f"Importe promedio: {df['importe'].mean():.2f}")
    print(f"Importe máximo: {df['importe'].max():.2f}")
    print("\nVentas por región:\n")
    print(df.groupby("region")["importe"].sum())


def main():
    ruta = "ventas.csv"
    if not Path(ruta).exists():
        print(f"No se encontró el archivo {ruta}")
        return

    df = cargar_datos(ruta)
    mostrar_estadisticas_generales(df)

    resumen = generar_resumen(df)
    resumen.to_csv("resumen_ventas.csv", index=False, encoding="utf-8")
    print("\nResumen guardado en resumen_ventas.csv")


if __name__ == "__main__":
    main()
```

Flujo:

1. Carga el CSV, convierte `importe` a numérico, descarta filas sin importe.
2. Muestra estadísticas generales.
3. Agrupa por región y cliente, calcula cantidad de operaciones, total y promedio.
4. Guardar el resumen en un nuevo CSV.

Con muy pocas líneas ya tienes un **pipeline simple de análisis**.

---

## 39.8 Un poco de NumPy en pandas

Aunque no profundizaremos en NumPy puro aquí, verás que pandas se integra muy bien con él. Por ejemplo:

```python
import numpy as np

df["importe_log"] = np.log(df["importe"] + 1)
df["importe_norm"] = (df["importe"] - df["importe"].mean()) / df["importe"].std()
```

Aquí:

* `np.log` aplica logaritmo a toda la columna.
* Estás creando una versión normalizada del importe (media 0, desvío estándar 1), útil para análisis más avanzados.

Muchos métodos de pandas ya usan NumPy por debajo, así que en tareas básicas no necesitas tocar NumPy directamente, pero conocerlo te ayuda cuando das el siguiente paso hacia análisis más sofisticados.

---

## 39.9 Resumen del capítulo

En este capítulo:

* Entendiste el rol de **NumPy** (arrays numéricos eficientes) y **pandas** (tablas de datos tipo hoja de cálculo) como herramientas centrales para el análisis de datos en Python.
* Aprendiste a cargar datos desde **CSV** con `read_csv`, controlando separadores, codificación y parsing de fechas.
* Viste cómo **inspeccionar rápidamente** un dataset usando `head`, `info`, `shape`, `columns`, `describe`, y cómo identificar valores faltantes y tipos de datos problemáticos.
* Practicaste **limpieza básica**: detección y tratamiento de valores nulos (`isna`, `dropna`, `fillna`), conversión de tipos (`to_numeric`, `to_datetime`) y filtrado de filas.
* Implementaste **agregaciones y estadísticas simples** con pandas: sumas, medias, máximos, conteos, `value_counts`, `groupby` con uno o varios campos y agregaciones múltiples.
* Usaste **tablas dinámicas (pivot tables)** con `pivot_table` para obtener tablas cruzadas similares a las de Excel.
* Construiste un **script completo de informe de ventas** que carga, limpia, analiza y genera un resumen en CSV, demostrando cómo automatizar tareas de análisis sin herramientas externas pesadas.
* Viste un primer contacto entre pandas y NumPy para aplicar transformaciones vectorizadas (logaritmos, normalización).

---

# Capítulo 40

## Visualización de datos con Python

Tener datos limpios y agregados es solo la mitad del trabajo: la otra mitad es **contar una historia** con ellos. Una buena gráfica puede revelar patrones que una tabla no deja ver fácilmente. En este capítulo aprenderás a crear gráficos básicos (líneas, barras, histogramas) con **matplotlib** y verás cómo **seaborn** facilita estilos más modernos. También aprenderás a personalizar ejes, títulos y estilos, y a **exportar imágenes** para informes y presentaciones.

---

## 40.1 Ecosistema de visualización en Python

Las dos librerías clave que vamos a usar son:

* **matplotlib**: la base de casi toda la visualización en Python.

  * Muy flexible y poderosa.
  * API algo verbosa, pero estándar de facto.

* **seaborn**: construida sobre matplotlib.

  * Ofrece gráficos estadísticos de alto nivel.
  * Estilos por defecto más agradables.
  * Integración directa con `pandas`.

Instalación:

```bash
pip install matplotlib seaborn
```

En los ejemplos asumiremos:

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
```

---

## 40.2 Primeros pasos con matplotlib

El patrón básico con `matplotlib.pyplot` es:

1. Preparar datos.
2. Crear una figura y uno o más ejes.
3. Dibujar el gráfico.
4. Ajustar títulos, etiquetas, leyendas.
5. Mostrar o guardar.

Ejemplo mínimo:

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [2, 3, 5, 4, 7]

plt.plot(x, y)
plt.title("Ejemplo simple")
plt.xlabel("Eje X")
plt.ylabel("Eje Y")
plt.show()
```

* `plt.plot` crea un gráfico de línea.
* `plt.show()` abre una ventana interactiva (o muestra inline en Jupyter).

Una forma más explícita (recomendada en proyectos grandes) es usar la API orientada a objetos:

```python
fig, ax = plt.subplots()

ax.plot(x, y)
ax.set_title("Ejemplo simple")
ax.set_xlabel("Eje X")
ax.set_ylabel("Eje Y")

plt.show()
```

Aquí `ax` es un objeto “ejes” donde dibujas y ajustas todo.

---

## 40.3 Gráficos de líneas: tendencias en el tiempo

Los gráficos de líneas son ideales para **series temporales** o datos donde importa el orden.

Supongamos un DataFrame con ventas diarias:

```python
import pandas as pd

datos = {
    "fecha": pd.date_range("2024-01-01", periods=7, freq="D"),
    "ventas": [100, 120, 90, 150, 130, 160, 170],
}
df = pd.DataFrame(datos)
```

### 40.3.1 Línea simple con matplotlib

```python
fig, ax = plt.subplots()

ax.plot(df["fecha"], df["ventas"], marker="o")
ax.set_title("Ventas diarias")
ax.set_xlabel("Fecha")
ax.set_ylabel("Ventas")
ax.grid(True)

fig.autofmt_xdate()  # Formatea las fechas para que no se solapen

plt.show()
```

Puntos importantes:

* El parámetro `marker="o"` dibuja puntos en cada observación.
* `ax.grid(True)` activa una cuadrícula ligera.
* `fig.autofmt_xdate()` rota las etiquetas de fecha para mejorar la lectura.

### 40.3.2 Usar seaborn para líneas

Con seaborn, el mismo gráfico se simplifica:

```python
import seaborn as sns

sns.set_theme(style="whitegrid")

fig, ax = plt.subplots()
sns.lineplot(data=df, x="fecha", y="ventas", marker="o", ax=ax)

ax.set_title("Ventas diarias")
fig.autofmt_xdate()

plt.show()
```

* `sns.set_theme` establece un estilo global agradable.
* `lineplot` acepta directamente un DataFrame y nombres de columnas.

---

## 40.4 Gráficos de barras: comparar categorías

Cuando quieres comparar cantidades entre categorías (productos, regiones, etc.), las barras son muy útiles.

Supongamos:

```python
datos = {
    "region": ["Norte", "Sur", "Este", "Oeste"],
    "ventas": [400, 300, 500, 250],
}
df = pd.DataFrame(datos)
```

### 40.4.1 Barras con matplotlib

```python
fig, ax = plt.subplots()

ax.bar(df["region"], df["ventas"])
ax.set_title("Ventas por región")
ax.set_xlabel("Región")
ax.set_ylabel("Ventas")

plt.show()
```

Para mostrar etiquetas de valor sobre cada barra:

```python
fig, ax = plt.subplots()
barras = ax.bar(df["region"], df["ventas"])

for bar in barras:
    altura = bar.get_height()
    ax.annotate(
        f"{altura}",
        xy=(bar.get_x() + bar.get_width() / 2, altura),
        xytext=(0, 3),
        textcoords="offset points",
        ha="center",
        va="bottom",
    )

ax.set_title("Ventas por región")
plt.show()
```

### 40.4.2 Barras con seaborn

```python
fig, ax = plt.subplots()
sns.barplot(data=df, x="region", y="ventas", ax=ax)

ax.set_title("Ventas por región")
plt.show()
```

Seaborn aplica por defecto barras con error estándar si hay múltiples observaciones por categoría; si tus datos ya son agregados, se comporta como un bar chart simple.

---

## 40.5 Histogramas: distribución de una variable

Los histogramas muestran cómo se distribuye una variable numérica en rangos (bins). Son útiles para ver si los datos son simétricos, sesgados, si hay valores extremos, etc.

Supongamos una columna de edades:

```python
import numpy as np

edades = np.random.randint(18, 70, size=200)
```

### 40.5.1 Histograma con matplotlib

```python
fig, ax = plt.subplots()

ax.hist(edades, bins=10, edgecolor="black")
ax.set_title("Distribución de edades")
ax.set_xlabel("Edad")
ax.set_ylabel("Frecuencia")

plt.show()
```

* `bins=10` define cuántos bloques tendrá el histograma.
* `edgecolor="black"` dibuja bordes alrededor de las barras (mejora la legibilidad).

### 40.5.2 Histograma con seaborn

```python
fig, ax = plt.subplots()
sns.histplot(edades, bins=10, kde=True, ax=ax)

ax.set_title("Distribución de edades")
ax.set_xlabel("Edad")
plt.show()
```

* `kde=True` añade una curva de densidad estimada (útil para ver la forma de la distribución).

---

## 40.6 Personalización de ejes, títulos y estilos

Un gráfico profesional no solo se ve bonito; también es **claro** y **coherente**.

### 40.6.1 Títulos, etiquetas y leyendas

Con la API orientada a objetos:

```python
fig, ax = plt.subplots()

ax.plot([1, 2, 3], [10, 20, 15], label="Serie A")
ax.plot([1, 2, 3], [5, 25, 12], label="Serie B")

ax.set_title("Comparación de series")
ax.set_xlabel("Índice")
ax.set_ylabel("Valor")
ax.legend()  # muestra leyenda

plt.show()
```

### 40.6.2 Límites de ejes y ticks

```python
ax.set_xlim(0, 4)   # límites eje X
ax.set_ylim(0, 30)  # límites eje Y

ax.set_xticks([1, 2, 3])
ax.set_yticks([0, 10, 20, 30])
```

Si usas fechas, a menudo conviene dejar que matplotlib decida los ticks, pero puedes ajustarlos si lo necesitas.

### 40.6.3 Estilos globales

Matplotlib incluye estilos predefinidos:

```python
import matplotlib.pyplot as plt

plt.style.use("ggplot")    # estilo tipo ggplot
# plt.style.use("seaborn-v0_8")  # según la versión de matplotlib

# A partir de aquí, los gráficos usan ese estilo
```

Con seaborn:

```python
import seaborn as sns

sns.set_theme(style="whitegrid")  # otros: "darkgrid", "white", "dark"
```

Puedes definir un estilo propio estableciendo fuentes, tamaños y colores por defecto, pero para empezar estos presets son suficientes para informes internos.

---

## 40.7 Subplots: varios gráficos en una sola figura

Muchas veces quieres mostrar varias vistas de los mismos datos (por ejemplo, una serie temporal y el histograma de sus valores).

Con `subplots` puedes crear una cuadrícula de ejes:

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))

# Primer gráfico: línea
axes[0].plot(df["fecha"], df["ventas"], marker="o")
axes[0].set_title("Ventas diarias")
axes[0].set_xlabel("Fecha")
axes[0].set_ylabel("Ventas")
fig.autofmt_xdate()

# Segundo gráfico: histograma
axes[1].hist(df["ventas"], bins=5, edgecolor="black")
axes[1].set_title("Distribución de ventas")
axes[1].set_xlabel("Ventas")
axes[1].set_ylabel("Frecuencia")

plt.tight_layout()  # Ajusta espacios entre subplots
plt.show()
```

* `figsize` controla el tamaño total.
* `axes` es un array de ejes; los indexas como cualquier lista.
* `tight_layout` evita solapamientos.

---

## 40.8 Exportar gráficos a archivos de imagen

Para informes, presentaciones o dashboards sencillos a veces no quieres mostrar el gráfico en pantalla, sino **guardar la imagen**.

En lugar de `plt.show()`, usa:

```python
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [10, 20, 15])
ax.set_title("Ejemplo para guardar")

fig.savefig("grafico_ejemplo.png", dpi=300, bbox_inches="tight")
```

Parámetros importantes:

* `dpi=300`: resolución, 300 es adecuado para impresión.
* `bbox_inches="tight"`: recorta automáticamente los márgenes blancos.

Puedes guardar en varios formatos:

* `.png`: bitmap, muy común.
* `.jpg`: comprimido (ojo con pérdida de calidad).
* `.pdf`, `.svg`: vectoriales, ideales para documentos y escalado sin pérdida.

Si quieres tanto mostrar como guardar, llamas a `savefig` antes de `plt.show()`.

---

## 40.9 Pequeño script de informe visual

Imagina que quieres un script que lea un CSV de ventas y genere dos gráficos:

1. Línea de ventas por fecha.
2. Barras de ventas por región.

Guardando las imágenes en una carpeta `out/`.

```python
# informe_visual.py

import pandas as pd
import matplotlib.pyplot as plt
from pathlib import Path

def cargar_datos(ruta: str) -> pd.DataFrame:
    df = pd.read_csv(
        ruta,
        parse_dates=["fecha"],
        encoding="utf-8",
    )
    df["importe"] = pd.to_numeric(df["importe"], errors="coerce")
    df = df.dropna(subset=["importe"])
    return df

def grafico_ventas_diarias(df: pd.DataFrame, ruta_salida: Path):
    df_diario = df.groupby("fecha")["importe"].sum().reset_index()

    fig, ax = plt.subplots(figsize=(8, 4))
    ax.plot(df_diario["fecha"], df_diario["importe"], marker="o")
    ax.set_title("Ventas diarias")
    ax.set_xlabel("Fecha")
    ax.set_ylabel("Importe")
    ax.grid(True)
    fig.autofmt_xdate()

    ruta_salida.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(ruta_salida, dpi=300, bbox_inches="tight")
    plt.close(fig)

def grafico_ventas_por_region(df: pd.DataFrame, ruta_salida: Path):
    df_region = df.groupby("region")["importe"].sum().reset_index()

    fig, ax = plt.subplots(figsize=(6, 4))
    ax.bar(df_region["region"], df_region["importe"])
    ax.set_title("Ventas por región")
    ax.set_xlabel("Región")
    ax.set_ylabel("Importe")

    for bar in ax.patches:
        altura = bar.get_height()
        ax.annotate(
            f"{altura:.0f}",
            (bar.get_x() + bar.get_width() / 2, altura),
            ha="center",
            va="bottom",
            xytext=(0, 3),
            textcoords="offset points",
        )

    ruta_salida.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(ruta_salida, dpi=300, bbox_inches="tight")
    plt.close(fig)

def main():
    df = cargar_datos("ventas.csv")
    grafico_ventas_diarias(df, Path("out/ventas_diarias.png"))
    grafico_ventas_por_region(df, Path("out/ventas_por_region.png"))
    print("Gráficos guardados en la carpeta out/")

if __name__ == "__main__":
    main()
```

Con este script:

* Tomas el CSV como en capítulos anteriores.
* Generas dos imágenes listas para insertar en un informe o presentación.
* Cierras las figuras (`plt.close(fig)`) para evitar consumir memoria innecesariamente si creas muchas.

---

## 40.10 Resumen del capítulo

En este capítulo:

* Conociste el rol de **matplotlib** como base de la visualización en Python y cómo **seaborn** añade una capa de gráficos estadísticos de alto nivel y estilos más modernos.
* Aprendiste a crear **gráficos de líneas** para series temporales, **barras** para comparar categorías e **histogramas** para analizar distribuciones.
* Viste cómo **personalizar títulos, etiquetas, leyendas, límites de ejes y estilos globales**, usando tanto la API de `pyplot` como la API orientada a objetos (`fig`, `ax`).
* Usaste **subplots** para combinar varios gráficos en una sola figura, con control del tamaño y la disposición.
* Aprendiste a **exportar gráficos como imágenes** (`png`, `pdf`, etc.) con `savefig`, listos para informes, presentaciones o dashboards sencillos.
* Implementaste un **script de informe visual** que carga datos de ventas, los limpia, genera gráficos y los guarda automáticamente en disco.

---

# Capítulo 41

## Automatización de tareas ofimáticas

Gran parte del trabajo “real” con Python no está en algoritmos sofisticados, sino en quitarle trabajo repetitivo a Excel, Word y al PDF. Informes mensuales, resúmenes de ventas, listados de alumnos, actas, recibos, certificados… todo eso puede automatizarse.

En este capítulo verás:

* Cómo leer y escribir hojas de cálculo con `openpyxl`.
* Cómo generar PDFs sencillos para reportes y comprobantes.
* Cómo manipular documentos de texto (Word) desde Python.
* Ejemplos orientados a tareas administrativas y de oficina.

La idea es que al terminar puedas imaginarte un flujo típico: leer datos de Excel, procesarlos con Python y generar informes en PDF o DOCX listos para enviar.

---

## 41.1 Automatizar hojas de cálculo con `openpyxl`

`openpyxl` es la librería estándar para trabajar con archivos **Excel (`.xlsx`)** sin necesitar tener Excel instalado.

Instalación:

```bash
pip install openpyxl
```

### 41.1.1 Crear un libro nuevo y escribir datos

Supongamos que quieres crear un reporte de ventas mensual:

```python
# crear_reporte_excel.py

from openpyxl import Workbook

def main():
    wb = Workbook()
    ws = wb.active
    ws.title = "Ventas"

    # Encabezados
    ws["A1"] = "Fecha"
    ws["B1"] = "Cliente"
    ws["C1"] = "Importe"

    datos = [
        ("2024-01-01", "Ana", 100),
        ("2024-01-01", "Luis", 200),
        ("2024-01-02", "María", 300),
    ]

    fila = 2
    for fecha, cliente, importe in datos:
        ws.cell(row=fila, column=1, value=fecha)
        ws.cell(row=fila, column=2, value=cliente)
        ws.cell(row=fila, column=3, value=importe)
        fila += 1

    wb.save("reporte_ventas.xlsx")


if __name__ == "__main__":
    main()
```

Puntos clave:

* `Workbook()` crea un libro nuevo.
* `wb.active` devuelve la hoja activa.
* Puedes escribir con notación tipo Excel (`"A1"`) o con `cell(row, column, value=...)`.

---

### 41.1.2 Leer un archivo existente y realizar cálculos

Ahora partimos de un `ventas.xlsx` y queremos:

* Leer las filas.
* Calcular el total vendido.
* Escribir el total al final.

```python
# leer_y_actualizar_excel.py

from openpyxl import load_workbook

def main():
    wb = load_workbook("ventas.xlsx", data_only=True)
    ws = wb.active  # o wb["Ventas"] si conoces el nombre

    total = 0
    # Suponemos encabezados en fila 1, datos desde fila 2
    for fila in range(2, ws.max_row + 1):
        valor = ws.cell(row=fila, column=3).value  # columna 3 = importe
        if isinstance(valor, (int, float)):
            total += valor

    fila_total = ws.max_row + 2
    ws.cell(row=fila_total, column=2, value="TOTAL")
    ws.cell(row=fila_total, column=3, value=total)

    wb.save("ventas_con_total.xlsx")
    print("Total calculado:", total)


if __name__ == "__main__":
    main()
```

Notas:

* `load_workbook` abre un archivo existente.
* `ws.max_row` te dice la última fila con contenido.
* `data_only=True` hace que, si hay fórmulas, leas el valor calculado (si el archivo fue recalculado por Excel previamente).

---

### 41.1.3 Estilos básicos y formato de celdas

Para informes más legibles puedes aplicar estilos:

```python
# estilos_excel.py

from openpyxl import Workbook
from openpyxl.styles import Font, Alignment, PatternFill

def main():
    wb = Workbook()
    ws = wb.active
    ws.title = "Informe"

    # Encabezados
    encabezados = ["Producto", "Cantidad", "Precio", "Total"]
    for col, texto in enumerate(encabezados, start=1):
        c = ws.cell(row=1, column=col, value=texto)
        c.font = Font(bold=True)
        c.alignment = Alignment(horizontal="center")
        c.fill = PatternFill(start_color="DDDDDD", end_color="DDDDDD", fill_type="solid")

    datos = [
        ("Manzana", 10, 1.5),
        ("Banana", 5, 2.0),
        ("Naranja", 8, 1.2),
    ]

    fila = 2
    for producto, cantidad, precio in datos:
        ws.cell(row=fila, column=1, value=producto)
        ws.cell(row=fila, column=2, value=cantidad)
        ws.cell(row=fila, column=3, value=precio)
        ws.cell(row=fila, column=4, value=cantidad * precio)
        fila += 1

    # Ajustar ancho de columnas
    ws.column_dimensions["A"].width = 20
    ws.column_dimensions["B"].width = 10
    ws.column_dimensions["C"].width = 10
    ws.column_dimensions["D"].width = 10

    wb.save("informe_productos.xlsx")


if __name__ == "__main__":
    main()
```

Aquí:

* `Font(bold=True)` pone negrita.
* `Alignment(horizontal="center")` centra el texto.
* `PatternFill` rellena el fondo de la celda.
* `column_dimensions["A"].width` ajusta anchos.

---

### 41.1.4 Fórmulas y resúmenes automáticos

Puedes escribir fórmulas igual que en Excel:

```python
from openpyxl import Workbook

wb = Workbook()
ws = wb.active

ws["A1"] = "Cantidad"
ws["B1"] = "Precio"
ws["C1"] = "Total"

datos = [
    (10, 1.5),
    (5, 2.0),
    (8, 1.2),
]

fila = 2
for cantidad, precio in datos:
    ws.cell(row=fila, column=1, value=cantidad)
    ws.cell(row=fila, column=2, value=precio)
    # Formula: =A2*B2
    ws.cell(row=fila, column=3, value=f"=A{fila}*B{fila}")
    fila += 1

# Total general
ws["B6"] = "TOTAL"
ws["C6"] = "=SUM(C2:C4)"

wb.save("informe_con_formulas.xlsx")
```

Cuando abras el archivo en Excel, las fórmulas se calcularán. Si luego vuelves a leerlo con `data_only=True`, obtendrás los valores.

---

## 41.2 Generar PDFs básicos desde Python

Para generar PDFs desde código hay varias opciones; una de las más usadas es **ReportLab**.

Instalación:

```bash
pip install reportlab
```

### 41.2.1 PDF de texto simple

Ejemplo: generar un reporte mensual simple con título y algunas líneas de texto:

```python
# reporte_pdf_simple.py

from reportlab.lib.pagesizes import A4
from reportlab.pdfgen import canvas

def generar_reporte_pdf(nombre_archivo: str, titulo: str, lineas: list[str]):
    c = canvas.Canvas(nombre_archivo, pagesize=A4)
    ancho, alto = A4

    # Título
    c.setFont("Helvetica-Bold", 18)
    c.drawString(72, alto - 72, titulo)  # 72 puntos = 1 pulgada de margen superior

    # Cuerpo
    c.setFont("Helvetica", 12)
    y = alto - 100
    for linea in lineas:
        c.drawString(72, y, linea)
        y -= 18  # bajar línea

        # Si llegamos al final de la página, crear nueva
        if y < 72:
            c.showPage()
            c.setFont("Helvetica", 12)
            y = alto - 72

    c.save()


def main():
    lineas = [
        "Informe mensual de ventas",
        "",
        "Total de operaciones: 123",
        "Importe total: USD 45.678,90",
        "",
        "Detalle por región:",
        " - Norte: 12.345,60",
        " - Sur: 10.234,50",
        " - Este: 15.099,80",
        " - Oeste: 8.000,00",
    ]
    generar_reporte_pdf("reporte_mensual.pdf", "Reporte de ventas - Enero 2024", lineas)
    print("PDF generado.")


if __name__ == "__main__":
    main()
```

Este ejemplo:

* Usa tamaño A4.
* Dibuja texto en coordenadas (x, y) medidas en puntos.
* Crea nuevas páginas si el contenido no entra.

---

### 41.2.2 Tablas simples en PDF

Para un reporte más administrativo (por ejemplo, listado de facturas) puedes usar la parte de “platypus” de ReportLab, que facilita la creación de tablas.

```python
# reporte_pdf_tabla.py

from reportlab.lib import colors
from reportlab.lib.pagesizes import A4
from reportlab.platypus import SimpleDocTemplate, Table, TableStyle, Paragraph, Spacer
from reportlab.lib.styles import getSampleStyleSheet

def generar_reporte_facturas(nombre_archivo: str, filas: list[list[str]]):
    doc = SimpleDocTemplate(nombre_archivo, pagesize=A4)
    elementos = []
    estilos = getSampleStyleSheet()

    # Título
    titulo = Paragraph("Listado de facturas", estilos["Title"])
    elementos.append(titulo)
    elementos.append(Spacer(1, 12))

    # Tabla
    tabla = Table(filas)

    estilo_tabla = TableStyle([
        ("BACKGROUND", (0, 0), (-1, 0), colors.lightgrey),
        ("TEXTCOLOR", (0, 0), (-1, 0), colors.black),
        ("ALIGN", (0, 0), (-1, -1), "CENTER"),
        ("GRID", (0, 0), (-1, -1), 0.5, colors.grey),
        ("FONTNAME", (0, 0), (-1, 0), "Helvetica-Bold"),
        ("PADDING", (0, 0), (-1, -1), 4),
    ])
    tabla.setStyle(estilo_tabla)

    elementos.append(tabla)

    doc.build(elementos)


def main():
    filas = [
        ["Fecha", "Cliente", "Número", "Importe"],
        ["2024-01-01", "Ana", "F-0001", "100.00"],
        ["2024-01-02", "Luis", "F-0002", "250.50"],
        ["2024-01-03", "María", "F-0003", "300.00"],
    ]

    generar_reporte_facturas("facturas.pdf", filas)
    print("PDF con tabla generado.")


if __name__ == "__main__":
    main()
```

Este enfoque es ideal para:

* Listados de facturas.
* Nominas de alumnos o empleados.
* Resúmenes de inventario.

---

## 41.3 Manipulación de documentos (Word / DOCX)

Aunque el usuario final siga trabajando en Word, tú puedes **prellenar** documentos, generar plantillas, actas, contratos, certificados, etc. Para eso se usa normalmente `python-docx`.

Instalación:

```bash
pip install python-docx
```

### 41.3.1 Crear un documento desde cero

```python
# crear_docx_simple.py

from docx import Document

def main():
    doc = Document()
    doc.add_heading("Informe de actividad", level=1)

    doc.add_paragraph(
        "Este informe resume las actividades realizadas durante el mes de enero de 2024."
    )

    doc.add_heading("Resumen ejecutivo", level=2)
    doc.add_paragraph(
        "Se alcanzó el 95% de las metas de ventas y se incorporaron 3 clientes nuevos."
    )

    doc.add_heading("Detalle", level=2)
    lista = doc.add_paragraph()
    lista.style = "List Bullet"
    lista.add_run("Meta de ventas alcanzada.")
    doc.add_paragraph("Nuevos clientes: Empresa A, Empresa B, Empresa C.", style="List Bullet")

    doc.save("informe_actividad.docx")
    print("Documento DOCX generado.")


if __name__ == "__main__":
    main()
```

Funciones clave:

* `add_heading(text, level=1..4)` agrega títulos.
* `add_paragraph(text, style=...)` agrega párrafos.
* Puedes asignar estilos de Word (como "List Bullet", "List Number", etc.).

---

### 41.3.2 Usar una plantilla y reemplazar marcadores

Caso típico: tienes un modelo de certificado o carta con “huecos” a completar (por ejemplo, `{{NOMBRE}}`, `{{FECHA}}`, etc.).

1. Creas un documento en Word con texto como:

   > Certifico que {{NOMBRE}} ha completado el curso el día {{FECHA}}.

2. Lo guardas como `plantilla_certificado.docx`.

3. Usas Python para reemplazar los marcadores:

```python
# rellenar_plantilla_docx.py

from docx import Document

def rellenar_plantilla(ruta_plantilla: str, ruta_salida: str, contexto: dict[str, str]):
    doc = Document(ruta_plantilla)

    for p in doc.paragraphs:
        for clave, valor in contexto.items():
            marcador = "{{" + clave + "}}"
            if marcador in p.text:
                # hay que reemplazar en los runs
                for run in p.runs:
                    if marcador in run.text:
                        run.text = run.text.replace(marcador, valor)

    doc.save(ruta_salida)


def main():
    contexto = {
        "NOMBRE": "Ana García",
        "FECHA": "01/02/2024",
        "CURSO": "Introducción a Python",
    }
    rellenar_plantilla(
        "plantilla_certificado.docx",
        "certificado_ana.docx",
        contexto,
    )
    print("Certificado generado.")


if __name__ == "__main__":
    main()
```

Notas:

* Word divide el texto en “runs” (fragmentos con formato).
* A veces un marcador puede estar partido en varios runs; para casos más complejos hay técnicas adicionales (p. ej., reconstruir el texto completo del párrafo y volver a generar los runs).
* Para plantillas controladas por ti (sin cambios de formato en medio del marcador) este enfoque simple suele ser suficiente.

Con este patrón puedes generar decenas o cientos de certificados, cartas de invitación, contratos personalizados, etc., leyendo los datos desde CSV o Excel y llamando a `rellenar_plantilla` en un bucle.

---

## 41.4 Flujo típico de automatización ofimática

Para ver el conjunto, imagina este flujo:

1. Un área de ventas exporta un `ventas.xlsx` del sistema.
2. Un script en Python:

   * Carga y limpia los datos (`pandas` + `openpyxl`).
   * Calcula totales por cliente y región.
   * Genera un `reporte_ventas.xlsx` bien formateado.
   * Crea un PDF `resumen_ventas.pdf` con tablas y gráficos.
3. Opcionalmente, otro script recorre una lista de clientes y:

   * Toma una plantilla `informe_cliente.docx`.
   * Rellena variables (`NOMBRE`, `MES`, `TOTAL_COMPRAS`).
   * Genera un archivo por cliente, listo para revisar y enviar.

Este tipo de automatización:

* Reduce errores manuales (copiar/pegar, sumar a mano).
* Aumenta la velocidad de generación de informes.
* Libera tiempo para tareas de análisis, no de mecanografía.

---

## 41.5 Resumen del capítulo

En este capítulo:

* Aprendiste a usar **`openpyxl`** para crear, leer y modificar archivos Excel (`.xlsx`): escritura de celdas, lectura de datos, uso de estilos básicos, ajuste de columnas y escritura de fórmulas, orientado a informes administrativos.
* Viste cómo generar **PDFs básicos** con **ReportLab**, tanto con texto simple como con tablas usando `SimpleDocTemplate` y `Table`, ideales para listados, facturas y resúmenes formales.
* Conociste **`python-docx`** para crear y manipular documentos de Word: generación de informes desde cero y, sobre todo, uso de **plantillas** con marcadores para crear certificados, cartas y documentos personalizados.
* Integramos estas herramientas en un **flujo de trabajo ofimático** típico: leer datos desde hojas de cálculo, procesarlos con Python y generar salidas listas para ser distribuidas en formatos habituales de oficina (Excel, PDF, Word).

---

# Capítulo 42

## Interacción con hardware y sistema operativo

En este punto del libro ya tienes una buena base de Python “de puertas para adentro”: estructuras de datos, archivos, GUIs, web, análisis de datos. El siguiente paso es empezar a relacionarte con **el sistema operativo y el hardware**: leer información de la máquina, monitorear recursos y escribir pequeños scripts de mantenimiento que automaticen tareas rutinarias.

En este capítulo veremos:

* Cómo obtener información del sistema (SO, CPU, memoria).
* Cómo trabajar con el sistema de archivos para revisar espacio y detectar archivos problemáticos.
* Cómo monitorizar CPU, RAM y disco con una librería externa.
* Ejemplos de scripts de mantenimiento que podrías ejecutar de forma periódica.
* Una introducción suave a la automatización de tareas de administración sin meternos todavía en bajo nivel.

---

## 42.1 Información básica del sistema con la biblioteca estándar

Python incluye varios módulos para inspeccionar el entorno sin instalar nada adicional.

### 42.1.1 `platform` y `sys`: tipo de sistema y versión

```python
import platform
import sys

def mostrar_info_basica():
    print("=== Información básica del sistema ===")
    print("Sistema operativo:", platform.system())
    print("Versión SO:", platform.release())
    print("Versión detallada SO:", platform.version())
    print("Arquitectura:", platform.machine())
    print("Procesador:", platform.processor())
    print("Python:", sys.version)
    print("Implementación:", platform.python_implementation())

if __name__ == "__main__":
    mostrar_info_basica()
```

Con este script obtendrás un resumen de:

* Tipo de sistema (Windows, Linux, Darwin/macOS).
* Versión, arquitectura, procesador.
* Versión de Python con la que estás ejecutando el script.

Este tipo de información es muy útil en scripts que deben adaptarse según el sistema.

### 42.1.2 `os` y variables de entorno

El módulo `os` permite interactuar con partes del sistema operativo:

```python
import os

def mostrar_rutas_importantes():
    print("Directorio actual:", os.getcwd())
    print("Usuario activo:", os.getenv("USERNAME") or os.getenv("USER"))
    print("HOME:", os.path.expanduser("~"))

    print("\nAlgunas variables de entorno:")
    for clave in ("PATH", "SHELL", "COMSPEC"):
        valor = os.getenv(clave)
        if valor:
            print(f"{clave} = {valor[:60]}...")

if __name__ == "__main__":
    mostrar_rutas_importantes()
```

* `os.getcwd()` devuelve el directorio de trabajo actual.
* `os.getenv` lee variables de entorno (PATH, HOME, etc.).
* `os.path.expanduser("~")` da la carpeta de usuario.

---

## 42.2 Sistema de archivos y tareas de mantenimiento

Muchos scripts de “administración ligera” giran en torno a archivos: buscar, ordenar, medir, limpiar.

Usaremos `pathlib`, que ofrece una API más moderna que `os.path`.

### 42.2.1 Listar archivos y tamaños

```python
from pathlib import Path

def listar_archivos(ruta: str):
    base = Path(ruta)
    if not base.exists():
        print(f"La ruta {ruta} no existe.")
        return

    print(f"=== Contenido de {base.resolve()} ===")
    for item in base.iterdir():
        tipo = "DIR" if item.is_dir() else "FILE"
        tamaño = item.stat().st_size if item.is_file() else 0
        print(f"{tipo:4} {tamaño:10d} bytes  {item.name}")

if __name__ == "__main__":
    listar_archivos(".")
```

Esto te da una visión rápida de qué hay en una carpeta y cuánto ocupa cada archivo.

### 42.2.2 Localizar archivos muy grandes

Un problema típico de mantenimiento es detectar qué ocupa espacio en disco. Un script simple:

```python
from pathlib import Path

def archivos_grandes(ruta: str, minimo_mb: float = 100.0):
    base = Path(ruta)
    umbral = minimo_mb * 1024 * 1024

    print(f"=== Archivos mayores a {minimo_mb} MB en {base.resolve()} ===")

    for archivo in base.rglob("*"):
        if archivo.is_file():
            tamaño = archivo.stat().st_size
            if tamaño >= umbral:
                tamaño_mb = tamaño / (1024 * 1024)
                print(f"{tamaño_mb:8.2f} MB  {archivo}")

if __name__ == "__main__":
    archivos_grandes(".", minimo_mb=10)
```

* `rglob("*")` recorre recursivamente subdirectorios.
* Puedes usar este script con rutas como `C:\` (con cuidado) o `/home/usuario` para investigar qué consume espacio.

### 42.2.3 Limpiar archivos temporales antiguos (con precaución)

Ejemplo orientado a mantenimiento: eliminar archivos temporales de más de X días en una carpeta de logs.

```python
import time
from pathlib import Path

def limpiar_archivos_viejos(ruta: str, dias: int = 30, simulacion: bool = True):
    base = Path(ruta)
    ahora = time.time()
    limite_segundos = dias * 24 * 60 * 60

    print(f"=== Limpieza de archivos en {base.resolve()} (mayores a {dias} días) ===")
    print("Modo simulación:", simulacion)

    for archivo in base.rglob("*"):
        if not archivo.is_file():
            continue

        edad_segundos = ahora - archivo.stat().st_mtime
        if edad_segundos > limite_segundos:
            edad_dias = edad_segundos / (24 * 60 * 60)
            print(f"Eliminar: {archivo} (edad {edad_dias:.1f} días)")
            if not simulacion:
                try:
                    archivo.unlink()
                except Exception as e:
                    print(f"  Error al eliminar {archivo}: {e}")

if __name__ == "__main__":
    # Primero pruébalo con simulacion=True para ver qué borraría
    limpiar_archivos_viejos("logs", dias=60, simulacion=True)
```

Buenas prácticas:

* Siempre empieza en modo “simulación” (no borra nada, solo muestra).
* Limita el alcance a carpetas específicas (por ejemplo, `logs/`, `temp/`).
* No ejecutes scripts de borrado en rutas críticas sin estar muy seguro de lo que haces.

---

## 42.3 Monitoreo de recursos con `psutil`

Para leer métricas como uso de CPU, memoria o disco de forma portátil, una de las mejores opciones es la librería externa **`psutil`**.

Instalación:

```bash
pip install psutil
```

### 42.3.1 Uso de CPU, memoria y disco

```python
import psutil

def mostrar_recursos():
    print("=== CPU ===")
    print("Porcentaje de uso:", psutil.cpu_percent(interval=1), "%")
    print("Núcleos físicos:", psutil.cpu_count(logical=False))
    print("Lógicos (hilos):", psutil.cpu_count(logical=True))

    print("\n=== Memoria RAM ===")
    mem = psutil.virtual_memory()
    print("Total:", mem.total // (1024**2), "MB")
    print("Usada:", mem.used // (1024**2), "MB")
    print("Libre:", mem.available // (1024**2), "MB")
    print("Porcentaje:", mem.percent, "%")

    print("\n=== Disco ===")
    disco = psutil.disk_usage("/")
    print("Total:", disco.total // (1024**3), "GB")
    print("Usado:", disco.used // (1024**3), "GB")
    print("Libre:", disco.free // (1024**3), "GB")
    print("Porcentaje:", disco.percent, "%")

if __name__ == "__main__":
    mostrar_recursos()
```

* `cpu_percent(interval=1)` mide uso de CPU durante 1 segundo.
* `virtual_memory()` y `disk_usage(path)` devuelven estructuras con totales y porcentajes.

### 42.3.2 Listar procesos más pesados

Otro típico script de administración es detectar procesos que consumen muchos recursos:

```python
import psutil

def procesos_mas_pesados(top: int = 5):
    procesos = []
    for p in psutil.process_iter(attrs=["pid", "name", "memory_info", "cpu_percent"]):
        try:
            info = p.info
            memoria = info["memory_info"].rss  # bytes
            procesos.append(
                (memoria, info["cpu_percent"], info["pid"], info["name"])
            )
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue

    # Ordenar por memoria descendente
    procesos.sort(reverse=True, key=lambda x: x[0])

    print(f"=== Top {top} procesos por uso de RAM ===")
    for memoria, cpu, pid, nombre in procesos[:top]:
        memoria_mb = memoria / (1024 * 1024)
        print(f"PID {pid:6d}  RAM {memoria_mb:8.1f} MB  CPU {cpu:5.1f}%  {nombre}")

if __name__ == "__main__":
    procesos_mas_pesados(top=10)
```

No estamos matando procesos, solo observando. Para administración real puedes combinar esto con alertas (por ejemplo, enviar un correo o escribir en un log si un proceso supera cierto umbral).

---

## 42.4 Scripts de mantenimiento integrados

Veamos un pequeño “panel” de mantenimiento que combine varias de las ideas anteriores: inspección de disco, archivos grandes y monitor de recursos.

```python
# mantenimiento_basico.py

from pathlib import Path
import psutil
import time

def resumen_disco(ruta: str):
    ruta_path = Path(ruta)
    uso = psutil.disk_usage(ruta_path)
    total_gb = uso.total / (1024**3)
    usado_gb = uso.used / (1024**3)
    libre_gb = uso.free / (1024**3)
    print(f"=== Disco en {ruta_path.resolve()} ===")
    print(f"Total:  {total_gb:.1f} GB")
    print(f"Usado:  {usado_gb:.1f} GB ({uso.percent:.1f}%)")
    print(f"Libre:  {libre_gb:.1f} GB")

def archivos_grandes(ruta: str, minimo_mb: float = 500.0):
    from pathlib import Path
    base = Path(ruta)
    umbral = minimo_mb * 1024 * 1024
    encontrados = []

    for archivo in base.rglob("*"):
        if archivo.is_file():
            tamaño = archivo.stat().st_size
            if tamaño >= umbral:
                encontrados.append((tamaño, archivo))

    encontrados.sort(reverse=True, key=lambda x: x[0])

    print(f"\n=== Archivos mayores a {minimo_mb} MB en {base.resolve()} ===")
    for tamaño, archivo in encontrados[:20]:
        print(f"{tamaño / (1024**2):8.1f} MB  {archivo}")

def monitor_cpu_ram(segundos: int = 10):
    print("\n=== Monitor simple CPU/RAM ===")
    print("Ctrl+C para detener.")
    try:
        for _ in range(segundos):
            cpu = psutil.cpu_percent(interval=1)
            mem = psutil.virtual_memory()
            print(
                f"CPU: {cpu:5.1f}%  "
                f"RAM usada: {mem.percent:5.1f}% "
                f"({mem.used // (1024**2)} MB / {mem.total // (1024**2)} MB)"
            )
    except KeyboardInterrupt:
        print("\nMonitor detenido por el usuario.")

def main():
    resumen_disco("/")
    archivos_grandes("/", minimo_mb=1000)
    monitor_cpu_ram(segundos=5)

if __name__ == "__main__":
    main()
```

Este script:

* Muestra un resumen de disco.
* Lista archivos mayores a cierto tamaño (por ejemplo, 1 GB).
* Mide CPU y RAM durante algunos segundos.

En un entorno real podrías adaptar rutas, límites y salida (por ejemplo, guardar en un log en lugar de imprimir).

---

## 42.5 Automatización y ejecución periódica

Python no reemplaza a los planificadores del sistema, sino que se integra con ellos. Lo habitual es:

* Crear scripts que hagan una tarea concreta (limpiar, generar informes, comprobar espacio).
* Configurar el sistema operativo para que los ejecute periódicamente.

### 42.5.1 Lanzar comandos externos con `subprocess`

A veces necesitarás llamar a herramientas del sistema (por ejemplo, `df` en Linux o `wmic` en Windows). Puedes hacerlo con `subprocess`:

```python
import subprocess

def ejecutar_comando(comando: str):
    print(f"=== Ejecutando: {comando} ===")
    resultado = subprocess.run(
        comando,
        shell=True,
        capture_output=True,
        text=True,
    )
    print("Código de salida:", resultado.returncode)
    print("Salida estándar:")
    print(resultado.stdout)
    if resultado.stderr:
        print("Errores:")
        print(resultado.stderr)

if __name__ == "__main__":
    ejecutar_comando("echo Hola desde el sistema")
```

Reglas básicas:

* Para comandos sencillos y controlados, `shell=True` es práctico, pero siempre evita pasar datos no confiables del usuario.
* Comprueba `returncode` para saber si la orden tuvo éxito.

### 42.5.2 Programar tu script: cron y Task Scheduler

Aunque no entraremos en detalle (porque depende del sistema), la filosofía es:

* **En Linux / macOS**:

  * Usar `cron` o `systemd timers`.
  * Ejemplo conceptual de entrada en `crontab -e`:

    ```text
    0 3 * * * /usr/bin/python3 /ruta/a/mantenimiento_basico.py >> /var/log/mantenimiento.log 2>&1
    ```
* **En Windows**:

  * Usar el **Programador de tareas** (Task Scheduler).
  * Crear una tarea que ejecute `python.exe` con el argumento `ruta\al\script.py` a la hora programada.

La idea clave: el **planificador se encarga del “cuándo”**; tu script se encarga del “qué”.

---

## 42.6 Resumen del capítulo

En este capítulo:

* Aprendiste a obtener **información del sistema** usando la biblioteca estándar (`platform`, `sys`, `os`), incluyendo datos del sistema operativo, arquitectura, procesador y variables de entorno.
* Trabajaste con el **sistema de archivos** usando `pathlib` para listar archivos, medir tamaños, localizar archivos muy grandes y plantear scripts de limpieza de archivos antiguos, siempre con énfasis en probar primero en modo simulación antes de borrar.
* Conociste la librería externa **`psutil`** para **monitorizar recursos**: uso de CPU, memoria y disco, y para listar procesos ordenados por consumo de RAM.
* Integramos varios conceptos en un **script de mantenimiento básico** que resume el espacio de disco, localiza archivos grandes y ofrece un monitor simple de CPU/RAM.
* Viste cómo usar `subprocess` para **ejecutar comandos externos** y la filosofía de integrar tus scripts con los planificadores del sistema (cron en Linux/macOS, Task Scheduler en Windows) para conseguir automatización periódica sin entrar aún en detalles de bajo nivel.

---

# Capítulo 43

## Buenas prácticas de estilo y legibilidad

Programar no es solo hacer que el código funcione. Escribir código profesional implica que pueda ser **leído, entendido y mantenido** por otras personas (y por ti mismo dentro de seis meses). En proyectos reales, la mayoría del tiempo no se invierte en escribir código nuevo, sino en **leer y modificar código existente**. Por eso, las buenas prácticas de estilo no son decoración: son una herramienta de productividad y trabajo en equipo.

En este capítulo veremos:

* Qué es PEP 8 y cómo se traduce en reglas concretas.
* Cómo elegir **nombres claros** para variables, funciones y clases.
* Cuándo y cómo escribir **comentarios útiles** y docstrings.
* Uso de formateadores automáticos como `black`.
* Uso de linters como `flake8`, `pylint` o `ruff`.
* Por qué todo esto es clave para colaborar en proyectos medianos y grandes.

---

## 43.1 PEP 8: la guía de estilo oficial de Python

**PEP 8** es el documento que define el estilo recomendado para el código Python. No es una ley obligatoria, pero sí un estándar de facto: la mayoría de empresas y proyectos abiertos lo siguen (con pequeñas variaciones).

Algunas reglas clave:

1. **Sangría**: 4 espacios por nivel (no usar tabuladores).

2. **Largo de línea**: alrededor de 79–100 caracteres como máximo.

3. **Espacios alrededor de operadores**:

   ```python
   x = 1 + 2      # Bien
   x=1+2          # Difícil de leer
   ```

4. **Espacios después de coma**:

   ```python
   func(1, 2, 3)  # Bien
   func(1,2,3)    # Incómodo
   ```

5. **Líneas en blanco**:

   * 2 líneas en blanco entre funciones o clases de primer nivel.
   * 1 línea entre métodos dentro de una clase.

6. **Imports**:

   * Un import por línea:

     ```python
     import os
     import sys
     ```
   * Orden recomendado:

     1. librerías estándar
     2. librerías de terceros
     3. módulos del propio proyecto

   Separados por líneas en blanco.

Con el tiempo muchas de estas reglas se vuelven automáticas, pero al principio conviene ver ejemplos.

---

## 43.2 Nombres claros: el 50 % de la legibilidad

Un código con buena lógica pero malos nombres es difícil de seguir. Algunas pautas:

### 43.2.1 Estilos de nombres

En Python se suele usar:

* `snake_case` para variables y funciones:
  `total_ventas`, `calcular_promedio`, `enviar_reporte`.
* `PascalCase` para clases:
  `Usuario`, `ReporteMensual`, `GestorDeArchivos`.
* `UPPER_SNAKE_CASE` para constantes:
  `MAX_INTENTOS`, `RUTA_LOGS`, `TASA_IVA`.

Ejemplos:

```python
# Mal: nombres genéricos, abreviaturas confusas
def f(a, b):
    return a * 1.21 + b

# Bien: más claros
def calcular_precio_final(precio_base, costos_adicionales, tasa_iva=0.21):
    return precio_base * (1 + tasa_iva) + costos_adicionales
```

### 43.2.2 Longitud adecuada

* Nombres demasiado cortos (`x`, `y`, `a`) solo se justifican en contextos muy acotados, como bucles simples:

  ```python
  for i in range(10):
      ...
  ```
* Nombres excesivamente largos también pueden molestar. Busca el equilibrio:

  * `contador_clientes_activos` es mejor que `cca`, pero quizá con `clientes_activos` ya alcanza.

### 43.2.3 Evitar nombres ambiguos o engañosos

```python
# Malo: ¿está activo? ¿es un contador?
activo = 3

# Mejor:
cantidad_usuarios_activos = 3
```

Piensa en el nombre como si fuese un “mini comentario” sobre el propósito de la variable.

---

## 43.3 Comentarios y docstrings: explicar el “por qué”

Un error común es creer que “código limpio no necesita comentarios”. La realidad es más matizada:

* Comentarios para explicar el **por qué** se hace algo, no el “qué” evidente.
* Docstrings para documentar **funciones, clases y módulos**.
* Evitar comentarios redundantes que solo repiten lo obvio.

### 43.3.1 Comentarios útiles

```python
# Malo: comentario redundante
i = 0  # inicializa i en cero

# Mejor: aporta contexto
# Usamos un índice manual porque el archivo puede tener líneas vacías
indice_linea = 0
```

Otro ejemplo:

```python
# Malo
descuento = precio * 0.15  # calcula descuento

# Mejor
# Descuento de promoción de verano: 15 % sobre el precio listado
descuento = precio * 0.15
```

### 43.3.2 Docstrings en funciones

Un **docstring** es una cadena al inicio de una función, clase o módulo que describe su propósito.

```python
def calcular_total_con_impuestos(subtotal, tasa_iva=0.21):
    """
    Calcula el total de una factura incluyendo impuestos.

    :param subtotal: Importe antes de impuestos.
    :param tasa_iva: Tasa de IVA como número decimal (por defecto 0.21).
    :return: Total con impuestos incluidos.
    """
    return subtotal * (1 + tasa_iva)
```

Ventajas:

* Herramientas como `help(calcular_total_con_impuestos)` muestran el docstring.
* Linters y generadores de documentación pueden usarlo.
* Facilitan el onboarding de otros desarrolladores.

No hace falta documentar cada función trivial, pero sí las que forman parte de la “API” interna o pública de tu código.

---

## 43.4 `black`: formateo automático del código

Revisar manualmente espacios, sangrías y saltos de línea es una pérdida de tiempo. El formateador **`black`** resuelve este problema aplicando un estilo consistente a todo tu código.

### 43.4.1 Instalación y uso básico

Instalación:

```bash
pip install black
```

Uso básico en consola:

```bash
black mi_script.py
```

`black`:

* Reescribe el archivo con un estilo uniforme.
* Ajusta sangrías, líneas largas, comillas, etc.
* Es “opinado”: no te ofrece mil opciones, sino un estilo establecido.

Puedes pasar directorios:

```bash
black src/ tests/
```

### 43.4.2 Integración con editores

La mayoría de editores modernos (VS Code, PyCharm, etc.) permiten:

* Ejecutar `black` al guardar el archivo.
* Ver diferencias antes de aplicar.

La idea es que **dejes de pensar en el formateo**; solo escribes y `black` se encarga de lo mecánico.

---

## 43.5 Linters: `flake8`, `pylint`, `ruff`

Los **linters** son herramientas que analizan tu código en busca de:

* Problemas de estilo (PEP 8).
* Errores potenciales (variables no usadas, imports muertos, condiciones imposibles, etc.).
* Olores de código (funciones demasiado largas, nombres confusos, duplicado, etc., según el linter).

### 43.5.1 `flake8`: ligero y estándar

Instalación:

```bash
pip install flake8
```

Uso:

```bash
flake8 mi_proyecto/
```

Te mostrará mensajes del tipo:

```text
mi_script.py:10:1: F401 'os' imported but unused
mi_script.py:15:80: E501 line too long (95 > 79 characters)
```

* `F401`: import no utilizado.
* `E501`: línea demasiado larga, según PEP 8.

Puedes ajustar las reglas ignoradas en un archivo `setup.cfg` o `tox.ini`.

### 43.5.2 `pylint`: análisis más profundo

`pylint` va un paso más allá:

* Asigna una “nota” global a tu código.
* Detecta patrones más complejos.
* A veces puede ser demasiado estricto para proyectos pequeños, pero es muy útil en código empresarial.

Instalación:

```bash
pip install pylint
```

Uso:

```bash
pylint mi_script.py
```

Verás advertencias sobre:

* Nombres poco claros.
* Falta de docstrings.
* Uso de variables no definidas, etc.

### 43.5.3 `ruff`: linter rápido y multipropósito

`ruff` es un linter moderno que integra muchas reglas de `flake8` y otros en una herramienta muy rápida.

Instalación:

```bash
pip install ruff
```

Uso:

```bash
ruff check mi_proyecto/
```

También puede formatear y corregir algunos problemas automáticamente.

---

## 43.6 Flujo de trabajo recomendado

Una forma sana de trabajar en proyectos es combinar:

1. **Formateador automático** (`black` o similar):

   * Se encarga de estilo mecánico (sangrías, saltos de línea).
   * Ejecutado al guardar o antes de hacer commit.

2. **Linter** (`flake8`, `ruff`, `pylint`):

   * Señala problemas de estilo, errores potenciales y malas prácticas.
   * Ejecutado antes de subir cambios o integrado en CI (integración continua).

Por ejemplo, un flujo típico:

* Escribes tu código sin preocuparte demasiado por el formateo.
* Guardas, el editor ejecuta `black` automáticamente.
* Ejecutas `ruff` o `flake8` para revisar problemas.
* Corriges los avisos importantes.
* Haces commit.

De este modo, el equipo comparte:

* El mismo estilo visual (evita discusiones sobre espacios y comillas).
* Un mínimo estándar de calidad.

---

## 43.7 Legibilidad y trabajo en equipo

Más allá de las herramientas, hay principios generales que mejoran la vida de todos:

### 43.7.1 Funciones cortas y enfocadas

* Una función debería hacer **una sola cosa**, o al menos un grupo de cosas muy relacionadas.
* Si tu función supera fácilmente las 30–40 líneas, quizá sea momento de dividirla.

```python
# Demasiadas responsabilidades
def procesar_archivo_y_generar_informe(ruta):
    # abre archivo
    # limpia datos
    # calcula estadísticas
    # genera gráfico
    # guarda pdf
    # envía correo
    ...

# Mejor: descomponer
def leer_y_limpiar_datos(ruta):
    ...

def calcular_estadisticas(df):
    ...

def generar_pdf_estadisticas(est, ruta_pdf):
    ...

def enviar_informe_por_correo(ruta_pdf, destinatarios):
    ...
```

Esto no solo mejora la legibilidad; también facilita las pruebas unitarias y la reutilización.

### 43.7.2 Cohesión y acoplamiento

Sin entrar en teoría pesada:

* **Alta cohesión**: las partes del código que están juntas deben estar fuertemente relacionadas.
* **Bajo acoplamiento**: un módulo no debería depender innecesariamente de detalles internos de otro.

Ejemplo práctico:

* Un módulo `reportes.py` que define funciones para generar informes.
* Otro `datos.py` que se encarga de acceder a la base de datos.

Que `reportes.py` llame a funciones públicas de `datos.py` es normal; que acceda a variables internas o estructuras privadas no lo es.

### 43.7.3 Comentarios en equipo y convenciones explícitas

En proyectos reales se suele formalizar:

* Un archivo `CONTRIBUTING.md` con reglas de estilo y flujos de trabajo.
* Uso de plantillas de docstring.
* Reglas específicas: por ejemplo, “toda función pública debe tener docstring” o “prohibido usar variables de una sola letra salvo en bucles simples”.

Lo importante es que el equipo entienda que el código no es solo funcional, sino también una forma de comunicación.

---

## 43.8 Resumen del capítulo

En este capítulo:

* Conociste **PEP 8** como guía de estilo oficial de Python y revisaste sus reglas más prácticas: sangría, largo de línea, espacios, imports y organización general.
* Profundizaste en la importancia de **nombres claros**, usando `snake_case`, `PascalCase` y constantes en mayúsculas, evitando abreviaturas confusas y nombres engañosos.
* Viste cómo escribir **comentarios útiles**, enfocándote en el “por qué” y no en repetir lo obvio, y cómo usar **docstrings** para documentar funciones y clases.
* Aprendiste a usar **`black`** para el formateo automático del código, eliminando discusiones sobre estilo mecánico.
* Conociste linters como **`flake8`**, **`pylint`** y **`ruff`**, que ayudan a encontrar errores potenciales, problemas de estilo y malas prácticas antes de que lleguen a producción.
* Revisaste principios generales de **legibilidad y trabajo en equipo**: funciones cortas y enfocadas, alta cohesión, bajo acoplamiento y convenciones compartidas.

---

# Capítulo 44

## Estructura profesional de proyectos

Hasta ahora has escrito muchos scripts y módulos sueltos. Eso está bien para aprender, pero en cuanto un proyecto crece un poco, necesitas algo más sólido que “un archivo gigante en el escritorio”. La **estructura del proyecto** es lo que diferencia un script improvisado de un proyecto profesional que puede crecer, testearse, documentarse y publicarse.

En este capítulo aprenderás:

* Cómo organizar carpetas, módulos y paquetes.
* Dónde colocar los tests, la documentación y los archivos de configuración.
* Un esqueleto de proyecto estándar que puedas reutilizar para nuevos proyectos.
* Algunos consejos para preparar tu código para ser instalable (como paquete) más adelante.

La idea es que, al terminar, puedas crear un nuevo proyecto con una base limpia y clara, sin “inventar” cada vez la estructura.

---

## 44.1 De script suelto a proyecto organizado

El punto de partida habitual es algo así:

```text
mi_script.py
```

O quizás:

```text
script1.py
script2.py
utilidades.py
```

Esto se vuelve inmanejable muy rápido: no hay separación clara entre código de aplicación, utilidades, tests, datos, etc. El objetivo es pasar a algo más estructurado:

```text
mi_proyecto/
    src/
        mi_proyecto/
            __init__.py
            core.py
            utils.py
    tests/
        test_core.py
        test_utils.py
    docs/
        index.md
    pyproject.toml
    README.md
    .gitignore
```

No es la única forma posible, pero se parece bastante a lo que encontrarás en la mayoría de proyectos modernos.

---

## 44.2 Módulos y paquetes: repaso rápido

Para entender la estructura, repasemos la terminología:

* **Módulo**: archivo `.py` importable.

  * Ejemplo: `utils.py` es un módulo; lo importas con `import utils` o `from utils import algo`.

* **Paquete**: carpeta con un archivo `__init__.py` dentro.

  * Ejemplo:

    ```text
    mi_proyecto/
        __init__.py
        core.py
        utils.py
    ```

    Se importa con `import mi_proyecto.core`.

El paquete te permite agrupar varios módulos relacionados bajo un mismo “apellido” (`mi_proyecto`). Dentro de un paquete puedes tener subpaquetes, y así organizar proyectos grandes en niveles.

---

## 44.3 Estructura básica recomendada

Un esquema general (simplificado) podría ser:

```text
mi_proyecto/
    src/
        mi_proyecto/
            __init__.py
            core.py
            utils.py
            cli.py
    tests/
        test_core.py
        test_utils.py
    docs/
        index.md
    examples/
        ejemplo_basico.py
    pyproject.toml
    README.md
    LICENSE
    .gitignore
```

Veamos el rol de cada parte.

### 44.3.1 Carpeta `src/` y paquete principal

La carpeta `src/` contiene el **código fuente** de tu proyecto. Dentro de ella:

```text
src/
    mi_proyecto/
        __init__.py
        core.py
        utils.py
        cli.py
```

Ventajas de usar un directorio `src/`:

* Evita ciertos problemas al ejecutar tests desde la raíz (no se mezcla el código instalado con el local).
* Obliga a que las importaciones sean explícitas (`from mi_proyecto.core import ...`), en lugar de importar “por accidente” archivos sueltos en la raíz.

El paquete principal (`mi_proyecto/`) es el “nombre” de tu librería o aplicación. Dentro puedes agrupar:

* `core.py`: lógica principal.
* `utils.py`: funciones auxiliares.
* `cli.py`: punto de entrada para una herramienta de línea de comandos, si la hay.
* Subcarpetas como `services`, `models`, `api`, etc., en proyectos más grandes.

### 44.3.2 Carpeta `tests/`

Aquí van tus **tests**:

```text
tests/
    test_core.py
    test_utils.py
```

Convenciones habituales:

* Nombres `test_*.py` o `*_test.py`.
* Uso de frameworks como `pytest`.
* Los tests importan desde el paquete principal, igual que lo harán los usuarios:

  ```python
  # tests/test_core.py
  from mi_proyecto.core import funcion_principal

  def test_funcion_principal():
      resultado = funcion_principal(2, 3)
      assert resultado == 5
  ```

Separar tests en su carpeta evita mezclar código de producción con código de prueba.

### 44.3.3 Carpeta `docs/`

La documentación, en el formato que prefieras:

```text
docs/
    index.md
    uso_basico.md
    referencia_api.md
```

Aunque al principio sea mínima, es bueno acostumbrarse a:

* Un `index.md` que explique qué hace el proyecto.
* Guías de uso básico.
* Ejemplos de código.

Más adelante podrías usar generadores de documentación (Sphinx, MkDocs) para convertir esto en una web.

### 44.3.4 Otros directorios habituales

* `examples/`: scripts de ejemplo que muestran casos de uso.
* `scripts/`: herramientas internas (por ejemplo, scripts para limpiar datos, generar fixtures, etc.).
* `data/` o `resources/`: datos estáticos, plantillas, archivos de configuración internamente usados por el proyecto.

---

## 44.4 Archivos de configuración clave

Un proyecto profesional no solo tiene código; también necesita metadata y configuración. Algunos archivos típicos:

### 44.4.1 `pyproject.toml`

Es el estándar moderno para definir proyectos en Python. Puede contener:

* Nombre del proyecto.
* Dependencias.
* Información de empaquetado.
* Configuración de herramientas (`black`, `ruff`, etc.).

Ejemplo muy simplificado:

```toml
[project]
name = "mi_proyecto"
version = "0.1.0"
description = "Un ejemplo de estructura profesional de proyecto en Python"
authors = [
    { name = "Alejandro G. Vera", email = "ejemplo@example.com" },
]
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
    "pandas",
    "requests",
]

[tool.black]
line-length = 88
target-version = ["py310"]

[tool.ruff]
line-length = 88
```

No vamos a entrar en todo el detalle de empaquetado todavía, pero tener este archivo desde el principio te permite:

* Instalar el proyecto en modo editable (`pip install -e .`).
* Mantener dependencias y configuración en un solo lugar.

### 44.4.2 `README.md`

El README es la puerta de entrada al proyecto:

* Explica qué hace el proyecto.
* Cómo instalarlo.
* Cómo usarlo en 3–4 pasos.
* A veces incluye ejemplos y capturas.

Ejemplo mínimo:

# mi_proyecto

Pequeña librería de ejemplo para demostrar una estructura profesional de proyecto en Python.

## Instalación

```bash
pip install -e .
````

## Uso básico

```python
from mi_proyecto.core import saludar

print(saludar("Alexx"))
```

````

(En el libro deberás escapar correctamente los bloques de código si mezclas Markdown.)

### 44.4.3 `.gitignore`

Si usas Git (muy recomendable), `.gitignore` define qué archivos o carpetas no se deben versionar (archivos temporales, compilados, entornos virtuales, etc.).

Ejemplo típico:

```text
# Entornos virtuales
venv/
.env/

# Archivos de Python generados
__pycache__/
*.pyc

# Archivos de herramientas
.coverage
.mypy_cache/
.pytest_cache/

# Archivos de sistema
.DS_Store
Thumbs.db
````

Puedes partir de plantillas estándar (por ejemplo, el `.gitignore` recomendado para Python en GitHub) y adaptarlo.

### 44.4.4 Licencia (`LICENSE`)

Si planeas compartir el código (en GitHub, por ejemplo), es buena práctica incluir una licencia:

* MIT, Apache-2.0, GPL-3.0, etc.
* Define qué pueden y no pueden hacer otros con tu código.

Aunque no entremos en detalles legales, incluir una licencia explícita evita ambigüedades.

---

## 44.5 Crear un esqueleto reutilizable

Vamos a construir un pequeño “esqueleto base” que puedas copiar para cualquier nuevo proyecto.

Supongamos que quieres crear un proyecto llamado `gestion_tareas`. Podrías tener:

```text
gestion_tareas/
    src/
        gestion_tareas/
            __init__.py
            core.py
            cli.py
    tests/
        test_core.py
    docs/
        index.md
    pyproject.toml
    README.md
    .gitignore
```

### 44.5.1 Contenido inicial de `src/gestion_tareas/core.py`

```python
# src/gestion_tareas/core.py

"""
Módulo core de gestion_tareas.

Aquí iría la lógica principal de tu aplicación/librería.
"""


def agregar_tarea(lista_tareas: list[str], descripcion: str) -> None:
    """
    Agrega una nueva tarea a la lista.

    :param lista_tareas: Lista de tareas existentes.
    :param descripcion: Descripción de la nueva tarea.
    """
    lista_tareas.append(descripcion)


def listar_tareas(lista_tareas: list[str]) -> list[str]:
    """
    Devuelve una copia de la lista de tareas.

    :param lista_tareas: Lista de tareas existentes.
    :return: Lista de tareas.
    """
    return list(lista_tareas)
```

### 44.5.2 Contenido inicial de `src/gestion_tareas/cli.py`

```python
# src/gestion_tareas/cli.py

"""
Punto de entrada de línea de comandos para gestion_tareas.
"""

from .core import agregar_tarea, listar_tareas


def main():
    tareas: list[str] = []

    while True:
        print("\n1) Agregar tarea")
        print("2) Listar tareas")
        print("3) Salir")
        opcion = input("Elige una opción: ").strip()

        if opcion == "1":
            descripcion = input("Descripción de la tarea: ").strip()
            agregar_tarea(tareas, descripcion)
            print("Tarea agregada.")
        elif opcion == "2":
            print("\nTareas pendientes:")
            for i, t in enumerate(listar_tareas(tareas), start=1):
                print(f"{i}. {t}")
        elif opcion == "3":
            print("Hasta luego.")
            break
        else:
            print("Opción no válida.")
```

### 44.5.3 Test inicial en `tests/test_core.py`

```python
# tests/test_core.py

from gestion_tareas.core import agregar_tarea, listar_tareas


def test_agregar_y_listar_tareas():
    tareas: list[str] = []
    agregar_tarea(tareas, "Estudiar Python")
    agregar_tarea(tareas, "Escribir tests")

    resultado = listar_tareas(tareas)

    assert resultado == ["Estudiar Python", "Escribir tests"]
    # Nos aseguramos de que listar_tareas devuelva una copia
    assert resultado is not tareas
```

### 44.5.4 `pyproject.toml` mínimo

```toml
[project]
name = "gestion_tareas"
version = "0.1.0"
description = "Ejemplo de estructura profesional de proyecto en Python."
readme = "README.md"
requires-python = ">=3.10"
dependencies = []

[tool.black]
line-length = 88

[tool.ruff]
line-length = 88
select = ["E", "F", "W"]
```

Con esto ya tienes un proyecto:

* Instalable en modo editable.
* Con tests básicos.
* Con estructura clara para crecer.

---

## 44.6 Adaptar la estructura según el tipo de proyecto

No todos los proyectos son iguales, pero puedes partir del mismo esqueleto y ajustar:

* **Librería** (por ejemplo, un paquete reutilizable que subes a PyPI):

  * Enfoque en el código bajo `src/mi_paquete`.
  * Documentación clara en `docs/`.
  * Tests extensos.
  * Configuración de empaquetado y versiones.

* **Aplicación de línea de comandos**:

  * Módulo `cli.py` o paquete `cli/`.
  * Entrypoints definidos en `pyproject.toml` (más adelante).
  * Tests centrados en la lógica de negocio, no en la interacción directa con `input()`.

* **Aplicación web**:

  * Submódulos como `api`, `models`, `routes`, `services`.
  * Directorio `config/` o variables de entorno para ajustes.
  * Integración con herramientas de despliegue, contenedores, etc.

La estructura base sigue siendo parecida; lo que cambia es la organización interna del paquete principal.

---

## 44.7 Resumen del capítulo

En este capítulo:

* Viste por qué es importante pasar de scripts sueltos a una **estructura de proyecto profesional**, donde el código, los tests, la documentación y la configuración están claramente separados.
* Repasaste la diferencia entre **módulos** y **paquetes**, y cómo agrupar módulos relacionados dentro de un paquete bajo `src/`.
* Conociste una estructura básica recomendada con carpetas como `src/`, `tests/`, `docs/`, `examples/` y archivos clave como `pyproject.toml`, `README.md`, `.gitignore` y `LICENSE`.
* Aprendiste a definir un **esqueleto reutilizable** de proyecto, incluyendo módulos iniciales (`core.py`, `cli.py`), tests de ejemplo y configuración mínima para herramientas como `black` y `ruff`.
* Entendiste que, aunque el detalle puede variar según el tipo de proyecto (librería, CLI, aplicación web), la filosofía general se mantiene: código organizado, tests separados, documentación accesible y configuración centralizada.

---

# Capítulo 45

## Distribución de paquetes y publicación en PyPI

Ya sabes crear proyectos organizados, escribir código limpio y añadir tests. El siguiente paso lógico es **compartir tus librerías con el mundo**: que cualquiera pueda hacer `pip install tu-paquete` y usarlas en su código. Para eso existe **PyPI** (Python Package Index) y el ecosistema moderno de empaquetado alrededor de `pyproject.toml`.

En este capítulo verás:

* Qué es exactamente un paquete instalable y qué papel juega PyPI.
* Cómo definir tu proyecto en `pyproject.toml` usando el estándar moderno.
* Qué es el **versionado semántico** y cómo aplicarlo.
* Cómo construir (`build`) tu paquete.
* Cómo subirlo primero a TestPyPI y luego a PyPI “real”.
* Buenas prácticas para que tu librería sea mantenible y profesional.

La meta es que puedas tomar un proyecto Python y convertirlo en un paquete instalable con `pip`.

---

## 45.1 Qué es un paquete y qué es PyPI

Un **paquete instalable** es un conjunto de archivos (código, metadatos, etc.) empaquetados en uno o varios artefactos:

* **sdist** (source distribution): paquete de código fuente.
* **wheel** (`.whl`): distribución binaria lista para instalar rápido.

`pip` descarga estos artefactos desde un índice, normalmente **PyPI**.

* **PyPI**: repositorio público oficial de paquetes Python.
* **TestPyPI**: clon de pruebas, ideal para ensayar tu proceso de publicación sin “ensuciar” el índice principal.

La idea general es:

1. Tienes un proyecto estructurado (`src/mi_paquete/...`).
2. Lo defines en `pyproject.toml`.
3. Construyes las distribuciones (`python -m build`).
4. Subes esas distribuciones a PyPI con `twine`.
5. Cualquier persona con Python puede instalarlo con `pip install mi-paquete`.

---

## 45.2 Estructura mínima de un paquete instalable

Partiremos de una estructura típica basada en `src`:

```text
mi_paquete/
    src/
        mi_paquete/
            __init__.py
            core.py
    tests/
        test_core.py
    README.md
    pyproject.toml
```

Contenido mínimo de `src/mi_paquete/core.py`:

```python
# src/mi_paquete/core.py

def saludar(nombre: str) -> str:
    return f"Hola, {nombre}!"
```

Y en `src/mi_paquete/__init__.py`:

```python
# src/mi_paquete/__init__.py

from .core import saludar

__all__ = ["saludar"]
__version__ = "0.1.0"
```

El atributo `__version__` es una convención útil para exponer la versión desde el propio paquete.

---

## 45.3 `pyproject.toml`: el corazón del empaquetado moderno

`pyproject.toml` es el archivo estándar donde defines:

* Metadatos del proyecto (`[project]`).
* Sistema de construcción (`[build-system]`).
* Configuración de herramientas (`[tool.black]`, `[tool.ruff]`, etc.).

Un ejemplo mínimo usando `setuptools` como backend:

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mi-paquete-ejemplo"
version = "0.1.0"
description = "Un ejemplo mínimo de paquete para distribución en PyPI."
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
authors = [
    { name = "Alejandro G. Vera", email = "autor@example.com" },
]
keywords = ["ejemplo", "tutorial", "python"]
dependencies = [
    # "requests>=2.0,<3.0",  # añade dependencias si las necesitas
]

classifiers = [
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3 :: Only",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
]

[project.urls]
Homepage = "https://example.com/mi-paquete"
Source = "https://github.com/usuario/mi-paquete"
Issues = "https://github.com/usuario/mi-paquete/issues"

[tool.setuptools.packages.find]
where = ["src"]
```

Puntos importantes:

* `name`: el nombre con el que aparecerá en PyPI (debe ser único).
* `version`: versión actual del paquete.
* `requires-python`: versiones de Python soportadas.
* `dependencies`: lista de dependencias instaladas automáticamente por `pip`.
* `classifiers`: etiquetas estándar que ayudan a los usuarios a encontrar y entender tu paquete.
* `[tool.setuptools.packages.find]` indica a setuptools que busque paquetes bajo `src/`.

Con esto ya tienes un paquete **definido**. Falta construirlo y publicarlo.

---

## 45.4 Versionado semántico

El **versionado semántico** (SemVer) propone usar versiones del tipo:

```text
MAJOR.MINOR.PATCH
```

Por ejemplo: `0.1.0`, `1.4.2`, `2.0.0`.

Interpretación típica:

* `MAJOR`: cambios **incompatibles** (rompen APIs públicas).
* `MINOR`: nuevas funcionalidades compatibles hacia atrás.
* `PATCH`: corrección de bugs y cambios menores compatibles.

Ejemplos:

* Pasar de `0.1.0` a `0.1.1`: misma API, se corrige un bug.
* Pasar de `0.1.0` a `0.2.0`: se añaden funciones sin romper compatibilidad (idealmente).
* Pasar de `1.3.0` a `2.0.0`: se han hecho cambios que pueden romper código de usuarios.

En fase inicial se suele trabajar en `0.x.y` para indicar que la API aún puede cambiar más bruscamente.

Puedes mantener la versión en dos sitios:

1. En `pyproject.toml` (`[project].version`).
2. En el código (`__version__` en `__init__.py`).

Lo importante es mantenerlos **sincronizados**. Muchas personas automatizan esto con herramientas como `bump2version` o similares, pero el flujo manual también es válido.

---

## 45.5 Construir el paquete con `build`

La herramienta recomendada hoy para construir distribuciones es `build`.

Instalación:

```bash
pip install build
```

Desde la raíz del proyecto (donde está `pyproject.toml`):

```bash
python -m build
```

Esto creará una carpeta `dist/` con, por ejemplo:

```text
dist/
    mi_paquete_ejemplo-0.1.0.tar.gz     # sdist
    mi_paquete_ejemplo-0.1.0-py3-none-any.whl  # wheel
```

Antes de subir, es buena idea comprobar que el paquete se puede instalar localmente desde esos artefactos:

```bash
pip install dist/mi_paquete_ejemplo-0.1.0-py3-none-any.whl
```

Y luego, en Python:

```python
>>> import mi_paquete
>>> mi_paquete.saludar("Alexx")
'Hola, Alexx!'
```

Si esto funciona, el paquete está, al menos, instalable.

---

## 45.6 Subir el paquete con `twine`

Para subir artefactos a PyPI se usa **`twine`**, que habla con el servidor de manera segura.

Instalación:

```bash
pip install twine
```

---

### 45.6.1 Publicar primero en TestPyPI

Siempre es buena práctica probar primero en **TestPyPI**:

1. Crea una cuenta en `https://test.pypi.org/`.
2. Genera un **API token** desde tu perfil.
3. Guarda ese token en un gestor de contraseñas.

Para subir:

```bash
twine upload --repository testpypi dist/*
```

`twine` te pedirá usuario y contraseña, o un token si lo configuras. También puedes usar el parámetro `-u __token__` y `-p <tu_token>`.

Una vez subido, puedes probar la instalación desde TestPyPI:

```bash
pip install -i https://test.pypi.org/simple mi-paquete-ejemplo
```

Si todo va bien, ya comprobaste que:

* El paquete se sube.
* Se puede instalar.
* `pip` resuelve las dependencias.

---

### 45.6.2 Publicar en PyPI “real”

Cuando estés conforme con el resultado en TestPyPI:

1. Crea una cuenta en `https://pypi.org/` (si no la tienes).
2. Genera un token de PyPI.
3. Ejecuta:

```bash
twine upload dist/*
```

A partir de ese momento, cualquier persona podrá instalar tu paquete con:

```bash
pip install mi-paquete-ejemplo
```

Si luego haces cambios, recuerda:

* Subir siempre con una **versión nueva** (PyPI no permite sobrescribir una versión existente).
* Actualizar `version` en `pyproject.toml` y (si lo usas) `__version__` en `__init__.py`.

---

## 45.7 Buenas prácticas al distribuir librerías

Algunas recomendaciones para que tus paquetes sean agradables de usar:

1. **Nombre claro y único**

   * Evita nombres demasiado genéricos (`utils`, `tools`).
   * Intenta que el nombre sea fácil de recordar y de buscar.

2. **README completo**

   * Explica en pocas líneas qué hace la librería.
   * Incluye un ejemplo mínimo de uso.
   * Indica requisitos y versiones de Python soportadas.

3. **Dependencias razonables**

   * No añadas dependencias innecesarias.
   * Evita “pinchar” versiones exactas salvo necesidad (`==`), mejor rangos (`>=x,<y`).

4. **Tests y CI**

   * Mantén una suite de tests decente; así evitas publicar versiones rotas.
   * Si puedes, integra una herramienta de integración continua (GitHub Actions, GitLab CI, etc.) para correr tests en cada cambio.

5. **Changelog**

   * Lleva un archivo `CHANGELOG.md` con un resumen de cambios por versión.
   * Ayuda a los usuarios a entender qué se rompió o qué se añadió.

6. **Versionado honesto**

   * Si rompes APIs públicas, incrementa el MAJOR.
   * Si agregas funcionalidades compatibles, incrementa el MINOR.
   * Para pequeños arreglos, incrementa el PATCH.

---

## 45.8 Resumen del capítulo

En este capítulo:

* Entendiste qué es un **paquete instalable** y el rol de **PyPI** y **TestPyPI** como índices de paquetes.
* Aprendiste a definir tu proyecto en un `pyproject.toml` moderno, especificando metadatos, dependencias y sistema de construcción.
* Revisaste el **versionado semántico** y cómo usarlo para comunicar cambios y compatibilidad a tus usuarios.
* Usaste la herramienta `build` para generar distribuciones (`sdist` y `wheel`) de tu paquete.
* Viste cómo usar `twine` para subir primero a TestPyPI y luego a PyPI, y cómo probar que `pip install` funciona correctamente.
* Recorriste un conjunto de **buenas prácticas** para hacer tus librerías más agradables de usar y más fáciles de mantener: nombres claros, README útil, dependencias razonables, tests, changelog y versionado honesto.

---

# Capítulo 46

## Documentación viva: de docstrings a sitios web

Un proyecto profesional no termina cuando “compila” o “pasa los tests”. Para que otras personas (e incluso tú mismo dentro de unos meses) puedan usarlo, extenderlo o corregirlo, necesitas **documentación**. No solo un README; una documentación viva que crezca al mismo tiempo que el código.

En este capítulo veremos:

* Cómo escribir **docstrings consistentes** que sirvan tanto para desarrolladores como para herramientas automáticas.
* Cómo generar documentación en HTML con **Sphinx** o **MkDocs** a partir de esos docstrings y de archivos Markdown.
* Cómo publicar esa documentación como **sitio estático** (por ejemplo, en GitHub Pages).
* Cómo mantener la documentación “viva”, actualizada junto con el código.

La idea es que tu proyecto pase de ser “un conjunto de archivos” a un **producto entendible por la comunidad**.

---

## 46.1 ¿Qué es una documentación “viva”?

La documentación viva es aquella que:

* Se genera a partir del código y de archivos de texto (Markdown, reStructuredText).
* Se mantiene en el mismo repositorio que el proyecto.
* Se actualiza y reconstruye cada vez que cambias el código (idealmente, con ayuda de CI).
* No es un PDF olvidado, sino una web navegable, con ejemplos, referencia de API y guías.

El pilar básico de esta documentación son los **docstrings**.

---

## 46.2 Docstrings consistentes: la base de todo

Un docstring es una cadena de texto que aparece al inicio de un módulo, clase, método o función. Sirve para describir:

* Qué hace.
* Qué parámetros recibe.
* Qué devuelve.
* Comportamientos especiales, efectos colaterales, excepciones relevantes.

Ejemplo mínimo:

```python
def saludar(nombre: str) -> str:
    """
    Devuelve un saludo personalizado.

    :param nombre: Nombre de la persona a saludar.
    :return: Cadena con el saludo.
    """
    return f"Hola, {nombre}!"
```

### 46.2.1 Estilos de docstring más usados

Hay varios estilos populares; lo importante es **elegir uno y ser consistente** en todo el proyecto.

1. **reStructuredText (reST) / Sphinx clásico**

   * Usa directivas `:param nombre:`, `:type nombre:` y `:return:`.
   * Muy integrado con Sphinx.

   ```python
   def dividir(a: float, b: float) -> float:
       """
       Divide dos números.

       :param a: Dividendo.
       :param b: Divisor. No debe ser cero.
       :return: Resultado de a / b.
       :raises ZeroDivisionError: Si b es cero.
       """
       return a / b
   ```

2. **Estilo Google**

   * Más cercano a texto “natural”.
   * Muy usado en proyectos modernos, compatible con Sphinx a través de extensiones.

   ```python
   def dividir(a: float, b: float) -> float:
       """Divide dos números.

       Args:
           a: Dividendo.
           b: Divisor. No debe ser cero.

       Returns:
           Resultado de a / b.

       Raises:
           ZeroDivisionError: Si b es cero.
       """
       return a / b
   ```

3. **Estilo NumPy**

   * Similar al de Google, con secciones formales (`Parameters`, `Returns`, etc.).
   * Muy usado en proyectos científicos.

   Cualquiera de ellos es válido mientras sea entendible y se mantenga coherencia.

### 46.2.2 Buenas prácticas para docstrings

* Primera línea: **una frase corta** describiendo la función de forma clara.

* Luego, si hace falta, un párrafo con más detalle.

* Secciones para parámetros, retorno y excepciones, siguiendo el estilo elegido.

* No repetir lo obvio del nombre; aportar contexto:

  ```python
  # Pobre:
  def get_data():
      """Gets data."""

  # Mejor:
  def cargar_configuracion(ruta: str) -> dict:
      """Carga la configuración de la aplicación desde un archivo JSON."""
  ```

* Usa los **type hints** del propio código para no duplicar tipos innecesariamente en la docstring, o bien para complementarlos con explicaciones.

---

## 46.3 Generar documentación con Sphinx

**Sphinx** es la herramienta clásica para documentación de proyectos Python. Toma archivos reStructuredText o Markdown, más los docstrings, y genera HTML, PDF, etc.

### 46.3.1 Instalación y configuración inicial

Instalación:

```bash
pip install sphinx
```

Desde la raíz de tu proyecto:

```bash
sphinx-quickstart docs
```

Esto creará una estructura base en `docs/` con archivos como:

* `conf.py`: configuración de Sphinx.
* `index.rst`: índice principal.

En proyectos modernos, suele ser buena idea:

* Habilitar la extensión `autodoc` para generar documentación de API desde docstrings.
* Habilitar `napoleon` si usas estilo Google o NumPy.

En `docs/conf.py`, añade:

```python
extensions = [
    "sphinx.ext.autodoc",
    "sphinx.ext.napoleon",
]

import os
import sys
sys.path.insert(0, os.path.abspath("../src"))
```

La última parte añade `src/` al `sys.path` para que Sphinx pueda importar tu paquete.

### 46.3.2 Autodoc: referencia de API desde el código

Supongamos que tu paquete se llama `mi_proyecto`. Crea un archivo `docs/api.rst`:

```rst
API Reference
=============

.. automodule:: mi_proyecto.core
   :members:
   :undoc-members:
   :show-inheritance:
```

Esto le indica a Sphinx:

* Importa `mi_proyecto.core`.
* Documenta todos sus miembros (`:members:`).
* Opcionalmente, muestra miembros sin docstring (`:undoc-members:`) para detectar huecos.
* Muestra herencia de clases.

Luego, en `index.rst`, enlaza la sección de API:

```rst
Bienvenido a la documentación de mi_proyecto
============================================

.. toctree::
   :maxdepth: 2

   api
```

### 46.3.3 Compilar la documentación

Desde la carpeta `docs/`:

```bash
make html
```

O, en Windows:

```bash
.\make.bat html
```

Sphinx generará HTML en `docs/_build/html/`. Abre `index.html` en el navegador y verás tu documentación con navegación, índices y referencia de API.

---

## 46.4 Documentación con MkDocs

**MkDocs** es una alternativa más ligera centrada en **Markdown**. Es muy popular para documentación sencilla y sitios modernos.

Instalación:

```bash
pip install mkdocs
```

Inicialización:

```bash
mkdocs new docs-site
```

Esto crea una estructura como:

```text
docs-site/
    docs/
        index.md
    mkdocs.yml
```

Puedes adaptar esto a tu proyecto, por ejemplo:

```text
mi_proyecto/
    docs/
        index.md
        guia_rapida.md
        api.md   # luego la rellenarás
    mkdocs.yml
```

### 46.4.1 Configuración básica de MkDocs

Ejemplo mínimo de `mkdocs.yml` en la raíz del proyecto:

```yaml
site_name: Documentación de mi_proyecto
docs_dir: docs
nav:
  - Inicio: index.md
  - Guía rápida: guia_rapida.md
  - API: api.md
```

Para ver la documentación localmente:

```bash
mkdocs serve
```

Abre la URL que indique (por defecto `http://127.0.0.1:8000`) y verás tu sitio.

### 46.4.2 Integrar docstrings en MkDocs

MkDocs no tiene, por defecto, un `autodoc` como Sphinx, pero puedes:

1. Generar una referencia de API en Markdown usando herramientas como `mkdocstrings` o scripts propios.
2. Mantener una documentación de API más resumida a mano.

Una aproximación sencilla para un libro de introducción:

* Usar MkDocs para documentación “narrativa” (guías, tutoriales).
* Usar Sphinx si necesitas una referencia exhaustiva de API, o apoyarte en herramientas complementarias más adelante.

---

## 46.5 Publicar documentación como sitio estático

Una vez que generas la documentación (Sphinx o MkDocs), el resultado es **HTML estático**. Eso significa que puedes subirlo a:

* GitHub Pages.
* GitLab Pages.
* Cualquier servicio de hosting estático.

### 46.5.1 Publicar Sphinx en GitHub Pages (concepto)

Flujo conceptual:

1. Generas el HTML:

   ```bash
   (cd docs && make html)
   ```
2. Tienes el HTML en `docs/_build/html/`.
3. Subes ese directorio a una rama especial (`gh-pages`) o a la carpeta `docs/` de tu repositorio, según el modo de GitHub Pages que uses.

Por ejemplo, si usas la rama `gh-pages`:

* Creas la rama.
* Copias el contenido de `docs/_build/html/` en la raíz de esa rama.
* Empujas a GitHub.
* Configuras GitHub Pages para usar la rama `gh-pages`.

Más adelante puedes automatizar estos pasos con una acción de GitHub Actions.

### 46.5.2 Publicar MkDocs en GitHub Pages

MkDocs tiene un comando específico:

```bash
mkdocs gh-deploy
```

Este comando:

* Construye el sitio.
* Crea/actualiza la rama `gh-pages` con el HTML.
* Configura automáticamente los archivos necesarios.

De nuevo, en un escenario más avanzado integrarías esto en una pipeline de CI para que se actualice sola cuando hagas cambios en `main`.

---

## 46.6 Hacer que la documentación sea realmente “viva”

Tener docstrings y un sitio está bien, pero la clave es que:

1. **Se regenere automáticamente** cuando cambies el código.
2. **Se revise** junto con el código (code review).
3. **Se trate como parte del producto**, no como un extra opcional.

Buenas prácticas:

* Exigir docstrings al menos en funciones y clases públicas.
* Añadir comprobaciones de calidad de docstrings en tu linter o pipeline (por ejemplo, revisar que no falten parámetros).
* Integrar la generación de documentación en tu sistema de integración continua:

  * Por ejemplo, una acción que ejecuta `sphinx-build` o `mkdocs build` y falla si algo está roto.
* Mantener una sección de **“Cambios recientes”** o `CHANGELOG` enlazada desde la documentación.
* Usar ejemplos ejecutables (por ejemplo, notebooks o scripts) que estén probados por tests.

La idea es que cualquier cambio significativo en la API vaya acompañado de:

* Cambios en el código.
* Tests que lo verifiquen.
* Actualización de la documentación.

---

## 46.7 Resumen del capítulo

En este capítulo:

* Entendiste el concepto de **documentación viva**: documentación que acompaña al código, se genera desde docstrings y archivos de texto, y se reconstruye ante cada cambio.
* Viste cómo escribir **docstrings consistentes**, revisando estilos habituales (reST, Google, NumPy) y buenas prácticas para describir funciones, parámetros, retornos y excepciones.
* Aprendiste a usar **Sphinx** para generar documentación en HTML, configurando extensiones como `autodoc` y `napoleon` para construir una referencia de API directamente desde tu código.
* Conociste **MkDocs** como alternativa ligera basada en Markdown para crear sitios de documentación modernos y sencillos de navegar.
* Revisaste cómo **publicar la documentación** como sitio estático, especialmente en GitHub Pages, tanto para proyectos Sphinx como MkDocs.
* Viste cómo convertir la documentación en una parte central del flujo de trabajo: exigida, revisada y actualizada junto con el código y los tests.

---

# Capítulo 47

## Patrones de diseño en Python

En proyectos pequeños puedes “ir tirando” con soluciones ad hoc, pero a medida que el código crece empiezan a repetirse problemas de estructura: cómo crear objetos, cómo intercambiar comportamientos, cómo notificar cambios. Los **patrones de diseño** son soluciones probadas a estos problemas recurrentes.

En este capítulo veremos varios patrones clásicos (Singleton, Factory, Strategy, Observer y otros) **adaptados al estilo dinámico de Python**, sin caer en la sobreingeniería típica de algunos ejemplos de libros de orientación a objetos.

Objetivos:

* Entender qué problema resuelve cada patrón.
* Ver implementaciones “pythonicas”, simples y pragmáticas.
* Reconocer cuándo un patrón aporta claridad y cuándo solo complica.

---

## 47.1 Un comentario previo: Python no es Java

Muchos patrones nacieron para lenguajes estáticamente tipados y menos flexibles. En Python, algunas necesidades desaparecen o se resuelven con cosas más simples:

* Funciones de primera clase (pasar funciones como argumentos).
* Clases ligeras.
* Diccionarios y closures.
* Módulos que ya son “singletons naturales”.

El objetivo no es “usar patrones porque sí”, sino tenerlos como **vocabulario** para razonar y comunicar soluciones.

---

## 47.2 Singleton: una única instancia (¿es realmente necesario?)

**Problema**: quieres asegurarte de que solo exista una instancia de una determinada clase (por ejemplo, un logger global, una configuración compartida).

En Python, muy a menudo puedes evitar Singleton y usar:

* Un módulo (`config.py`) con variables globales.
* Una instancia creada al inicio y pasada donde se necesite.

Aun así, veamos una implementación razonable.

### 47.2.1 Singleton simple con módulo

`config.py`:

```python
# config.py

OPCIONES = {
    "debug": True,
    "base_datos_url": "sqlite:///mi_db.sqlite",
}

def activar_modo_produccion():
    OPCIONES["debug"] = False
```

Cualquier módulo que haga `import config` comparte el mismo diccionario `OPCIONES`. No hay nada más “singleton” que eso.

### 47.2.2 Singleton con clase y caché de instancia

Si por diseño quieres una clase, puedes cachear la instancia en `__new__`:

```python
class Logger:
    _instance = None

    def __new__(cls, nombre: str = "app"):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.nombre = nombre
        return cls._instance

    def log(self, mensaje: str) -> None:
        print(f"[{self.nombre}] {mensaje}")


if __name__ == "__main__":
    log1 = Logger("primero")
    log2 = Logger("segundo")

    log1.log("Hola")
    log2.log("Mundo")

    print(log1 is log2)  # True
```

* La primera vez se crea la instancia.
* Las siguientes llamadas devuelven la misma.

Úsalo con moderación. Si puedes pasar una instancia explícita, suele ser más claro y más fácil de testear.

---

## 47.3 Factory: centralizar la creación de objetos

**Problema**: la lógica de creación de objetos se vuelve compleja o depende de parámetros (tipo, configuración, entorno). No quieres que el resto del código esté lleno de `if` y `elif` decidiendo qué clase instanciar.

### 47.3.1 Factory function (versión simple y muy común)

Ejemplo: creamos distintos tipos de “repositorios de datos” según una configuración.

```python
class RepoMemoria:
    def guardar(self, dato: str) -> None:
        print(f"Guardando en memoria: {dato}")


class RepoArchivo:
    def __init__(self, ruta: str):
        self.ruta = ruta

    def guardar(self, dato: str) -> None:
        with open(self.ruta, "a", encoding="utf-8") as f:
            f.write(dato + "\n")


def crear_repo(config: dict):
    tipo = config.get("tipo", "memoria")
    if tipo == "memoria":
        return RepoMemoria()
    elif tipo == "archivo":
        ruta = config.get("ruta", "datos.txt")
        return RepoArchivo(ruta)
    else:
        raise ValueError(f"Tipo de repo desconocido: {tipo}")
```

Uso:

```python
config = {"tipo": "archivo", "ruta": "salida.log"}
repo = crear_repo(config)
repo.guardar("Hola")
```

Ventajas:

* El resto del código no sabe qué clase específica se está usando, solo conoce la “interfaz” (`guardar`).
* Cambiar el tipo de repositorio es tan simple como cambiar la configuración.

### 47.3.2 Factory basada en diccionarios de clases

Si tienes muchas variantes, puedes evitar múltiples `if`:

```python
class ReportePDF:
    def generar(self, datos: dict) -> None:
        print("Generando reporte PDF...")


class ReporteHTML:
    def generar(self, datos: dict) -> None:
        print("Generando reporte HTML...")


REGISTRO_REPORTES = {
    "pdf": ReportePDF,
    "html": ReporteHTML,
}


def crear_reporte(formato: str):
    clase = REGISTRO_REPORTES.get(formato)
    if clase is None:
        raise ValueError(f"Formato no soportado: {formato}")
    return clase()
```

Uso:

```python
reporte = crear_reporte("pdf")
reporte.generar({"ventas": 1000})
```

Este patrón (diccionario de “factories”) es muy pythonico y reduce código repetitivo.

---

## 47.4 Strategy: intercambiar comportamientos

**Problema**: quieres poder variar parte del comportamiento de un objeto (por ejemplo, un algoritmo de descuento, una política de cálculo de comisiones) sin llenar tu código de `if tipo == "x": ...`.

Idea: definir una interfaz común para la estrategia y pasar diferentes implementaciones.

### 47.4.1 Versión orientada a objetos

```python
from abc import ABC, abstractmethod


class EstrategiaPrecio(ABC):
    @abstractmethod
    def calcular(self, base: float) -> float:
        ...


class PrecioSinDescuento(EstrategiaPrecio):
    def calcular(self, base: float) -> float:
        return base


class PrecioDescuentoPorcentaje(EstrategiaPrecio):
    def __init__(self, porcentaje: float):
        self.porcentaje = porcentaje

    def calcular(self, base: float) -> float:
        return base * (1 - self.porcentaje)


class PrecioDescuentoFijo(EstrategiaPrecio):
    def __init__(self, monto: float):
        self.monto = monto

    def calcular(self, base: float) -> float:
        return max(base - self.monto, 0.0)


class Carrito:
    def __init__(self, estrategia: EstrategiaPrecio):
        self.estrategia = estrategia
        self.items: list[float] = []

    def agregar(self, precio: float) -> None:
        self.items.append(precio)

    def total(self) -> float:
        base = sum(self.items)
        return self.estrategia.calcular(base)
```

Uso:

```python
carrito = Carrito(EstrategiaPrecio( ))  # Esto no compila, solo ejemplo conceptual
```

En realidad:

```python
carrito = Carrito(PrecioDescuentoPorcentaje(0.1))
carrito.agregar(100)
carrito.agregar(50)
print(carrito.total())  # 135.0
```

Cambiar la estrategia no requiere cambiar la clase `Carrito`:

```python
carrito.estrategia = PrecioDescuentoFijo(20)
print(carrito.total())  # 130.0
```

### 47.4.2 Versión “funcional” con funciones como estrategias

En Python, muchas veces basta con pasar funciones:

```python
from collections.abc import Callable

EstrategiaFunc = Callable[[float], float]


def sin_descuento(base: float) -> float:
    return base


def descuento_porcentaje(porcentaje: float) -> EstrategiaFunc:
    def aplicar(base: float) -> float:
        return base * (1 - porcentaje)
    return aplicar


class CarritoFuncional:
    def __init__(self, estrategia: EstrategiaFunc = sin_descuento):
        self.estrategia = estrategia
        self.items: list[float] = []

    def agregar(self, precio: float) -> None:
        self.items.append(precio)

    def total(self) -> float:
        base = sum(self.items)
        return self.estrategia(base)
```

Uso:

```python
carrito = CarritoFuncional(descuento_porcentaje(0.15))
carrito.agregar(100)
carrito.agregar(50)
print(carrito.total())  # 127.5
```

Ventaja: muy poco código, fácil de testear y extender.

---

## 47.5 Observer: notificar cambios a múltiples interesados

**Problema**: tienes un objeto “sujeto” que cambia su estado y quieres que **otros objetos** (observadores) sean notificados automáticamente (por ejemplo, una GUI que se actualiza cuando cambia el modelo).

### 47.5.1 Implementación simple de Observer

```python
from typing import Protocol, Any


class Observador(Protocol):
    def actualizar(self, evento: str, datos: Any) -> None:
        ...


class SujetoObservable:
    def __init__(self):
        self._observadores: list[Observador] = []

    def suscribir(self, observador: Observador) -> None:
        self._observadores.append(observador)

    def desuscribir(self, observador: Observador) -> None:
        self._observadores.remove(observador)

    def _notificar(self, evento: str, datos: Any) -> None:
        for obs in list(self._observadores):
            obs.actualizar(evento, datos)


class ListaTareas(SujetoObservable):
    def __init__(self):
        super().__init__()
        self._tareas: list[str] = []

    def agregar(self, tarea: str) -> None:
        self._tareas.append(tarea)
        self._notificar("tarea_agregada", tarea)

    def completar(self, tarea: str) -> None:
        if tarea in self._tareas:
            self._tareas.remove(tarea)
            self._notificar("tarea_completada", tarea)

    @property
    def tareas(self) -> list[str]:
        return list(self._tareas)
```

Observadores concretos:

```python
class ConsolaObservador:
    def actualizar(self, evento: str, datos: Any) -> None:
        print(f"[Consola] Evento: {evento} Datos: {datos}")


class ContadorTareasObservador:
    def __init__(self):
        self.total = 0

    def actualizar(self, evento: str, datos: Any) -> None:
        if evento == "tarea_agregada":
            self.total += 1
        elif evento == "tarea_completada":
            self.total = max(self.total - 1, 0)
```

Uso:

```python
lista = ListaTareas()
obs_consola = ConsolaObservador()
obs_contador = ContadorTareasObservador()

lista.suscribir(obs_consola)
lista.suscribir(obs_contador)

lista.agregar("Escribir capítulo de patrones")
lista.agregar("Practicar guitarra")
lista.completar("Escribir capítulo de patrones")

print("Total tareas (según observador):", obs_contador.total)
```

Este patrón es útil cuando quieres desacoplar la fuente de datos de quienes reaccionan a sus cambios (GUI, logs, métricas, etc.).

---

## 47.6 Otros patrones útiles en Python

Sin entrar al detalle de todos los patrones clásicos, hay algunos que encajan muy bien con Python:

### 47.6.1 Context Manager (`with`): patrón “acquire-release”

**Problema**: necesitas asegurarte de que al salir de una sección de código se liberen recursos (cerrar archivos, conexiones, locks).

Python resuelve esto con **context managers**:

```python
from contextlib import contextmanager
from time import perf_counter


@contextmanager
def medir_tiempo(nombre: str):
    inicio = perf_counter()
    try:
        yield
    finally:
        fin = perf_counter()
        print(f"[{nombre}] Duración: {fin - inicio:.4f} segundos")


if __name__ == "__main__":
    with medir_tiempo("cálculo pesado"):
        suma = sum(range(10_000_000))
```

Patrón clásico RAII / acquire-release, pero integrado en el lenguaje.

### 47.6.2 Adapter: envolver una interfaz distinta

**Problema**: quieres usar una clase de terceros cuya interfaz no coincide con lo que tu código espera.

Ejemplo simple:

```python
class ServicioA:
    def envia(self, texto: str) -> None:
        print(f"ServicioA envía: {texto}")


class ServicioB:
    def send_message(self, message: str) -> None:
        print(f"ServicioB send_message: {message}")


class AdaptadorServicio:
    def __init__(self, servicio):
        self.servicio = servicio

    def enviar(self, mensaje: str) -> None:
        if hasattr(self.servicio, "envia"):
            self.servicio.envia(mensaje)
        elif hasattr(self.servicio, "send_message"):
            self.servicio.send_message(mensaje)
        else:
            raise TypeError("Servicio no soportado")
```

Uso:

```python
notificador_a = AdaptadorServicio(ServicioA())
notificador_b = AdaptadorServicio(ServicioB())

notificador_a.enviar("Hola desde A")
notificador_b.enviar("Hola desde B")
```

Con esto, tu código solo conoce el método `enviar`, aunque debajo haya APIs distintas.

---

## 47.7 Cuándo usar patrones (y cuándo no)

Algunas recomendaciones prácticas:

* Empieza por la **solución más simple posible**. Si con una función o un diccionario te alcanza, no introduzcas clases complejas solo para “usar patrones”.
* Usa los patrones como **vocabulario de comunicación**:

  * “Aquí usamos Strategy para las políticas de precio”.
  * “Este módulo se comporta como un Observer sobre X”.
* Introduce patrones cuando:

  * Ves código repetitivo con `if/elif` dependiendo de tipos o modos.
  * Quieres aislar decisiones de construcción de objetos (Factory).
  * Necesitas desacoplar productores y consumidores de eventos (Observer).
  * Los cambios en un lugar producen cambios constantes en otros (falta de separación de responsabilidades).

Recordatorio: en Python, muchas “implementaciones de libro” pueden simplificarse usando funciones, closures, diccionarios, context managers y módulos.

---

## 47.8 Resumen del capítulo

En este capítulo:

* Repasaste el contexto de los **patrones de diseño** y por qué en Python conviene adaptarlos a un estilo más dinámico, evitando sobreingeniería.
* Viste que **Singleton** suele resolverse de manera natural con módulos o instancias compartidas, y cómo implementarlo con una clase cuando es estrictamente necesario.
* Usaste **Factory** para centralizar la creación de objetos, ya sea con una función que decide qué clase instanciar o con un registro de clases en un diccionario.
* Implementaste **Strategy** tanto con clases como con funciones, para intercambiar algoritmos (por ejemplo, políticas de descuento) sin llenar de `if` tu código.
* Construiste un **Observer** sencillo para notificar cambios a múltiples observadores desacoplados, ideal para GUIs, logs o métricas.
* Viste otros patrones muy naturales en Python: **Context Manager** como acquire-release y **Adapter** para unificar interfaces de objetos heterogéneos.
* Reflexionaste sobre **cuándo** usar patrones y cuándo basta con soluciones sencillas, usando los patrones más como concepto y vocabulario que como dogma.

---

# Capítulo 48

## Seguridad básica en tus scripts y aplicaciones

Python te permite crear scripts y aplicaciones útiles muy rápido, pero eso tiene un peligro: es igual de fácil introducir **vulnerabilidades** sin darte cuenta. Aunque no estés construyendo “un banco online”, hay errores comunes que pueden exponer contraseñas, datos personales, tokens de API y hasta dar acceso al sistema operativo.

En este capítulo veremos un “mínimo profesional” de seguridad:

* Manejo seguro de contraseñas y secretos.
* Variables de entorno y archivos de configuración.
* Validación y sanitización de entradas.
* Riesgos de inyección (shell, SQL, web).
* Buenas prácticas con librerías y dependencias.

La idea no es convertirte en experto en seguridad, sino evitar los errores más básicos y peligrosos en tus scripts y aplicaciones Python.

---

## 48.1 Contraseñas y secretos: nunca en el código

Primer mensaje clave:

> Nunca incluyas contraseñas, claves privadas ni tokens directamente en el código fuente.

Ejemplo inseguro:

```python
# INSEGURO
DB_USER = "admin"
DB_PASS = "supersecreto123"
```

Si ese archivo termina en un repositorio (GitHub, GitLab, etc.), la contraseña queda expuesta para siempre, incluso si la borras en un commit posterior.

### 48.1.1 Dónde sí guardar secretos

Opciones razonables:

1. **Variables de entorno**.
2. **Archivos de configuración fuera del repositorio** (`.env`, `.cfg`, etc.).
3. **Gestores de secretos** (Vault, AWS Secrets Manager, etc.; más avanzado).

Para el contexto de este libro, nos centraremos en las dos primeras.

### 48.1.2 Variables de entorno

En lugar de:

```python
DB_USER = "admin"
DB_PASS = "supersecreto123"
```

usamos:

```bash
# en tu entorno (Linux/macOS)
export DB_USER="admin"
export DB_PASS="supersecreto123"
```

Y en Python:

```python
import os

DB_USER = os.getenv("DB_USER")
DB_PASS = os.getenv("DB_PASS")

if DB_USER is None or DB_PASS is None:
    raise RuntimeError("Faltan variables de entorno DB_USER o DB_PASS")
```

Ventajas:

* El código fuente se mantiene libre de secretos.
* Puedes usar distintas credenciales por entorno sin tocar el código (desarrollo, producción, laboratorio).

---

## 48.2 Archivos `.env` y configuración externalizada

En desarrollo es frecuente usar archivos `.env`:

```text
# .env (NO subir a git)
DB_USER=admin
DB_PASS=supersecreto123
DEBUG=true
```

Y en Python, con `python-dotenv` (opcional pero cómodo):

```bash
pip install python-dotenv
```

```python
# config.py

from dotenv import load_dotenv
import os

load_dotenv()  # lee el archivo .env en el directorio actual

DB_USER = os.getenv("DB_USER")
DB_PASS = os.getenv("DB_PASS")
DEBUG = os.getenv("DEBUG", "false").lower() == "true"
```

Buenas prácticas:

* Añadir `.env` a `.gitignore` para evitar subirlo al repositorio.
* Si necesitas un ejemplo, crea `.env.example` sin secretos reales, solo nombres:

  ```text
  # .env.example
  DB_USER=tu_usuario
  DB_PASS=tu_contraseña
  DEBUG=false
  ```

---

## 48.3 Nunca guardes contraseñas en texto plano

En sistemas que autentican usuarios (aunque sea un script “interno”), no deberías guardar contraseñas como texto plano.

### 48.3.1 Hash de contraseñas

En lugar de guardar `"miPassword123"`, guarda un **hash seguro** (por ejemplo, con `bcrypt`):

```bash
pip install bcrypt
```

```python
import bcrypt

def hash_password(password: str) -> bytes:
    # genera un salt aleatorio y devuelve un hash
    return bcrypt.hashpw(password.encode("utf-8"), bcrypt.gensalt())

def check_password(password: str, password_hash: bytes) -> bool:
    return bcrypt.checkpw(password.encode("utf-8"), password_hash)
```

Uso:

```python
hash_guardado = hash_password("miPassword123")

print(check_password("miPassword123", hash_guardado))  # True
print(check_password("otraCosa", hash_guardado))       # False
```

Puntos clave:

* Jamás necesitas volver a “leer” la contraseña original.
* Solo comparas el intento del usuario con el hash almacenado.

---

## 48.4 Validación y sanitización de entradas

Cualquier dato que venga de **fuera de tu control** debe considerarse no confiable:

* Entrada de usuario (`input()`, formularios).
* Archivos subidos.
* Parámetros de línea de comandos.
* Datos de redes, APIs externas, etc.

### 48.4.1 Validar siempre lo que esperas

Ejemplo simple: un script que recibe una edad y calcula algo.

Inseguro (acepta cualquier cosa):

```python
edad = input("Introduce tu edad: ")
años_restantes = 65 - int(edad)
```

Esto romperá si el usuario introduce “hola”. Mejor:

```python
def pedir_entero(mensaje: str, minimo: int | None = None, maximo: int | None = None) -> int:
    while True:
        texto = input(mensaje).strip()
        if not texto.isdigit():
            print("Debe ser un número entero positivo.")
            continue

        valor = int(texto)
        if minimo is not None and valor < minimo:
            print(f"Debe ser mayor o igual a {minimo}.")
            continue
        if maximo is not None and valor > maximo:
            print(f"Debe ser menor o igual a {maximo}.")
            continue

        return valor


edad = pedir_entero("Introduce tu edad: ", minimo=0, maximo=120)
print("Edad introducida:", edad)
```

Vale para:

* Evitar excepciones por formatos incorrectos.
* Mantener límites razonables (por ejemplo, edad entre 0 y 120).

### 48.4.2 Validar listas, opciones y patrones

Para entradas de tipo “elige una opción”:

```python
opciones = {"1": "crear", "2": "listar", "3": "borrar"}

op = input("Elige opción (1-3): ").strip()
if op not in opciones:
    print("Opción inválida")
    exit(1)
```

Para validar formatos más complejos (emails, fechas, etc.), puedes usar expresiones regulares o librerías específicas, pero siempre con una idea clara de qué formato es válido.

---

## 48.5 Inyección en comandos del sistema (`subprocess`)

Un error frecuente es construir comandos usando cadenas concatenadas con la entrada del usuario:

```python
# INSEGURO
import subprocess

nombre_archivo = input("Archivo a borrar: ").strip()
comando = f"rm {nombre_archivo}"
subprocess.run(comando, shell=True)
```

Si el usuario introduce:

```text
archivo.txt; rm -rf /
```

el comando resultante puede ser desastroso.

### 48.5.1 Cómo hacer llamadas seguras con `subprocess`

Regla básica: **no uses `shell=True` salvo que sea estrictamente necesario** y nunca pases datos no confiables al shell.

Versión más segura:

```python
import subprocess
from pathlib import Path

def borrar_archivo(ruta: str):
    archivo = Path(ruta)

    if not archivo.exists():
        print("El archivo no existe.")
        return

    # Aquí no usamos shell, pasamos una lista de argumentos
    subprocess.run(["rm", str(archivo)], check=True)


if __name__ == "__main__":
    nombre_archivo = input("Archivo a borrar: ").strip()
    # Podrías añadir validaciones extra, por ejemplo impedir rutas absolutas
    borrar_archivo(nombre_archivo)
```

Al pasar argumentos como lista, evitas que el shell interprete caracteres especiales (`;`, `&&`, `|`, etc.).

---

## 48.6 Riesgos de inyección SQL

Si usas bases de datos, uno de los errores más conocidos es construir consultas concatenando strings:

```python
# INSEGURO
import sqlite3

conn = sqlite3.connect("usuarios.db")
cur = conn.cursor()

usuario = input("Usuario: ").strip()
password = input("Password: ").strip()

query = f"SELECT * FROM usuarios WHERE usuario = '{usuario}' AND password = '{password}'"
cur.execute(query)
fila = cur.fetchone()
```

Un atacante puede introducir algo como:

```text
' OR '1'='1
```

y romper la lógica de autenticación (inyección SQL).

### 48.6.1 Consultas parametrizadas

La forma correcta es **parametrizar** las consultas:

```python
import sqlite3

conn = sqlite3.connect("usuarios.db")
cur = conn.cursor()

usuario = input("Usuario: ").strip()
password = input("Password: ").strip()

query = "SELECT * FROM usuarios WHERE usuario = ? AND password = ?"
cur.execute(query, (usuario, password))
fila = cur.fetchone()
```

Notas:

* No construyes la consulta concatenando valores.
* El driver escapa adecuadamente los parámetros.
* La sintaxis de parámetros puede variar según librería (`?`, `%s`, `:nombre`, etc.), pero la idea es la misma.

Por supuesto, en un sistema real no guardarías la contraseña en texto plano, sino hashes como vimos antes.

---

## 48.7 Riesgos de inyección en plantillas web

Si trabajas con frameworks web (Flask, Django, FastAPI, etc.), debes evitar concatenar HTML a mano con datos no confiables:

```python
# INSEGURO
nombre = request.args.get("nombre", "")
html = f"<h1>Hola {nombre}</h1>"
return html
```

Si `nombre` contiene HTML o JavaScript, puede provocar un **XSS** (Cross-Site Scripting).

Los motores de templates (Jinja2, etc.) suelen escapar automáticamente las variables:

```python
# Ejemplo conceptual con Jinja2

# plantilla.html
<h1>Hola {{ nombre }}</h1>
```

Y en el código:

```python
return render_template("plantilla.html", nombre=nombre)
```

La clave de seguridad aquí:

* Usa motores de plantillas que escapen por defecto.
* No marques contenido como “seguro” (`|safe`) a menos que estés 100 % seguro de su origen.

---

## 48.8 Dependencias y librerías: el riesgo viene de fuera

Cada vez que añades una dependencia, añades también:

* Código que no controlas.
* Posibles vulnerabilidades.
* Problemas de versiones.

Algunas prácticas prudentes:

1. **Usar versiones conocidas y mantenidas**

   * Evita instalar paquetes muy antiguos o sin actividad en años.

2. **Fijar versiones en `requirements.txt` o `pyproject.toml`**

   * Por ejemplo, en `requirements.txt`:

     ```text
     requests>=2.31,<3.0
     ```

3. **Actualizar con criterio**

   * No ignores advertencias de seguridad (por ejemplo, dependabot, pip-audit, etc.).
   * Antes de subir una actualización a producción, prueba los cambios en un entorno de pruebas.

4. **Desconfiar de dependencias desconocidas**

   * Paquetes con nombres parecidos a otros populares pueden ser typosquatting malicioso.

---

## 48.9 Logging y errores: no filtres información sensible

El logging es excelente para depurar, pero puede filtrar datos sensibles si no tienes cuidado.

Ejemplo inseguro:

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def autenticar(usuario: str, password: str) -> bool:
    logger.info("Intento de login: usuario=%s, password=%s", usuario, password)
    ...
```

Nunca deberías loguear contraseñas ni datos extremadamente sensibles.

Mejor:

```python
def autenticar(usuario: str, password: str) -> bool:
    logger.info("Intento de login para usuario=%s", usuario)
    ...
```

También es importante:

* En mensajes de error hacia el usuario final, no mostrar trazas completas ni rutas internas del sistema.
* Guardar logs sensibles en ubicaciones seguras y con permisos adecuados.

---

## 48.10 Checklist mínimo de seguridad para tus scripts

Antes de dar por “listo” un script o aplicación, recorre mentalmente esta lista:

1. **¿Hay contraseñas o tokens en el código?**

   * Si la respuesta es sí, muévelos a variables de entorno o .env.

2. **¿Validas todas las entradas externas?**

   * ¿Tienes control de rangos, formatos, longitudes?
   * ¿Qué pasa si te envían una cadena vacía, un número negativo, un texto malformado?

3. **¿Usas `subprocess` con `shell=True` y datos de usuario?**

   * Si sí, reevalúa: ¿puedes pasar argumentos como lista sin shell?

4. **¿Construyes consultas SQL concatenando strings?**

   * Cambia a consultas parametrizadas.

5. **¿Logueas datos sensibles?**

   * Revisa los `logger.info`, `print`, etc.
   * Asegúrate de no exponer contraseñas, claves, tokens.

6. **¿Tus dependencias están actualizadas y fijadas?**

   * ¿Tienes al menos un `requirements.txt` o `pyproject.toml` que documente versiones?

7. **¿Manejas errores con mensajes claros pero no reveladores?**

   * Mensajes amigables para el usuario; detalles técnicos solo en logs internos.

---

## 48.11 Resumen del capítulo

En este capítulo:

* Viste por qué **nunca debes guardar contraseñas o secretos en el código**, y cómo usar variables de entorno y archivos `.env` para configuraciones sensibles.
* Aprendiste a usar **hashes de contraseñas** (por ejemplo, con `bcrypt`) para no almacenar contraseñas en texto plano.
* Profundizaste en la **validación y sanitización de entradas**, evitando confiar en cualquier cosa que venga del exterior (usuarios, archivos, redes).
* Revisaste los riesgos de **inyección en comandos del sistema** al usar `subprocess` y cómo mitigarlos evitando `shell=True` con datos no confiables.
* Entendiste la importancia de usar **consultas SQL parametrizadas** para prevenir inyecciones SQL.
* Viste riesgos de **inyección en plantillas web** (XSS) y cómo mitigarlos usando motores de templates que escapan contenido por defecto.
* Repasaste buenas prácticas con **dependencias**, control de versiones y actualizaciones.
* Trataste el tema de **logging seguro**, evitando filtrar contraseñas y datos sensibles en los logs.
* Terminaste con un **checklist mínimo de seguridad** para aplicar a cualquier script o aplicación antes de compartirla o desplegarla.

---

# Capítulo 49

## De script suelto a aplicación completa

Has visto por separado muchos ladrillos: tipos de datos, módulos, POO, bases de datos, CLIs, documentación, empaquetado. En este capítulo vamos a **integrarlos en un proyecto ejemplo**, pasando de un script suelto a una aplicación pequeña pero completa, con:

* Estructura de carpetas profesional.
* Configuración externa.
* Base de datos SQLite.
* Interfaz de línea de comandos (CLI).
* Tests automatizados.
* Documentación mínima pero útil.

La idea no es construir “la gran aplicación definitiva”, sino que veas un flujo realista que puedas reutilizar para tus propios proyectos.

Trabajaremos sobre un proyecto sencillo: **un gestor de tareas en consola**.

---

## 49.1 Punto de partida: el script suelto

El típico script inicial podría ser algo así:

```python
# tareas.py (versión “rápida y sucia”)

tareas: list[str] = []

while True:
    print("\n1) Agregar tarea")
    print("2) Listar tareas")
    print("3) Salir")
    opcion = input("Elige opción: ").strip()

    if opcion == "1":
        descripcion = input("Descripción: ").strip()
        tareas.append(descripcion)
    elif opcion == "2":
        for i, tarea in enumerate(tareas, start=1):
            print(f"{i}. {tarea}")
    elif opcion == "3":
        break
    else:
        print("Opción inválida")
```

Funciona, pero:

* No hay persistencia (al cerrar se pierde todo).
* Toda la lógica está en un solo archivo.
* No hay tests ni documentación.
* No hay forma limpia de configurarlo.

Vamos a refactorizarlo hacia una **aplicación estructurada**.

---

## 49.2 Definir el alcance: nuestro “MVP”

Queremos un pequeño gestor de tareas llamado `gestion_tareas` con:

* **Funciones básicas**:

  * Agregar tarea.
  * Listar tareas.
  * Marcar tarea como completada.
* **Persistencia** en SQLite.
* **Configuración** de la ruta de la base de datos vía variable de entorno o `.env`.
* **CLI** con subcomandos, por ejemplo:

  * `gestion-tareas add "Comprar pan"`
  * `gestion-tareas list`
  * `gestion-tareas done 3`
* **Tests** para la capa de negocio.
* **Documentación** mínima: README y docstrings.

Es suficiente para practicar cómo integrar todo.

---

## 49.3 Estructura de proyecto

Creamos una estructura tipo:

```text
gestion_tareas/
    src/
        gestion_tareas/
            __init__.py
            config.py
            db.py
            core.py
            cli.py
    tests/
        test_core.py
    docs/
        index.md
    pyproject.toml
    README.md
    .gitignore
    .env.example
```

* `config.py`: lectura de configuración (ruta DB, modo debug).
* `db.py`: conexión a SQLite y funciones de acceso a datos.
* `core.py`: lógica de negocio (agregar, listar, completar).
* `cli.py`: interfaz de línea de comandos.
* `tests/`: pruebas unitarias sobre `core.py`.
* `docs/` y `README.md`: documentación.

---

## 49.4 Configuración y base de datos

### 49.4.1 Configuración (`config.py`)

Usamos una variable de entorno `DB_URL` (o un `.env`) para apuntar a la base:

```python
# src/gestion_tareas/config.py

import os
from pathlib import Path

DEFAULT_DB_PATH = Path.home() / ".gestion_tareas.db"


def get_db_url() -> str:
    """
    Devuelve la URL de la base de datos.

    Se lee de la variable de entorno DB_URL. Si no está definida, se usa
    una base SQLite en el home del usuario.
    """
    db_url = os.getenv("DB_URL")
    if db_url:
        return db_url
    return f"sqlite:///{DEFAULT_DB_PATH}"
```

En este ejemplo usamos una “pseudo URL” para mantener la idea; más adelante en `db.py` la interpretaremos como ruta SQLite.

### 49.4.2 Acceso a SQLite (`db.py`)

Usaremos `sqlite3` directamente para mantenerlo simple:

```python
# src/gestion_tareas/db.py

import sqlite3
from pathlib import Path
from typing import Iterable

from .config import get_db_url


def _extraer_ruta_sqlite(db_url: str) -> Path:
    # Esperamos algo tipo sqlite:///ruta
    if not db_url.startswith("sqlite:///"):
        raise ValueError(f"DB_URL no soportada: {db_url}")
    return Path(db_url.replace("sqlite:///", "", 1))


def obtener_conexion() -> sqlite3.Connection:
    ruta = _extraer_ruta_sqlite(get_db_url())
    ruta.parent.mkdir(parents=True, exist_ok=True)
    conn = sqlite3.connect(ruta)
    conn.row_factory = sqlite3.Row
    return conn


def inicializar_db() -> None:
    conn = obtener_conexion()
    try:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS tareas (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                descripcion TEXT NOT NULL,
                completada INTEGER NOT NULL DEFAULT 0
            )
            """
        )
        conn.commit()
    finally:
        conn.close()


def insertar_tarea(descripcion: str) -> int:
    conn = obtener_conexion()
    try:
        cur = conn.execute(
            "INSERT INTO tareas (descripcion) VALUES (?)",
            (descripcion,),
        )
        conn.commit()
        return cur.lastrowid
    finally:
        conn.close()


def obtener_tareas() -> Iterable[sqlite3.Row]:
    conn = obtener_conexion()
    try:
        cur = conn.execute(
            "SELECT id, descripcion, completada FROM tareas ORDER BY id"
        )
        return list(cur)
    finally:
        conn.close()


def marcar_completada(task_id: int) -> bool:
    conn = obtener_conexion()
    try:
        cur = conn.execute(
            "UPDATE tareas SET completada = 1 WHERE id = ?",
            (task_id,),
        )
        conn.commit()
        return cur.rowcount > 0
    finally:
        conn.close()
```

Esta capa se encarga solo de **persistencia**; no sabe nada de reglas de negocio.

---

## 49.5 Lógica de negocio y CLI

### 49.5.1 Lógica en `core.py`

```python
# src/gestion_tareas/core.py

from dataclasses import dataclass
from typing import Iterable

from . import db


@dataclass
class Tarea:
    id: int
    descripcion: str
    completada: bool


def inicializar() -> None:
    """Prepara la base de datos para su uso."""
    db.inicializar_db()


def agregar_tarea(descripcion: str) -> Tarea:
    if not descripcion.strip():
        raise ValueError("La descripción de la tarea no puede estar vacía.")
    task_id = db.insertar_tarea(descripcion.strip())
    return Tarea(id=task_id, descripcion=descripcion.strip(), completada=False)


def listar_tareas() -> Iterable[Tarea]:
    filas = db.obtener_tareas()
    return [
        Tarea(
            id=f["id"],
            descripcion=f["descripcion"],
            completada=bool(f["completada"]),
        )
        for f in filas
    ]


def completar_tarea(task_id: int) -> bool:
    if task_id <= 0:
        raise ValueError("El id de la tarea debe ser positivo.")
    return db.marcar_completada(task_id)
```

Aquí están las **reglas de dominio**:

* No se aceptan descripciones vacías.
* Validamos ids positivos.
* Transformamos filas de la base en objetos `Tarea`.

### 49.5.2 CLI con `argparse` (`cli.py`)

```python
# src/gestion_tareas/cli.py

import argparse
from . import core


def cmd_init(_: argparse.Namespace) -> None:
    core.inicializar()
    print("Base de datos inicializada.")


def cmd_add(args: argparse.Namespace) -> None:
    tarea = core.agregar_tarea(args.descripcion)
    print(f"Tarea creada con id {tarea.id}")


def cmd_list(_: argparse.Namespace) -> None:
    tareas = list(core.listar_tareas())
    if not tareas:
        print("No hay tareas.")
        return

    for t in tareas:
        estado = "✔" if t.completada else " "
        print(f"[{estado}] {t.id:3d}  {t.descripcion}")


def cmd_done(args: argparse.Namespace) -> None:
    ok = core.completar_tarea(args.id)
    if ok:
        print(f"Tarea {args.id} marcada como completada.")
    else:
        print(f"No se encontró tarea con id {args.id}.")


def construir_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="gestion-tareas",
        description="Gestor de tareas en línea de comandos.",
    )

    subparsers = parser.add_subparsers(dest="comando", required=True)

    # init
    p_init = subparsers.add_parser("init", help="Inicializa la base de datos")
    p_init.set_defaults(func=cmd_init)

    # add
    p_add = subparsers.add_parser("add", help="Agrega una nueva tarea")
    p_add.add_argument("descripcion", help="Descripción de la tarea")
    p_add.set_defaults(func=cmd_add)

    # list
    p_list = subparsers.add_parser("list", help="Lista las tareas")
    p_list.set_defaults(func=cmd_list)

    # done
    p_done = subparsers.add_parser("done", help="Marca una tarea como completada")
    p_done.add_argument("id", type=int, help="ID de la tarea")
    p_done.set_defaults(func=cmd_done)

    return parser


def main(argv: list[str] | None = None) -> None:
    parser = construir_parser()
    args = parser.parse_args(argv)
    args.func(args)
```

Ejemplos de uso:

```bash
gestion-tareas init
gestion-tareas add "Estudiar Python"
gestion-tareas list
gestion-tareas done 1
```

Más adelante, con el empaquetado, podrías definir un entry-point para que `gestion-tareas` sea un comando real.

---

## 49.6 Tests automatizados

Creamos un test sencillo para la lógica de negocio, sin tocar la CLI:

```python
# tests/test_core.py

import os
from pathlib import Path

from gestion_tareas import core, config


def _usar_db_temporal(tmp_path: Path, monkeypatch) -> None:
    db_url = f"sqlite:///{tmp_path / 'test.db'}"
    monkeypatch.setenv("DB_URL", db_url)


def test_agregar_y_listar_tareas(tmp_path, monkeypatch):
    _usar_db_temporal(tmp_path, monkeypatch)
    core.inicializar()

    core.agregar_tarea("Primera")
    core.agregar_tarea("Segunda")

    tareas = list(core.listar_tareas())
    assert len(tareas) == 2
    assert tareas[0].descripcion == "Primera"
    assert tareas[0].completada is False


def test_completar_tarea(tmp_path, monkeypatch):
    _usar_db_temporal(tmp_path, monkeypatch)
    core.inicializar()

    t = core.agregar_tarea("Algo por hacer")
    assert not t.completada

    ok = core.completar_tarea(t.id)
    assert ok

    tareas = list(core.listar_tareas())
    assert tareas[0].completada is True
```

Este ejemplo asume que usas `pytest` y sus fixtures (`tmp_path`, `monkeypatch`). La lógica:

* Cada test usa una base de datos temporal.
* Verifica que agregar/listar/completar funcionan como se espera.

Con unos pocos tests, ya tienes una red de seguridad sobre tu capa de negocio.

---

## 49.7 Documentación mínima

### 49.7.1 README.md

Un `README.md` mínimo podría incluir:

# gestion_tareas

Pequeño gestor de tareas en línea de comandos escrito en Python, usado como ejemplo
de aplicación completa en este libro.

## Instalación (modo desarrollo)

```bash
pip install -e .
````

## Uso

```bash
gestion-tareas init
gestion-tareas add "Estudiar Python"
gestion-tareas list
gestion-tareas done 1
```

La base de datos por defecto se guarda en `~/.gestion_tareas.db`. Puedes
cambiarla con la variable de entorno `DB_URL`:

```bash
export DB_URL="sqlite:////ruta/a/otra.db"
```



### 49.7.2 Docstrings

Ya vimos varios en `core.py` y `config.py`. Si más adelante añades Sphinx o MkDocs, podrás generar una referencia automática desde ellos.

---

## 49.8 De ejemplo didáctico a aplicación real

Este proyecto no es una herramienta “definitiva”, pero integra todo lo que has aprendido:

- Estructura de proyecto profesional (`src/`, `tests/`, `docs/`).  
- Configuración y manejo de variables de entorno.  
- Persistencia en base de datos SQLite.  
- Lógica de negocio separada de acceso a datos y de la interfaz.  
- Interfaz CLI basada en `argparse`.  
- Tests automatizados con `pytest`.  
- Documentación básica en README y docstrings.

A partir de aquí, podrías:

- Añadir una capa web (Flask, FastAPI) reusando `core.py`.  
- Cambiar SQLite por una base de datos más robusta sin tocar la CLI.  
- Publicar el proyecto en PyPI para usarlo con `pip install`.  
- Integrar CI para ejecutar tests y construir documentación automáticamente.

---

# Capítulo 50

## Tu camino como desarrollador Python avanzado

Has llegado al final del recorrido de este libro, pero en realidad estás en el principio de algo más grande: **convertir Python en una carrera sostenible**. Ya no eres un principiante que “toca de oído”; tienes base sólida, sabes estructurar proyectos, escribir tests, documentar y publicar paquetes. La pregunta ahora es: ¿y después qué?

En este capítulo vamos a:

* Explorar **rutas de especialización**: data science, desarrollo web, automatización, DevOps y IA.
* Ver cómo **seguir aprendiendo** de forma organizada.
* Diseñar estrategias para construir un **portafolio real**.
* Entender cómo **contribuir a proyectos open source**.
* Pensar en cómo transformar todo esto en **trabajo y carrera a largo plazo**.

No se trata de “saber todo”, sino de elegir tus batallas y avanzar con intención.

---

## 50.1 Rutas de especialización en Python

Python es un lenguaje multipropósito. Eso es una ventaja y un riesgo: puedes perderte en un mar de posibilidades. Una forma útil de avanzar es elegir una **ruta principal** (tu foco) y una o dos áreas secundarias (complementos).

### 50.1.1 Data Science y análisis de datos

Perfil: te interesa trabajar con datos, estadísticas, gráficos, modelos.

Pilares técnicos:

* Librerías base: `numpy`, `pandas`.
* Visualización: `matplotlib`, `seaborn`, posiblemente `plotly`.
* Machine learning clásico: `scikit-learn`.
* Limpieza y preparación de datos: manejo de datos faltantes, tipos, outliers.
* SQL y bases de datos relacionales.

Ejercicios de portafolio:

* Análisis exploratorio de un dataset público (Kaggle, datos abiertos de gobiernos).
* Dashboard de indicadores usando `pandas` + gráficos.
* Pequeños modelos de predicción (clasificación / regresión) con evaluación clara.

Más adelante:

* Deep learning (PyTorch, TensorFlow).
* Big data / streaming (Spark, sistemas distribuidos).
* Data engineering: pipelines, ETL, orquestadores (Airflow, Prefect).

### 50.1.2 Desarrollo web

Perfil: te interesa construir aplicaciones que otros usen desde el navegador.

Pilares técnicos:

* Frameworks:

  * Micro: Flask, FastAPI.
  * Full stack: Django.
* HTTP, REST, JSON, autenticación básica (tokens, sesiones).
* HTML, CSS y nociones de JavaScript (aunque tu foco sea el backend).
* Bases de datos y ORM (Django ORM, SQLAlchemy).

Ejercicios de portafolio:

* API REST sencilla: alta/listado de recursos (tareas, notas, productos).
* Mini aplicación con login y CRUD completo (por ejemplo, gestor de gastos).
* Integración con un servicio externo (API de clima, pagos de prueba, etc.).

Más adelante:

* Seguridad web (CSRF, XSS, inyección, autenticación robusta).
* Arquitecturas de microservicios, colas (RabbitMQ, Redis), WebSockets.
* Despliegue en la nube (Docker, contenedores, servicios PaaS).

### 50.1.3 Automatización y scripting

Perfil: disfrutas automatizando tareas, integrando sistemas, escribiendo scripts que ahorran tiempo a otros.

Pilares técnicos:

* `subprocess`, `pathlib`, `os`, `shutil`: interacción con el sistema operativo.
* Manejo de archivos (CSV, Excel, JSON, logs).
* Scraping web responsable (`requests`, `BeautifulSoup`).
* Automatización de tareas ofimáticas (`openpyxl`, generación de reportes).

Ejercicios de portafolio:

* Script que organiza archivos en carpetas por fecha/tipo.
* Herramienta CLI que conecta a una API (por ejemplo, descarga precios de criptomonedas y genera un reporte).
* Automatizador de informes: lee datos, los procesa y genera un Excel o PDF.

Más adelante:

* Automatización de flujos de trabajo empresariales (integrar varios sistemas).
* Bots (por ejemplo, integración con Slack, Telegram, etc.).
* Integración con RPA (Robotic Process Automation) y herramientas low-code/no-code.

### 50.1.4 DevOps / Infraestructura como código

Perfil: te atraen los servidores, el despliegue, los pipelines y la automatización de infraestructuras.

Pilares técnicos:

* Fundamentos de Linux, redes, servicios, logs.
* Contenedores: Docker.
* CI/CD: GitHub Actions, GitLab CI u otro.
* Infraestructura como código (IaC): Terraform, Ansible, etc.
* Scripts Python para orquestar despliegues, gestionar recursos, tratar logs.

Ejercicios de portafolio:

* Proyecto demo que se construye y testea automáticamente con CI.
* Script Python que despliega una app Dockerizada en un servidor de prueba.
* Herramienta que analiza logs y genera alertas básicas.

Más adelante:

* Kubernetes, observabilidad (Prometheus, Grafana), seguridad en pipelines.
* Automatización avanzada de entornos multi-cloud.

### 50.1.5 Inteligencia Artificial y machine learning

Perfil: te interesa que la máquina “aprenda patrones” y tome decisiones a partir de datos.

Pilares técnicos:

* Fundamentos de matemáticas para ML (álgebra lineal, probabilidad básica, estadística).
* `numpy`, `pandas`, `scikit-learn` para ML clásico.
* Introducción a deep learning con PyTorch o TensorFlow.
* Conceptos de overfitting, evaluación, validación cruzada, métricas.

Ejercicios de portafolio:

* Clasificador de spam vs no spam con datos de ejemplo.
* Modelo de regresión para predecir un valor numérico (precio de casas, por ejemplo).
* Pequeño sistema de recomendación básico.

Más adelante:

* NLP (procesamiento de lenguaje natural).
* Visión por computadora.
* Fine-tuning, modelos grandes, IA generativa.

---

## 50.2 Cómo seguir aprendiendo sin dispersarse

El peor enemigo en esta etapa es la dispersión: mil cursos, mil tutoriales, proyectos que no terminas. Para evitarlo, puedes aplicar una estrategia simple:

### 50.2.1 Ciclo “aprender – practicar – producir”

1. **Aprender**:

   * Eliges un tema concreto (por ejemplo, “API REST con FastAPI”).
   * Consumes una fuente principal (libro, curso bien estructurado, documentación oficial).

2. **Practicar**:

   * Reproduces los ejemplos y los modificas.
   * Haces pequeños experimentos sobre la misma idea.

3. **Producir**:

   * Creas un mini proyecto propio, con nombre, README, código limpio.
   * Lo subes a GitHub o similar.

Solo entonces pasas al tema siguiente. Esto crea un rastro tangible de tu aprendizaje.

### 50.2.2 Plan trimestral

En lugar de pensar en “el año entero”, piensa en bloques de 3 meses:

* Eliges 1 ruta principal (por ejemplo, web backend).
* Eliges 2–3 objetivos concretos:

  * Completar X curso/libro.
  * Construir 2 proyectos pequeños.
  * Añadir 1 contribución open source.

Al final del trimestre:

* Haces una revisión honesta: ¿qué terminó? ¿qué quedó a medias?
* Ajustas el siguiente trimestre según tu experiencia.

---

## 50.3 Portafolio: mostrar tu trabajo de forma profesional

Tu portafolio es **tu prueba de que sabes hacer cosas**, más allá de lo que digas en un CV. Aunque no tengas experiencia laboral formal, puedes demostrar mucho con proyectos personales bien presentados.

### 50.3.1 Qué debe tener un buen proyecto de portafolio

Para cada proyecto, intenta incluir:

* Un **README claro**: qué hace, cómo se instala, cómo se usa.
* Código legible, con estructura razonable (no un solo archivo gigantesco).
* Al menos algunos **tests** (aunque sean pocos).
* Ejemplos de configuración (variables de entorno, `.env.example`).
* Una breve explicación de las decisiones técnicas.

Ejemplo de secciones de README:

* Descripción breve.
* Requisitos.
* Instalación.
* Uso rápido (un ejemplo).
* Notas técnicas (frameworks usados, patrones, etc.).

### 50.3.2 Tipos de proyectos muy valorados

* APIs limpias con documentación (por ejemplo, usando FastAPI).
* Herramientas CLI con `argparse` o `click`.
* Scripts que resuelvan problemas reales (generar reportes, organizar archivos, etc.).
* Pequeñas aplicaciones web con base de datos, autenticación y tests.
* Notebooks bien explicados para análisis de datos o ML (si vas por data science).

No necesitas 20 proyectos; mejor 4–5 bien cuidados que 20 repositorios a medio hacer.

---

## 50.4 Contribuir a proyectos open source

Contribuir a open source es una de las formas más potentes de:

* Aprender de código profesional.
* Conectar con otros desarrolladores.
* Dar señales claras a posibles empleadores o clientes.

### 50.4.1 Cómo empezar sin miedo

Pasos razonables:

1. Elige un proyecto que **uses** o te interese (una librería, framework, herramienta).
2. Lee el `README`, el `CONTRIBUTING.md` y las issues etiquetadas como `good first issue` o similar.
3. Empieza por algo pequeño:

   * Mejorar documentación.
   * Arreglar un typo.
   * Añadir un test sencillo.
   * Mejorar un mensaje de error.

El objetivo no es “mostrar que sabes más que el autor”, sino integrarte en la dinámica:

* Preguntar con respeto.
* Proponer cambios concretos.
* Aceptar feedback en las revisiones.

### 50.4.2 Beneficios concretos

* Te acostumbras a trabajar con PRs, revisiones, estándares de código.
* Ves cómo se estructuran proyectos grandes.
* Tu nombre aparece en el historial de contribuciones de repositorios públicos.

A largo plazo puedes:

* Mantener módulos propios dentro de un proyecto mayor.
* Proponer nuevas funcionalidades.
* Convertirte en mantenedor de pequeñas herramientas.

---

## 50.5 Hacer de Python una carrera sostenible

Saber programar es una pieza. Para vivir de esto a largo plazo, también necesitas estrategias más “humanas” y profesionales.

### 50.5.1 Soft skills que importan

* **Comunicación escrita**:

  * Explicar problemas.
  * Escribir issues claras.
  * Documentar decisiones técnicas.

* **Trabajo en equipo**:

  * Saber pedir ayuda.
  * Dar feedback sin atacar.
  * Respetar el tiempo de los demás.

* **Gestión del tiempo y expectativas**:

  * No prometer plazos irreales.
  * Aprender a dividir tareas grandes en partes realistas.

### 50.5.2 Primeros pasos profesionales

Dependiendo de tu contexto, podrías:

* Buscar prácticas, pasantías o roles junior.
* Trabajar como freelance en proyectos pequeños (automatización, scripts a medida, webs sencillas).
* Crear contenido educativo (posts, tutoriales, cursos) para reforzar tu autoridad en un tema.

En todos los casos:

* Tu portafolio será clave.
* Tu participación en comunidades (foros, grupos locales, meetups) puede abrir puertas.

### 50.5.3 Cuidar el largo plazo

Evita estas trampas:

* Quedarte solo con lo que sabes hoy: el ecosistema cambia, necesitas seguir aprendiendo.
* Quemarte por exceso de trabajo o comparación constante con otros.
* Aceptar trabajos con condiciones destructivas pensando que “es lo que hay para empezar”.

En cambio:

* Avanza con pequeños incrementos continuos.
* Construye una base sólida en fundamentos (algoritmia, redes, sistemas, bases de datos).
* Mantén tus propios proyectos vivos, aunque sea con poco tiempo por semana.

---

## 50.6 Resumen y cierre

En este capítulo:

* Exploraste **rutas de especialización** dentro del ecosistema Python: data science, web, automatización, DevOps e IA, entendiendo qué tecnologías y tipos de proyectos se asocian a cada una.
* Viste cómo **seguir aprendiendo** de forma estructurada, usando ciclos de aprender–practicar–producir y planes trimestrales, en lugar de dispersarte en recursos sueltos.
* Diseñaste una visión clara de lo que debe contener un **portafolio profesional**: proyectos pequeños pero completos, con README, estructura, tests y decisiones técnicas explícitas.
* Entendiste cómo dar tus primeros pasos en el **open source**, empezando por contribuciones pequeñas, aprendiendo del feedback y ganando visibilidad real.
* Reflexionaste sobre cómo convertir Python en una **carrera sostenible**, integrando habilidades técnicas con habilidades humanas: comunicación, trabajo en equipo, gestión del tiempo y cuidado personal.

Este libro te ha acompañado desde “cero absoluto” hasta una visión integral y profesional del desarrollo en Python. A partir de aquí, el camino ya no es lineal ni está escrito: lo construyes tú, combinando todo lo que has aprendido con tus intereses, tus valores y las oportunidades que decidas crear o aprovechar.

Python es solo la herramienta; el proyecto más importante que estás construyendo eres tú mismo como desarrollador.

---

## Autor: Alejandro G Vera

