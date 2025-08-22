# pre text
# Funktionelbeskrivelse
## Model
* personal/work → array af tasks, gemmes i Local Storage.
* Task = objekt med fx { id, text, done }.
## View (UI)
* Liste af tasks, hver med:
* Cirkel til venstre (status-indikator).
* Tekst for task.
* Knap Add Task nederst.
* Knap Tilbage nederst.
## Controller
* Når siden åbnes → hent tasks fra Local Storage (personal).
### Render tasks i en liste:
* Cirkel = tom hvis done = false.
* Cirkel = checkmark hvis done = true.
### Klik på cirkel:
* Skift status til done = true.
* Fjern task fra listen (eller vis den som færdig).
* Gem ændringen i Local Storage.
### Klik på Add Task:
* Åbn inputfelt.
* Bruger indtaster tekst.
* Gem ny task i personal.
* Opdater visning.
### Klik på Tilbage:
* Naviger til To-Do Lists Page.