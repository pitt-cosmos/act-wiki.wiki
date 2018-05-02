



###  Enter your Feynman account directory and type: 
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh 

### Let the installer run 
### Type: 
bash Miniconda2-latest-Linux-x86_64.sh 
### Type: 
ENTER 
### Go through License Agreement To accept License terms and type: 
yes 
### Specify your file location as:
 /mnt/act3/users/<your_username>/miniconda2

### Let the installer run and type: 
yes 

### Open a new terminal to start using miniconda
### In new terminal window type: 
conda install jupyter notebook 

### Install by typing:
Y 
### to proceed to install all needed packages 

### To open a jupyter notebook, type:
jupyter notebook 



### Next copy the following 3 files from Yilun’s profile at: cd /mnt/act3/users/yilun/anaconda2 

bin/moby2 
lib/python2.7/site-packages/moby2-0.1-py2.7.egg-info 
lib/python2.7/site-packages/moby2 3. 
#### (Make sure to copy to the same places in your own driectory 
### In your /.bashrc, comment:

#unset FLAGS 
#unset U 
#module load python 
#source /mnt/act3/users/mhasse/shared/moby2_env.bash 

### Add the following lines: 

export MOBY2_PREFIX=/mnt/act3/users/mhasse/shared/build 
export PATH=$MOBY2_PREFIX/bin:${PATH} 
export LD_LIBRARY_PATH=LD_LIBRARY_PATH:$MOBY2_PREFIX/lib 4. 

### Refresh the setting by source ~/.bashrc

### Use the conda command to install numpy, scipy, matplotlib
	
## Installing my MySQLdb is more difficult


pip install mysqlclient 

