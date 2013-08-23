### Benutzer anlegen
Um in MySQL einen neuen Benutzer anzulegen ist ein Statement mit folgender Syntax erforderlich:

`CREATE USER '<benutzername>'@'localhost' IDENTIFIED BY '<passwort>';`

### Datenbank anlegen
Eine neue Datenbank kann mit dem folgenden Befehl angelegt werden:

`CREATE DATABASE <datenbank>;`

### Rechte vergeben
Rechte auf eine Datenbank können wie folgt an einen Benutzer vergeben werden:

`GRANT ALL ON <datenbank>.* TO '<benutzername>'@'localhost';`

### SQL-File einspielen
Um ein Dumpfile einzuspielen kann folgender Befehl verwendet werden:

`mysql -u <benutzername> -p -h localhost <datenbank> < D:\pcattemplates.sql`
