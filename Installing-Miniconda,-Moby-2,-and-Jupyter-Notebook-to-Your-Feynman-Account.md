# Installing miniconda on Feynman
Enter your Feynman account directory  and next type: 

```
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh 
```
Let the installer run fully and then write: 
```
bash Miniconda2-latest-Linux-x86_64.sh 
```
Hit: ```
 ENTER```

Go through License Agreement and accept license terms 
Specify your file location as:
```
 /mnt/act7/users/<your_username>/miniconda2
```
Let the installer run and type: `yes`

## Installing Juypter Notebook
In new terminal window log into your Feynman account directory and type: 
```
conda install jupyter notebook 
```
and install the jupyter notebook package and all other needed packages.

Next, make sure that  you are able to open a jupyter notebook, by typing:
```
jupyter notebook 
```
## Next, we will install moby2 to your individual Feynman account. 
Copy the following 3 files from Yilun’s anaconda at: 
```python
cd /mnt/act7/users/yilun/anaconda2 
```
```
bin/moby2 
lib/python2.7/site-packages/moby2-0.1-py2.7.egg-info 
lib/python2.7/site-packages/moby2
lib/python2.7/site-packages/pyfits
lib/python2.7/site-packages/pyfits-3.4-py2.7-linux-x86_64.egg-info
```

##### Use cp -r to copy the pyfits files 
#### (Make sure to copy all files to the same places in your own directory )
In your /.bashrc, comment:
```
#unset FLAGS 
#unset U 
#module load python 
#source /mnt/act3/users/mhasse/shared/moby2_env.bash 
```

### Add the following lines: 
```
export MOBY2_PREFIX=/mnt/act3/users/mhasse/shared/build 
export PATH=$MOBY2_PREFIX/bin:${PATH} 
export LD_LIBRARY_PATH=LD_LIBRARY_PATH:$MOBY2_PREFIX/lib
```
4. Refresh the setting by source ~/.bashrc

### Use the conda command to install numpy, scipy, matplotlib, ephem and mysql.

```
conda install numpy
conda install scipy
conda install matplotlib
conda install ephem
conda install mysql
```
	
### Note: MySQL is sometimes difficult to install and mysqlclient can work instead. To install MySQLdb use a pip command. Write:
```
pip install mysqlclient
```

Now that these are all installed, check that you are able to import moby2 by writing
```
python -c "import moby2"
``` 
and making sure it runs.

# Using Feynman from Jupyter Notebook

In your Feynman terminal type, 
``` 
jupyter notebook --generate-config
```
To set a password for your account write:
``` 
jupyter notebook password
```
Create and verify the password you wish to use with your Jupyter Notebook.
### Now you will be able to access Feynman in Jupyter Notebook
## In your LOCAL terminal write:
``` 
ssh -N -f -L localhost:8888:localhost:8888 <your_username>@feynman.princeton.edu
```
## Going back to the Feynman terminal, use the command,
```
jupyter notebook --no-browser
```
to open Jupyter without the browser opening automatically.

#### The Feynman library will now be able to be accessed from Jupyter Notebook through your web browser at http://localhost:8888/.


