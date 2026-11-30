Wspólna baza jest ta sama; różni się tylko warstwa aplikacji (CI / build / Docker).

## Wspólne (Python i Node)

Załóż nazwy, np. `mojorg/app-priv` + `mojorg/app-pub`.

1. **Utwórz 2 repo** na GitHubie: prywatne + publiczne (pub może być puste).
2. **Skopiuj szablon do priv:**
   ```sh
   mkdir app-priv && cd app-priv
   rsync -a --exclude .git /home/ms/proj/github-ext/priv-pub-template/ ./
   git init -b main
   ```
3. **Podmień placeholdery:**
   ```sh
   rg -n 'YOUR_ORG|YOUR_PRIV|YOUR_PUB|YOUR_GITHUB_USERNAME' .
   # np. YOUR_ORG→mojorg, YOUR_PRIV→app-priv, YOUR_PUB→app-pub
   ```
4. **Secrets na priv** → Environment `public-publish`:
   - Variable: `PUBLIC_REPOSITORY=mojorg/app-pub`
   - Secret: `PUBLISH_TOKEN` (PAT z `contents:write` na pub) — albo App `PUBLISH_APP_*`
5. **Settings priv:** tylko squash merge, message = PR title.
6. **Remotes + gałęzie:**
   ```sh
   git remote add origin git@github.com:mojorg/app-priv.git
   git remote add public git@github.com:mojorg/app-pub.git
   git config merge.ours.driver true
   git add -A && git commit -m "chore: bootstrap from priv-pub-template"
   git push -u origin main
   git checkout -b dev && git push -u origin dev
   ```
7. **Codziennie:** feature → PR → `dev` → promote PR → squash → `main` → sync do pub.

**Zostaw zawsze:** `__version__.py`, `.github/scripts/`, workflowy A, `.gitattributes` — to napędza bump i sync.

---

## 1. Projekt Python

Szablon już jest pod Pythona — najmniej roboty.

1. Wrzuć kod zamiast `src/priv_pub_template/` (albo rozbuduj ten pakiet).
2. Ustaw `pyproject.toml` (name, deps, `[project.optional-dependencies] dev`).
3. Testy aplikacji w `tests/` — zostaw `test_bump_*` / `test_build_promote_*`.
4. `ci.yml` już robi: `pip install ".[dev]"` → ruff → coverage/unittest. Dostosuj tylko jeśli używasz pytest itp.
5. `Dockerfile` pod swoją aplikację.
6. Smoke:
   ```sh
   git checkout dev
   # mały commit feat: ...
   git push origin dev
   # Actions: Dev Pipeline → promote PR → tytuł feat:/fix: → squash na main
   ```

Wheel + GHCR zostają jak w szablonie (działa out-of-the-box).

---

## 2. Projekt Node

Proces git/release zostaje; zmieniasz CI/build.

1. Usuń placeholder Pythona (opcjonalnie): `src/priv_pub_template/`, zależnie od potrzeb `pyproject.toml` możesz **zostawić tylko pod skrypty bump** (to Python w Actions — OK).
2. Dodaj swój Node: `package.json`, `src/` / `app/`, lockfile.
3. **Wersja:** nadal plik `__version__.py` (Actions go bumpują). W `package.json` albo:
   - synchronizuj z `__version__.py` w skrypcie build, albo
   - trzymaj wersję aplikacji tylko w `__version__.py` i czytaj ją w runtime.
4. **`ci.yml`** — zamiast ruff/unittest np.:
   ```yaml
   - uses: actions/setup-node@v4
     with:
       node-version: "22"
       cache: npm
   - run: npm ci
   - run: npm test
   - run: npm run lint   # jeśli masz
   ```
   Krok sprawdzający `__version__.py` możesz zostawić (ten sam regex).
5. **`dev.yml` / `main-release.yml`:**
   - Zostaw: bump (`bump_main_version.py`), tagi, promote, rsync, sync-dev.
   - Zamień „Build wheel” na np. `npm pack` / `npm run build` + artifact.
   - Release attach: zamiast `dist/*.whl` → twój artifact (tarball, zip).
   - Docker: `Dockerfile` pod Node; kroki GHCR możesz zostawić.
6. Do `.syncignore` + rsync dodaj: `node_modules/`, `.next/` itd.
7. Na runnerze bump nadal potrzebuje Pythona 3 — krok `setup-python` w bump **zostaw** (nawet w projekcie Node).

---

## Minimalna różnica

| | Python | Node |
|--|--------|------|
| Kod | podmień `src/` + `pyproject.toml` | dodaj `package.json`, dostosuj CI |
| CI | prawie bez zmian | Node setup + `npm test` |
| Artefakt release | wheel | `npm pack` / build output |
| Bump / sync / promote | bez zmian | bez zmian (`__version__.py` + skrypty) |

Jak masz konkretne nazwy repo (org + priv/pub), mogę wypisać gotowe komendy `sed`/`rg` pod Twoje placeholdery albo od razu dostosować workflowy pod Node w kopii szablonu.

Gotowe lokalnie. Aplikacja FastAPI + pełny proces priv→pub.

### Co powstało
| Katalog | Rola |
|---------|------|
| `/home/ms/proj/github-ext/hello-priv` | prywatne (app + workflowy) |
| `/home/ms/proj/github-ext/hello-pub` | stub publiczny |

App: `GET /`, `/health`, `/version` · **65 testów OK**.

### Co Ty musisz zrobić (GitHub)

`gh` ma **nieważny token** — bez tego nie utworzę remote’ów.

```sh
gh auth login -h github.com
```

Potem (albo z [PRACTICE.md](hello-priv/PRACTICE.md)):

```sh
# 1) utwórz i wypchnij priv
gh repo create pythonms/hello-priv --private \
  --source=/home/ms/proj/github-ext/hello-priv --remote=origin --push

cd /home/ms/proj/github-ext/hello-priv
git checkout -b dev && git push -u origin dev

# 2) pub
gh repo create pythonms/hello-pub --public --description "Public mirror of hello-priv"
git remote add public git@github.com:pythonms/hello-pub.git
```

Na **hello-priv** → Environment `public-publish`:
- Variable `PUBLIC_REPOSITORY` = `pythonms/hello-pub`
- Secret `PUBLISH_TOKEN` (PAT z `contents:write` na pub)
- Settings: tylko squash merge, message = PR title
- Allow GitHub Actions to create and approve pull requests !

### Lokalny smoke teraz

```sh
cd /home/ms/proj/github-ext/hello-priv
source .venv/bin/activate
python -m hello_app   # http://localhost:8000/docs
```

Jak zrobisz `gh auth login`, mogę od razu utworzyć repo i wypchnąć gałęzie.

Na GitHubie:

1. Otwórz: [https://github.com/settings/tokens](https://github.com/settings/tokens)  
   (albo: avatar → **Settings** → **Developer settings** → **Personal access tokens**)

2. Wybierz typ:
   - **Fine-grained** (zalecane) → *Generate new token*
   - albo **Classic** → *Generate new token (classic)*

### Fine-grained (lepsze do `PUBLISH_TOKEN`)
- **Resource owner:** `pythonms`
- **Repository access:** tylko `hello-pub`
- **Permissions → Repository:**
  - **Contents:** Read and write  
  - **Metadata:** Read (domyślnie)
- Wygeneruj, skopiuj token raz

### Classic (prostsze, szersze)
- Scope: **`repo`** (pełny dostęp do prywatnych/publicznych repo w koncie)
- Działa, ale ma więcej uprawnień niż trzeba

Potem w **hello-priv** → Settings → Environments → `public-publish` → Secret:

`PUBLISH_TOKEN` = wklejony PAT

Do `gh auth login` możesz użyć tego samego tokena (classic z `repo` + ewentualnie `workflow`) albo osobnego.
