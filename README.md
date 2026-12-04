# Workshop Title
This template allows you to quickly flesh out a workshop.

## Usage
There are several ways to proceed. Most importantly is to get all the files in a directory and put them under version control.

### Use the repository as template
GitHub offers the means to [create a repository from a template][github:template].

Once the repository is created you have to configure it.

### Manual
Here describe a manual process of getting a workshop template under control.

1. Create a directory
2. Enter the directory
3. Use `git init` to put the directory under version control.
4. Add this repository as a remote with `git remote add template git@github.com:fifth-postulate/workshop-template.git`
5. Fetch the remote code `git fetch template`
6. Git checkout the main branch `git checkout -b main template/main`
7. Configure the repository.
8. Rebase to have a tailered commit for your workshop `git rebase -i 76de`
9. Push your fresh workshop to a remote repository of your choice

## Configuration
Here you find an overview of all the places where a fresh copy of the repository needs to be configured.

* `workshop/guide/book.toml`: Set the workbook title.
* `workshop/guide/src/SUMMARY.md`: Set the summary title.
* `workshop/guide/src/title.md`: Describe the title page of the workbook.
* `workshop/guide/src/introduction/origin.md`: Describe why the workshop was created.
* `workshop/guide/src/appendix/sources.md`: Link to the correct repository and releases.

For an explaination for the each directory see `DIRECTORIES.md`.

## Development
We use Make to automate various tasks in this project. Run 

```plain
make
```

To kick things off.

[github:template]: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository
