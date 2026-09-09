# Guía de Estilo y Convenciones (Void Team)

## 1. Idioma
* **Código fuente:** Los nombres de clases, métodos y variables se escribirán en **inglés** (ej. `Player`, `updatePosition()`). Esto facilita la integración con libGDX.
* **Documentación y Comentarios:** Se escribirán en **español** para asegurar la máxima comprensión del equipo.
* **Issues, Commits y Pull/Merge Requests:** Se escribirán en **español**.

## 2. Nombres de Clases e Interfaces
* Utilizar **PascalCase** (Mayúscula inicial en cada palabra).
* Las clases deben ser sustantivos (ej. `GameManager`, `PhysicsEngine`).
* Las interfaces deben indicar un comportamiento (ej. `Renderable`, `InputProcessor`).

## 3. Nombres de Métodos y Variables
* Utilizar **camelCase** (Primera letra minúscula, siguientes palabras con mayúscula inicial).
* Los métodos deben ser verbos que indiquen la acción (ej. `calculateDeltaTime()`, `drawSprite()`).
* Las variables deben ser descriptivas. Evitar letras sueltas excepto en ciclos cortos (como `i`, `j`).

## 4. Constantes y Paquetes
* **Constantes (`static final`):** Utilizar **SCREAMING_SNAKE_CASE** (Todo mayúsculas separadas por guion bajo, ej. `MAX_PLAYERS = 4`).
* **Paquetes:** Todo en **minúsculas** sin caracteres especiales. Deben reflejar la estructura del motor (ej. `org.voidteam.engine.core`, `org.voidteam.engine.api`).

## 5. Organización de Archivos
* Un solo archivo `.java` por cada clase pública.
* Respetar la estructura de Gradle: el código fuente va en `src/main/java/` y los recursos (imágenes, sonidos) en `assets/`.

## 6. Uso de Comentarios
* **No comentar lo obvio:** El código debe explicarse por sí mismo mediante buenos nombres de variables.
* Utilizar comentarios de bloque o línea (`//` o `/* */`) únicamente para explicar el **"por qué"** de una lógica compleja, no el "qué".

## 7. Documentación (Javadoc)
* Todas las interfaces públicas del módulo `engine-api` deben tener Javadoc detallando qué hacen, sus parámetros (`@param`) y su valor de retorno (`@return`).

## 8. Comprobaciones antes de un Pull Request (Merge Request)
Antes de solicitar una revisión, el autor debe ejecutar y verificar:
1. `./gradlew build` finaliza sin errores.
2. El código nuevo no rompe la ejecución del menú o los juegos de prueba.
3. Se eliminaron sentencias de depuración (`System.out.println`) innecesarias.
4. No hay credenciales, paths absolutos de la computadora local (ej. `C:/Usuarios/...`), ni datos personales.