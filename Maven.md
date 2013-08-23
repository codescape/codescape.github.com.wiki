### Java-Compiler-Level setzen

Um das Java-Compiler-Level zu setzen muss nicht zwingend das maven-compiler-plugin konfiguriert werden. Einfacher geht es über das Setzen der folgenden beiden Properties:

    <properties>
        <maven.compiler.source>1.6</maven.compiler.source>
        <maven.compiler.target>1.6</maven.compiler.target>
    </properties>

### Encoding setzen

Um das Encodibng sowohl für die Verarbeitung von Ressourcen als auch für die Ausgabe in den Reports zu setzen, müssen die beiden folgenden Properties gesetzt werden:

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    </properties>

### Name des erzeugten Artefaktes bestimmen

Das Standardverhalten von Maven sieht vor, dass bei der Erzeugung von Artefakten (beispielsweise einer JAR) die Namenskonvention `<Projektname>-<Projektversion>.jar` verwendet wird. Möchte man einen davon abweichenden Namen verwenden, so wird das Element <finalName/> im Zweig <build/> verwendet.

    <build>
        <finalName>${project.artifactId}</finalName>
    </build>

### Konfiguration über settings.xml

Für die Konfiguration von Maven muss eine Datei mit dem Namen settings.xml im Verzeichnis `~/.m2/settings.xml` angelegt werden.

    <settings xmlns="http://maven.apache.org/SETTINGS/1.1.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0 http://maven.apache.org/xsd/settings-1.1.0.xsd">
    
    	<!-- Lokales Repository für heruntergeladene Artefakte -->
    	<localRepository>D:\java\apache-maven-repository\</localRepository>
    
    	<!-- Konfiguration von Servern über ihre Repository-ID -->
    	<servers>
    		<server>
    			<id>my-repository-id</id>
    			<username>some-user</username>
    			<password>some-pass</password>
    		</server>
    	</servers>
    
    </settings>
