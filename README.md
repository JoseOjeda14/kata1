# Kata 1 - Ingeniería del Software II

En esta primera kata he creado un proyecto básico en Java con **Maven** e **IntelliJ IDEA** para practicar el flujo de trabajo con **Git** (ramas `master` y `develop`, commits progresivos y *merge*) y el uso de `record` en Java moderno. La aplicación define una entidad `Person` con nombre y fecha de nacimiento, calcula su edad y la muestra por consola.

## Objetivo

* Configurar un proyecto Java con Maven y un fichero `.gitignore` adecuado (excluyendo `target/`, `out/`, `.class` y `.jar`).
* Aplicar un flujo de trabajo básico con **Git** utilizando las ramas `master` y `develop`, commits pequeños e integración final mediante *merge*.
* Pasar de una clase tradicional (`Person` con constructor y *getter*) a un `record` inmutable en Java moderno y calcular la edad a partir de un `LocalDate`.

## Dependencias y versión de JDK

* **JDK:** OpenJDK 24 / 26 (Java moderno).
* **Gestor de proyectos:** Maven (`kata1`, versión `1.0`).
* **Dependencias:** no se requieren librerías externas (únicamente la librería estándar `java.time.LocalDate`).

## Estructura del proyecto

* `pom.xml`: configuración base del proyecto Maven (versión actualizada a `1.0`).
* `.gitignore`: reglas para ignorar compilados y archivos temporales (`target/`, `out/`, `*.class`, `*.jar`, etc.).
* `src/main/java/software/ulpgc/katas/`:
  * `Person.java`: `record` que recibe `name` (`String`) y `birthday` (`LocalDate`), define la constante `DAYS_PER_YEAR = 365` y expone el método `age()` apoyándose en `toYears(long days)`.
  * `Main.java`: clase principal que instancia un objeto `Person` y muestra su nombre y edad calculada por consola.

## Flujo de trabajo en Git

1. **`Project Create`**: creación inicial del proyecto Maven en `master` y creación de la rama `develop`.
2. **`Pom and gitignore modificate`**: ajuste de la versión del `pom.xml` a `1.0` y ampliación de `.gitignore` con `out/`, `*.class` y `*.jar`.
3. **`Person Create`**: creación de la clase `Person` en `develop`.
4. **`Age implemented`**: refactorización de `Person` a `record`, adición de `LocalDate birthday`, método `age()`/`toYears(long days)` y constante `DAYS_PER_YEAR`.
5. **`Main implemented`**: creación de `Main.java` y prueba de ejecución.
6. **`Merge branch 'develop'`**: integración de `develop` en `master`, subida al repositorio remoto y alineación de `develop` con `master`.

## Cómo compilar y ejecutar

1. **Requisitos previos:** tener instalado **IntelliJ IDEA** con OpenJDK y Maven.
2. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/JoseOjeda14/kata1.git
   ```
3. **Abrir y ejecutar:** abrir la carpeta `kata1` en IntelliJ IDEA y ejecutar la clase `software.ulpgc.katas.Main`.
4. **Salida esperada:**

   ```text
   La edad de Jose es de 21
   ```

   *(El número varía según la fecha actual en la que se ejecute el programa.)*

## Repositorio y vídeo explicativo

* **Repositorio:** https://github.com/JoseOjeda14/kata1
* **Vídeo explicativo (máx. 7 minutos):** `[AÑADIR_ENLACE_AQUÍ]`