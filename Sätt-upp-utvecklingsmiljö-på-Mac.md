1. Installera HomeBrew (XCode command line tools installeras automatiskt) och följ eventuella instruktioner.
2. Installera ett gäng paket med `brew install git python jpeg`
3. Installera stöd för virtuella Python-miljöer med `pip install virtualenv`
4. Skapa en virtuell miljö med `virtualenv ~/venv/litheblas`
5. Öppna den virtuella miljön med `. ~/venv/litheblas/bin/activate`
6. Klona git-repot (till godtycklig plats) med GitHub-klienten: https://mac.github.com/
7. Gå till nämnda godtyckliga plats och installera alla dependencies med `pip install -Ur requirements.txt`.

# Hämta data från gamla Blåsbasen med blasbassync och MySQL
Homebrew installerar (om du inte säger något annat) en MySQL-klient som (lång historia kort) är "för ny" för Blåsbasen. Så här gör du för att installera en version som fungerar:

1. ```cd `brew --prefix` ```
2. `git checkout 336c976 /usr/local/Library/Formula/mysql.rb`
3. `brew install mysql`
4. `brew switch mysql 5.5.29`
5. `pip install mysql-python` i din virtualenv