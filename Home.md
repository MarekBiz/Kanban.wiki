# Wiki dla projektu Kanban

## Wprowadzenie
Kanban to aplikacja do zarządzania zespołami i projektami, która wspiera organizację zadań w systemie tablic Kanban.  
Projekt jest oparty na **Django** jako backend oraz **React** na frontendzie.  
Dodatkowo, aplikacja integruje **Firebase** do zarządzania kontami użytkowników i danymi.

# Funkcjonalności

- **Rejestracja i logowanie użytkowników.**
- **Tworzenie tablic Kanban** z możliwością przeciągania i upuszczania zadań.
- **Przypisywanie zadań do użytkowników.**
- **Obsługa wielu projektów** jednocześnie.

---

## Instalacja

### Wymagania
- **Node.js** (wersja 16+)
- **npm** (menedżer pakietów Node.js)

### Instrukcja instalacji
1. Sklonuj repozytorium:
   ```bash
   git clone https://github.com/MarekBiz/Kanban.git

2. Przejdź do katalogu projetku:
   ```bash
   cd Kanban

3. Zainstaluj zależnośći:
   ```bash
   npm install

4. Przy zakładaniu konta na Firebase upewnij się, że zaktualizowałeś konfigurację w pliku firebase.js:
- **Znajdź sekcję firebaseConfig w pliku firebase.js.**
- **Podmień dane na te wygenerowane przez Firebase dla Twojego projektu.**

