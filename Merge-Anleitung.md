Änderungen in Branch `featureX` (und `master`), Mergen von `featureX` nach `master`:

1. Laden vom Branch `master` in Git und Squeak über `git checkout master` und Monticello/filetree
2. Mergen/Laden vom Branch `featureX` nach `master` über `git merge -s recursive -X theirs featureX`
3. Mergen des Codes in Squeak über Monticello/filetree
4. Speichern der Änderungen über `git add --all` und `git commit --amend`