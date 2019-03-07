1. Merge your branch into master:

```bash
git checkout master && git pull
git merge --no-ff origin/<JIRA-ID>
```

2. Prepare and release the build:

```bash
mvn release:prepare
mvn release:perform
```

3. Please write a brief description of your release on this page: [releases](https://github.com/hhru/nuts-and-bolts/releases)

