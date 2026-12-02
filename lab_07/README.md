# Lab 07 - Galeria zdjęć — kamera, pamięć urządzenia, geolokalizacja i REST API

## Co zostało zrealizowane

Aplikacja w Ionic React z Capacitorem. W zakładce „Galeria” można zrobić zdjęcie aparatem i obejrzeć je w siatce razem z pozostałymi.

- Zadanie 1: Robienie zdjęć przez `@capacitor/camera` i wyświetlanie ich w `IonGrid`.
- Zadanie 2: Zdjęcia trafiają do systemu plików urządzenia (`@capacitor/filesystem`), a lista zdjęć do `@capacitor/preferences`. Po ponownym otwarciu aplikacji galeria jest nadal wyświetlana.
- Zadanie 3: Do każdego zdjęcia dopisywane są współrzędne GPS (`@capacitor/geolocation`).
- Zadanie 4: Na podstawie współrzędnych z API Open-Meteo pobierana jest aktualna temperatura. Widać ją pod zdjęciem obok lokalizacji.

Cała obsługa zdjęć jest w hooku `src/hooks/usePhotoGallery.ts`, a widok w `src/pages/Tab2.tsx`. Jeśli lokalizacja jest niedostępna albo nie ma internetu, zdjęcie i tak się zapisuje, tylko bez opisu.

## Uruchomienie

Wymagania: Node.js z npm oraz Ionic CLI.

Z głównego katalogu repozytorium `ztam-laboratoria` wykonaj:

```bash
cd lab_07
npm install
ionic serve
```

Otwórz adres z terminala, np. [http://localhost:8100](http://localhost:8100), wejdź w zakładkę „Galeria” i pozwól przeglądarce korzystać z kamery oraz lokalizacji.

## Zrzuty ekranu

### Pusta galeria

<details>
<summary>Pokaż obraz</summary>

<img src="img/galeria_pusta.png" alt="Pusta galeria" width="1200">

</details>

### Robienie zdjęcia

<details>
<summary>Pokaż obraz</summary>

<img src="img/aparat.png" alt="Okno aparatu" width="1200">

</details>

### Galeria ze zdjęciami, lokalizacją i temperaturą

<details>
<summary>Pokaż obraz</summary>

<img src="img/galeria.png" alt="Galeria ze zdjęciami, lokalizacją i temperaturą" width="1200">

</details>

### Odpowiedź Open-Meteo w zakładce Network

<details>
<summary>Pokaż obraz</summary>

<img src="img/network.png" alt="Odpowiedź Open-Meteo w zakładce Network" width="1200">

</details>

### Zdjęcia zapisane w pamięci aplikacji

<details>
<summary>Pokaż obraz</summary>

<img src="img/storage.png" alt="Zapisane zdjęcia w pamięci aplikacji" width="1200">

</details>

### Galeria po odświeżeniu strony

<details>
<summary>Pokaż obraz</summary>

<img src="img/galeria_po_odswiezeniu.png" alt="Galeria po odświeżeniu strony" width="1200">

</details>

## Trudności / refleksja

### Aplikacja na telefonie

Z braku czasu nie zdążyłem zbudować i uruchomić aplikacji na telefonie, więc całość sprawdziłem w przeglądarce w trybie urządzenia mobilnego.
