## GitFlow

El flujo de trabajo con Git aplicado al versionamiento semántico es en gran medida práctico, intuitivo y fácil de implementar; aunque no en todos los casos, veloz.

El modelo de ramificación en Git (depende del enfoque o metodología a seguir) consiste por lo general, en trabajar de forma colaborativa con distintas ramas que contienen una porción de funcionalidad del software entero. Una vez terminada la fase de desarrollo y pruebas, todas aquellas ramas que se desarrollaron pasan a formar parte de una versión estable del software. Al igual que cuando un bug aparece, se crea una rama aparte para trabajar en su solución hasta que este haya quedado solucionado y posteriormente se integra a la rama principal.

### GitFlow y SemVer

Para trabajar con el versionamiento semántico al trabajar con Git debemos tener en cuenta los siguientes aspectos:

#### Ramificaciones

**Master**. Es la rama principal y la que contiene la última versión pública estable del software.

**Development.** Contiene la última versión inestable del proyecto. Contiene cambios que aún no están en producción pero que están listos para poder formar un nuevo release.

**Tag.** Es el indicador de un nuevo release (por ende contiene un snapshot de la misma).

**Hotfix.** Rama temporal para trabajar en la corrección de un bug.

**Release.** Rama temporal para trabajar en un nuevo release.

**Feature.** Rama temporal en la que se trabaja en una nueva característica.

<img src="../../images/gitflow.png" alt="Git Flow">

Las ramas **master** y **development** longevas y deben existir en todo momento.

Las ramas **release** y **feature** deben de crearse a partir de **development**.

Cada **feature** debe existir en su propia rama (con su identificador por nombre) cuando esté concluido el desarrollo, deberá integrarse con **development**.

Las ramas **tag** se crean a partir de **hotfix** o **release** y se integran con **master**.

Los **hotfix** se crean a partir de la rama **master**.

<img src="../../images/masteranddevelop.png" alt="Master and develop branches">


#### Resumen

Para asegurarnos tener una buena implementación de SemVer en los proyectos donde utilizamos Git, debemos comprometernos a seguir las reglas antes mencionadas. Esto a su vez nos permitirá tener proyectos con una mayor comprensión del historial de cambios y a
su vez una mayor facilidad de compresión del software para los nuevos desarrolladores.

<img src="../../images/overviewgitflow.png" alt="Overview Git Flow">