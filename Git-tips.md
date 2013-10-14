最基本的操作可以参考Github Help的[Bootcamp](https://help.github.com/categories/54/articles)系列（特别是[Fork A Repo](https://help.github.com/articles/fork-a-repo)）

Fork后的项目如何更新
-----
Fork出项目后需要做的第一件事情：

```bash
$ git remote add upstream [<origin project path>]
```

以后rebase的时候：
```bash
$ git rebase upstream [<branch>]
```

注意之前先checkout到要rebase的分支中。