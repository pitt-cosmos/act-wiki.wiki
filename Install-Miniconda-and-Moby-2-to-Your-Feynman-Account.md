# Installing miniconda on Feynman
Enter your Feynman account directory  and next type: 

```python
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh 
```
Let the installer run fully and then write: 
```python
bash Miniconda2-latest-Linux-x86_64.sh 
```
Type: ```
 ENTER```

Go through License Agreement and accept license terms 
Specify your file location as:
```python
 /mnt/act3/users/<your_username>/miniconda2
```
Let the installer run and type: ```
yes```

Open a new terminal to start using miniconda
## Installing Juypter Notebook
In new terminal window type: 
```python
conda install jupyter notebook 
```
and install the jupyter notebook package and all other needed packages.

Next, make sure that  you are able to open a jupyter notebook, by typing:
```python
jupyter notebook 
```
## Next, we will install moby2 to your individual Feynman account. 
Copy the following 3 files from Yilun’s profile at: 
```python
cd /mnt/act3/users/yilun/anaconda2 
```
```python

bin/moby2 
lib/python2.7/site-packages/moby2-0.1-py2.7.egg-info 
lib/python2.7/site-packages/moby2 3. 
```
#### (Make sure to copy to the same places in your own driectory )
In your /.bashrc, comment:
```python

#unset FLAGS 
#unset U 
#module load python 
#source /mnt/act3/users/mhasse/shared/moby2_env.bash 
```

### Add the following lines: 
```python

export MOBY2_PREFIX=/mnt/act3/users/mhasse/shared/build 
export PATH=$MOBY2_PREFIX/bin:${PATH} 
export LD_LIBRARY_PATH=LD_LIBRARY_PATH:$MOBY2_PREFIX/lib 4. 
```
Refresh the setting by source ~/.bashrc

Use the conda command to install numpy, scipy, matplotlib
	
Installing my MySQLdb is more difficult. Write:
```python
pip install mysqlclient 
```

Now that these are all installed, check that you are able to import moby2 by writing
```python
python -c "import moby2"
``` 
and making sure it runs.

# Using Feynman from Jupyter Notebook

In your Feynman terminal type, 
```python 
jupyter notebook --generate-config
```
To set a password for your account write:
```python 
jupyter notebook password
```
Create and verify the password you wish to use with your Jupyter Notebook.

## In your LOCAL terminal write:
```python 
ssh -N -f -L localhost:8888:localhost:8888 <your_username>@feynman.princeton.edu
```
## Going back to the Feynman terminal, use the command,
```python
jupyter notebook --no-browser
```
to open Jupyter without the browser opening automatically.

#### The Feynman library will now be able to be accessed from Jupyter Notebook through your web browser  at http://localhost:8888/.


