
### ZAD 1
### Metryki log_attempts_total z wget
log_attempts_total{found="true"} 2.0
log_attempts_total{found="false"} 4.0

Nie dajemy hash_prefix do metryk z dwóch powodów. Po pierwsze, byłby to wyciek danych – każdy z dostępem do Grafany widziałby kawałki sprawdzanych haseł. Po drugie, Prometheus tworzy osobny wykres dla każdej innej etykiety: found to tylko dwie opcje (tak/nie), a różnych prefiksów są tysiące, co by go szybko zapchało. Po komendzie docker compose up -d --build log licznik wraca do zera, bo działa tylko w pamięci RAM kontenera i po restarcie zaczyna liczyć od nowa.



### ZAD 2
### Usługa `log` w pipeline CI/CD

Zielone uruchomienie workflow z build-log:https://github.com/franzulek/breach-checker/actions/runs/50271442714

Wynik kroku „Usługa log zapisała próbę” z logu verify:

Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-18T10:00:41Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-18T10:00:41+00:00', 'hash_prefix': '7c4a8', 'found': True}


Test dymny sprawdza log usługi log, ponieważ backend odpowiada użytkownikowi nawet wtedy, gdy nie uda mu się wysłać informacji o próbie do usługi log. Samo poprawne działanie strony nie potwierdza więc, że komunikacja między tymi kontenerami działa — trzeba osobno sprawdzić, czy wpis faktycznie trafił do logu.

### ZAD 3
### Cache - szybko, ale nieaktualnie

* **Pierwsze sprawdzenie:**
 found
-----
False

* **Po `INSERT` do bazy :**
found
-----
False

* **Redis TTL:** (integer) 11
* **Redis DEL:** (integer) 0

* **Po DEL :** 
{
  "found": true
}
* **Po zatrzymaniu Redisa :** 
{
  "found": true
}

**Linie z logów backendu:**
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:18:01] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny

backend-1  | 127.0.0.1 - - [18/Dec/2026 10:13:01] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss

backend-1  | 127.0.0.1 - - [18/Dec/2026 10:11:23] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit


Backend odpowiadał false, ponieważ w Redisie została zapisana stara, nieaktualna informacja (tzw. nieaktualny cache), więc aplikacja odczytała wynik z pamięci podręcznej i nie zaglądała już do bazy PostgreSQL. Można to naprawić na dwa sposoby: usuwać lub aktualizować dany klucz w Redisie przy każdej zmianie w bazie (inwalidacja cache) albo ustawić krótszy czas wygaśnięcia wpisów (TTL), żeby stare dane szybciej znikały. Gdyby w funkcji find_cached nie było bloku except redis.RedisError, zatrzymany Redis wywołałby nieobsłużony wyjątek i endpoint zwróciłby użytkownikowi błąd serwera (HTTP 500) zamiast pobrać wynik bezpośrednio z bazy.
