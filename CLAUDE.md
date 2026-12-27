# CLAUDE.md · repo menu-de-familia

⚠️ **Repositori públic.** Aquí no s'hi escriuen mai dades personals o de salut, rutes privades, claus ni informació interna. Tampoc als missatges de commit.

## 1. Idioma i manera de treballar
- Sempre en català. Respostes breus i esquemàtiques.
- Fer només el que es demana. Davant del dubte, preguntar abans d'actuar.
- Mai enviar missatges, fer pagaments ni esborrar dades sense un sí explícit.
- Mai teclejar ni demanar contrasenyes, claus o tokens.
- Si existeix `CLAUDE.local.md` (no es puja), llegir-lo: diu on són els contextos del projecte.

## 2. Què hi ha
- **App actual: `nova/index.html`** (un sol fitxer). Adreça: menu-de-familia.pages.dev/nova/. Imatges a `nova/img/`.
- `admin.html`: administració. `guia.html`: manual d'usuari.
- `index.html` i `adapter.js` de l'arrel: primera versió, generada amb `tools/build_app.py` des de fitxers que no són al repositori. No regenerar-la.
- `supabase/patch_NN_*.sql`: numeració correlativa. No s'apliquen sols: cal executar-los al SQL Editor.
- `supabase/functions/` (`avisos`, `dibuixa`, `informe`, `llegeix`): tampoc es despleguen soles.
- SQL i funcions en producció: només amb l'OK d'en Josep.

## 3. Disseny
- Canviar només el que es demana; la resta queda exactament igual.
- Propostes en imatges numerades, una al costat de l'altra. No s'implementen fins que hi ha l'OK.
- El mínim text possible: abans una imatge que un text.
- Icones: fetes amb Canva, mai dibuixades a mà ni dins de caixes ombrejades.
- Els desplegables no es tanquen mai sols: s'apilen i es tanquen d'un en un.

## 4. Provar
- `python3 -m http.server` i obrir `/nova/`, a mida de mòbil (390×844).
- L'app treballa amb la base de dades real: no desar-hi res de prova.

## 5. Publicar
Cada push a `main` es publica sol.

1. `sh nova/bump.sh` (versió nova; sempre que es toqui `nova/`).
2. `git pull --rebase origin main`. Si hi ha conflictes, aturar-se i avisar.
3. Revisar el diff: cap dada personal.
4. Commit i `git push origin HEAD:main`.
5. Comprovar que `/nova/version.json` dona la versió nova.
