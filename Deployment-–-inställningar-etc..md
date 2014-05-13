# Förberedelser
Installera nödvändiga paket:
`apt-get install python-pip python-virtualenv nginx supervisor`

Sätt upp den virtuella miljön
`sudo virtualenv --no-site-packages /opt/litheblas`
`sudo chown -R root:sudo /opt/litheblas`
`sudo chmod -R g+w /opt/litheblas`

Aktivera miljön
`source /opt/litheblas/bin/activate`

Installera django mm.
`pip install django-cms`

# Klona koden från GitHub


Lämna den virtuella miljön
`deactivate`