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

![image](https://github.com/user-attachments/assets/fd8645a7-547a-4a24-a936-ec20b36a99d0)

## 1.20.6 and forward
To make a ring via datapack you just have to add a `component mob:effect` in the result of the recipe. Like this:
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
      "mob:effect" : "minecraft:saturation"
    }
  }
}
```
The result will be this:

![image](https://github.com/user-attachments/assets/fd8645a7-547a-4a24-a936-ec20b36a99d0)

## 1.21.4 and forward
To make a ring via datapack you just have to add a `component mob:effect` in the result of the recipe. Like this:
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
      "mob:effect" : "minecraft:saturation"
    }
  }
}
```
The result will be this:

![image](https://github.com/user-attachments/assets/fd8645a7-547a-4a24-a936-ec20b36a99d0)
