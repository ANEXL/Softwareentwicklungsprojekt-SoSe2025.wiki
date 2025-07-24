# Analyse der Code-Qualität: Best Practices

Leider sind wir bei der Nutzung von MVVM immer wieder in Versionierungsprobleme gelaufen, da wir unser Projekt von Anfang an auf .NET 9.0 ausgelegt hatten aber einige NuGet-Pakete noch keine noetige Aktualisierung erfahren hatten. Das Umsetzen dieses Programms mit ViewModels zur besseren Trennung von UI und Logik waere professioneller und wartbarer gewesen, wie wir es auch in unserem UML-Konzept geplant hatten. Zudem erwies sich das testen des Codes auch deswegen als schwierig.

## Umgesetzte Best Practices

### 1. Objektorientierte Programmierung (OOP)
* **Kapselung:** Die Datenmodelle (`Uebung`, `Workout`) kapseln ihre Eigenschaften und bieten öffentliche Getter/Setter.
* **Trennung von Verantwortlichkeiten:** Die Datenzugriffslogik ist in der Klasse `DatabaseService` gekapselt, während die UI-Logik in den jeweiligen Pages (`MainPage`, `WorkoutPage`) liegt.
* **Namensräume:** Die Klassen sind in sinnvolle Namensräume (`Models`, `Services`, `Converters`) unterteilt, was die Übersichtlichkeit und Wartbarkeit erhöht.
* **Wiederverwendbarkeit:** Der `UebungIdToBezeichnungConverter` ist als eigenständige Klasse implementiert und kann in verschiedenen Views wiederverwendet werden.

### 2. .NET MAUI-spezifische Best Practices
* **AppShell-Navigation:** Die Navigation wird über die `AppShell` geregelt, was der empfohlenen Struktur für MAUI-Projekte entspricht.
* **Ressourcen und Data Binding:** Ressourcen wie Converter werden über XAML-Ressourcen eingebunden und genutzt.
* **Asynchrone Datenzugriffe:** Datenbankzugriffe erfolgen asynchron (`async`/`await`), was die UI reaktionsfähig hält.
* **ObservableCollection:** Für dynamische Listen in der UI werden `ObservableCollection<T>` verwendet, sodass Änderungen automatisch reflektiert werden.

---

## Nicht umgesetzte Best Practices (Potenzial zur Verbesserung)

### 1. MVVM-Pattern (Model-View-ViewModel)
* **Fehlende ViewModels:** Es gibt keine expliziten ViewModel-Klassen. Die gesamte Logik (UI-Logik, Datenmanipulation, Validierung) befindet sich direkt im Code-Behind der Pages (`MainPage.xaml.cs`, `WorkoutPage.xaml.cs`).
    > **Best Practice:** In .NET MAUI wird dringend empfohlen, ViewModels zu verwenden, um die Logik von der View zu trennen und die Testbarkeit sowie Wartbarkeit massiv zu erhöhen.

### 2. Separation of Concerns (SoC)
* **Vermischung von UI- und Geschäftslogik:** In den Pages findet sich viel Logik, die besser in ViewModels oder dedizierte Services ausgelagert wäre (z.B. Validierung, Datenmanipulation, Navigationslogik).

### 3. Fehlende Unit-Tests
* **Eingeschränkte Testbarkeit:** Durch die fehlende Trennung in ViewModels und Services ist die automatisierte Testbarkeit der Geschäfts- und UI-Logik stark eingeschränkt oder unmöglich.