1. Merge your branch into master:

```bash
git checkout master && git pull --ff-only

git merge origin/<JIRA-ID>
```

2. Prepare and release the build:

```bash
mvn release:prepare

mvn release:perform
```

3. Please write a brief description of your release on this page: [releases](https://github.com/hhru/nuts-and-bolts/releases)

   * Put a note if your release breaks backward compatibility: 
     > :warning: This release breaks backward compatibility.

   * Specify instructions for migration if needed. Here is an example: [nuts-and-bolts-parent-4.0.0](https://github.com/hhru/nuts-and-bolts/releases/tag/nuts-and-bolts-parent-4.0.0)


