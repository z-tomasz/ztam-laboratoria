# Lab 08 - Flutter — pierwsza aplikacja: generator nazw

## Co zostało zrealizowane

Aplikacja we Flutterze. Generuje losowe pary angielskich słów, pozwala dodawać wybrane pary do ulubionych i wyświetla je na osobnym ekranie.

Cały kod jest w pliku `lib/main.dart`.

## Uruchomienie

Wymagania: Flutter SDK oraz Android Studio z emulatorem Androida.

Z głównego katalogu repozytorium `ztam-laboratoria` wykonaj:

```bash
cd lab_08
flutter pub get
flutter emulators --launch <id_emulatora>
flutter run
```

Listę dostępnych emulatorów i ich identyfikatory pokazuje `flutter emulators`.

## Zrzuty ekranu

### Lista par słów z zaznaczonymi ulubionymi

<details>
<summary>Pokaż obraz</summary>

<img src="img/lista-slow.png" alt="Lista par słów z zaznaczonymi ulubionymi" width="400">

</details>

### Ekran „Saved Suggestions”

<details>
<summary>Pokaż obraz</summary>

<img src="img/zapisane-slowa.png" alt="Ekran Saved Suggestions" width="400">

</details>
