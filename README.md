# FoodModKC2MP-banquets

🇪🇸 [Versión en español](README.es.md)

Noble and inn banquets for the **[FoodModKC2MP](https://github.com/RobertoAran/FoodModKC2MP)** cooking mod for KCD:MP.

> **Status: design.** There is no code yet. This page describes **how** the module would work. For **what** banquets are and their rules, see the [banquet design](https://github.com/RobertoAran/FoodModKC2MP/blob/main/docs/en/banquets.md).

## In one paragraph

A banquet is a role-play meal served in courses. Each course is a *(Banquet)* dish plus a *(Banquet)* drink. Guests must eat the courses in order, inside the banquet zone and within the time limit. Eating the dessert closes the banquet: nourishment and drink are set to 100, hunger and thirst drop more slowly for a while (satiety), and the guest gets a buff based on the main course and the average quality rank.

## Requirements

| Needs | Why |
|---|---|
| [`FoodModKC2MP-core`](https://github.com/RobertoAran/FoodModKC2MP-core) | Config, player state, persistence, texts |
| [`FoodModKC2MP-foods`](https://github.com/RobertoAran/FoodModKC2MP-foods) | The *(Banquet)* dishes and drinks |
| The server's cooking system | Cooking (Banquet) items with a rank, cook level, kitchen zones |

If any of these is missing or disabled, the module logs a warning and does not start.

## Sub-modules

Each one can be turned on or off in the config.

| Sub-module | What it does | Requires |
|---|---|---|
| `nobleBanquet` | 4-course banquet in the castle | `buffs`, `nourishment` |
| `innBanquet` | 2-course banquet in an inn | `buffs`, `nourishment` |
| `buffs` | Gives the banquet buff; the better buff wins; repeating refreshes it | — |
| `nourishment` | Sets nourishment and drink to 100; applies satiety | — |

## Banquet types

| | `nobleBanquet` | `innBanquet` |
|---|---|---|
| Zone | Castle banquet zone | Inn zone |
| Courses | starter → soup → main → dessert | main → dessert |
| Time limit | 2 h | 2 h |
| Satiety | 30% slower, 1 h | 30% slower, 30 min |
| Buff | +5 charisma, +2…+5 attribute, 4 h | +1 charisma, +1…+2 attribute, 2 h |

## How a guest's banquet progresses

```
            eat starter (Banquet) in zone
  [none] ─────────────────────────────────► [course 1]
                                               │ dish + valid drink eaten
                                               ▼
                                           [course 2] ─► [course 3] ─► [course 4]
                                                                          │ dish + drink eaten
                                                                          ▼
                                                                      [finished]
                                                                 nourishment/drink = 100
                                                                 satiety + buff

  time limit reached at any step ──► [expired]   (progress discarded, nothing given)
```

The inn banquet works the same way, with only two courses (main → dessert).

### What happens when a guest eats or drinks a (Banquet) item

1. **Is it a (Banquet) item?** If not, ignore it: normal food works as usual.
2. **Cancel its effect.** (Banquet) items give no nourishment or health. Alcohol is handled separately by the game, so drinks still make you drunk.
3. **Is the guest inside the right zone?** If not, show a notice ("This banquet dish only counts inside the banquet hall") and stop.
4. **Does it belong to the current course?**
   - No banquet open and the item is the first course → open the banquet and start the timer.
   - Item is the current course's dish, or a valid drink for it → mark it.
   - Anything else (wrong order, expired) → it does not count.
5. **Course complete** (dish + drink)? Store the ranks and move to the next course.
6. **Last course complete?** Finish the banquet (see below).

### Finishing the banquet

1. Average rank = all dishes' and drinks' ranks ÷ number of items, **truncated** (3.75 → 3).
2. Attribute from the main course category: meat and poultry → strength; rabbit or fish → agility; vegetables → vitality.
3. Set nourishment and drink to 100.
4. Start satiety (hunger and thirst drop 30% slower).
5. Give the buff from the table below. If the guest already has a banquet buff, **the better one wins**. The same buff again **refreshes** its duration.

| Average rank | Noble (4 h) | Inn (2 h) |
|---|---|---|
| 1 | +5 charisma, +2 attribute | +1 charisma, +1 attribute |
| 2 | +5 charisma, +3 attribute | +1 charisma, +2 attribute |
| 3 | +5 charisma, +4 attribute | +1 charisma, +2 attribute |
| 4 | +5 charisma, +5 attribute | +1 charisma, +2 attribute |

## Saved data

Saved in the database so it survives disconnects and server restarts:

| Data | When it is cleared |
|---|---|
| Banquet progress (type, current course, ranks eaten, start time) | On finishing or when the time limit runs out |
| Active buff (type, attribute, amount, end time) | When it ends |
| Active satiety (end time) | When it ends |

Timers are cancelled when a player disconnects and recreated from the saved data when they come back.

## Configuration (proposed)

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

The final format depends on how the server's config is set up.

## KCD:MP API that would be used

| Need | API |
|---|---|
| Detect eating/drinking and cancel the effect | `SetItemUseCheck`, `OnPlayerUseItem` |
| Zones | `CreateCircleZone` / `CreateZone`, `IsPlayerInZone` |
| Nourishment | `GetPlayerNourishment`, `SetPlayerNourishment` |
| Drink/thirst | Server's own system (not in the KCD:MP API) |
| Buffs | `GivePlayerBuff`, `RemovePlayerBuff`, `HasPlayerBuff` |
| Timers | `SetTimer`, `KillTimer`, `OnPlayerDisconnect` |
| Notices | `ShowNotification` |
| Saving | `GetDatabase()` |

## Open issues

- **Custom buffs:** the KCD:MP API gives existing game buffs; it does not document how to create a "+5 charisma, +X attribute" buff. The game's buff list needs checking before this can be built as designed.
- **Satiety:** no game buff slows hunger, so it would be a timer that gives back 30% of what drops.
- **Thirst:** belongs to the server's system; needs their code.
- **Zones:** how the admins will mark out banquet and inn zones is not decided yet.
