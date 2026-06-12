# Coding Challenge: Silent Pairing – Chaos Task Manager (REST-API)

Willkommen zu dieser Coding Challenge! Dies ist eine Übung in **Silent Pairing**, API-Design und dem Umgang mit dynamischer Business-Logik ohne Absprache.

## 📋 Die Regeln
1. **Keine Absprache:** Während der gesamten Challenge dürft ihr euch nicht über die API-Struktur, Datenmodelle oder Endpunkte unterhalten.
2. **Der 5-Minuten-Wechsel:** Alle 5 Minuten wechselt die Person an der Tastatur. Wenn der Timer klingelt, werden die Hände **sofort** von der Tastatur genommen (auch wenn der Code mitten in einer Zeile steht oder nicht kompiliert!).
3. **Kein Löschen:** Es darf kein bereits geschriebener Code gelöscht werden. Ihr müsst mit dem arbeiten, was eure Vorgänger hinterlassen haben. Anpassungen und Erweiterungen sind erlaubt, radikale "Resets" nicht.
4. **Kommentare:** Code-Kommentare sind erlaubt, um zu dokumentieren, was der Code *tut*. Es ist strengstens verboten, Kommentare als Arbeitsanweisungen zu nutzen (z.B. `// TODO: Schreib du den POST-Endpoint`).

---

## 🎯 Die Aufgabe
Entwickelt eine minimale REST-API für eine To-Do-Liste (In-Memory, keine echte Datenbank nötig). Um die Sache spannend zu machen, gelten besondere Logik-Regeln für die Tasks.

### Die API-Spezifikationen:
* **Tasks** haben mindestens: Eine ID, einen Titel, eine Priorität (z.B. `1 = Hoch`, `2 = Medium`, `3 = Niedrig`) und einen Status (`erledigt` / `offen`).
* **Die "Chaos"-Logik (Beispiel):** Wenn ein neuer Task mit Priorität `1 (Hoch)` via POST hinzugefügt wird, muss das System automatisch eine Konsequenz für bestehende Tasks auslösen (z.B. alle anderen offenen Tasks rutschen eine Prioritätsstufe nach unten, oder ein zufälliger alter Task wird gelöscht, oder die Titel anderer Tasks bekommen das Präfix "[ESKALIERT]"). *Die genaue Logik entwickelt ihr dynamisch während des Schreibens!*

### Euer Ziel nach 60 Minuten:
Die API läuft lokal und kann via Postman, `curl` oder Browser getestet werden:
* `POST /tasks`: Erstellt einen neuen Task (und löst die Chaos-Logik aus).
* `GET /tasks`: Listet alle aktuellen Tasks auf.
* `PUT` oder `POST /tasks/{id}/complete`: Markiert einen Task als erledigt.

Möge das kontrollierte Chaos beginnen! 🚀
