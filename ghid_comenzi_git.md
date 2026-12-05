# Comenzi Git: init, add, commit și push

Acest ghid explică pe scurt cele patru comenzi Git de bază și cum se folosesc împreună.

## 1. `git init`

**Ce face:** inițializează un repository Git în directorul curent. Git creează un director ascuns numit `.git`, în care păstrează istoricul și informațiile despre proiect.

```bash
git init
```

Folosește comanda o singură dată, când începi să urmărești un proiect cu Git.

## 2. `git add`

**Ce face:** adaugă modificările în *staging area* (zona de pregătire). Asta înseamnă că selectezi ce modificări vor intra în următorul commit.

Adaugă un anumit fișier:

```bash
git add main.cpp
```

Adaugă toate modificările din directorul curent:

```bash
git add .
```

`git add` nu salvează încă modificările în istoricul proiectului; doar le pregătește pentru commit.

## 3. `git commit`

**Ce face:** creează un punct de salvare în istoricul repository-ului, folosind modificările pregătite cu `git add`.

```bash
git commit -m "Descrierea modificărilor"
```

Mesajul dintre ghilimele ar trebui să explice pe scurt ce ai schimbat, de exemplu:

```bash
git commit -m "Add linked list implementation"
```

Un commit este salvat local. Nu este trimis automat pe GitHub sau pe alt server.

## 4. `git push`

**Ce face:** trimite commit-urile locale către repository-ul remote (de exemplu, unul găzduit pe GitHub).

```bash
git push
```

Dacă nu ai configurat încă un remote sau publici pentru prima dată branch-ul, poți folosi:

```bash
git push -u origin main
```

`origin` este numele remote-ului, iar `main` este numele branch-ului. Opțiunea `-u` setează upstream-ul, astfel încât la următoarele publicări să fie suficient, de obicei, `git push`.

## Fluxul obișnuit de lucru

După ce ai inițializat repository-ul și ai configurat remote-ul, ciclul obișnuit este:

```bash
git add .
git commit -m "Descrierea modificărilor"
git push
```

Pe scurt:

1. **`add`** — alegi modificările care vor fi incluse.
2. **`commit`** — salvezi acele modificări în istoricul local.
3. **`push`** — trimiți commit-urile către repository-ul remote.

## Configurarea remote-ului (necesară pentru push)

Dacă ai creat repository-ul local cu `git init`, trebuie să îl conectezi la un repository remote înainte de primul `push`:

```bash
git remote add origin https://github.com/UTILIZATOR/REPOSITORY.git
```

Înlocuiește adresa de exemplu cu URL-ul repository-ului tău. Poți verifica remote-urile configurate cu:

```bash
git remote -v
```

Dacă branch-ul principal trebuie să se numească `main`, îl poți redenumi astfel:

```bash
git branch -M main
```

Apoi, la primul push:

```bash
git push -u origin main
```

## Exemplu complet: proiect nou

```bash
# Inițializează Git în directorul proiectului
git init

# Pregătește fișierele
git add .

# Creează primul commit
git commit -m "Initial commit"

# Conectează repository-ul local la cel de pe GitHub
git remote add origin https://github.com/UTILIZATOR/REPOSITORY.git

# Publică branch-ul main pentru prima dată
git branch -M main
git push -u origin main
```

**De reținut:** `init` creează repository-ul local, `add` pregătește modificările, `commit` le înregistrează în istoricul local, iar `push` trimite commit-urile către remote.
