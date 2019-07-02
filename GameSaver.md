# GameSaver.gd
Skrypt odpowiada za zapisywanie i wczytywanie danych gracza. Zapisuje je co jedną sekundę i wczytuje je po uruchomieniu gry.

## Parameters

| Type | Name | Description |
|-|-|-|
| `String` | `SAVE_PATH` | Ścieżka, gdzie ma być utworzony plik z danymi gracza, z niego są wczytywane i w nim są zapisywane dane gracza |
| `bool` | `OFFINE_LIMIT` | Pozwala ograniczyć czas za który gracz dostał by nagrodę nie będąc w grze. |
| `int` | `OFFINE_LIMIT_TIME` | Maksymalny czas za który gracz otrzyma nagrodę nie będąc w grze |
| `float` | `OFFINE_BONUS_GOLD_RATIO` | współczynnik złota gracza które jest zdobywane podczas jego nieobecności. Ta liczba (zazwyczaj ze zboru x ∈ (0,1) ) jest mnożona przez `gold_on_second` oraz `offline_time` |
| `float` | `OFFINE_BONUS_XP_RATIO` | współczynnik doświadczenia gracza które jest zdobywane podczas jego nieobecności. Ta liczba (zazwyczaj ze zboru x ∈ (0,1) ) jest mnożona przez `xp_on_second` oraz `offline_time` |

## Methods

| Type | Name | Description |
|-|-|-|
| `void` | `_process` | opis |
| `void` | `save_game` | opis |
| `void` | `load_game` | opis |