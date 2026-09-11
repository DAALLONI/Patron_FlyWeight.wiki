# Diagrama UML

## Versión con Flyweight

El siguiente diagrama muestra la implementación del patrón Flyweight. 
El estado intrínseco (`tipo` y `sonido`) se encuentra en `Gunter` y es compartido
por múltiples objetos `PosicionGunter`, mientras que la posición (`x`, `y`)
corresponde al estado extrínseco.

![Diagrama UML - Flyweight](https://raw.githubusercontent.com/DAALLONI/Patron_FlyWeight/main/uml/diagrama-flyweight.png)

## Versión sin Flyweight

En esta versión, cada `GunterCompleto` almacena tanto el estado intrínseco
como el estado extrínseco, por lo que no existe reutilización de objetos.

![Diagrama UML - Sin Flyweight](https://raw.githubusercontent.com/DAALLONI/Patron_FlyWeight/main/uml/diagrama-sin-flyweight.png)
