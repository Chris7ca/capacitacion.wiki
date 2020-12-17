## SemVer Semantic Versioning

Es un conjunto de reglas y restricciones que indican cómo tener un control de versiones de un producto de software. Estas reglas indican cómo deben ir incrementando los indicadores numéricos de cada versión del software.

Los aspectos a tomar en cuenta para trabajar con esta especificación de control de versiones, son los siguientes:

La nomenclatura para el versionado semántico consta de un conjunto de tres dígitos siempre positivos, por ejemplo: **1.12.10 (Major.Minor.Patch)**. Estos números suelen incrementarse de acuerdo a las modificaciones que el software presente.

- **Major:** incrementa cuando se realizan cambios a la API (cambios que rompen la compatibilidad con la versión anterior, aunque estos cambios solo afecten a una minúscula parte del software).

- **Minor:** cuando se agrega funcionalidad de una manera compatible con versiones anteriores.

- **Patch:** cuando se realiza correcciones de errores compatibles con versionesanteriores.

Las restricciones principales para la correcta aplicación de el versionamiento semántico son:

- Cada *release*, *feature*, *hotfix* publicado, deberá afectar el versionamiento del producto de software.

- Cuando una nueva versión incrementa la versión **Major**, las versiones **Minor** y **Patch** deberán de establecerse en 0

- Cuando la versión **Minor** aumenta, la versión **Patch** deberá establecerse en 0.

- El incremento de las versiones **Patch** no afectan a las versiones **Minor** y **Major**.

- Los *labels* deben estar después de la versión **Patch**, separados por un guión medio (ejemplo: **0.2.6-alpha**, **1.8.55-rc**).

