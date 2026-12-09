# 1. Metryki usługi `log`

```text
log_attempts_total{found="true"} 3.0
log_attempts_total{found="false"} 3.0
```

```text
Dla "true": 3
Dla "false": 9
```

Etykietą licznika jest tylko `found`, ponieważ przekazywanie `hash_prefix` naruszałoby prywatność użytkowników poprzez ujawnianie fragmentów hashy ich haseł w systemie monitoringu. W Prometheusie każda unikalna kombinacja etykiet tworzy osobny szereg czasowy, więc dodanie tysięcy różnych prefiksów obciążyłoby pamięć i spowolniło bazę danych. Po wykonaniu polecenia `docker compose up -d --build log` stary kontener zostaje usunięty i zastąpiony nowym, co zeruje licznik (ponieważ biblioteka `prometheus-client` przechowuje jego stan wyłącznie w ulotnej pamięci RAM procesu aplikacji).

# 2. Usługa `log` w pipline

https://github.com/T3cLin3/breach-checker/actions/runs/48331547378

```text
log-1  | log: {'time': '2026-12-09T15:05:49+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

Backend zwraca odpowiedź użytkownikowi niezależnie od tego, czy usługa `log` poprawnie odebrała i zapisała zdarzenie, więc sama odpowiedź HTTP z backendu nie gwarantuje sprawnego działania audytu. Sprawdzenie logów usługi `log` weryfikuje integrację między kontenerami w sieci Docker oraz potwierdza, że nowo zbudowany obraz z rejestru faktycznie działa i przetwarza żądania.

# 3. Cache - szybko, ale nieaktualnie

Wyniki poleceń `curl`, `TTL` i `DEL`

Pierwsze sprawdzenie (`curl` przed dodaniem do bazy):
```json
{
  "found": false
}
```

Drugie sprawdzenie (`curl` po `INSERT` do bazy, przed usunięciem z cache):
```json
{
  "found": false
}
```

Sprawdzenie czasu życia (`TTL`) i usunięcie klucza (`DEL`) w Redisie:
```text
TTL: (integer) 263
DEL: (integer) 1
```

Trzecie sprawdzenie (`curl` po usunięciu klucza z Redisa):
```json
{
  "found": true
}
```

Czwarte sprawdzenie (`curl` po zatrzymaniu kontenera `redis`):
```json
{
  "found": true
}
```

Logi backendu
```text
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny
```

Backend odpowiadał `false`, mimo że skrót trafił już do bazy, ponieważ pierwsze zapytanie zapisało wynik negatywny w Redisie, a kolejne trafiło w cache (`cache=hit`) i zwróciło nieaktualną wartość bez odpytywania PostgreSQL. Można to naprawić na dwa sposoby: unieważniając (usuwając lub aktualizując) klucz w Redisie przy dodawaniu nowych wpisów do bazy (cache invalidation) albo rezygnując z zapisywania w cache wyników negatywnych (lub ustawiając dla nich bardzo krótki `TTL`). Gdyby w funkcji `find_cached` zabrakło obsługi `except redis.RedisError`, zatrzymanie kontenera Redis spowodowałoby nieobsłużony wyjątek połączenia i zwrócenie przez backend błędu HTTP 500 zamiast awaryjnego pobrania danych bezpośrednio z bazy.
