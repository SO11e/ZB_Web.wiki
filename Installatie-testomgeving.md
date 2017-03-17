# Installatie

## 1. Repo clonen & config file maken
1. Clone de Git-repo naar je computer
2. Open command line en navigeer naar de zojuist door je Git client aangemaakte map.
3. Als je op Windows zit gebruik je het volgende commando: `copy .env.example .env && notepad .env`, voor MacOS gebruik je `cp .env.example .env && nano .env`.
4. Voer achter `APP_KEY=` een (random) string van exact 32 tekens in. Dit mogen kleine letters, hoofdletters en cijfers zijn.
5. Windows: druk op `Ctrl+S`, MacOS: druk op `Ctrl+C`, `y` en vervolgens `Enter` om op te slaan.
6. Sluit de command line.

## 2. Composer installeren
Laravel maakt gebruik van Composer als package manager.
1. Ga naar de [Composer download pagina](https://getcomposer.org/download/).
2. Windows: klik op Composer-Setup.exe en installeer deze. MacOS: [voer deze instructies uit](https://getcomposer.org/doc/00-intro.md#globally).
3. Open de command line en controleer of composer correct is geïnstalleerd door `composer` uit te voeren.
4. Navigeer met de command line naar de Git-repo. 
5. Voer `composer install` uit. Alle benodigde packages worden nu geïnstalleerd in de map.

## 3. De webapp runnen
Het is aangeraden om IntelliJ IDEA/PHPStorm te gebruiken en de PHP plugin te installeren. Hierna kun je een Run Configuration maken voor de webapp. Als je geen gebruik maakt van IntellIJ IDEA/PHPStorm kun je de volgende instructies gebruiken om de webapp uit te voeren.
1. Open command line en navigeer naar de Git-repo als je deze niet meer open hebt staan.
2. Voer het volgende commando uit: `php -S 127.0.0.1:80 -t ./public`. **Vervang je :80 door je eigen poort (als je dat wilt), MacOS gebruikers kunnen het beste poort 8080 gebruiken omdat poorten < 1024 root rechten vereisen.**
3. Als het goed is start PHP nu een simpele webserver op de door jouw gekozen poort.