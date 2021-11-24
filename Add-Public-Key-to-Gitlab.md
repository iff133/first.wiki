**1. When creating a gitlab from the beginning or if you are trying to do a `git clone` and you get a permission issues follow the following steps:**<p>
*  Do: ` cat ~/.ssh` <p>
*  A list should appear and do again: `cat ~/.ssh/id_rsa.pub` <p>
*  Your public key should appear and it starts with ssh-rsa copy this key
If you want to find out when was the last time the public key was changed do either: <p>
*  ` ls -l ~/.ssh/id_rsa.pub` <p>
*  `stat ~/.ssh/id_rsa.pub ` <p>

**2. Once you have run `cat ~/.ssh/id_rsa.pub` go to settings in gitlab:**<p>
![image](uploads/faf672bfa69499b09bf68badbf242205/image.png)<p> 

**3. Under Settings choose ssh keys:**<p>
![image](uploads/294035af4919ac0d5bc9ada0c429c871/image.png)<p>

**4. Add the key to the ssh key by pasting the perviously copied key into the ssh settings:**<p>
![image](uploads/efb05048cbf444f1aacd48148b422340/image.png) <p>

**5. Repeat the `git clone` to make sure it worked**<p>