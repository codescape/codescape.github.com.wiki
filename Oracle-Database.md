### http-Port der Oracle Database 10g Express Edition

#### Auslesen des http-Ports
Der Port unter dem die Management-Konsole der Oracle XE Datenbank erreichbar ist, kann mit dem folgenden SQL-Select abgefragt werden. Die Management-Konsole ist dann unter `http://localhost:http-port/apex` erreichbar.

    select dbms_xdb.gethttpport as "HTTP-Port", dbms_xdb.getftpport as "FTP-Port" from dual;

#### Setzen des http-Ports
Wenn man auf dem Standard-Port 8080 beispielsweise eine Tomcat Instanz laufen lassen möchte, so muss der http-Port der Oracle XE Management-Konsole geändert werden. Hierfür kann gegen die XE-Datenbank der folgende Befehl ausgeführt werden.

    begin
        dbms_xdb.sethttpport('9090');
    end;
    /

### Platzhalter in SQL-Skripten

Platzhalter können in SQL-Skripten mit vorangestelltem `&` oder vorangestelltem `&&` referenziert werden. 
* `&`: Referenzierung einer Variable. Wenn die Variable nicht definiert ist, wird die Eingabe eines Wertes gefordert und der Wert nach Verwendung wieder "vergessen".
* `&&`: Referenzierung einer Variable. Wenn die Variable nicht definiert ist, wird die Eingabe eines Wertes gefordert und der Wert in der Variable auch nach Verwendung vorgehalten.

Am Beispiel kann dies wie folgt im Skript verwendet werden:

    DEFINE mira_user = "MIRA"
    GRANT SELECT ON view_domains TO &mira_user;
    GRANT SELECT ON view_requests TO &mira_user;

Ohne die Zeile `DEFINE...` würde zweimal nach einem Wert für die Variable `mira_user` gefragt. bei Verwendung von `&&` anstelle von `&` würde lediglich beim ersten Mal nach einem Wert gefragt.

Ein guter Artikel zu diesem Thema: [Spice up your SQL Scripts with Variables](http://www.orafaq.com/node/515)

### Benutzer anlegen

    CREATE USER %USERNAME% IDENTIFIED BY "%PASSWORD%"
      DEFAULT TABLESPACE USERS
      TEMPORARY TABLESPACE TEMP
      PROFILE DEFAULT
      ACCOUNT UNLOCK;
    GRANT CONNECT, RESOURCE TO %USERNAME%;

### Benutzer mit abgelaufenem Passwort aktivieren

Wenn ein Benutzer aufgrund eines abgelaufenen Passwortes deaktiviert wurde, so muss zuerst das Passwort geändert und dann der Benutzer wieder aktiviert werden.

    alter user BENUTZERNAME identified by PASSWORT;
    alter user BENUTZERNAME account unlock;

### Trigger für das Setzen einer ID auf Basis einer Sequence

Wenn die ID einer Tabelle mittels Sequence aus der Datenbank gefüllt werden soll, so greift man häufig auf einen Trigger zurück. Hierfür ist folgender Code am Beispiel einer "Customers"-Tabelle erforderlich.

    -- Tabelle anlegen
    create table customers (
      id number(19,0),
      name varchar2(255) not null,
      primary key (id)
    );
    
    -- Sequence anlegen
    create sequence customers_id_seq start with 1;

    -- Trigger anlegen
    create or replace trigger customers_id_trigger
    before insert on customers for each row
    begin
      select customers_id_seq.nextval into :new.id from dual;
    end;
    /