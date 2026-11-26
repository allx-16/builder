# Respuestas – Patrón Builder

## Salida obtenida

```
User{firstName='Juan', lastName='Pérez', age=30, phone='+123456789', address='Calle Falsa 123'}
User{firstName='María', lastName='Gómez', age=0, phone='+987654321', address=''}
User{firstName='Carlos', lastName='López', age=25, phone='', address='Avenida Siempre Viva 742'}
```

Los objetos se crean con distintas combinaciones de parámetros; los que no se indican toman su valor por defecto (`0` o `""`).

## Preguntas de análisis

**¿Cómo mejora la legibilidad?** Cada valor va acompañado del nombre del método que lo asigna (`.age(30)`, `.phone(...)`), así que se entiende qué es cada dato sin revisar el orden de los parámetros de un constructor. Además, solo se escriben los parámetros opcionales que se necesitan, en cualquier orden, sin pasar `0` o `""` de relleno.

**¿Qué ventaja tiene que `Builder` sea estática e interna?** Al ser *interna*, puede acceder al constructor privado de `User` y queda agrupada con la clase que construye. Al ser *estática*, se puede crear sin tener antes un objeto `User` (`new User.Builder(...)`), que es justo lo que se necesita porque el `User` todavía no existe.

**¿Garantiza la inmutabilidad?** Sí, en este caso: todos los campos de `User` son `private final`, no hay setters y el constructor es privado, así que una vez creado con `build()` el objeto no puede cambiar. Lo que es mutable es el `Builder`, no el `User`. La garantía tiene un límite: si `User` tuviera campos de tipos mutables (por ejemplo, una `List`), habría que copiarlos de forma defensiva para que la inmutabilidad fuera completa. Con `String` e `int` no hay ese problema.
