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

7. W terminalu (ALT + F12) stwórz komponent, któremu będziesz tworzył formatkę poprzez wydanie polecenia `ng g component StronaGlowna`. Zauważ że bez docelowa nazwa komponentu bedzie StronaGlownaComponent, ale wpisujemy bez slowa Component czyli np. `ng g component DodawanieOferty`.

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
```html
<mat-card>
  <form class="example-form">
    <!-- tutaj kod formularza -->
  </form>
</mat-card>
```
14. Przydało by się dodać jakiś komponent, np. input (wprowadzanie tekstu - pole tekstowe). Lista komponentów dla formularzy dostępna jest [tutaj](https://material.angular.io/components/categories/forms). Na przed chwilą podanej stronie przejdźmy do input a następnie do zakładki API. W pierwszym kodzie w pierwszym nagłówku jaki się pojawi wyświetla się informacja jaki moduł musimy zaimportować aby użyć tego komponentu. Jest to _MatInputModule_. Przejdźmy więc do pliku app.module.ts i do elementu imports w obiekcie @NgModule dodajmy _MatInputModule_. Podkreśli się on na czerwono, kliknijmy na niego i zaimportujmy (lewy alt + enter a potem znowu enter).

15. Po zaimportowaniu komponentu możemy już go użyć w naszym pliku .html. Jak? Spójrzmy na zakładkę examples dokumentacji Angular Material. Przy danym przykładzie mamy ikonę podglądu kodu. Kod dzieli się na kod html, kod typescript i kod css. Nas interesuje w tym momencie głównie kod html. Warto przejrzeć wszystkie przykłady i jak najwięcej z nich wyciągnąć. Spojrzyć też na dane z modelu jakie mają być wprowadzane. Ciekawym przykładem jest _Inputs in a form_. Bazując na modelu dziedziny, prototypach i własnej analizie będziemy tworzyć formularz. Ja powstawiam najpierw pola typu Input.
```html
    <mat-form-field class="example-full-width">
      <input matInput placeholder="Tytuł">
    </mat-form-field>
    <table class="example-full-width" cellspacing="0"><tr>
      <td><mat-form-field class="example-full-width">
        <input matInput placeholder="Cena minimalna" type="number">
      </mat-form-field></td>
      <td><mat-form-field class="example-full-width">
        <input matInput placeholder="Cena maksymalna" type="number">
      </mat-form-field></td>
    </tr></table>
```
16. Zapewne po dodaniu tych pól i odświeżeniu strony zauważysz, że coś nie działa jak powinno. Świetnym narzędziem do debugowania jest konsola programisty (ctrl + shift + i w Chrome). Pojawił się tam komunikat, że trzeba zaimportować moduł _BrowserAnimationsModule_. Śmiało! Już wiesz jak to robić, dodaj odpowiedni wpis do odpowiedniego pliku.

17. W przypadku oferty, na pierwszy rzut oka trzy pola tekstowe to wszystko. Zajmijmy się teraz polem promocji. Będzie to _Slide toggle_ ze strony dokumentacji przytoczonej wcześniej. Patrzymy na przykład i doklejamy taki fragment kodu:
```html
<mat-slide-toggle>Czy wyróżnić ofertę?</mat-slide-toggle>
```

18. Odśwież stronę. Widzisz białą stronę? Zapomniałeś zaimportować odpowiedniego modułu w aplikacji. Znajdź w dokumentacji o który moduł chodzi (zakładka API) i zrób to.

19. Formularz dodawania oferty nabiera kształtów, ale brakuje jeszcze list wyboru (do typów enumeratywnych oraz miejscowości nadania i docelowej). Zazwyczaj do samego wstawienia komponentów wystarczy nam przeglądanie przykładów. Jeżeli chcemy jakieś niestandardowe zachowanie to odwołujemy się do zakładki API. Do miast potrzebujemy listy wyboru pojedynczej opcji, o takiej:
```html
    <table class="example-full-width" cellspacing="0"><tr>
      <td><mat-form-field class="example-full-width">
      <mat-select placeholder="Miasto początkowe">
        <mat-option>Warszawa</mat-option>
        <mat-option>Kraków</mat-option>
        <mat-option>Pruszków</mat-option>
        <mat-option>Halinów</mat-option>
        <mat-option>Ostrów Mazowiecka</mat-option>
      </mat-select>
    </mat-form-field></td>
      <td><mat-form-field class="example-full-width">
      <mat-select placeholder="Miasto docelowe">
        <mat-option>Warszawa</mat-option>
        <mat-option>Kraków</mat-option>
        <mat-option>Pruszków</mat-option>
        <mat-option>Halinów</mat-option>
        <mat-option>Ostrów Mazowiecka</mat-option>
      </mat-select>
    </mat-form-field></td>
    </tr></table>
```
Korzystasz z nowego komponentu, co musisz zrobić? Yhym!

20. Teraz czas na listy wyboru wielokrotnego wyboru. Komponent ten sam, więc dobra wiadomość, że nie musisz go znowu importować. [Tutaj](https://material.angular.io/components/select/overview#multiple-selection) jest przykład z wyborem wielokrotnym. Nie potrzebujemy na razie generowania listy z obiektów javascript, więc po małej przeróbce kodu otrzymujemy:
```html
<mat-form-field>
  <mat-select placeholder="Toppings" [formControl]="toppings" multiple>
    <mat-option *ngFor="let topping of toppingList" [value]="topping">{{topping}}</mat-option>
  </mat-select>
</mat-form-field>
```

21a. Na koniec został do dodania komponent ustawiania czasu. W końcu oferta musi dotyczyć konkretnego dnia i godziny. [Datepicker](https://material.angular.io/components/datepicker/overview) pozwoli nam na dodanie kalendarza, niestety do godzin nie ma komponentu w tym pakiecie (są jedynie zewnętrzne), więc wyratujemy się wpisywaniem godziny do pola tekstowego. 
```html
<table class="example-full-width" cellspacing="0"><tr>
      <td><mat-form-field class="example-full-width">
      <input matInput [matDatepicker]="picker" placeholder="Data wyjazdu">
      <mat-datepicker-toggle matSuffix [for]="picker"></mat-datepicker-toggle>
      <mat-datepicker #picker></mat-datepicker>
      </mat-form-field></td>
      <td><mat-form-field class="example-full-width">
        <input matInput placeholder="Godzina wyjazdu" type="time">
      </mat-form-field></td>
    </tr></table>
```
Konsola pokazuje nam po odpaleniu strony, że musimy zaimportować moduł adaptera. Wybierzmy _MatNativeDateModule_ i zaimportujmy go.

21b. Zapomnielibyśmy o przycisku potwierdzającym chęć dodania oferty. Podaję link i liczę, że po tym mini-kursie już dasz radę dodać przycisk sam: [link](https://material.angular.io/components/button/examples)

22. Formularz gotowy. Jeżeli wszystko działa i uważasz, że analiza danych jest kompletna i inni też tak uważają, możesz zgłosić go do połączenia. Najpierw za-commit-uj swoje zmiany. Alt + 9. To jest magiczne okno zarządzania repozytorium. Wcisnij Ctrl + K. Pokażą się zmienione pliki i dodane przez Ciebie. Zazwyczaj zaznaczasz je wszystkie, ale warto przejrzeć czy na pewno zrobiłeś zmiany w tych plikach. Po zaznaczeniu pod spodem wpisz komentarz do Commita, np. _Dodanie podstrony dodawania oferty wraz z formatką._. Po prawej stronie w Author wpisz:
> NickZGitHub <email_z_github>

np.
> VictorAtPL \<p.podbielski@gmail.com\>

Z opcji pod spodem ma być zaznaczone tylko _Optimize imports_. Następnie najedź na Commit i kliknij Commit and push. W nowym oknie kliknij Push. Teraz Twoje zmiany widoczne są na GitHub. Należy zrobić Pull requesta, czyli zadanie dla mnie, w którym zweryfikuję kod, poprawność jego działania, a jak będzie źle to będziesz mógł wypchnąć kolejne zmiany na swojej gałęzi przez połączeniem Twojego kodu z głównym kodem aplikacji. Menu VCS -> Git -> Create Pull Request. W Title ważne aby było przekazane co jest głównym powodem Pull requesta, np. _Dodanie podstrony dodawania oferty wraz z formatką_. Kliknij OK. Pull request został utworzony. Wejdź na GitHub, odszukaj swój pull request i w Reviewers i Assigners dodaj mnie (VictorAtPL).

23. Pull request, który został utworzony podczas tego mini-kursu to: [ten](https://github.com/VictorAtPL/FastCourier/pull/1/files) Po przejściu do zakładki _Files changed_ widać, co zmieniłem względem stanu początkowego kursu (master). Dobry podgląd dla Was.