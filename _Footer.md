# Comparación de memoria

Se realizaron pruebas utilizando un ejército de 100.000 Gunters
en ambas implementaciones. Para garantizar que las condiciones
fueran equivalentes, ambas versiones utilizaron las mismas
posiciones y alternaron entre los tipos "Normal" y "Con sombrero".

La memoria utilizada se obtuvo mediante la clase `MemoryDisplay`,
midiendo el estado de la memoria antes y después de crear el ejército.

| Implementación | Objetos Gunter creados | Posiciones creadas | Memoria antes (MB) | Memoria después (MB) | Memoria utilizada (MB) |
|---|---:|---:|---:|---:|---:|
| Sin Flyweight | 100.000 | 100.000 | 1.4871 | 4.7106 | 3.2236 |
| Con Flyweight | 2 | 100.000 | 1.4870 | 3.9431 | 2.4561 |

## Análisis

La implementación sin Flyweight creó 100.000 objetos `GunterCompleto`.
Cada uno de estos objetos almacena tanto el estado intrínseco
(`tipo` y `sonido`) como el estado extrínseco (`x` y `y`).

En cambio, la implementación con Flyweight creó únicamente 2 objetos
`Gunter`: uno correspondiente al tipo `Normal` y otro correspondiente
al tipo `Con sombrero`. Las 100.000 posiciones se almacenaron en
objetos `PosicionGunter`, que mantienen el estado extrínseco y una
referencia al `Gunter` compartido.

En esta ejecución, la versión sin Flyweight utilizó 3.2236 MB,
mientras que la versión con Flyweight utilizó 2.4561 MB.

Por lo tanto, el uso del patrón Flyweight permitió ahorrar
aproximadamente 0.7675 MB de memoria, equivalente a una reducción
aproximada del 23.8 % respecto a la implementación sin Flyweight.

Estos resultados permiten comprobar experimentalmente que compartir
el estado intrínseco evita crear múltiples copias innecesarias de
la misma información.