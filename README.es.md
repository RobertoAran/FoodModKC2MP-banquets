# FoodModKC2MP-banquets

🇬🇧 [English version](README.md)

Banquetes nobles y de posada del mod de cocina **[FoodModKC2MP](https://github.com/RobertoAran/FoodModKC2MP)** para KCD:MP.

> **Estado: diseño.** Todavía no hay código. Esta página explica **cómo** funcionaría el módulo. Para saber **qué** son los banquetes y sus reglas, mira el [diseño de banquetes](https://github.com/RobertoAran/FoodModKC2MP/blob/main/docs/es/banquetes.md).

## En un párrafo

Un banquete es una comida de rol servida por tandas. Cada tanda es un plato *(Banquet)* y una bebida *(Banquet)*. Los invitados tienen que comer las tandas en orden, dentro de la zona del banquete y antes del tiempo máximo. Al comer el postre se cierra el banquete: la alimentación y la bebida se ponen a 100, el hambre y la sed bajan más despacio durante un rato (saciedad) y el invitado recibe un buff según el plato principal y la media de rangos.

## Requisitos

| Necesita | Para qué |
|---|---|
| [`FoodModKC2MP-core`](https://github.com/RobertoAran/FoodModKC2MP-core) | Configuración, estado del jugador, guardado, textos |
| [`FoodModKC2MP-foods`](https://github.com/RobertoAran/FoodModKC2MP-foods) | Los platos y bebidas *(Banquet)* |
| El sistema de cocina del servidor | Cocinar objetos (Banquet) con rango, nivel de cocinero, zonas de cocina |

Si falta alguno o está desactivado, el módulo avisa en el log y no arranca.

## Submódulos

Cada uno se puede activar o desactivar en la configuración.

| Submódulo | Qué hace | Necesita |
|---|---|---|
| `nobleBanquet` | Banquete de 4 tandas en el castillo | `buffs`, `nourishment` |
| `innBanquet` | Banquete de 2 tandas en una posada | `buffs`, `nourishment` |
| `buffs` | Da el buff del banquete; gana el mejor; repetir lo renueva | — |
| `nourishment` | Pone alimentación y bebida a 100 y aplica la saciedad | — |

## Tipos de banquete

| | `nobleBanquet` | `innBanquet` |
|---|---|---|
| Zona | Zona de banquete del castillo | Zona de la posada |
| Tandas | entrante → sopa → principal → postre | principal → postre |
| Tiempo máximo | 2 h | 2 h |
| Saciedad | 30 % más lento, 1 h | 30 % más lento, 30 min |
| Buff | +5 carisma, +2…+5 atributo, 4 h | +1 carisma, +1…+2 atributo, 2 h |

## Cómo avanza el banquete de un invitado

```
            come el entrante (Banquet) en la zona
  [ninguno] ────────────────────────────────────► [tanda 1]
                                                     │ plato + bebida válida
                                                     ▼
                                                 [tanda 2] ─► [tanda 3] ─► [tanda 4]
                                                                              │ plato + bebida
                                                                              ▼
                                                                         [terminado]
                                                                alimentación/bebida = 100
                                                                    saciedad + buff

  se acaba el tiempo en cualquier paso ──► [caducado]   (se borra el progreso, no da nada)
```

El mini banquete de posada funciona igual, pero con dos tandas (principal → postre).

### Qué pasa cuando un invitado come o bebe un objeto (Banquet)

1. **¿Es un objeto (Banquet)?** Si no, se ignora: la comida normal funciona como siempre.
2. **Se cancela su efecto.** Los objetos (Banquet) no dan alimentación ni vida. El alcohol lo gestiona el juego aparte, así que las bebidas siguen emborrachando.
3. **¿Está en la zona correcta?** Si no, sale un aviso (*"This banquet dish only counts inside the banquet hall"*) y no cuenta.
4. **¿Es de la tanda que toca?**
   - No hay banquete abierto y es de la primera tanda → se abre el banquete y empieza el tiempo.
   - Es el plato de la tanda actual, o una bebida válida para ella → se marca.
   - Cualquier otra cosa (fuera de orden, tiempo pasado) → no cuenta.
5. **¿Tanda completa** (plato + bebida)? Se guardan los rangos y se pasa a la siguiente.
6. **¿Última tanda completa?** Se termina el banquete (ver abajo).

### Al terminar el banquete

1. Media de rangos = suma de los rangos de platos y bebidas ÷ número de objetos, **sin decimales** (3,75 → 3).
2. Atributo según la categoría del principal: carne y aves → fuerza; conejo o pescado → agilidad; verduras → vitalidad.
3. Alimentación y bebida a 100.
4. Empieza la saciedad (hambre y sed bajan un 30 % más despacio).
5. Se da el buff de la tabla. Si el invitado ya tiene un buff de banquete, **gana el mejor**. El mismo buff otra vez **renueva** la duración.

| Media de rangos | Noble (4 h) | Posada (2 h) |
|---|---|---|
| 1 | +5 carisma, +2 atributo | +1 carisma, +1 atributo |
| 2 | +5 carisma, +3 atributo | +1 carisma, +2 atributo |
| 3 | +5 carisma, +4 atributo | +1 carisma, +2 atributo |
| 4 | +5 carisma, +5 atributo | +1 carisma, +2 atributo |

## Datos que se guardan

Se guardan en la base de datos para sobrevivir a desconexiones y reinicios del servidor:

| Dato | Cuándo se borra |
|---|---|
| Progreso del banquete (tipo, tanda actual, rangos comidos, hora de inicio) | Al terminarlo o al pasar el tiempo máximo |
| Buff activo (tipo, atributo, cantidad, hora de fin) | Cuando se acaba |
| Saciedad activa (hora de fin) | Cuando se acaba |

Los temporizadores se cancelan cuando el jugador se desconecta y se vuelven a crear con los datos guardados cuando vuelve.

## Configuración (propuesta)

```
banquets.noble.enabled            = true
banquets.noble.timeLimitMinutes   = 120
banquets.noble.satietyPercent     = 30
banquets.noble.satietyMinutes     = 60
banquets.noble.buffMinutes        = 240
banquets.noble.drinks             = wine, spicedWine, mead, beer, water, almondMilk, grapeMust

banquets.inn.enabled              = true
banquets.inn.timeLimitMinutes     = 120
banquets.inn.satietyPercent       = 30
banquets.inn.satietyMinutes       = 30
banquets.inn.buffMinutes          = 120
banquets.inn.drinks               = beer, mead, wine, water, milk

banquets.finalNourishment         = 100
banquets.finalDrink               = 100
banquets.notifyOutsideZone        = true
```

El formato final depende de cómo esté montada la configuración del servidor.

## API de KCD:MP que se usaría

| Necesidad | API |
|---|---|
| Detectar comer/beber y cancelar el efecto | `SetItemUseCheck`, `OnPlayerUseItem` |
| Zonas | `CreateCircleZone` / `CreateZone`, `IsPlayerInZone` |
| Alimentación | `GetPlayerNourishment`, `SetPlayerNourishment` |
| Bebida/sed | Sistema propio del servidor (no está en la API de KCD:MP) |
| Buffs | `GivePlayerBuff`, `RemovePlayerBuff`, `HasPlayerBuff` |
| Temporizadores | `SetTimer`, `KillTimer`, `OnPlayerDisconnect` |
| Avisos | `ShowNotification` |
| Guardado | `GetDatabase()` |

## Pendiente

- **Buffs propios:** la API de KCD:MP da buffs que ya existen en el juego; no documenta cómo crear un "+5 carisma, +X atributo". Hay que revisar la lista de buffs antes de poder hacerlo tal cual está diseñado.
- **Saciedad:** no hay buff del juego que frene el hambre, así que sería un temporizador que devuelve el 30 % de lo que baja.
- **Sed:** es del sistema del servidor; hace falta su código.
- **Zonas:** todavía no está decidido cómo marcarán los admins las zonas de banquete y de posada.
