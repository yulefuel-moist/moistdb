# Welcome to the `moistdb` repo!

Here you will find tools for managing the SR points system. All data are stored in an SQLite database called `moistdb.sqlite`. Changes pushed to this repo will be reflected on [https://moistpoints.netlify.app](https://moistpoints.netlify.app) and [https://moistsrpoints.netlify.app](https://moistsrpoints.netlify.app) (the plain old site).

## Workflow

1. Call `git pull` to fetch an up-to-date version of the database and tools.
    1.a For Github Desktop: Click the `Fetch origin` button near the top of the window.
2. Open `MoistDBGui.exe` and follow the instructions to add new SR pages or item awrds (or both).
3. Call `GenerateHtml.exe` to create HTML pages with the updated points.
4. Call `git commit -m "<your commit message>"` followed by `git push`.
    4.a For Github Desktop: Write a summary (lower left) and press `Commit <X> files to main`. Then click `Push origin` near the top window.

## Tools

For maintainers, I recommend using only two tools:
1. `MoistDBGui.exe`. 
2. `GenerateHtml.exe`.

With `MoistDBGui.exe` you can:
- Add new points from https://www.softres.it.
- Enter awarded items.

The executable `GenerateHtml.exe` re-creates the HTML pages for the plain old site for the point system. (The new site fetches data directly from the database).

The `sqlite3.exe` CLI is provided here too to perform simple queries. See scripts in the `SqlScripts/` folder.

### Legacy tools

- `AddItemAwards.exe` CLI tool to enter awarded items.
- `AddSoftReserves.exe` CLI tool to enter data from a https://www.softres.it page.
- `AddDataFromCSVFile.exe` CLI tool to add data from the old SR system with hundreds of CSV-files. **Should not be used!**

## Database diagram

![](Resources/DatabaseRelations.png)