https://github.com/victoria0848/ToDoApp2.wiki.git
# Funktionsbeskrivelse – Create New List Page

### todoLists → array af alle lister (gemmes i Local Storage).

### Ny liste → string (titel), tom task-array gemmes under listenavn i Local Storage.
### View (UI)
* Inputfelt: Listenavn (tekstfelt, én linje).
* Knap Gem.
* Knap Tilbage.
### Controller (Handlinger)
* Når siden åbnes → render inputfelt + knapper.
* Bruger indtaster listenavn i inputfelt.
* Trykker på Gem →
* Valider input (ikke tomt).
### Tilføj listenavn til todoLists i Local Storage.
Opret tom array i Local Storage under nøglen = listenavn.
Naviger tilbage til To Do Lists page.
### Trykker på Tilbage →
Naviger tilbage uden at gemme.