# Wystawianie kolekcji

- **Wystawiamy najmniejszy, najbardziej ogólny interfejs, który spełnia zadanie** (powiązane z Interface Segregation).
- **Nie wystawiamy mutowalnych kolekcji, jeśli nie ma takiej potrzeby.** `IReadOnlyList<T>` / `IReadOnlyCollection<T>` stosujemy, gdy kolekcja ma być w runtime tylko czytana (np. z założenia wypełniana tylko w Inspectorze).
- **Jeśli istnieje przypadek zmiany kolekcji w runtime, wystawiamy mutowalny interfejs** (np. `IList<T>`). Wolimy to od `IReadOnlyList<T>` z dodatkowymi metodami `Add` / `Remove`, które wprowadzają zamęt i zaśmiecają klasę zawierającą kolekcję.

```csharp
[SerializeField]
private List<Waypoint> waypoints;           // wypełniana tylko w Inspectorze
public IReadOnlyList<Waypoint> Waypoints => waypoints;

private readonly List<Actor> actors = new();
public IList<Actor> Actors => actors;       // inne klasy dodają i usuwają aktorów w runtime
```

Źle:

```csharp
public IReadOnlyList<Actor> Actors => actors;

public void AddActor(Actor actor)           // metody tylko przekazujące do listy
{
    actors.Add(actor);
}

public void RemoveActor(Actor actor)
{
    actors.Remove(actor);
}
```

## Gdy przy zmianie kolekcji klasa musi coś zrobić

- **Jeśli przy zmianie kolekcji klasa musi coś zrobić** (walidacja, event, odświeżenie stanu), wybieramy jedno z dwóch podejść:
  - **klasa jest mała** i `Add` / `Remove` jej nie zagracają → dodajemy te metody i wystawiamy `IReadOnlyList<T>`,
  - **klasa ma wiele funkcji** i `Add` / `Remove` dodałyby niepotrzebnego chaosu → piszemy własną implementację `IList<T>` (może być klasą zagnieżdżoną), która przy zmianie kolekcji wywołuje skutek w klasie głównej, i wystawiamy ją jako `IList<T>`. Wygodnie jest dziedziczyć po `Collection<T>` i nadpisać `InsertItem`, `RemoveItem`, `SetItem` i `ClearItems`, żeby żadna zmiana nie ominęła klasy głównej.

```csharp
public class Squad : MonoBehaviour
{
    private ActorCollection actors;
    public IList<Actor> Actors => actors;

    private void Awake()
    {
        actors = new ActorCollection(this);
    }

    private void RefreshFormation() { ... }

    private class ActorCollection : Collection<Actor>
    {
        private readonly Squad squad;

        public ActorCollection(Squad squad)
        {
            this.squad = squad;
        }

        protected override void InsertItem(int index, Actor item)
        {
            base.InsertItem(index, item);
            squad.RefreshFormation();
        }

        protected override void RemoveItem(int index)
        {
            base.RemoveItem(index);
            squad.RefreshFormation();
        }

        protected override void SetItem(int index, Actor item)
        {
            base.SetItem(index, item);
            squad.RefreshFormation();
        }

        protected override void ClearItems()
        {
            base.ClearItems();
            squad.RefreshFormation();
        }
    }
}
```
