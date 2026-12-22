# Masterblog

Lokales Python-/Flask-Lernprojekt für einen einfachen Blog. Beiträge können angelegt, angezeigt, bearbeitet und gelöscht werden. Die Daten werden in `blog_posts.json` gespeichert.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install Flask
python app.py
```

Lokal: http://127.0.0.1:5001. Keine produktive Anwendung: Authentifizierung, CSRF-Schutz, Mehrbenutzerbetrieb und sichere Deployment-Konfiguration fehlen.
