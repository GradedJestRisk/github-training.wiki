# Wiki

Implemented using [Gollum](https://github.com/gollum/gollum/wiki)

## Using folder

[Discussion](https://stackoverflow.com/questions/11088285/github-wiki-directories)

https://github.com/rhys-vdw/github-wiki-sidebar-generator

What you need is `_Sidebar.md` file using :
- as target, wiki URL + file name (without extension) ;
- file should not have the same name across repository, or only one of it will be displayed .

Sample file
```
Column-storage:
- [BigQuery](https://github.com/GradedJestRisk/db-training/wiki/BigQuery) 

Document:
- [Mongo](https://github.com/GradedJestRisk/db-training/wiki/MongoDB)
```

Each link cannot reference local file, or they will be displayed raw when opened.
```markdown
[README](folder/README.md)
```