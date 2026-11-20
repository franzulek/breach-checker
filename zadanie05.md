zadanie 1

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose up -d --build
[+] up 6/6
 ✔ Image metody-wirtualizacji-laboratoria-pliki-5-frontend       Built                                                                 2.7s
 ✔ Image metody-wirtualizacji-laboratoria-pliki-5-backend        Built                                                                 2.6s
 ✔ Network metody-wirtualizacji-laboratoria-pliki-5_default      Created                                                               0.0s
 ✔ Container metody-wirtualizacji-laboratoria-pliki-5-db-1       Healthy                                                               6.3s
 ✔ Container metody-wirtualizacji-laboratoria-pliki-5-backend-1  Healthy                                                              11.9s
 ✔ Container metody-wirtualizacji-laboratoria-pliki-5-frontend-1 Started


 C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose ps
NAME                                                  IMAGE                                               COMMAND                  SERVICE    CREATED              STATUS                        PORTS
metody-wirtualizacji-laboratoria-pliki-5-backend-1    metody-wirtualizacji-laboratoria-pliki-5-backend    "python app.py"          backend    About a minute ago   Up About a minute (healthy)   5000/tcp
metody-wirtualizacji-laboratoria-pliki-5-db-1         postgres:16-alpine                                  "docker-entrypoint.s…"   db         About a minute ago   Up About a minute (healthy)   5432/tcp
metody-wirtualizacji-laboratoria-pliki-5-frontend-1   metody-wirtualizacji-laboratoria-pliki-5-frontend   "/docker-entrypoint.…"   frontend   About a minute ago   Up About a minute             0.0.0.0:8080->80/tcp, [::]

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
zadanie 2

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose exec db psql -U turek -d bazzzzar -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

Po docker compose down 

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose exec db psql -U turek -d bazzzzar -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
ERROR:  duplicate key value violates unique constraint "leaked_hashes_pkey"
DETAIL:  Key (hash)=(bc45408273d7e1914b741c3407b0b559764f7876) already exists.

Po docker compose down -v

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose exec db psql -U turek -d bazzzzar -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

Polecenie docker compose down zatrzymuje i usuwa jedynie kontenery oraz sieć, ale pozostawia nienaruszony wolumen Dockera , w którym PostgreSQL przechowuje swoje pliki, dzięki czemu dopisany rekord przetrwał restart. Dopiero flaga -v (docker compose down -v) usuwa powiązane z projektem wolumeny, całkowicie kasując stan bazy danych wraz z nowym wpisem. Po ponownym uruchomieniu (up -d) oficjalny obraz PostgreSQL wykrywa pusty katalog danych i automatycznie wykonuje skrypty inicjalizujące bazę, odtwarzając strukturę tabeli oraz 89 bazowych skrótów z próbki.


--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
zadanie 3

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose ps
NAME                                                  IMAGE                                               COMMAND                  SERVICE    CREATED         STATUS                   PORTS
metody-wirtualizacji-laboratoria-pliki-5-backend-1    metody-wirtualizacji-laboratoria-pliki-5-backend    "python app.py"          backend    2 minutes ago   Up 2 minutes (healthy)   5000/tcp
metody-wirtualizacji-laboratoria-pliki-5-backend-2    metody-wirtualizacji-laboratoria-pliki-5-backend    "python app.py"          backend    2 minutes ago   Up 2 minutes (healthy)   5000/tcp
metody-wirtualizacji-laboratoria-pliki-5-backend-3    metody-wirtualizacji-laboratoria-pliki-5-backend    "python app.py"          backend    2 minutes ago   Up 2 minutes (healthy)   5000/tcp
metody-wirtualizacji-laboratoria-pliki-5-db-1         postgres:16-alpine                                  "docker-entrypoint.s…"   db         2 minutes ago   Up 2 minutes (healthy)   5432/tcp
metody-wirtualizacji-laboratoria-pliki-5-frontend-1   metody-wirtualizacji-laboratoria-pliki-5-frontend   "/docker-entrypoint.…"   frontend   2 minutes ago   Up 17 seconds            0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose exec frontend nslookup backend
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:

Non-authoritative answer:
Name:   backend
Address: 172.19.0.4
Name:   backend
Address: 172.19.0.3
Name:   backend
Address: 172.19.0.5

PRZED RESTARCIE
C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose logs backend.
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:13:32] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:13:33] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:13:33] "POST /check HTTP/1.1" 200 -

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>

PO RESTARCIE
[+] restart 0/1t_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose restart frontend
 - Container metody-wirtualizacji-laboratoria-pliki-5-frontend-1 Restarting                                0.5s

C:\Users\Student_PL\Downloads\laby\metody-wirtualizacji-laboratoria-pliki-5>docker compose logs backend
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:13:31] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:13:32] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:13:33] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:15:50] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-3  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:13:32] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:13:33] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:13:33] "POST /check HTTP/1.1" 200 -
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:15:50] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:15:51] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454...
backend-1  | 172.19.0.6 - - [20/Nov/2026 10:15:52] "POST /check HTTP/1.1" 200 -


Nginx w kontenerze frontend tłumaczy nazwę domenową backend na adres IP tylko raz — podczas startu i wczytywania konfiguracji (gdy istniała wyłącznie jedna replika backend-1), a następnie cachuje ten adres w pamięci, przez co wszystkie zapytania powinny trafić do pierwszego kontenera. Dopiero restart kontenera frontend zmusza Nginxa do ponownego pobrania wszystkich trzech adresów IP i dlatego później ruch w sieci powinnien się równo rozkładać. Skalowanie byłoby niemożliwe przy pozostawieniu mapowania ports: "5000:5000", ponieważ na maszynie-hoście tylko jeden proces może nasłuchiwać na danym porcie (5000) — uruchomienie drugiej i trzeciej repliki zakończyłoby się błędem