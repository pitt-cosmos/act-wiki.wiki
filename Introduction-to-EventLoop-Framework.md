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
This creates an event loop, and we need to specify where it should look for the data sets. We will use a utility class called `SampleHandler`. 
```python
from eventloop.base import EventLoop, SampleHandler

# Create an event loop
loop = EventLoop()

# Load coincident signals in folder outputs/coincident_signals/
sh = SampleHandler(input_dir="outputs/coincident_signals/")

# Add the sample handler to our pipeline
loop.add_handler(sh)
```
This gives our pipeline an access to the data store. From here, to add the `PixelFilter` routine that we wrote just now, simply write
```python
loop.add_routine(PixelFilter())
```
and `EventLoop` runs by index, meaning that you need to specify an index range for your input data that the event loop should run over. 
```python
start = 0
end = 10
loop.run(start, end)
```
This will run the first 10 datasets in the folder specified in the `SampleHandler`. The final codes look like
```python
from eventloop.base import EventLoop, SampleHandler

# Create an event loop
loop = EventLoop()

# Load coincident signals in folder outputs/coincident_signals/
sh = SampleHandler(input_dir="outputs/coincident_signals/")

# Add the sample handler to our pipeline
loop.add_handler(sh)

# Add PixelFilter Routine
loop.add_routine(PixelFilter())

# Run the pipeline
start = 0
end = 10
loop.run(start, end)
```

