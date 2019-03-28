# Uruchomienie systemu
Aby uruchomić presto na wszystkich vmkach należy wykonać poniższe polecenie. Najpierw wykonujemy je na serwerze: presto-coordinator

`/opt/presto/bin/launcher start`

Czekamy aż coordinator się uruchomi. W pliku: ** /var/presto/data/var/log/server.log** powinna być następująca informacja:

`INFO    main    com.facebook.presto.server.PrestoServer ======== SERVER STARTED ========`

W dalszej kolejności uruchamiamy workery.