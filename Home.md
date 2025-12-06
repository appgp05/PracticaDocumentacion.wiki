# Repositorio de Prácticas de Documentación

Este repositorio contiene las prácticas de documentación realizadas para los lenguajes **JavaScript** y **PHP**. Se han utilizado varias herramientas para facilitar y mejorar el proceso de documentación en ambos lenguajes.

## Herramientas Utilizadas

A continuación se describen las herramientas y librerías utilizadas en este repositorio:

- **npm**: Gestor de paquetes para proyectos JavaScript
- **composer**: Gestor de paquetes para proyectos PHP
- **jsdoc**: Herramienta para generar documentación en JavaScript
- **phpDocumentor**: Herramienta para generar documentación en PHP

### Enlaces útiles:
- [phpDocumentor](https://phpdoc.org/)
- [JSDoc](https://jsdoc.app/)

## Estructura del Proyecto

La estructura del proyecto está organizada de la siguiente manera:

/docs # Documentación generada
/src # Código fuente
/js # Archivos JavaScript
/php # Archivos PHP

### Lenguajes Documentados

**JavaScript** y **PHP** han sido los lenguajes utilizados en este repositorio. A continuación, se presenta un ejemplo de cómo se genera la documentación para ambos lenguajes.

#### Ejemplo de Código en JavaScript

```javascript
/**
 * Función para sumar dos números.
 * @param {number} a - Primer número
 * @param {number} b - Segundo número
 * @returns {number} Resultado de la suma
 */
function sumar(a, b) {
  return a + b;
}


/**
 * Función para sumar dos números.
 *
 * @param int $a Primer número
 * @param int $b Segundo número
 * @return int Resultado de la suma
 */
function sumar($a, $b) {
    return $a + $b;
}