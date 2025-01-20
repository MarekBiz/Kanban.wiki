# Wiki dla projektu Kanban

## Wprowadzenie
Kanban to aplikacja do zarządzania zespołami i projektami, która wspiera organizację zadań w systemie tablic Kanban.  
Projekt jest oparty na **Django** jako backend oraz **React** na frontendzie.  
Dodatkowo, aplikacja integruje **Firebase** do zarządzania kontami użytkowników i danymi.

# Funkcjonalności

- **Rejestracja i logowanie użytkowników.**
- **Tworzenie tablic Kanban** z możliwością przeciągania i upuszczania zadań.
- **Obsługa wielu projektów** jednocześnie.
- **Dodawanie i usuwanie tablic**.
- **Dodawanie i usuwanie zadań**.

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

# Uruchomienie

## Frontend

Aby uruchomić aplikację, użyj komendy:

    npm run dev

Strona powinna być dostępna pod adresem:

   http://localhost:5173/

## Backend

Aby uruchomić symulację backendu za pomocą Firebase Emulator, użyj komendy:

    npm run fb-emulators

Strona Firebase powinna być dostępna pod aresem:

   http://127.0.0.1:4000/

# Konfiguracja Firebase

1. **Zarejestruj się w Firebase.**
2. **Wygeneruj konfigurację Firebase** dla aplikacji webowej.
3. **Zaktualizuj plik `firebase.js`**, podmieniając istniejący obiekt `firebaseConfig` na dane uzyskane z Firebase.

### Przykładowa konfiguracja:

   ```javascript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-auth-domain",
     projectId: "your-project-id",
     storageBucket: "your-storage-bucket",
     messagingSenderId: "your-messaging-sender-id",
     appId: "your-app-id"
   };



