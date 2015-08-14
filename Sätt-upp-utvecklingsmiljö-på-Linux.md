# Förutsättningar
* Python (i debian behövs både paketet python och python-dev för att django ska installeras med pip)
* pip
* För denna guide: Debian/Ubuntu eller annan *nix
* Godtyckligt gränssnitt för Git

Jag förespråkar att man kör hela applikationen i en virtuell Python-miljö. Finns massor med guider hur man gör: https://www.google.se/#q=python+virtualenv&qscrl=1

# Installera nödvändiga Python-paket
Efter att du har klonat hela alltet från git, gå in i första mappen som heter blasfisk (va fan Olle!?) och kör följande:

`pip install --upgrade -r requirements.txt`

# Synka databasen
I första mappen som heter litheblas kör du följande:

`./manage.py syncdb`

`./manage.py migrate`

# Starta utvecklingsservern
I första mappen som heter litheblas kör du följande:

`./manage.py runserver --settings=litheblas.dev.settings`

eller om du vill komma åt servern från andra datorer än localhost:

`./manage.py runserver --settings=litheblas.dev.settings 0.0.0.0:8000`