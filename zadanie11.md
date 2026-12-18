# 1. Zasoby i `OOMKilled`

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> docker stats --no-stream --format "{{.Name}} {{.MemUsage}}"
k8s_db_db-9c8d7b548-pw4sw_default_2d83bf3b-0766-4757-a53a-5436b6f5903d_0 20.58MiB / 15.29GiB
k8s_backend_backend-6486f476f-h4wv8_default_d4f36d3e-e281-43bf-a5f9-b757373397cf_0 71.21MiB / 15.29GiB
k8s_backend_backend-6486f476f-pkzj4_default_d7e8721f-b779-4c4b-8351-70fbba3451e4_0 85.25MiB / 15.29GiB
k8s_log_log-67686c447d-p6snm_default_fa6bdd16-40ed-4cb3-984d-4a94a5d2316a_0 32.8MiB / 15.29GiB
k8s_redis_redis-64b9d7575c-5xsm7_default_0e3fcd70-3717-4c76-ad30-1c95d5a6c5d0_0 6.59MiB / 15.29GiB
k8s_frontend_frontend-58c86c6476-7fzjw_default_79f874a8-6218-4501-9bc0-0cdc498b7348_0 16.24MiB / 15.29GiB
```

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> kubectl get pods -l app=log -w
NAME                   READY   STATUS      RESTARTS     AGE
log-5bd9f9cbfd-k8n82   1/1     Running     1 (0s ago)   1s
log-6d6579bc5f-fttrj   0/1     Completed   0            114s
log-6d6579bc5f-fttrj   0/1     Completed   0            115s
log-6d6579bc5f-fttrj   0/1     Completed   0            115s
log-6d6579bc5f-fttrj   0/1     Completed   0            115s
log-5bd9f9cbfd-k8n82   0/1     OOMKilled   1 (1s ago)   2s
log-5bd9f9cbfd-k8n82   0/1     CrashLoopBackOff   1 (12s ago)   13s
log-5bd9f9cbfd-k8n82   1/1     Running            2 (12s ago)   13s
log-5bd9f9cbfd-k8n82   0/1     OOMKilled          2 (13s ago)   14s
```

```bash
Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Fri, 18 Dec 2026 14:25:25 +0100
      Finished:     Fri, 18 Dec 2026 14:25:25 +0100
```

`Requests` to gwarantowana liczba zasobów zarezerwowanych dla kontenera, a `limits` to górna granica zużycia zasobów, której kontener nie może przekroczyć.
Kod wyjścia `137` oznacza, że proces został zabity przez mechanizm OOM Killer, bo kontener przekroczył przydzielony limit pamięci.
Przekroczenie limitu dla procesora nie zabije a jedynie spowolni proces i sprawi, że musi czekać na kolejne cykle procesora.
Strona działała, ponieważ `backend` i `frontend` działają niezależnie od usługi `log`.

# 2. Sondy dla `log` i bazy

```bash
    Liveness:   tcp-socket :5432 delay=0s timeout=1s period=10s #success=1 #failure=3
    Readiness:  exec [sh -c pg_isready -h localhost -U "$POSTGRES_USER" -d "$POSTGRES_DB"] delay=0s timeout=1s period=5s #success=1 #failure=3
```

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> kubectl delete -f k8s/
NAME                       READY   STATUS              RESTARTS   AGE
backend-588998678b-6dmnk   0/1     ContainerCreating   0          0s
backend-588998678b-j2l5h   0/1     ContainerCreating   0          0s
db-858456b4f7-kzdvw        0/1     ContainerCreating   0          0s
frontend-87b8cd8f4-5cvnk   0/1     ContainerCreating   0          0s
log-59657bc8f7-hlgrp       0/1     ContainerCreating   0          0s
log-59657bc8f7-kr97f       0/1     Completed           0          115s
redis-68fd9446d-62bnv      0/1     Completed           0          18m
redis-68fd9446d-vkdpd      0/1     ContainerCreating   0          0s
backend-588998678b-6dmnk   0/1     ContainerCreating   0          1s
db-858456b4f7-kzdvw        0/1     ContainerCreating   0          1s
frontend-87b8cd8f4-5cvnk   0/1     ContainerCreating   0          1s
backend-588998678b-6dmnk   0/1     Running             0          1s
redis-68fd9446d-vkdpd      0/1     ContainerCreating   0          1s
frontend-87b8cd8f4-5cvnk   1/1     Running             0          1s
db-858456b4f7-kzdvw        0/1     Running             0          1s
redis-68fd9446d-vkdpd      1/1     Running             0          1s
backend-588998678b-j2l5h   0/1     ContainerCreating   0          1s
redis-68fd9446d-62bnv      0/1     Completed           0          18m
redis-68fd9446d-62bnv      0/1     Completed           0          18m
redis-68fd9446d-62bnv      0/1     Completed           0          18m
log-59657bc8f7-kr97f       0/1     Completed           0          116s
log-59657bc8f7-kr97f       0/1     Completed           0          116s
log-59657bc8f7-kr97f       0/1     Completed           0          116s
log-59657bc8f7-hlgrp       0/1     ContainerCreating   0          1s
backend-588998678b-j2l5h   0/1     Running             0          1s
log-59657bc8f7-hlgrp       0/1     Running             0          1s
backend-588998678b-6dmnk   0/1     Error               0          2s
log-59657bc8f7-hlgrp       1/1     Running             0          2s
backend-588998678b-6dmnk   0/1     Running             1 (0s ago)   2s
backend-588998678b-j2l5h   0/1     Error               0            3s
backend-588998678b-j2l5h   0/1     Running             1 (1s ago)   3s
log-59657bc8f7-hlgrp       1/1     Running             0            4s
backend-588998678b-6dmnk   0/1     Error               1 (2s ago)   4s
backend-588998678b-j2l5h   0/1     Error               1 (3s ago)   5s
db-858456b4f7-kzdvw        1/1     Running             0            6s
db-858456b4f7-kzdvw        1/1     Running             0            6s
backend-588998678b-6dmnk   0/1     CrashLoopBackOff    1 (7s ago)   10s
backend-588998678b-j2l5h   0/1     CrashLoopBackOff    1 (7s ago)   11s
backend-588998678b-j2l5h   0/1     Running             2 (11s ago)   15s
backend-588998678b-6dmnk   0/1     Running             2 (12s ago)   15s
backend-588998678b-6dmnk   1/1     Running             2 (13s ago)   16s
backend-588998678b-j2l5h   1/1     Running             2 (12s ago)   16s
```

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> kubectl exec -it deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
 count         
-------
    89
(1 row)
```

```text
Hash dla `Kot-w-Kapeluszu-2026` nie istnieje w bazie.
```

Ponieważ `backend` uruchomił się równolegle z bazą i próbował się z nią połączyć - nie zabezpieczyła przed tym sonda `readiness` - a to kończyło proces błędem i wymuszało restart.
Dane zniknęły, ponieważ komenda `kubectl delete -f k8s/` usunęła wszystkie obiekty zdefiniowane w tym katalogu, w tym `PVC`. Usunięcie PVC spowodowało zwolnienie i wyczyszczenie `PV` bo jego Reclaim Policy była ustawiona na `Delete`.
Aby zapobiegać takiej sytuacji można, np.:
- trzymać definicje poza folderem `k8s/`
- zmienić ustawienie polityki z `Delete` na `Retain`

# 3. ConfigMap a działające Pody

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> kubectl exec deploy/backend -- printenv LOG_URL
http://log:5001/log
```

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> kubectl exec deploy/backend -- printenv LOG_URL
http://log:5999/log  
```

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-' -w " czas: %{time_total}s\n"                                                                                                                                                       
{"found":true}
 czas: 1.016390s
```

```bash
PS C:\Users\Student\Bartosz-Hauff\breach-checker> kubectl logs deploy/backend
Found 2 pods, using pod/backend-5b4f6c4c9c-cnqgf
[2026-12-18 13:53:51 +0000] [1] [INFO] Starting gunicorn 26.2.0
[2026-12-18 13:53:51 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
[2026-12-18 13:53:51 +0000] [1] [INFO] Using worker: sync
[2026-12-18 13:53:51 +0000] [7] [INFO] Booting worker with pid: 7
[2026-12-18 13:53:51 +0000] [8] [INFO] Booting worker with pid: 8
W bazie jest 89 hashy
W bazie jest 89 hashy
check: hash=7c4a8... cache=miss
log: usługa niedostępna - odpowiadam bez zapisu próby
```

Po wykonaniu `kubectl apply` na zasobie ConfigMap działający pod nadal miał starą wartość `LOG_URL`, ponieważ zmienne środowiskowe w Kubernetesie są wstrzykiwane do kontenera tylko w momencie jego uruchamiania i nie aktualizują się automatycznie w trakcie działania. Polecenie `rollout restart` nie zmienia obrazu kontenera, co wymusza bezpieczne utworzenie nowych podów z aktualną konfiguracją. Odpowiedź na zapytanie `curl` trwała o około sekundę dłużej niż zwykle, ponieważ backend próbował połączyć się z błędnym portem 5999 i czekał aż do upłynięcia ustalonego czasu oczekiwania na połączenie z usługą logowania.
