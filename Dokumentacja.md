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
* GET `/swagger`
* GET `/swagger/v1/swagger.json`	

## Users
* GET `/api/users/me` - Pobiera dane dla zalogowanego użytkownika  
Response: `{"UserId": "string", "UserName": "string", "Email": "string", "FirstName": "string", "LastName": "string", "IsAdmin": true, "IsLibrarian": true}`

* GET `/api/users/authenticate/refresh` - Odświeżenie tokenu  
Response: `{"token": "string", "refresh": "string", "expires": "string"}`

* GET `/api/users/profileView` - Pobiera dodatkowe dane o użytkowniku  
Response: `{"BooksCount": 0,"AvgRatings": 0}`

* POST `/api/users/authenticate` - Próba uwierzytelnienia użytkownika  
Request: `{ "Username": "string", "Password": "string"}`  
Response: `{ "token": "string", "refresh": "string", "expires": "string"}`  

* POST `​/api​/users​/authenticate​/recover` - Odzyskiwanie tokenu  
Request: `{ "Token": "string"}`  
Response: `{"token": "string", "refresh": "string", "expires": "string"}`

* POST `/api/users` - Rejestracja użytkownika  
Request: `{ "UserName": "string", "Email": "string", "Password": "string", "FirstName": "string", "LastName": "string"}`

## Books
* GET `/api/books?search=string&author=string&lib=number` - Pobiera książki spełniające podane parametry  
Response: `[{ "Title": "string", "AuthorFullName": "string"}]`  

* GET `/api/books/{authorFullName}/{bookTitle}` - Pobiera podaną książkę  
Response: `{ "Title": "string", "Description": "string", "AuthorFullName": "string"}`

* GET `/api/books/{bookId}` - Pozwala wyszukać książkę po jej id  
Response: `{"BookId": "number", "Title": "string", "AuthorName": "string", "AuthorSurname": "string", "LibraryId": "number", "Description": "string"}`  

* GET `/api/avalibleBooks?search=string&autho=string` - Zwraca listę dostępnych (nie wypożyczonych) książek  
Response: `[{"BookId": 0, "Title": "string", "AuthorFullName": "string"}]`

* POST `/api/books` - Pozwala utworzyć książkę  
Request: `{"Title": "string", "Description": "string", "AuthorName": "string", "AuthorSurname": "string", "BookCopies": [{"BookId": 0, "Library": {"LibraryId": 0, "Name": "string", "LocationName": "string", "LocationStreet": "string"}}]}`  
Response `{"BookId": "number", "Title": "string", "AuthorName": "string", "AuthorSurname": "string", "LibraryId": "number", "Description": "string"}`  

* PUT `/api/books/{bookId}` - Pozwala edytować książkę  
Request: `{"Title": "string", "Description": "string", "AuthorName": "string", "AuthorSurname": "string", "BookCopies": [{"BookId": 0, "Library": {"LibraryId": 0, "Name": "string", "LocationName": "string", "LocationStreet": "string"}}]}`  
Response: `{"BookId": "number", "Title": "string", "AuthorName": "string", "AuthorSurname": "string", "LibraryId": "number", "Description": "string"}`  

* DELETE `/api/books/{bookId}` - Usuwa książkę  

## Libraries
* GET `/api/libraries` - Wyświetla listę bibliotek  
Response `"Id": "number", "Name": "string", "LocationName": "string", "LocationStreet": "string"`

* GET `/api/libraries/{libraryId}` - Pobiera dane biblioteki  
Response `{ "LibraryID": 0, "Name": "string", "LocationName": "string", "LocationStreet": "string"}`  

* POST `/api/libraries` - Tworzy bibliotekę  
Request: `{"LibraryId": 0, "Name": "string", "LocationId": 0}`  
Response: `{"LibraryId": "number", "Name": "string", "LocationId": "number"}`  

* PUT `/api/libraries/{libraryId}` - Edytowanie biblioteki  
Request: `{"LibraryId": 0, "Name": "string", "LocationId": 0}`  
Response: `{"LibraryId": "number", "Name": "string", "LocationId": "number"}`  

* DELETE: `/api/libraries/{libraryId}` - Usuwa bibliotekę  
Request: `{"libraryId": "number"}`

## Reviews
* GET `/api/reviews/{id}` - Pobiera recenzję  
Response: `{"Id": "number", "Rate": "number", "Desctiption": "string", "UserId": "string", "BookId": "number"}`

* GET `/api/books/{authorFullName}/{bookTitle}` - Pobiera recenzję dla książki  
Response: `{ "Title": "string", "Description": "string", "AuthorFullName": "string"}`

* GET `/api/reviews/{authorFullName}/{bookTitle}/check` - Sprawdza czy użytkownik może dodać recenzję do książki
Response: `true`

* POST `/api/reviews` - Tworzy recenzję  
Request: `{"Id": 0, "Rate": 0, "Description": "string"}`
Response `{"Id": "number", "Rate": "number", "Desctiption": "string", "UserId": "string", "BookId": "number"}`

## Borrows
* GET `/api/borrows/{id}` - Pobiera recenzję  
Response `"BorrowId": "number", "LibrarianUserId": "string", "ReturnLibrarianUserId": "string", "UserId": "string", "BookId": "number", "BorrowTime": "DateTime", "ReturnTime": "Datetime", "Status": "number"`  

* GET `/api/borrows?search=string` - Pobiera listę wypożyczeń  
Response: `{"BorrowId": 0, "Title": "string", "AuthorFullName": "string", "FirstName": "string", "LastName": "string"}`

* POST `/api/borrows` - Tworzy wypożyczenie  
Request: `{"BorrowId": 0, "LibrarianUserId": "string", "ReturnLibrarianUserId": "string", "UserId": "string", "BookId": 0, "BorrowTime": "2020-06-18T09:16:08.701Z", "ReturnTime": "2020-06-18T09:16:08.701Z", "Status": 0}`  

* PUT `/api/borrows/{borrowId}` - Zwracanie książki  

## Location  
* GET `/api/location/{locationId}/location` - Zwraca lokację o podanym id  
Request: `{"locationId": "number"}`  
Response: `{"name": "string", "zipCode": "string", "street": "string"}`  

* GET `/api/location/{locationId}` - Zwraca lokacje o podanym id  
Request: `{"locationId": "number"}`  
Response: `{"locationId": "number", "name": "string", "zipCode": "string", "street": "string"}`  

* PUT `/api/location/{locationId}` - Edycja lokacji  
Request: `{"LocationId": 0, "Name": "string", "ZipCode": "string", "Street": "string"}`  

* DELETE `/api/location/{locationId}` - Usuwa lokacje  

* POST `/api/location` - Tworzenie lokacji  
Request: `{"LocationId": 0, "Name": "string", "ZipCode": "string", "Street": "string"}`  

## Roles  
* GET `/api/roles` - Pobiera listę ról
Response: `[{"RoleId": 0, "Username": "string", "libraryName": "string", "UserRole": 0}]`

* GET `/api/roles/{roleId}` - zwraca role o podanym id 
Response: `{"RoleId": 0, "UserId": "string", "LibraryId": 0, "UserRole": 0}`  

* PUT `/api/roles/{roleId}` - edycja roli  
Request: `{"RoleId": 0, "UserId": "string", "LibraryId": 0, "UserRole": 0}`  

* DELETE `/api/roles/{roleId}` - usuwa role  

* POST `/api/roles` - tworzenie roli  
Request: `{"RoleId": 0, "UserId": "string", "LibraryId": 0, "UserRole": 0}`  
