Änderungen in Branch `featureX` (und `developer`), Mergen von `featureX` nach `developer`:

1. Laden vom Branch `developer` in Git und Squeak über `git checkout developer` und Monticello/filetree
2. Mergen/Laden vom Branch `featureX` nach `developer` über `git merge -s recursive -X theirs featureX`
3. Mergen des Codes in Squeak über Monticello/filetree
4. Speichern der Änderungen über `git add --all` und `git commit --amend`