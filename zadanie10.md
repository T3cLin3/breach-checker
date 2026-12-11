# 1. Utwardzenie backendu i usługi `log`

Stan Podów backendu podczas pierwszej próby (`kubectl get pods -l app=backend`)

```text
NAME                       READY   STATUS             RESTARTS      AGE
backend-5dd5cf596-d5xck    1/1     Running            2 (3m ago)    3m15s
backend-fd448cb59-7kv46    0/1     CrashLoopBackOff   1 (2s ago)    6s
backend-fd448cb59-h5sjb    0/1     CrashLoopBackOff   1 (2s ago)    5s
```

Błąd z logów nowego Poda

```text
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Wyniki poleceń weryfikujących

```bash
$ kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)
$ kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1
$ kubectl exec deploy/backend -- touch /tmp/test
$ kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000
$ kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1
```

W manifeście Kubernetesa opcja `read_only: true` z `docker-compose.yml` odpowiada polu `securityContext.readOnlyRootFilesystem: true`, `cap_drop: ["ALL"]` odpowiada `securityContext.capabilities.drop: ["ALL"]`, `security_opt: no-new-privileges:true` odpowiada `securityContext.allowPrivilegeEscalation: false`, natomiast `tmpfs: [/tmp]` realizuje się poprzez podpięcie w `volumeMounts` wolumenu `emptyDir` z `medium: Memory` pod ścieżką `/tmp`. Strona działała mimo awarii nowych Podów, ponieważ Deployment przy zmianie wzoru Poda (strategia RollingUpdate) utrzymuje dotychczasowe sprawne Pody i nie usuwa wszystkich starych replik przed uruchomieniem nowych, dzięki czemu Service `backend` kierował ruch do działającej instancji. Wpis `CapEff: 0000000000000000` oznacza wyzerowaną maskę efektywnych uprawnień jądra Linux (Effective Capabilities), co potwierdza, że główny proces kontenera działa bez żadnych uprzywilejowanych zdolności systemowych.

# 2. Dane w `emptyDir` i cache

Wyniki poleceń (`curl`, `INSERT`, `DEL`, `count(*)`)

```bash
# 1. Sprawdzenie skrótu przed dodaniem do bazy
$ curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash": "bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":false}

# 2. Dodanie skrótu do bazy i usunięcie klucza z Redisa
$ kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

$ kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

# 3. Ponowne sprawdzenie skrótu (odczyt z bazy i zapis do cache)
$ curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash": "bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":true}

# 4. Sprawdzenie skrótu oraz liczby rekordów po usunięciu Poda bazy danych
$ curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash": "bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":true}

$ kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
 count 
-------
    89
(1 row)

# 5. Usunięcie klucza z Redisa i końcowe sprawdzenie skrótu
$ kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

$ curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash": "bc45408273d7e1914b741c3407b0b559764f7876"}'
{"found":false}
```

```text
[pod/backend-69db88c886-vhxbw/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-c42lp/backend] check: hash=bc454... cache=hit
```

Po usunięciu Poda bazy danych backend nadal odpowiadał "found": true, ponieważ wynik wcześniejszego zapytania znajdował się w pamięci podręcznej Redis (cache=hit), której Pod nie był restartowany, więc aplikacja nie odpytywała nowej bazy. Dane PostgreSQL były przechowywane w wolumenie typu emptyDir, którego cykl życia jest ściśle powiązany z Podem, dlatego usunięcie Poda db bezpowrotnie skasowało całą zawartość bazy wraz z ręcznie dodanym skrótem. Nowy Pod bazy utworzony przez Deployment wystartował z pustym katalogiem danych, co automatycznie uruchomiło skrypt inicjalizujący init.sql z obiektu ConfigMap i odtworzyło jedynie bazowe 89 rekordów. W przeciwieństwie do emptyDir, nazwany wolumen pgdata w Docker Compose jest przechowywany trwale poza cyklem życia kontenera, dzięki czemu po wykonaniu docker compose down i ponownym up (bez flagi -v) dodane dane pozostają w bazie.

# 3. Skalowanie i awaria usługi `log`

Wynik `nslookup backend` przy trzech replikach

```text
Server:         10.96.0.10
Address:        10.96.0.10:53

Name:   backend.default.svc.cluster.local
Address: 10.96.147.53
```

Linie logów z nazwami trzech różnych Podów backendu

```text
[pod/backend-69db88c886-c42lp/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-cddd9/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-vhxbw/backend] check: hash=bc454... cache=hit
```

Liczba Podów po ponownym `kubectl apply -f k8s/backend.yaml`

Docelowo pozostają **2 Pody** (`backend-69db88c886-c42lp` oraz `backend-69db88c886-vhxbw` w stanie `Running`), natomiast trzecia replika (`backend-69db88c886-cddd9`) przechodzi w stan `Terminating` i zostaje usunięta:

```text
NAME                       READY   STATUS        RESTARTS   AGE
backend-69db88c886-c42lp   1/1     Running       0          25m
backend-69db88c886-cddd9   1/1     Terminating   0          2m9s
backend-69db88c886-vhxbw   1/1     Running       0          25m
```

Wynik `curl` z czasem odpowiedzi przy zatrzymanej usłudze `log` (`--replicas 0`)

```text
{"found":false}
 czas: 0.031924s
```

Przy trzech replikach polecenie `nslookup backend` w Kubernetesie zwraca **jeden** stały wirtualny adres IP obiektu `Service` (`ClusterIP`: `10.96.147.53`), podczas gdy w Docker Compose przy `--scale backend=3` wewnętrzny DNS zwraca bezpośrednio **trzy** osobne adresy IP kontenerów. Frontendu nie trzeba było restartować, ponieważ Nginx kieruje ruch na stały adres IP usługi `backend`, a za równoważenie obciążenia (*load balancing*) i dynamiczne dopisywanie adresu IP nowej repliki do listy końcówek (`Endpoints`/`EndpointSlice`) odpowiada sam klaster. Ponowne wykonanie `kubectl apply -f k8s/backend.yaml` przywróciło 2 repliki, ponieważ w podejściu deklaratywnym źródłem prawdy o stanie pożądanym jest manifest YAML (w którym zapisano `replicas: 2`), a nie doraźne polecenie imperatywne `kubectl scale`. Zatrzymanie Podów usługi `log` poprzez zmniejszenie replik do zera spowolniło odpowiedź minimalnie (`0.031924s`), ponieważ sam obiekt `Service` o nazwie `log` nie został usunięty - nazwa `log` pozostała w DNS klastra, więc próba połączenia była natychmiast odrzucana błędem *Connection refused* zamiast długiego oczekiwania na *timeout* zapytania DNS jak po `docker compose stop log`.
