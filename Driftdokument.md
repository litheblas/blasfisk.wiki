Driftdokumentet är till för att samla allehanda kunskap som rör produktionsservern.

## Kommandon
### Omstart av applikationsservern
Användbart om menyändringar gjorda i django-CMS inte slår.<br>
`sudo supervisorctl restart gunicorn-blasfisk`

### Omstart av reverse proxy
`respektive sudo service nginx restart`