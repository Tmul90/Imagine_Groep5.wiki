Hoe bepaal je de naam?
Bij Classes:
| **Code** | **Conventie** |
| --- | --- |
| public class Enemy | De naam van je Class is altijd in het engels en begint met een hoofdletter |
| public class EnemyShip | Als je Class naam uit meerdere woorden bestaat: gebruik PascalCasing |
| public class EnemyShip | Een Class is altijd een 'object'. Bijvoorbeeld een Wapen, Tafel, TargetFollower |

variables
| **Code** | **Conventie** |
| --- | --- |
| private int _speed | De naam van je variabele is altijd in het engels en begint met een underscore, gevolgd door een kleine letter |
| private int _scrollSpeed | Als de naam van je variabele uit meerdere woorden bestaat: gebruik camelCasing |
| [SerializeField] private int scrollSpeed | Private serialized fields hebben geen underscore |
| public const string HowToPlay = "howToPlay"; | Een constant schrijf je d.mv. PascalCasing en begint met een hoofdletter |
| public int Speed { get; } = 5; | Properties (getters/setters) starten met een hoofdletter. |