EventLoop framework is developed to facilitate the analysis of transient events in a large number of TODs. It acts as a pipeline of different algorithmic routines. Each EventLoop pipeline has a shared data store that can be read / write by any routine.  Here are some descriptions of the major components in the framework.  

## Routine
A routine is a reusable unit of an algorithm that does some work on a shared data. Consider an example of studying cosmic ray like events, one is interested in events that affect maximally 10 pixels and lasting up to 50 sampling points. In terms of routines, there are three routines:
- A routine that filter events by the number of pixels affected
- A routine that filter events by the duration
- A routine to save the filtered data for further analysis. 

For example, to implement the first filter, declare a class that inherits the `Routine` class. This will ensure that it has the necessary methods needed for `EventLoop` to work. 
```python
from eventloop.base import Routine
class PixelFilter(Routine):
    def __init__(self):
        Routine.__init__(self)
````
The above code declares a subclass of `Routine` called `PixelFilter`. Each routine has a standard set of methods that determine its behavior in a pipeline. There are three important methods in a routine,
```python
class PixelFilter(Routine):
    def __init__(self):
        Routine.__init__(self)

    def initialize(self):
        """ Scripts that you want to run before processing the first data file"""

    def execute(self):
        """ Scripts that you want to run for each data file """

    def finalize(self):
        """ Scripts that you want to run after processing all data files
```
Each of these methods bind to the pipeline in a specific time. Under `execute` function, add the following lines
```python
cosig = self.get_context().get_store().get("data")
```
The first `self.get_context()` is a method of a routine to gain an access to the pipeline (`EventLoop`). This is particularly important since the pipeline has a shared data store. `self.get_context().get_store()` retrieves this shared data store. Since it can be accessed by all routines. it is a way to pass processed data down the pipeline, like a factory. `get("data")` simply retrieve the data stored under a key named `data`, which by convention stores the coincident signals. This line, seemingly complicated, retrieves the concident signals associated with the particular TOD that's being looked at. 

***
**Update on May 2:** There is now a short-cut to retrieve the shared data store which is equivalent
```python
# Before
cosig = self.get_context().get_store().get("data")
# After
cosig = self.get_store()
```
Similarly, `get_id()` and `get_name()` also get short cut like
```python
# To get tod_id
# Before
self.get_context().get_id()

# After
self.get_id()
```
and
```python
# To get tod_name
# Before
self.get_context().get_name()

# After 
self.get_name()
```
***

Next we can do some filtering on the data, suppose we have a filter function written `filter_by_pixels()`,
```python
def execute(self):
    cosig = self.get_context().get_store().get("data")
    cosig_filtered = filter_by_pixels(cosig)  # apply some filter to the data
   
    # Update the data in the data store after modification
    self.get_context().get_store().set("data", cosig_filtered)
```
Now we successfully implemented a routine that takes the data from the shared data store, applies some filtering to it and saves it back to the shared data store. This modified data can be read and modified by other routines down the pipeline. This is the gist of the EventLoop framework. The final codes looks like
```python
class PixelFilter(Routine):
    def __init__(self):
        Routine.__init__(self)

    def execute(self):
        """ Scripts that you want to run for each data file """
        cosig = self.get_context().get_store().get("data")
        cosig_filtered = filter_by_pixels(cosig)  # apply some filter to the data
   
        # Update the data in the data store after modification
        self.get_context().get_store().set("data", cosig_filtered)
```
We will see how to add this to a pipeline in the next section.

## EventLoop
`EventLoop` is a pipeline of routines that loop over coinsident events. To start with
```python
from eventloop.base import EventLoop

# Create an event loop
loop = EventLoop()
```
This creates an event loop, and we need to specify the list of datasets that it should loop through. Use the built-in method `add_tod_list`,
```python
from eventloop.base import EventLoop, SampleHandler

# Create an event loop
loop = EventLoop()

# Add the list of underlying TODs to loop through
loop.add_tod_list("data/s16_pa3_list.txt")
```
What this is doing is to give you access to the list of TODs, but the data is not loaded yet. This is to provide flexibility to handle all kinds of analysis. For this case, we want to study a preprocessed dataset containing all coincident signals located at `outputs/coincident_signals/`. To do that we will use a built-in routine called `DataLoader`

```python
from eventloop.base import DataLoader

loop.add_routine(DataLoader(input_dir="outputs/coincident_signals/"))
```
This routine by default will load the data stored in the folder specified one by one and store the loaded data in the shared data store under a key called `data`. The routines after it should be able to access the loaded data under this key `data`. To add the `PixelFilter` routine that we wrote just now, simply write
```python
loop.add_routine(PixelFilter())
```
and `EventLoop` runs by index, meaning that you need to specify an index range for your input data that the event loop should run over. 
```python
start = 0
end = 10
loop.run(start, end)
```
This will run the first 10 datasets in the folder specified. The final codes look like
```python
from eventloop.base import EventLoop, DataLoader

# Create an event loop
loop = EventLoop()

# Add the list of underlying TODs to loop through
loop.add_tod_list("data/s16_pa3_list.txt")

# Load coincident signals in folder outputs/coincident_signals/
loop.add_routine(DataLoader(input_dir="outputs/coincident_signals/"))

# Add PixelFilter Routine
loop.add_routine(PixelFilter())

# Run the pipeline
start = 0
end = 10
loop.run(start, end)
```
This can be used for testing purpose, but in production, we often want to run the pipeline over say ~10,000 TODs. Next, I will show you how to run over a large number of datasets by submitting jobs to the computing grid.

## Slurm
Slurm is the underlying layer that distributes the job to multiple nodes. It has its own syntax and requirements, and one can always google around to learn how to use it. Here I will only show you how to use Slurm with the EventLoop framework. In our framework, there is a built-in support to Slurm. To make a script runnable by slurm, simply modify `start` and `end` to be parameters parsed in command line. Without slurm,
```python
# Without slurm
start = 0
end = 10
loop.run(start, end)
```
With slurm
```python
# With slurm
import sys

start = int(sys.argv[1])  # get 1st command-line argument
end = int(sys.args[2])    # get 2nd command-line argument
loop.run(start, end)
```
This is all that needs to be changed. To submit the script via slurm, use a utility script called `slurm_submit.py` at the project root directory. Here is a description of the options in the script,
```
usage: slurm_submit.py [-h] --script SCRIPT --name NAME --nworker NWORKER
                            --start START --end END

optional arguments:
  -h, --help         show this help message and exit
  --script SCRIPT    name of script
  --name NAME        name of the job on SLURM
  --nworker NWORKER  number of workers
  --start START      starting index
  --end END          ending index
```
For example to submit a script called `compile_cuts.py` to the grid to run over 10000 TODs, simply call
```
python slurm_submit.py --script="compile_cuts.py" --name="compile_cuts" --nworker=100 --start=0 --end=10000
```
This will split the job to 100 workers each working on 100 TODs, which is much more managable now. 