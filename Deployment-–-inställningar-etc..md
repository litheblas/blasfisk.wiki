# Installation
## Installera nödvändiga paket
`apt-get install git python-pip python-virtualenv nginx supervisor libpq-dev python-dev postgresql postgresql-contrib libjpeg-dev`

## Sätt upp den virtuella miljön
`sudo virtualenv /opt/venvs/blasfisk/`

## Aktivera miljön och sätt upp git
`source /opt/venvs/blasfisk/bin/activate`

`cd /opt`

`sudo git clone git@github.com:LiTHeBlas/blasfisk.git`

Se nedan hur du uppdaterar koden från Github.

`sudo ln -s /opt/litheblas.org/litheblas/config/supervisor.conf /etc/supervisor/conf.d/gunicorn-blasfisk.conf`


## Sätt upp exim4 (mailserver)
`sudo dpkg-reconfigure exim4-config`

Välj 'internet'-läge. I övrigt verkar standardinställningarna fungera.

## Sätt upp PostgreSQL
`sudo su – postgres`

`createdb blasfisk`

`createuser –P`

Namn: `blasfisk`

Lösenord: *för hemligt för github*

Frågor: `n`, `n`, `n`

`psql`

`GRANT ALL PRIVILEGES ON DATABASE blasfisk TO blasfisk;`

Tryck Ctrl+D för att komma ut ur SQL-skalet.

`exit`

# Underhåll
## Uppdatera (eller installera) från GitHub

`cd /opt/blasfisk`

`git pull`

`source /opt/venvs/blasfisk/bin/activate`

`pip install -Ur requirements.txt`

`./manage.py collectstatic`

`sudo supervisorctl restart gunicorn-blasfisk`