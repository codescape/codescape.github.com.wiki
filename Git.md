### SVN zu Git Migration
Zuerst muss eine Textdatei mit den Autoren erstellt werden. Das Format sieht wie folgt aus:

    sgl = Stefan Glase <stefan.glase@googlemail.com>

Im Anschluss kann mit dem folgenden Befehl die Migration angestoßen werden. Diese scheitert, sobald ein Commit von einem Nutzer stammt, der nicht in der Textdatei authors.txt erfasst ist.

    git svn clone --no-metadata -A authors.txt -t tags -b branches -T trunk https://svn.example.com/svn/repo

### Setzen von Benutzername und E-Mail

Für die Identifikation des Benutzers bei Commits muss der Benutzername und die E-Mail-Adresse gesetzt werden. Hierfür werden die folgenden Befehle auf der Konsole ausgeführt.

    git config --global user.name 'Stefan Glase'
    git config --global user.email 'stefan.glase@googlemail.com'
