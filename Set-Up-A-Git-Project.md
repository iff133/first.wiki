**1. Create a New Project in Gitlab:**<p>
![image](uploads/0af761cd018d931db443a8065d2c0fa8/image.png)<p>

**2. Set Up the Project name, the visibility and select the READ.me option:**<p>
![image](uploads/c4434a038ea779654b1f64d6796249eb/image.png)<p> 

**3. Then you will be directed to this page:**<p>
![image](uploads/0ab04ab29a035a77b9e5372bc98241cc/image.png)<p>

**4. Go to the folder where you would like the git to be in:**<p>
### Make sure you open the folder in WSL(Windows Subsystem for Linux ):Ubuntu <p>
![image](uploads/08290178c5739d444e08eba2c0375eaf/image.png)<p>
Use the command: **`git clone git@gitlab.demarq.com:iff11/new3.git`** to clone that repo into that folder -> This will create a folder with the repo's name<p>
Got into that folder -> command: **`cd name_repo`** (e.g. **`cd new3`** or **`cd etl_pipeline`**)<p>
The master branch should now appear next to the projects path<p>
![image](uploads/bbf25f052d238696be23c85c24cf5596/image.png)<p>

**5. Then just add folders/files as normal:**<p>
![image](uploads/e686c4a78b56a05ad8f63f6a884c58b5/image.png)<p>

**6. Once you are ready to commit:** <p>
**a.** Check **git status** -> command: **`git status`** <p>
Untracked should show up like so: <p>
![image](uploads/5f8ffee6a5ffdb3a23973a09839b9f8b/image.png) <p>
**b.** Use **`git add .specific_file_name`** <p>
or **git add .** to add all files -> command: **`git add .`**<p>
![image](uploads/ecda05ef8690410299a189763a866285/image.png)<p>
**c.** Check **git status** -> command: **`git status`**<p>
The files that appeared in red in **a** should now be **green**<p>
![image](uploads/020df7af34094e1a0f87fe529cd9a597/image.png)<p>
The files are now ready to be commited**<p>
**d.** To commit do a **git commit** and a message must be added -> command: **`git commit -m"MESSAGE GOES HERE"`**<p>
![image](uploads/6a98d34036c72b5d7ea8558ea0c1b7ee/image.png)<p>
Output:<p>
![image](uploads/a11ff7c2985d141dbcaf5116ee246b18/image.png)<p>
**e.** To push to the branch of interest -> command: **`git push`**<p>
![image](uploads/422b885af7f2bbce905f0cd6a82fea67/image.png)<p>
Accept merges on gitlab and then do a git push -> command: **`git pull`**<p>
![image](uploads/eff4b3f3532cc0612318fd19e6501720/image.png)<p>

#### Useful Git Scripts<p>
**Create a new branch->** command: **`git checkout -b branch_name`** <p>
**Delete an old branch locally->** command: **`git branch -d branch_name`** <p>
**List all the branches->** command: **`git branch -a`** <p>
**Open the git manual->** command: **`man git`** <p>
**Open the help manual->** command: **`git helo`** <p>

#### Useful Links <p>
https://git-scm.com/book/en/v2/Getting-Started-Getting-Help <p>