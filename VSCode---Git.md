# XML bearbeiten mit VSCode und Git

### VSCode installieren

VSCode: https://code.visualstudio.com/  

### Scholarly XML Extension installieren

In der linken Navbar finden Sie "Extensions". Suchen Sie nach "Scholarly XML" und installieren Sie es. Jetzt werden die XML-Dateien mti dem TEI-Schema validiert. Sie können auch neue Tags in einer Datei sehr einfach mit `Strg + E` einfügen.

### Git Installieren

https://git-scm.com/book/en/v2/Getting-Started-Installing-Git 

### GitHub Repository Clonen und bearbeiten

Zuerst erstellen Sie einen neuen Ordner, in dem Sie die Dateien speichern und bearbeiten werden. Dann in VSCode `File -> Open Folder` und öffnen Sie ihn.

In VSCode ist ein integriertes Terminal. Sie wird mit ``Strg + Shift + ` ``. Sie sollten ein Terminal unten sehen.

![](./images/terminal.png)

Gehen Sie zu GitHub und kopieren Sie die URL des Repositoriums. 

![](./images/klonen.png)

In der Terminal bei VSCode schreiben Sie:

`git clone ` + URL des Repositoriums, das gerade kopiert wurde.

Es kann sein, dass Sie Benutzername und Password von GitHub eingeben müssen.

Danach sollten Sie die lokale Kopie im neuen Ordner finden. Sie können einfach die Dateien mit VSCode bearbeiten. 

![](./images/files-vs.png)

### Mit Git arbeiten.

Immer bevor Sie anfangen öffnen Sie das Terminal und schreiben:

`git pull origin master` 

Damit werden die Änderungen in der Cloud heruntergeladen.

Vor dem ersten hochladen von Änderungen müssen einmalig noch die Nutzerdaten in Git hinterlegt werden: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup

Dazu im Terminal mutatis mutandis eingeben:
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com

Wenn Änderungen hochgeladen werden sollen:

`git add .`

`git commit -m "Hier können Sie sagen, was Sie geändert haben"`

`git push origin master`

Ihre Änderungen werden in die Cloud hochgeladen. Jedes Commit wird da gespeichert. So kann man die ganze Geschichte der Dateien sehen.

Alternativ kann man die Änderungen auch über den Bereich Source Control im Code Editor erst als Stage, dann als Commit übernehmen.

