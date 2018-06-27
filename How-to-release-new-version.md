1. Merge your branch into master:

```bash
git checkout master && git pull --ff-only

git merge origin/<JIRA-ID> master
```

2. Prepare and release the build:

```bash
mvn release:prepare

mvn release:perform
```

3. Add notes to your release on the page: https://github.com/hhru/nuts-and-bolts/releases

