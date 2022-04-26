## 1.0 Meetings

#### 1.1 Jour Fixe

PL: <span dir="">Einladung wird spätestens 3 Tage vor dem Meeting gesendet.</span> Formal, mit Agenda. An: Kunde, Coach, Team.

Protokoll spätestens 3 Tage nach Meeting kurze Benachrichtigung per E-Mail an Kunde, Team, Coach,

#### 1.2 Protokoll

Es muss bei jedem stattfinden Meeting Protokoll geführt werden. Das Team wechselt sich intern mit der Protokollführung ab. Das [Template](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/meeting_minutes/Template_Minutes.docx) ist im Wiki Repository abgelegt. Das Protokoll muss folgende Punkte beinhalten:

* Zeit
* Anwesende 
* Protokollführer
* Grober Inhalt des Meetings
* Beschlüsse, Feststellungen & Action Items

Nach Fertigstellung des Protokolls muss dieses...
* Vom QB freigegeben werden
* Im Wiki Repository abgelegt und in der [Terminübersicht](https://inf-git.th-rosenheim.de/sep-wif-22/datavis/-/wikis/Termine.md) verlinkt werden

## 2.0 Repository

#### 2.1 README

Die [README.md](https://inf-git.fh-rosenheim.de/sep-wif-22/datavis/-/blob/prod/README.md) Datei ist der Einstiegspunkt für den Besucher unseres Repositories und muss deswegen die folgende Punkte abgedeckt haben

* Kurze Beschreibung der App
* Installationsanleitung
* Überblick der Verzeichnisstruktur
  
Die oben gennanten Punkte müssen im produktiven Branch stets zu dem aktuellen Stand der Applikation passsen.

#### 2.2 Branches

Im Repository wird nach dem [Git-Flow Branching Modell](https://www.bluesource.at/blog/detail/git-flow) gearbeitet. Eine genauere Erklärung ist im README zu finden. Alle neu angelegten branches für features, fixes, etc. müssen aus dem Development-Branch stammen. Deswegen die folgenden Schritte beachten:

`git checkout dev` <br>
`git branch feature/new-cool-stuff` <br>
`git checkout feature/new-cool-stuff`

#### 2.3 Commits

Um eine saubere Versionskontrolle zu gewährleisten ist eine saubere Commit-History ausschlaggebend. 

* Alle Commit Messages sollten einen ähnlichen Aufbau haben. Eine gute Vorgehensweise ist [hier](https://cbea.ms/git-commit/) zufinden. Im Wesentlichen muss die Commit Message in folgende Satzstruktur eingefügt werden können: <br> `If applied, this commit will >>commit msg<<.`
    >**Beispiel:** <br>
    Der Entwickler hat einen Schreibfehler im README verbessert. Der folgende Commit-Befehl ist zu verwenden: <br>
    `git commit -m "Fix Typo in README"`


* Commits decken im besten Fall nur einen einzelnen Teil der Änderung ab. Ein Entwickler muss somit im Laufe seiner Session mehr mals commiten. Beim Arbeiten mit dem Terminal kann der Dateipfad übergeben werden
  
   >**Beispiel** (weiterführend): <br>
    Der Entwickler hat bevor er den Schreibfehler im README gefunden und verbessert hat, auch noch andere Datein bearbeitet. Es ist nun wichtig nicht alle seine Änderungen auf ein Mal zu commiten. Der folgenden Commit-Befehl ist zu verwenden:<br>
   `git commit -m "Fix Typo in README" ./README.md`

## 3.0 Issues

## 4.0 Wiki

#### 4.1 Dokumenten Management

<<<<<<< HEAD
## 5.0 Teamwork
=======
<span dir="">Alle </span> Dokumente werden an entsprechender Stelle in der gitlab Wiki abgelegt.

Die Dokumente sind sichtbar zu verlinken, damit man schnell und einfach auf sie zugreifen kann

## 05 Teamwork

Falls ein Teammitglied bei einem Meeting oder Standup nicht teilnehmen konnte, wird er zeitnahe über Discord über den (neuen) Stand des Projektes informiert.
>>>>>>> 004877888ad84e5644b24a7fddf409c95cb16540
