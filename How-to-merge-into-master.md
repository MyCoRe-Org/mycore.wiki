Hinweise zum Mergen vom LTS in den Master:

* git checkout 2018.06.0.x; git pull; git checkout master; git pull; git merge --log=1000 --no-commit 2018.06.0.x
* anschließend mycore bauen mit "CI=true mvn clean install"
* wenn alles OK ist: git commit
* Nachricht bearbeiten (ich sortiere die Tickets nach Nummer)
* dann noch ein "git push"
* das ganze funktioniert unter Linux