# MTG Tracker

Mobile-optimierte Ein-Datei-App (`index.html`) zum Erfassen und Auswerten von Magic-Matches zwischen zwei Personen. Die Daten liegen in einer Firebase Realtime Database, nicht lokal im Browser. Dadurch sehen beide Spieler auf jedem Gerät denselben Stand.

## 1. Firebase einrichten (kostenlos, ca. 5 Minuten)

1. Auf https://console.firebase.google.com ein neues Projekt anlegen (Google Analytics kann aus bleiben).
2. **Build → Realtime Database → Datenbank erstellen**, Standort z. B. `europe-west1`, Start im **Testmodus**.
3. Die angezeigte URL kopieren, z. B. `https://mein-projekt-default-rtdb.europe-west1.firebasedatabase.app`.
4. Im Tab **Regeln** Folgendes einfügen und veröffentlichen:

```json
{
  "rules": {
    "matches": {
      ".read": true,
      ".write": true,
      "$id": {
        ".validate": "newData.hasChildren(['ts','decks','winner','dice'])"
      }
    }
  }
}
```

Hinweis: Jeder, der die Datenbank-URL kennt, kann lesen und schreiben. Für ein privates Spaßprojekt ist das in Ordnung. Die URL steht aber im öffentlichen Quelltext der Seite. Wenn dich das stört, nutze ein privates Repo (GitHub Pages braucht dafür einen bezahlten Plan) oder ergänze Firebase Authentication.

## 2. App konfigurieren

In `index.html` ganz oben im Block `CONFIG`:

- `DB_URL`: die Firebase-URL von oben
- `PLAYERS`: die beiden Spielernamen
- `DECKS`: die 16 Decknamen

Die Spiele speichern Spieler- und Decknamen als Text. Wenn du später einen Namen änderst, taucht er in den alten Spielen weiterhin unter dem alten Namen auf.

## 3. Auf GitHub Pages hosten

1. Neues GitHub-Repo anlegen, `index.html` (und diese README) hochladen.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`** auswählen und speichern.
3. Nach ca. einer Minute ist die App unter `https://<dein-name>.github.io/<repo>/` erreichbar.
4. Tipp fürs Handy: Seite öffnen und im Browser-Menü **„Zum Home-Bildschirm hinzufügen“** wählen.

## Funktionen

- **Spiel:** Deck beider Spieler per Dropdown, Gewinner, Würfelwurf-Gewinner, Speichern. Die letzten Spiele lassen sich bei Fehleingaben löschen.
- **Spieler:** Siegquote, Würfelwurf-Quote, Siegquote nach gewonnenem bzw. verlorenem Würfelwurf, pro Deck Nutzung und Siegquote.
- **Decks:** Deck wählbar mit Einsätzen, Siegquote, Nutzung pro Spieler, Bilanz gegen jedes Gegner-Deck und Ranking aller Decks.
- **Duelle:** Head to Head für zwei gewählte Decks oder für ein Deck gegen alle, dazu farbige Matrix aller Decks (antippen für Details).
