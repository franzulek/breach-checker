## Zadanie 09

### Metryki `log_attempts_total` z `wget`
log_attempts_total{found="true"} 2.0
log_attempts_total{found="false"} 4.0

### Analiza
Nie dajemy `hash_prefix` do metryk z dwóch powodów. Po pierwsze, byłby to wyciek danych – każdy z dostępem do Grafany widziałby kawałki sprawdzanych haseł. Po drugie, Prometheus tworzy osobny wykres dla każdej innej etykiety: `found` to tylko dwie opcje (tak/nie), a różnych prefiksów są tysiące, co by go szybko zapchało. Po komendzie `docker compose up -d --build log` licznik wraca do zera, bo działa tylko w pamięci RAM kontenera i po restarcie zaczyna liczyć od nowa.




### Usługa `log` w pipeline CI/CD

* **Zielone uruchomienie workflow z `build-log`:** [wklej link do runa na GitHub Actions]
* **Wynik kroku „Usługa log zapisała próbę” z logu `verify`:**
```text
log-1  | log: {'time': '...', 'hash_prefix': '7c4a8', 'found': True}
