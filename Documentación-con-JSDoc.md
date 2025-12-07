# Documentación con JSDoc

JSDoc es una herramienta ampliamente utilizada para generar documentación para código JavaScript. En esta sección, te explicamos cómo usar JSDoc para documentar tu código JavaScript de forma eficiente.

## ¿Qué es JSDoc?

JSDoc es una herramienta que extrae comentarios del código fuente y los convierte en documentación HTML. Estos comentarios proporcionan detalles sobre las funciones, parámetros y valores de retorno, lo que facilita la comprensión y el uso del código.

## Sintaxis básica de JSDoc

JSDoc utiliza una sintaxis especial para describir las funciones y los parámetros de tu código JavaScript. Los comentarios se deben colocar justo antes de la definición de la función o clase.

### Ejemplo de documentación con JSDoc:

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
