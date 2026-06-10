# How to create a Ring recipe:
## 1.20.1 and below
To make a ring via datapack you just have to add a `nbt effect` in the result of the recipe. Like this:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "AAA",
    "ARA",
    "AAA"
  ],
  "key": {
    "R": {
      "item": "justpotionrings:potion_ring"
    },
    "A": {
      "item": "minecraft:apple"
    }
  },
  "result": {
    "item": "justpotionrings:ring",
    "nbt": {
      "effect" : "minecraft:saturation"
    }
  }
}
```
The result will be this:

<img alt="2026-06-10_15 34 36" src="https://github.com/user-attachments/assets/be16fe7e-1c87-4c6f-a903-02d5ea92f9db" />

## 1.20.6 and forward
To make a ring via datapack you just have to add a `component effect` in the result of the recipe. Like this:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "AAA",
    "ARA",
    "AAA"
  ],
  "key": {
    "R": {
      "item": "justpotionrings:potion_ring"
    },
    "A": {
      "item": "minecraft:apple"
    }
  },
  "result": {
    "id": "justpotionrings:ring",
    "components": {
      "effect" : "minecraft:saturation"
    }
  }
}
```
The result will be this:

<img alt="2026-06-10_15 34 36" src="https://github.com/user-attachments/assets/be16fe7e-1c87-4c6f-a903-02d5ea92f9db" />

## 1.21.4 and forward
To make a ring via datapack you just have to add a `component effect` in the result of the recipe. Like this:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "AAA",
    "ARA",
    "AAA"
  ],
  "key": {
    "R": "justpotionrings:potion_ring",
    "A": "minecraft:apple"
  },
  "result": {
    "id": "justpotionrings:ring",
    "components": {
      "effect" : "minecraft:saturation"
    }
  }
}
```
The result will be this:

<img alt="2026-06-10_15 34 36" src="https://github.com/user-attachments/assets/be16fe7e-1c87-4c6f-a903-02d5ea92f9db" />