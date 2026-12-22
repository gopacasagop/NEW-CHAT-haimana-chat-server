# Haimana Radio Chat — Server (.exe)

Acest repository conține codul sursă al serverului **Haimana Radio Chat** (`main.go`) și workflow-ul **GitHub Actions** pentru compilarea automată în executabil Windows (`HaimanaRadioChat.exe`).

## Cum generezi `.exe` pe GitHub

1. Creează un repository nou pe GitHub (ex. `haimana-chat-server`).
2. Dezarhivează ZIP-ul pe PC și încarcă **conținutul** lui în repository (inclusiv folderul `.github/workflows/build-exe.yml`, `main.go` și `go.mod`).
   - *Atenție:* dacă încarci din browser (Add file → Upload files), asigură-te că tragi și folderul `.github`.
3. Intră în tab-ul **Actions** din GitHub.
4. Selectează workflow-ul **Build Haimana Radio Chat (.exe)** și așteaptă să termine (sau apasă **Run workflow**).
5. La final, descarcă arhiva **HaimanaRadioChat-Windows-x64** din secțiunea **Artifacts** — înăuntru ai `HaimanaRadioChat.exe`.

## Pornire pe PC / Server

- Pune `HaimanaRadioChat.exe` în folderul tău de server (lângă `config.txt` și `haimana_chat.db` existente, dacă faci update).
- Rulează-l. Serverul pornește implicit pe portul `3080` (`http://localhost:3080`).
