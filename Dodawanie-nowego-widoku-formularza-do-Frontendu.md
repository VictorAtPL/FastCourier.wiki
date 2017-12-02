0. Sprawdzamy czy mamy zainstalowanego NodeJS i Angular Cli (`npm install -g @angular/cli`)
1. Odpalamy WebStorm i wybieramy opcje importu projektu z GitHuba - link do projektu https://github.com/VictorAtPL/FastCourier/
2. Importujemy projekt logujac sie na GitHuba
3. Czekamy aż projekt się załaduje
4. Po załadowaniu projektu wciskamy ALT + F12. W konsoli wklepujemy `npm install`.
5. Zakładamy, że każdy pracuje na swojej gałęzi a potem ja (Piotr) scali wyniki. Po prawej stronie na dole w IDE jest napis:
> Git: master

Klikamy na ten napis i wciskamy _New branch_. W branch name zakładamy konwencje:
> Kto-nad_czym

np.
> VictorAtPL-formatka_dodawania_oferty

Po kliknięciu w ok zostaniemy przeniesieni do swojej gałęzi.

6. Póki co na potrzeby stworzenia formatek załóżmy, że jedna formatka - jeden komponent. Docelowo wiele formatek będzie w jednym komponencie (np. komponent OfertaComponent będzie miał w sobie szablony wyświetlania oferty, edytowania jej i dodawania). Załóżmy notację AkcjaNa_czymComponent, np. DodawanieOfertyComponent, EdytowanieOfertyComponent, LogowanieComponent, RejestracjaComponent, ZgloszenieUzytkownikaComponent, EdycjaProfiluUzytkownikaComponent etc.

7. Stwórz komponent, któremu będziesz tworzył formatkę poprzez wydanie polecenia `ng g component StronaGlowna`. Zauważ że bez słowa Component, czyli np. `ng g component DodawanieOferty`.

8. Przejdź do pliku app.module.ts. Nie możesz znaleźć pliku? Wciśnij dwa razy szybko shift i wpisz nazwę. Do tablicy o nazwie Routes dopisz przed ścieżką fallback-ową (path: **) taki kawałek kodu:
```javascript
  { 
    path: 'oferta/dodaj',
    component: StronaGlownaComponent,
    data: { title: 'Fast Courier' }
  },
```
Oczywiście zamień nazwę komponentu na swoją i w tytule dodaj
> \- Co robimy w komponencie

np.
> Fast Courier - Edytowanie profilu użytkownika

Nie zapomnij też o zmianie ścieżki, którą będziesz wykorzystywał w menu!

9. W pliku app.component.ts dopisz do tablicy navLinks link w menu:
```javascript
      ,
      {
        'label': 'Dodaj oferte',
        'path': '/oferta/dodaj'
      }
```
10. Wybierz z menu View -> Tool Windows -> npm. W oknie, które się pojawi kliknij start i wciśnij enter. Przejdź do adresu [localhost:4200](http://localhost:4200) i zweryfikuj czy po wciśnięciu w menu Twojego linku widzisz komunikat, że Twój komponent działa.
11. W katalogu src/app utworzył się wcześniej katalog z Twoim komponentem. Interesuje nas głównie plik .html, który otwieramy.
12. Zakładamy, że formularz osadzimy w komponencie [Mat Card](https://material.angular.io/components/card/overview). Jest on już dodany do aplikacji, więc nie trzeba go importować. Importowania nauczymy się za chwilę. Zanim osadzimy formularz, osadźmy informacje o stronie. Do pliku .html zamiast obecnej zawartości wklejmy:
```html
<mat-card>
  <mat-card-title>Formularz dodawania oferty</mat-card-title>
  <mat-card-content>Ten formularz pozwala na dodanie oferty do serwisu.</mat-card-content>
</mat-card>
```
Po przejściu na przeglądarkę i odświeżeniu strony, w zakładce _Dodaj ofertę_ powinna pokazać się wprowadzona wcześniej informacja.
13. Przejdźmy do dodawania formularza. Osadźmy go także w Mat Card. 
```
<mat-card>
  <form class="example-form">
    <!-- tutaj kod formularza -->
  </form>
</mat-card>
```
14. Przydało by się dodać jakiś komponent, np. input (wprowadzanie tekstu - pole tekstowe). Lista komponentów dla formularzy dostępna jest [https://material.angular.io/components/categories/forms](tutaj). Na przed chwilą podanej stronie przejdźmy do input a następnie do zakładki API. W pierwszym kodzie w pierwszym nagłówku jaki się pojawi wyświetla się informacja jaki moduł musimy zaimportować aby użyć tego komponentu. Jest to _MatInputModule_. Przejdźmy więc do pliku app.module.ts i do imports w @NgModule dodajmy _MatInputModule_. Podkreśli się on na czerwono, kliknijmy na niego i zaimportujmy (alt + spacja -> enter).