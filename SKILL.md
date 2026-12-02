---
name: bipolar-rules
description: Wspólne zasady studia Bipolar Games dla projektów Unity - styl kodu C# (hermetyzacja, SOLID, formatowanie, kolejność składowych klasy, nazewnictwo, eventy, enumy, Reset, RequireComponent, NaughtyAttributes, Input System), struktura folderów Assets/_Project i moduły studia z Assets/Bipolar, podpisywanie commitów agenta. Używaj przy każdym pisaniu, zmienianiu i refaktoryzacji skryptów C# (MonoBehaviour, ScriptableObject) oraz przy dodawaniu plików i scen do projektu Unity.
---

# BIPOLAR_RULES — wspólne zasady studia Bipolar Games

Uniwersalne zasady struktury projektu i stylu kodu, wspólne dla wszystkich projektów Unity studia Bipolar.
Instrukcje specyficzne dla projektu są w `AGENTS.md` (lub odpowiedniku) danego repozytorium.

> Zmiany w tym skillu wprowadzamy tylko na wyraźne polecenie użytkownika. Jeśli zasada dotyczy
> tylko jednego projektu, wpisz ją do `AGENTS.md` tego projektu.
> W razie konfliktu pierwszeństwo mają zasady z `AGENTS.md` projektu.

## Pytanie ≠ polecenie

- **Gdy użytkownik zadaje pytanie, odpowiedz na nie i nic nie zmieniaj.** Nie edytuj plików, nie commituj i nie wprowadzaj zmian „przy okazji”. Czytać kod wolno, żeby odpowiedzieć.
- **Pytając, użytkownik chce się dowiedzieć:** poznać kod i przesłanki stojące za danymi implementacjami.
- **Działaj dopiero na wyraźne polecenie.** Jeśli w odpowiedzi proponujesz zmianę, opisz ją i poczekaj na decyzję.

## Co przeczytać przed zadaniem

Pliki leżą obok `SKILL.md`. **Przed rozpoczęciem zadania przeczytaj wszystkie pliki z wiersza, który pasuje do tego, co robisz** (jedno zadanie może pasować do kilku wierszy).

| Gdy… | Przeczytaj |
|---|---|
| piszesz lub zmieniasz **jakikolwiek kod C#** | `formatting.md`, `class-layout.md`, `naming.md` |
| tworzysz lub zmieniasz **komponent** (`MonoBehaviour`, `ScriptableObject`), dodajesz mu pola lub referencje | powyższe + `component-references.md` |
| komponent potrzebuje **referencji** do innego komponentu, obiektu sceny lub assetu (`RequireComponent`, `Reset()`, `GetComponent`, `Find...`, domyślne referencje skryptu) | `component-references.md` |
| dodajesz **event, delegat** lub subskrypcję, nazywasz handler | `events.md` |
| wystawiasz **kolekcję** (właściwość lub metoda zwracająca listę, tablicę, słownik) albo dodajesz metody `Add` / `Remove` | `collections.md` |
| dodajesz **enum** albo typ/rodzaj czegokolwiek (NPC, przedmiot, stan, kategoria) | `enums-and-extensible-types.md` |
| obsługujesz **wejście gracza** (Input System, `InputActionReference`) | `input.md` |
| używasz atrybutów Inspectora z NaughtyAttributes (`Button`, `ShowNativeProperty` itd.) lub pokazujesz stan w Inspectorze | `naughty-attributes.md` |
| dodajesz **nowy plik, scenę, prefab, asset** lub nie wiesz, gdzie je położyć | `project-structure.md` |
| piszesz **nowy system** (serializacja, interakcje, sceny, zasoby) albo potrzebujesz referencji do interfejsu w Inspectorze | `studio-modules.md` |
| tworzysz README modułu w `Assets/Bipolar/` | `module-readme-template.md` |

## Zasady stosowane zawsze

- **Namespace bazowy** to nazwa projektu (np. `MagicJam`); namespace odpowiada folderowi pod `Scripts/`.
- Stosujemy zasady **SOLID**, a przede wszystkim **hermetyzację**.
- **Zakres min–max nie jest `Vector2`** (`x` = min, `y` = max). Taki zakres to osobna struktura albo osobne wartości `int` / `float` (`minSpeed`, `maxSpeed`).

### Hermetyzacja

- **Pola są zawsze prywatne.** Żadnych publicznych pól.
- **Na zewnątrz wystawiamy tylko właściwości** (najlepiej tylko do odczytu) i metody.
- Pola widoczne w Inspectorze to `private` + `[SerializeField]`, nigdy `public`.
- Setter publiczny tylko wtedy, gdy naprawdę jest potrzebny; preferuj `private set` lub metodę opisującą intencję (`Enable()`, `ApplyDamage(...)`).
- **Wystawiamy najmniejszy, najbardziej ogólny interfejs, który spełnia zadanie** (powiązane z Interface Segregation).
- **Nie wystawiamy mutowalnych kolekcji, jeśli nie ma takiej potrzeby.** `IReadOnlyList<T>` / `IReadOnlyCollection<T>` stosujemy, gdy kolekcja ma być w runtime tylko czytana (np. z założenia wypełniana tylko w Inspectorze).
- **Jeśli istnieje przypadek zmiany kolekcji w runtime, wystawiamy mutowalny interfejs** (np. `IList<T>`), zamiast `IReadOnlyList<T>` z metodami `Add` / `Remove`, które tylko przekazują wywołanie do listy.
- **Jeśli przy zmianie kolekcji klasa musi coś zrobić** (walidacja, event, odświeżenie stanu), **zanim to napiszesz, przeczytaj `collections.md`.**

### Atrybuty — w linijce POWYŻEJ pola

`[SerializeField]` (i pozostałe atrybuty: `[Tooltip]`, `[Range]`, `[Min]` itd.) piszemy **nad polem**. Pole jest zawsze w innej linijce niż atrybuty.

- **Krótkie atrybuty mogą stać w jednej linii obok siebie** (`[SerializeField, Min(0f)]`), o ile linia razem z wcięciem nie przekracza **80 znaków**. Nie każdy atrybut musi mieć własną linię.
- **Pojedynczy atrybut, który sam przekracza 80 znaków** (np. długi `[Tooltip]`), zostaje w swojej linii mimo to.
- **Wyjątek: `[Header]` jest zawsze w osobnej linii**, powyżej pozostałych atrybutów.

**Wyjątek: atrybut na argumencie funkcji piszemy w tej samej linii** co argument (`void Log([CallerMemberName] string caller = null)`).

```csharp
public class OperatorCamera : MonoBehaviour
{
    [Header("Movement")]
    [SerializeField]
    private float moveSpeed = 3f;
    public float MoveSpeed => moveSpeed;

    [Tooltip("Time to reach target velocity. 0 = instant.")]
    [SerializeField, Min(0f)]
    private float moveSmoothTime = 0.12f;

    private Camera cam;
    public Camera Camera => cam;

    public bool InputEnabled { get; private set; } = true;
}
```

Źle:

```csharp
public float moveSpeed = 3f;                    // publiczne pole
[SerializeField] private float moveSpeed = 3f;  // atrybut w tej samej linii co pole

[Header("Movement"), SerializeField]            // Header zawsze w osobnej linii
private float moveSpeed = 3f;
```

Poprawnie (wyjątek dla argumentów):

```csharp
private void Log(string message, [CallerMemberName] string caller = null) { ... }
```

### Pozostałe zasady SOLID w praktyce

- **Single Responsibility:** jeden `MonoBehaviour` = jedna odpowiedzialność. Zamiast jednego wielkiego managera — kilka małych komponentów.
- **Open/Closed, Dependency Inversion:** zależności przez interfejsy lub referencje ustawiane w Inspectorze (`[SerializeField]`), nie przez `FindFirstObjectByType` / `FindAnyObjectByType` / `GameObject.Find` w runtime. Wyjątek: `Reset()` (patrz `component-references.md`).
- **Interface Segregation:** małe, wąskie interfejsy (`IInteractive`, a nie `IEverything`).
- Komunikacja między systemami przez zdarzenia (`event Action<...>`) zamiast bezpośrednich wywołań w obie strony i cyklicznych zależności (patrz `events.md`).

### Commity agenta

Commity robione przez agenta są podpisane jako agent, a nie jako użytkownik systemowy (zazwyczaj `Kosmik`). Autora i commitującego ustawiamy w poleceniu, bez zmiany globalnej konfiguracji gita:

```
git -c user.name="Claude" -c user.email="noreply@anthropic.com" commit -m "..."
```

Stopkę `Co-Authored-By` zostawiamy, jeśli wymaga jej środowisko.
