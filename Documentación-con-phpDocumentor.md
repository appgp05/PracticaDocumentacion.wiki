# Documentación con phpDocumentor

phpDocumentor es una herramienta similar a JSDoc, pero orientada a proyectos PHP. Permite generar documentación de tu código PHP de manera automática a partir de los comentarios estructurados en el código.

## ¿Qué es phpDocumentor?

phpDocumentor es una herramienta para crear documentación en HTML de código PHP, y es especialmente útil para proyectos grandes y complejos. Al igual que JSDoc, phpDocumentor permite extraer la información de los comentarios estructurados en el código PHP y generar una documentación legible para otros desarrolladores.

## Sintaxis básica de phpDocumentor

La sintaxis de phpDocumentor es similar a la de JSDoc, pero con algunas diferencias. Los comentarios deben ir antes de las clases, funciones y métodos.

### Ejemplo de documentación con phpDocumentor:

```php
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