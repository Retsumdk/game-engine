# game-engine

> Deterministic 2D simulation engine with spatial entities, arena collision bounds, and seeded reproducible runs.

### What it is

Deterministic 2D simulation engine with spatial entities and collision bounds.

Real, working Python for the Retsumdk ecosystem with an executable test suite.

## Getting started

```bash
pip install -r requirements.txt
pytest -q
```

## License

[MIT](LICENSE) © Retsumdk

## Usage

```python
from game_engine import Arena

arena = Arena(width=100, height=100, seed=7)   # same seed -> same run
hero = arena.spawn("hero", 50, 50)
npc = arena.random_entity("npc")

arena.move(hero, 10, 0)                        # clamped to the arena bounds
arena.step(dx=1.0, dy=0.0)                     # advance every entity one frame
print(arena.collides(hero, npc, radius=5))
print(len(arena.entities_of("npc")))
```

## API

- `Arena(width, height, seed=None)` — rejects non-positive dimensions
- `spawn(kind, x, y)` / `random_entity(kind)` — place an entity, or place one from the seeded RNG
- `move(entity, dx, dy)` — moves and clamps to the arena, so an entity never leaves the grid
- `step(dx=1.0, dy=0.0)` — advances every entity one frame
- `collides(a, b, radius)` — circle overlap test between two entities
- `entities_of(kind)` — the entities of one kind

## Behaviour worth knowing

Randomness is seeded per arena, so a simulation replays identically from the same seed — which is what lets the test suite assert exact positions instead of asserting "something moved".

## Using it

```python
from game_engine import Arena

arena = Arena(width=640, height=480, seed=7)   # a seed makes runs reproducible
hero = arena.spawn("hero", 10, 10)
arena.spawn("crate", 320, 240)

arena.step(dx=2.0, dy=0.0)                      # advance one frame; positions clamp to the arena
print(arena.collides(hero, arena.entities_of("crate")[0], radius=12.0))
```

## API

| Call | Behaviour |
| --- | --- |
| `Arena(width, height, seed=None)` | Fixed bounds; a non-positive dimension raises `ValueError` |
| `spawn(kind, x, y)` / `random_entity(kind)` | Place an entity directly, or place one from the seeded RNG |
| `move(entity, dx, dy)` | Applies the delta and clamps the result inside the arena |
| `step(dx=1.0, dy=0.0)` | Moves every entity one frame — the simulation tick |
| `collides(a, b, radius)` | Circle test on squared distance, so no square root per frame |
| `entities_of(kind)` | Everything of one kind, for per-layer queries |

There is no renderer and no wall clock in the engine: it is pure simulation state, which is what makes two runs with the same seed comparable frame by frame.
