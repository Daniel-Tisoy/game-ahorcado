# Ahorcado

Un juego de ahorcado para consola desarrollado en Java. La aplicación muestra el progreso con letras ocultas y una representación ASCII del muñeco; el jugador intenta adivinar la palabra letra por letra.

## Características

- Juego por consola.
- Mostrar el progreso de la palabra con letras descubiertas.
- Seguimiento de hasta 7 errores.
- Representación ASCII de los estados del muñeco.
- Mensajes de victoria o derrota.

## Requisitos

- Java JDK 8 o posterior.
- Terminal compatible con salida Unicode para visualizar correctamente el dibujo.

## Ejecutar

Desde la raíz del repositorio:

```bash
javac ahorcado/*.java
java ahorcado.Principal
```

## Cómo jugar

1. La aplicación comienza con la palabra oculta.
2. Introduce una letra cuando aparezca `Adivina una letra:`.
3. Los aciertos revelan todas las posiciones de esa letra.
4. Cada letra incorrecta avanza una etapa del ahorcado.
5. Ganas al descubrir la palabra completa antes de agotar los intentos.

La palabra configurada actualmente es `HOMBRE` y puede cambiarse en `ahorcado/Principal.java`.

## Estructura

- `ahorcado/Principal.java`: punto de entrada y configuración de la palabra.
- `ahorcado/Juego.java`: lógica de entradas, aciertos, progreso y resultado.
- `ahorcado/Estados.java`: dibujo ASCII de los distintos estados del juego.

## Posibles mejoras

- Permitir seleccionar palabras aleatorias o listas por categoría.
- Evitar perder intentos por repetir la misma letra.
- Validar entradas con más de un carácter.
- Agregar pruebas unitarias y soporte para build con Maven o Gradle.
