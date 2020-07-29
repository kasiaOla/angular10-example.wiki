# Instrukcja uruchomienia aplikacji

1. Instalacja MongoDB
2. W konsoli cmd przejść do katalogu: `Program Files\MongoDB\Server\3.6\bin` w tym katalogu uruchomić polecenie:

`mongod.exe --logpath D:\mongo\logs --logappend --bind_ip 127.0.0.1 --auth --port 27017 --dbpath D:\mongo\data\db`

3. Ponownie uruchomić konsole cmd i przejść do katalogu: `Program Files\MongoDB\Server\3.6\bin` w tym katalogu uruchomić polecenie:

`mongo --port 27017 -u admin -p password --authenticationDatabase admin`

4. W katalogu projektu uruchomić należy serwer i apkę, poleceniem:

`npm run build:ssr && npm run serve:ssr`