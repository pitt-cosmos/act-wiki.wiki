Welcome to the Pitt ACT Wiki!
===
## Steps for new students
### Apply for a Feynman account (if work on TOD analysis)
Request through Fernando. Default password for the Feynman account is `tmp123`. Login to your account by
```
ssh -XY YOUR_USER_ID@feynman.princeton.edu"
```
Remember to replace `YOUR_USER_ID` with your user id provided in the confirmation email. For easiler navigation in the future, add the following alias in your local pc's `.bashrc` (for linux) or `.bash_profile` (for mac) or equivalent file for your os. 
```
alias act="ssh -XY YOUR_USER_ID@feynman.princeton.edu"
```
Alias take effects after you restart your terminal or can be manually refreshed by
```
source ~/.bashrc
```
(Replace `.bashrc` with the corresponding file in your os if different). To login to Feynman, type  
```
act
``` 
After logging in, take the following actions:
1. Change password:
```
passwd
```
2. Create your user folder at
```
/mnt/act3/users/
```
3. Initialize `.moby2`. 
```
cp /mnt/act3/users/mhasse/shared/dot_moby2_feynman $HOME/.moby2
```
For more information please refer to the instructions [here](http://physics.princeton.edu/actdata/users/mhasse/moby2/installation.html#installation-on-feynman). For the username and password to access this page please ask Fernando. 

4. Add the following lines in your `~/.bashrc`
```
unset FLAGS 
unset U
module load python
source /mnt/act3/users/mhasse/shared/moby2_env.bash
```
Then refresh your settings by
```
source ~/.bashrc
```

Then you should be all set to go. To test if `moby2` is working, run 
```
python -c "import moby2" 
```
If you don't see any errors it means `moby2` is running properly and you are all set to go.  

### Apply for Morfeo & Hermes accounts (if work on cut pipelines)
Request through Fernando -> Loic / Rolando. After obtaining access rights, login to morfeo via the following
```
ssh -XY YOUR_USER_ID@morfeo.astro.puc.cl
```
Remember to change your password after login via `passwd`. Morfeo is a gateway to the computing cluster in Hermes, next login to Hermes **from Morfeo** (not your local pc) by
```
ssh -XY YOUR_USER_ID@hermes.rolonet
```
Remember to change your password after login to Hermes. For easier navigation in the future, consider creating the following alias. In the `.bashrc` (`.bash_profile` or equivalent) in your **local computer**, add
```
alias morfeo="ssh -XY YOUR_USER_ID@morfeo.astro.puc.cl"
```
In the `.bashrc` **in Morfeo**, add 
```
alias hermes="ssh -XY YOUR_USER_ID@hermes.rolonet"
```
With these alias, you will then be able to login to morfeo by typing `morfeo` in your terminal, and then login to hermes by `hermes` **from morfeo**.

### List of things that you should know or read about before starting your projects
1. git & github (register an account if you don't have any)
    - commit codes, push / pull from remote repositories
    - branch, clone
    - create repositories on github
    - know how to write docs in markdown language

2. python (2.7)
    - basic python language
    - basic oop (object oriented programming) in python
        - define class, methods
        - inheritance
    - know how to install packages with anaconda & pip
    - basic numpy (array) operations
    - basic plotting from matplotlib
    - know how to use jupyter notebook

3. basic bash commands
    - basic file operations, ssh, etc.
 
4. moby2 
    - know how to retrieve data using moby2
    - know how to manipulate cuts 
    - follow Fernando's tutorials:
      - [tutorial 1](http://www.pitt.edu/~yig20/moby2_tutorial_1.pdf)
      - [tutorial 2](http://www.pitt.edu/~yig20/moby2_tutorial_2.pdf)

5. command line text editor
    - pick a good command line editor and be familiar with it 
    - options are: vim or emacs or nano or others if you prefer. 
    - I recommend emacs for beginners.

