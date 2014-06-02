# Installation
## Installera nödvändiga paket
`apt-get install git python-pip python-virtualenv nginx supervisor libpq-dev python-dev postgresql postgresql-contrib libjpeg-dev`

## Sätt upp den virtuella miljön
`sudo virtualenv /opt/litheblas.org/`

`sudo chown -R root:sudo /opt/litheblas.org/`

`sudo chmod -R g+w /opt/litheblas.org/`

## Aktivera miljön och sätt upp git
`source /opt/litheblas.org/bin/activate`

`mkdir /opt/litheblas.org/litheblas/`

`cd /opt/litheblas.org/litheblas/`

`git init`

Se nedan hur du hämtar koden från Github.

`sudo ln -s /opt/litheblas.org/litheblas/config/supervisor.conf /etc/supervisor/conf.d/gunicorn-litheblas.conf`

## Sätt upp exim4 (mailserver)
`sudo dpkg-reconfigure exim4-config`

Välj 'internet'-läge. I övrigt verkar standardinställningarna fungera.

## Sätt upp PostgreSQL
`sudo su – postgres`

`createdb litheblas`

`createuser –P`

Namn: `litheblas`

Lösenord: *för hemligt för github*

Frågor: `n`, `n`, `n`

`psql`

`GRANT ALL PRIVILEGES ON DATABASE litheblas TO litheblas;`

Tryck Ctrl+D.

`exit`

# Underhåll
## Uppdatera (eller installera) från GitHub
`source /opt/litheblas.org/bin/activate`

`cd /opt/litheblas.org/litheblas/`

`git pull git://github.com/Litheblas/litheblas master`

`pip install --upgrade -r requirements.txt`

`./manage.py collectstatic`

`sudo supervisorctl restart gunicorn-litheblas`