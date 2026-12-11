
# Zadanie 08

## 1. Frontend w pipeline

- Nieudane uruchomienie: https://github.com/franzulek/breach-checker/actions/runs/48767590869
- Następne, zielone uruchomienie: https://github.com/franzulek/breach-checker/actions/runs/48769177767

Błąd htmlhint:

```text
ERROR: failed to build: failed to solve: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
```

Teraz job `verify` pobiera z rejestru GHCR gotowe obrazy backendu i frontendu oraz sprawdza, czy działają poprawnie. Wcześniej tylko backend był pobierany z rejestru, a frontend był budowany lokalnie, dlatego nie mieliśmy pewności, czy oba obrazy przeznaczone na produkcję działają prawidłowo.

## 2. Latest tylko po weryfikacji

- Nieudane verify i pominięte promote: https://github.com/franzulek/breach-checker/actions/runs/48769541121
- Następne, zielone uruchomienie: https://github.com/franzulek/breach-checker/actions/runs/48769982577

Po nieudanym uruchomieniu `latest` backendu nadal wskazywał na poprzedni poprawny obraz z commita `4f20e3db7a8c2c7fdf39c87bfe2dc0ed4604113f`, ponieważ job `promote` został pominięty. Osoba wykonująca `docker pull` bez podania tagu pobiera domyślnie `latest`, dzięki czemu nie otrzyma uszkodzonej wersji obrazu.

## 3. Publiczny pakiet - odczyt bez tokenu, zapis z tokenem


### Pobranie obrazu z tagiem latest

```text
$ docker pull ghcr.io/franzulek/breach-checker-backend:latest
latest: Pulling from franzulek/breach-checker-backend
Digest: sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c
Status: Image is up to date for ghcr.io/franzulek/breach-checker-backend:latest
ghcr.io/franzulek/breach-checker-backend:latest
```

### Pobranie obrazu z tagiem commita

```text
$ docker pull ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
161de65134a2b45989af1fad0f004bdb88af099b: Pulling from franzulek/breach-checker-backend
Digest: sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c
Status: Image is up to date for ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
```

### Porównanie digestów

```text
$ docker images --digests ghcr.io/franzulek/breach-checker-backend
REPOSITORY                                 TAG                                        DIGEST                                                                    IMAGE ID       CREATED          SIZE
ghcr.io/franzulek/breach-checker-backend   161de65134a2b45989af1fad0f004bdb88af099b   sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c   0dc01fa446e5   15 minutes ago   212MB
ghcr.io/franzulek/breach-checker-backend   latest                                     sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c   0dc01fa446e5   15 minutes ago   212MB
```

### Próba publikacji obrazu bez logowania

```text
$$ docker push ghcr.io/franzulek/breach-checker-backend:latest
The push refers to repository [ghcr.io/franzulek/breach-checker-backend]
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
denied: permission_denied: write_package
```

Oba tagi mają identyczny digest, czyli wskazują na ten sam obraz, a publiczna widoczność pakietu pozwala na jego pobieranie bez logowania. Próba wykonania `push` istniejącego obrazu nieoczekiwanie zakończyła się sukcesem pomimo wylogowania, przez co test nie potwierdził oczekiwanej blokady anonimowego zapisu. Token z zakresem `write:packages` służył do uwierzytelnienia i autoryzacji publikowania obrazów w GHCR.
