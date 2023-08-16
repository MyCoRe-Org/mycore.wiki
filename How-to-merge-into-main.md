Hinweise zum Mergen vom LTS in den Main:

* git checkout 2022.06.x; git pull; git checkout main; git pull; git merge --log=1000 --no-commit 2022.06.x
* anschließend mycore bauen mit "CI=true mvn clean install"
* wenn alles OK ist: git commit
* Nachricht bearbeiten (ich sortiere die Tickets nach Nummer)
* dann noch ein "git push"
* das ganze funktioniert unter Linux