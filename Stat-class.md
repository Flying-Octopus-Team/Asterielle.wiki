# Stat

Stat is class created in ElfStats.gd file. [Read about ElfStats](https://github.com/Ajver/EvD/wiki/ElfStats).

## Parameters:

| Type | Name | Description |
|-|-|-|
| `String` | `name` | Name of this stat |
| `float` | `value` | Current value (not changed by changers) |
| `float` | `default_value` | Default value |
| `Array of StatChanger` | `changers` | Array of changers, that are modifing value before it's returned |

## Methods:

| Type | Name | Description |
|-|-|-|
| `void` | `_init(n:String, dv:float = 0)` | Initializator, runs by default when .new() method is called. Takes name of stat and default value |
| `void` | `set_value(v:float)` | Default value setter. Emits "value_changed" signal |
| `float` | `get_value()` | Default value getter. Returns value **changed by items** |
| `float` | `get_unchanged_value()` | Returns unchanged value |
| `void` | `reset()` | Resets value to default and remove all changers from array |
| `bool` | `named(n:String)` | Returns true if has the same name as given parameter |
| `void` | `add_changer(changer:Resource)` | Adds changer to changers array and recalculate `changed_value`, then emits "value_changed" signal |
| `void` | `calculate_changed_value()` | Calculates changed value based on current value and all changers in array |