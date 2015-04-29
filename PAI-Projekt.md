## Specyfikacja wymagań projektu

### Cel, zakres, funkcjonalność projektowanej aplikacji

Zadaniem projektowanego systemu jest możliwość udostępniania własnych zdjęć, grafik, obrazków itp. Użytkownik po rejestracji będzie miał możliwość utworzenia własnej galerii, wysyłanie swoich prac, komentowanie i przeglądanie innych grafik,  dodawanie do ulubionych prac innych użytkowników, możliwość „obserwowania” wybranych osób (otrzymywanie powiadomień jeżeli dany użytkownik udostępnił plik w swojej galerii).

System jest przeznaczony dla kreatywnych użytkowników, którzy chcą podzielić się swoją twórczością w Internecie. Dyskusje pomiędzy innymi użytkownikami pozwolą na doskonalenie swoich zdolności graficznych oraz rozwinięcie z nimi współpracy.

### Sprecyfikacja grup użytkowników

L.p. | Nazwa | Opis | Profil grupy | Nadgrupa | Podgrupy | Przypadki użycia | UPRAWNIENIA:
-----|-------|-------|---------|--------|--------|-----------|--------------
1|Admin|Osoba posiadająca pełną kontrolę nad aplikacją|Pełna kontrola| | | | Logowanie, wstawianie, edycja, zmiana uprawnień, usuwanie użytkowników/prac/komentarzy
2|User|Osoba zarejestrowana w aplikacji|Nazwa, hasło, email| | Premium user| |Logowanie, wstawianie, edycja, usuwanie
3|Guest|Osoba niezarejestrowana, odwiedzająca aplikację|Odczyt danych| | | | Rejestracja

|       | Przeglądanie profili | Rejestracja | Oglądanie prac/wpisów | Dodawanie prac/wpisów/komentarz | Edycja prac/komentarzy/wpisów | Usuwanie obiektów (prac/komentarzy/opisów) | Panel administratora |
|-------|----------------------|-------------|-----------------------|---------------------------------|-------------------------------|--------------------------------------------|----------------------|
| Admin |           x          |             |           x           |                x                |               x               |                      x                     |           x          |
| User  |           x          |             |           x           |                x*               |               x*              |                     x*                     |                      |
| Guest |           x          |      x      |           x           |                                 |                               |                                            |                      |

### Specyfikacja przypadków użycia

![](https://github.com/karlosos/Azureus/raw/master/docs/Zadania%20PAI/Zad%203%20-%20Rysunek.png)

## Modele danych

### Model bazy danych

![](https://github.com/karlosos/Azureus/blob/master/docs/Baza%20danych/schemat.png?raw=true)

### Model hypertekstu

![](https://github.com/karlosos/Azureus/raw/master/docs/Zadania%20PAI/hypertekst.png)

### Model prezentacji (widoki)
