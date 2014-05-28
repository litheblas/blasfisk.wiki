# Förberedelser
## Installera nödvändiga paket
`apt-get install git python-pip python-virtualenv nginx supervisor libpq-dev python-dev postgresql postgresql-contrib`

## Sätt upp den virtuella miljön
`sudo virtualenv /opt/litheblas.org/`

`sudo chown -R root:sudo /opt/litheblas.org/`

`sudo chmod -R g+w /opt/litheblas.org/`

## Aktivera miljön och sätt upp git
`source /opt/litheblas.org/bin/activate`

`mkdir /opt/litheblas.org/litheblas/`

`cd /opt/litheblas.org/litheblas/`

`git init`

# Uppdatera från GitHub
`source /opt/litheblas.org/bin/activate`

`cd /opt/litheblas.org/litheblas/`

`git pull git://github.com/Litheblas/litheblas master`



Lämna den virtuella miljön
`deactivate`