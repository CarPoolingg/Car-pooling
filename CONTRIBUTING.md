# 🤝 Zasady współpracy (Contributing Guidelines)

Cieszymy się, że rozwijasz razem z nami **🚗 Carpooling - Miejski System Współdzielenia Przejazdów**! Aby utrzymać porządek w repozytorium i sprawnie pracować w zespole, trzymamy się kilku prostych zasad. ✨

---

## 🚀 Jak pracujemy nad zadaniami (Workflow)

1. **Sprawdź zadanie w Jirze** - zobacz, jakie masz polecenie do zrealizowania, zmień jego status na *In Progress* i zabieraj się do pracy.
2. **Utwórz nową gałąź z aktualnego `main`** - nigdy nie wrzucamy zmian bezpośrednio na główną gałąź:

    git checkout main
   
    git pull origin main
   
    git checkout -b feature/ekran-logowania

4. **Wprowadź zmiany i wypchnij gałąź** na GitHuba (`git push -u origin nazwa-galezi`).
5. **Otwórz Pull Request (PR)** do gałęzi `main` - napisz krótko, co zostało zrobione.
6. **Code Review i Merge** - poczekaj na sprawdzenie i akceptację (*Approve*) od minimum jednej osoby z zespołu, a następnie połącz zmiany z `main`. 🎉

---

## 🌿 Nazewnictwo gałęzi i commitów

### 🔀 Gałęzie (Branches)
Każdy członek zespołu pracuje na gałęzi nazwanej swoim imieniem (małe litery, bez polskich znaków):
* `Szymon`
* `Michal`
* `Gabriel`
* `Daniel`
* `Jan`
* `Ania`

*(Wskazówka: przed rozpoczęciem nowego zadania zaktualizuj swoją gałąź o najnowsze zmiany z `main` komendą `git pull origin main`)* 🔄
### 💬 Commity
Piszemy krótko i konkretnie, co zostało zrobione:
* `Dodanie formularza logowania i walidacji pól`
* `Naprawa wyświetlania trasy przejazdu`
* `Aktualizacja instrukcji w README`

---

## 🛠️ Dobre praktyki przed wysłaniem Pull Requesta

* **🎨 Formatowanie i analiza kodu (Flutter):** Przed wysłaniem zmian uruchom lokalnie:

    dart format .
    flutter analyze

* **✅ Działająca aplikacja:** Upewnij się, że projekt kompiluje się bez błędów i nie psuje istniejących ekranów.
* **🔒 Bezpieczeństwo:** Nie wrzucaj do repozytorium plików `.env`, kluczy API ani prywatnych plików konfiguracyjnych edytora (pilnuje tego plik `.gitignore`).
* **📦 Małe, konkretne PR-y:** Staraj się, aby jeden Pull Request dotyczył jednego konkretnego tematu - ułatwia to Code Review reszcie zespołu.

---

## 💡 Zgłaszanie błędów i pomysłów

Jeśli zauważysz błąd w aplikacji lub wpadniesz na ciekawy pomysł, przejdź do zakładki **Issues** i skorzystaj z gotowych szablonów (*Bug report* 🐞 lub *Feature request* 🚀).
