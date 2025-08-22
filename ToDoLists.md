https://github.com/victoria0848/ToDoApp2.wiki.git
# Funktionsbeskrivelse – To-Do Lists Page
## Start
*  Åbn siden To-Do Lists.
*  Initialisér variabler for lister (fx lists = []).
## Hent data fra Local Storage
*  Robotten sender en anmodning til Local Storage.
*  Robotten læser nøglen "todoLists".
### Hvis data findes:
*  Konverter data til JSON-objekt.
*  Gem i variablen lists.
###Hvis ingen data findes:
*  Opret en standardstruktur med Personal og Work.
*  Gem i Local Storage under "todoLists".
## Vis lister på skærmen
*  Robotten går gennem lists.
*  For hver liste:
*  Render en knap med listens navn (fx Personal, Work).
*  Tilføj en separat knap: Create New List.
## Brugerhandlinger – valg af liste
###Hvis brugeren trykker på Personal:
*  Robotten åbner personal listen.
*  Robotten henter alle tasks fra Local Storage under "personal".
*  Robotten viser tasks med mulighed for: tilføj, rediger, slet.
*  Hvis brugeren trykker på Work:
*  Robotten åbner work listen.
*  Robotten henter alle tasks fra Local Storage under "work".
*  Robotten viser tasks med mulighed for: tilføj, rediger, slet.
## Brugerhandling – Create New List
### Hvis brugeren trykker på Create New List:
*  Robotten navigerer til siden Create New List.
*  Robotten venter på input fra brugeren (fx listenavn).
### Når brugeren trykker “Gem”:
*  Robotten gemmer den nye liste i Local Storage under "todoLists".
*  Robotten skaber et nyt JSON-objekt for denne liste (fx tom task-liste).
*  Robotten vender tilbage til To-Do Lists page.
*  Robotten opdaterer oversigten og viser den nye liste sammen med Personal og Work.
## Gem ændringer
### Når brugeren tilføjer, redigerer eller sletter en task i en liste:
*  Robotten opdaterer den valgte liste i Local Storage.
*  Robotten gemmer ændringerne med det samme, så data ikke går tabt.
## Navigering tilbage
### Hvis tilbage-knappen trykkes:
*  Robotten lukker den nuværende side.
*  Robotten navigerer tilbage til den forrige side.
## Slut
* Siden står klar og viser altid den nyeste version af listerne fra Local Storage.