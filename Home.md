Kanban Project Wiki

Wprowadzenie

Kanban to aplikacja do zarządzania zadaniami i zespołami, oparta na tablicy Kanban. Projekt wykorzystuje Django jako backend oraz React jako frontend. Umożliwia organizowanie zadań, przypisywanie ich do użytkowników i zarządzanie postępem prac w prosty, intuicyjny sposób.

Funkcjonalności

Rejestracja i logowanie użytkowników.

Tworzenie tablic Kanban z możliwością przeciągania i upuszczania zadań.

Przypisywanie zadań do użytkowników.

Obsługa wielu projektów jednocześnie.

Instalacja

Wymagania wstępne

Node.js (rekomendowana wersja: LTS)

npm

Konto w Firebase (patrz: Konfiguracja Firebase)

Krok 1: Klonowanie repozytorium

git clone https://github.com/MarekBiz/Kanban.git
cd Kanban

Krok 2: Instalacja zależności

Zainstaluj wszystkie wymagane zależności dla frontend i backend:

npm install

Uruchomienie

Frontend

Aby uruchomić aplikację, użyj komendy:

npm run dev

Backend

Aby uruchomić symulację backendu za pomocą Firebase Emulator, użyj komendy:

npm run fb-emulators

Konfiguracja Firebase

Zarejestruj projekt w Firebase.

Wygeneruj konfigurację Firebase dla aplikacji webowej.

Zaktualizuj plik firebase.js, podmieniając istniejący obiekt firebaseConfig na dane uzyskane z Firebase.

Przykład:

const firebaseConfig = {
  apiKey: "your-api-key",
  authDomain: "your-auth-domain",
  projectId: "your-project-id",
  storageBucket: "your-storage-bucket",
  messagingSenderId: "your-messaging-sender-id",
  appId: "your-app-id"
};

Contributing

Chcesz pomóc w rozwoju projektu? Super! Oto jak możesz się zaangażować:

Sforkuj repozytorium.

Utwórz nową gałąź na potrzeby swojej funkcji/poprawki.

git checkout -b nazwa-funkcji

Wprowadź zmiany i dodaj je do systemu kontroli wersji.

git add .
git commit -m "Opis zmian"

Wypchnij gałąź do swojego repozytorium.

git push origin nazwa-funkcji

Utwórz Pull Request w głównym repozytorium.

Licencja

Projekt jest udostępniony na licencji MIT. Szczegóły znajdują się w pliku LICENSE w repozytorium.