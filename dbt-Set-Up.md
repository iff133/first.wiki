**1. Instal dbt:**
command: `pip install dbt` <p>

**2. Create a dbt project:**
command: `dbt init [project_name]` <p>
This does three things:<p>
* creates a ~/.dbt/profiles.yml file if one does not already exist <p>
* creates a new folder called [project_name] <p>
* generates directories and sample files necessary to get started with dbt <p>
(https://docs.getdbt.com/docs/init)<p>

**3. Change the profile.yml file:**<p>
*  Go to the file's location, which is in the **HOME DIRECTORY: ~** -> command: `cd ~` <p>
*  cd the ./dbt file -> command: `cd ./dbt` <p>
*  Edit the file in the command line -> command: `nano profiles.yml` <p>

*  Before:<p>
![image](uploads/cf391201be6d2f857a66bae042ea10aa/image.png)<p>

*  After:<p>
![image](uploads/fa041c2f9d16c76242a3c886a0d72cfe/image.png)<p>
https://docs.getdbt.com/docs/supported-databases/profile-postgres/

**3.1 To save the changes:**<p>
*  Ctrl + O (save changes)<p>
*   Enter (accept changes)<p>
*   Ctrl + X (to exit)<p>
(https://help.ubuntu.com/community/Nano)<p>

**4. Create Models:** <p>
*   Each model is equivalent to a job and uses SQL (select statements) <p>
![image](uploads/ed93f3eef1cd52154a6e6baf6abd2c9d/image.png) <p>
*  Create a .sql file for every job that you want to run <p>
*  The `{{ config(materialized='table') }}` can be used so that the output is a new table in the database <p>
*  The name for the table will be the same as the name of the .sql file <p>
![image](uploads/28a0995135c785f3130be28a6187c498/image.png) <p>
*  The `ref` function can be used to select data from other models <p>
![image](uploads/3cba80ec72064b78dad434e6a6a9f42c/image.png) <p>

**5. Run the models:**
commnad: `dbt run`

**6. Access project's documentation:** <p>
*  commnad: `dbt docs generate` <p>
*  commnad: `dbt docs serve` <p>
*  navigate to: http://localhost:8080 <p>

https://docs.getdbt.com/docs/documentation-website <p>


### Useful Links <p>
https://blog.getdbt.com/what--exactly--is-dbt-/ <p>
https://docs.getdbt.com/ <p>
https://gitlab.demarq.com/demarq/dbt_mi/tree/master <p>
https://apple.stackexchange.com/questions/52461/how-to-save-and-exit-nano-bash-profile-in-terminal <p>