# GameSaver.gd
Skrypt odpowiada za zapisywanie i wczytywanie danych gracza. Zapisuje je co jedną sekundę i wczytuje je po uruchomieniu gry.

## Parameters

| Type | Name | Description |
|-|-|-|
| `String` | `SAVE_PATH` | Ścieżka, gdzie ma być utworzony plik z danymi gracza, z niego są wczytywane i w nim są zapisywane dane gracza |
| `bool` | `OFFINE_LIMIT` | Pozwala ograniczyć czas za który gracz dostał by nagrodę nie będąc w grze. |
| `int` | `OFFINE_LIMIT_TIME` | Maksymalny czas za który gracz otrzyma nagrodę nie będąc w grze |
| `float` | `OFFINE_BONUS_GOLD_RATIO` | współczynnik |
| `float` | `OFFINE_BONUS_XP_RATIO` | opis |

| `typ` | `nazwa` | opis |