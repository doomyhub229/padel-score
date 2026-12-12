# Padel Score

![Version](https://img.shields.io/badge/version-1.0.0-blue)

Aplicație web pentru gestionarea meciurilor de padel.

## Pagini
- **Jucători** (pagina principală, se deschide prima): adaugi și ștergi jucătorii.
- **Meci live**: formezi echipele (2 jucători) și scrii scorul fiecărui meci, cu butoane + și −.
- **Leaderboard**: clasamentul jucătorilor după punctele totale, cu media pe meci și de câte ori a stat fiecare pe bancă.
- **Reguli**: regulile jocului și cum folosești aplicația.

## Regulile jocului
- Echipe de 2 jucători, câte 4 jucători pe meci; ai nevoie de cel puțin 4 jucători.
- Dacă numărul nu e multiplu de 4 (de exemplu 10), joacă cel mai mare multiplu de 4, iar ceilalți stau pe bancă la rând: stau cei care au stat cel mai puțin, la întâmplare între ei.
- Meciul se joacă până la 24 de puncte (de exemplu 14 la 10) și se termină automat.
- Punctele echipei se adaugă fiecărui jucător din echipă.
- În fiecare rundă, coechipierii sunt alții decât în rundele anterioare.

## Rulare
Deschide `index.html` în browser. Datele se salvează local, în browserul tău.

## Publicare pe GitHub Pages
1. Încarcă `index.html` și `README.md` într-un repository.
2. Settings, apoi Pages, apoi Source: Deploy from a branch, branch `main`, folder `/ (root)`.
3. După un minut, aplicația e online la `https://NUME.github.io/NUME-REPO/`.
