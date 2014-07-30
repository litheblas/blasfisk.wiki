1. Installera python 2.7 från www.python.org
2. Installera git från http://git-scm.com/download/win
3. Installera githubklienten från https://windows.github.com/
4. Installera mingw32 från http://sourceforge.net/projects/mingw/files/
* `mingw-developer-toolkit`
* `mingw32-base`
* `mingw32-gcc` (bin, dev och lic)
* `mingw32-gcc-g++` (bin och dev)
* `mingw32-zlib`
5. Installera postgresql från http://www.enterprisedb.com/products-services-training/pgdownload#windows
6. Installera mysql connector/c från http://dev.mysql.com/downloads/connector/c/
7. Lägg in följande i PATH `C:\MinGW\bin;C:\MinGW\msys\1.0\bin;C:\Program Files (x86)\PostgreSQL\9.3\bin;`
8. Installera libz, libjpeg som beskrivet här: http://www.gaia-gis.it/spatialite-2.4.0/mingw_how_to.html (men ta senaste versionen av libz)
9. Installera pycharm från http://www.jetbrains.com/pycharm/
10. Installera setuptools från http://pypi.python.org/pypi/setuptools
11. Hämta hem projektet med githubklienten
12. easy_install pip (ligger i python27\scripts)
13. pip install virtualenv
14. Gå till en mapp du vill ha virtualenv och kör virtualenv litheblas
15. Lägg till <br>
`[build]`<br>
`compiler=mingw32` <br>
i `%sökväg-till-virtuell-pythonmiljö%\Lib\distutils\distutils.cfg`
16. Öppna `C:\MinGW\include\basetsd.h` och lägg till #ifndef och #endif på INT8, INT16, UINT8, UINT16 t ex: <br>
`+#ifndef INT8` <br>
`typedef signed char INT8;` <br>
`+#endif` <br>
17. Gå in till virtualenv\scripts och kör activate
18. Gå in till det nedladdade projektet och kör pip install -Ur requirements.txt
19. Knäpp händerna,slut ögonen och be till gudarna
20. Be lite till
21. Öppna ögonen
22. easy_install mysql-python
23. Kopiera `%github-project-root%\litheblas\secret.py_` och till `secret.py`. Öppna och editera.
24. python.exe manage.dev.py syncdb
25. python.exe manage.dev.py migrate
26. python.exe manage.dev.py createsuperuser
27. python.exe manage.dev.py runserver

För synkad databas:

1. Ladda ned plink.exe (på samma ställe som putty)
2. Sätt upp en ssh-tunnel med plink.exe -L 3307:localhost:3306 user@servernamn (med din ssh-användare och mot skorpan)
3. python.exe manage.dev.py syncpersons