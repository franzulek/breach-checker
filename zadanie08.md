# Zadanie 08

## 1. Frontend w pipeline

- Nieudane uruchomienie (build-frontend): https://github.com/franzulek/breach-checker/actions/runs/48767590869
- Następne, zielone uruchomienie: https://github.com/franzulek/breach-checker/actions/runs/48769177767

Błąd htmlhint:

```text
build-frontend	Budowanie obrazu produkcyjnego frontendu	2026-12-11T10:51:26.2658218Z #13 0.221 ^[[37m                   ^ ^[[31mTag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)^[[39m
```

Job `verify` pobiera z GHCR obrazy backendu i frontendu oznaczone SHA tego samego commita, a następnie uruchamia je bez lokalnego budowania. W poprzednim pipeline tylko backend był pobierany z rejestru, a frontend był budowany lokalnie, więc weryfikacja nie obejmowała obu publikowanych obrazów produkcyjnych.

## 2. Latest tylko po weryfikacji

- Nieudane verify i pominięte promote: https://github.com/franzulek/breach-checker/actions/runs/48769541121
- Następne, zielone uruchomienie: https://github.com/franzulek/breach-checker/actions/runs/48769982577

Po nieudanym uruchomieniu `latest` backendu nadal wskazywał na poprzedni poprawny obraz z commita `4f20e3db7a8c2c7fdf39c87bfe2dc0ed4604113f`, ponieważ `promote` został pominięty. Osoba wykonująca `docker pull` bez tagu pobiera domyślnie `latest`, więc nie otrzymała uszkodzonej wersji.

## 3. Publiczny pakiet — odczyt bez tokenu, zapis z tokenem

Po wykonaniu `docker logout ghcr.io` użyłem dodatkowo osobnej konfiguracji klienta Docker bez zapisanych danych logowania i bez credential helpera. Poniżej podaję rzeczywiste wyniki poleceń wykonanych w tej konfiguracji.

```text
$ docker pull ghcr.io/franzulek/breach-checker-backend:latest
latest: Pulling from franzulek/breach-checker-backend
Digest: sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c
Status: Image is up to date for ghcr.io/franzulek/breach-checker-backend:latest
ghcr.io/franzulek/breach-checker-backend:latest
```

```text
$ docker pull ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
161de65134a2b45989af1fad0f004bdb88af099b: Pulling from franzulek/breach-checker-backend
Digest: sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c
Status: Image is up to date for ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
```

```text
$ docker images --digests ghcr.io/franzulek/breach-checker-backend
REPOSITORY                                 TAG                                        DIGEST                                                                    IMAGE ID       CREATED          SIZE
ghcr.io/franzulek/breach-checker-backend   161de65134a2b45989af1fad0f004bdb88af099b   sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c   0dc01fa446e5   15 minutes ago   212MB
ghcr.io/franzulek/breach-checker-backend   latest                                     sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c   0dc01fa446e5   15 minutes ago   212MB
```

```text
$ docker push ghcr.io/franzulek/breach-checker-backend:latest
The push refers to repository [ghcr.io/franzulek/breach-checker-backend]
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
30cf67d7101c: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
286d8c291daa: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Waiting
30cf67d7101c: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
e3e428093f5e: Layer already exists
30cf67d7101c: Waiting
92f7c966033c: Waiting
da9ff5717b70: Waiting
30cf67d7101c: Waiting
92f7c966033c: Waiting
da9ff5717b70: Waiting
286d8c291daa: Waiting
83a14706aa6d: Waiting
30cf67d7101c: Waiting
92f7c966033c: Layer already exists
da9ff5717b70: Waiting
caffac827cf2: Waiting
e2f81450b674: Waiting
286d8c291daa: Layer already exists
83a14706aa6d: Layer already exists
0d0e49a63429: Waiting
da9ff5717b70: Waiting
caffac827cf2: Waiting
e2f81450b674: Waiting
0d0e49a63429: Layer already exists
30cf67d7101c: Waiting
e2f81450b674: Layer already exists
30cf67d7101c: Waiting
da9ff5717b70: Waiting
caffac827cf2: Layer already exists
30cf67d7101c: Layer already exists
da9ff5717b70: Layer already exists
latest: digest: sha256:0dc01fa446e5895794066b69121fe327b222e1a55de2a1b261707f0b0e93bd1c size: 2199
```

Oba tagi mają identyczny digest, co oznacza, że wskazują na ten sam obraz. Publiczna widoczność pakietu umożliwia pobranie bez logowania, ale zgodnie z dokumentacją GHCR nie nadaje uprawnień do zapisu. Push istniejącego tagu zakończył się sukcesem, mimo wylogowania i użycia osobnej konfiguracji bez zapisanych danych logowania; warstwy i digest były już obecne w rejestrze. Test nie wykazał odmowy zapisu, więc nie można na jego podstawie potwierdzić, że anonimowy zapis jest możliwy lub że został zablokowany. Token z zakresem `write:packages` służył do uwierzytelnienia i autoryzacji publikowania obrazów w GHCR.
