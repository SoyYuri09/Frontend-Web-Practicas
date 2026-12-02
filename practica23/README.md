# Práctica 23

## Ejercicio 1: El tubo de búsqueda

**¿Qué diferencia hay entre un signal y un Observable?**  
Un signal permite leer el valor actual de forma síncrona y notifica cuando cambia. Un Observable emite valores a lo largo del tiempo y permite trabajar con operadores de RxJS.

## Ejercicio 2: La caja de búsqueda

**¿Qué problema evita `switchMap` y qué pasaría con `mergeMap`?**  
`switchMap` cancela la búsqueda anterior cuando comienza una nueva, evitando resultados desactualizados. `mergeMap` mantendría todas las peticiones y podrían mostrarse en desorden.

**¿Qué pasa si se quita `catchError` y la API se apaga?**  
La búsqueda emitiría un error y el flujo se detendría; las siguientes búsquedas ya no funcionarían.
