# Użyte technologie
Projekt jako podstawę backendową zawierał będzie .NET Core Api, które będzie stroną serwera dla części użytkownika tworzonej w VueJs wersji TypeScript. Jako baza danych została wybrana baza MS SQL.
# Cel biznesowy
Stworzenie systemu zarządzania biblioteką, ułatwienie użytkownikom dostępu do spisu książek, z możliwością wybrania najbliższego oddziału biblioteki. Dzięki systemowi powiadomień użytkownik uzyska informacje o możliwości wypożyczenia książki, gdy tylko będzie ona dostępna. 
# Role biznesowe
## Użytkownik
* Wyszukiwanie informacji o książkach
* Dodawanie książek do kolekcji (zmiana statusu na: przeczytany, w trakcie czytania, do przeczytania)
* Obserwowanie dostępności książki
* Dodawanie recenzji oraz oceny do książki
## Bibliotekarz
* Wypożyczenie książki użytkownikowi
* Zmiana statusu książki na oddany
* Wyszukiwanie informacji o książce (historia wypożyczenia)
* Modyfikowanie informacji o książce
* Wyszukiwanie informacji o użytkowniku
## Osoba zarządzająca biblioteką
* Posiada wszystkie uprawnienia bibliotekarza
* Dodawanie, usuwanie oraz modyfikacja danych bibliotekarzy
## Administrator
* Posiada wszystkie uprawnienia osoby zarządzającej biblioteką
* Dodawanie, usuwanie oraz modyfikacja danych bibliotekarzy oraz osób zarządzających biblioteką
* Dodawanie, usuwanie oraz modyfikacja oddziałów biblioteki
# Funkcjonalność
W projekcie planowane jest dodanie panelu administratora i panelu użytkownika. Każda biblioteka będzie posiadała wyszukiwarkę książek po ich nazwie bądź autorze. Stworzona zostanie lista książek wraz z opcją jej sortowania. Każdy użytkownik będzie posiadał historię wypożyczonych książek, będzie mógł dodać recenzję wypożyczonych przez siebie książek oraz ocenić je. Biblioteki będa podzielone na oddziały.
# ERD
![ERD image](https://github.com/WhiteRaidho/LibraryCMS/blob/develop/Docs/ERD.png)
# API (endpoint'y)
## Swagger
* `/swagger`
* `/swagger/v1/swagger.json`	
## Users
* `/api/users/me` - Pobiera dane dla zalogowanego użytkownika  
`{"userId":"id","userName":"userName","email":"email@email.com","firstName":"firstName","lastName":"lastName"}`
## Books
* `/api/books` - Pobiera wszystkie dostępne książki  
`[{"title": "Book Title", "authorFullName": "John Smith"}]`
* `/api/{library_id}/books` - Pobiera dostępne książki dla podanej biblioteki  
`[{"title": "Book Title", "authorFullName": "John Smith"}]`
* `/api/books/{author_name}` - Pobiera książki wybranego autora  
`TODO`
* `/api/books/{author_name}/{book_title}` - Pobiera podaną książkę  
`TODO`