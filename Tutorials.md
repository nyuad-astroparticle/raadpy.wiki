This is a short tutorial to use ``raadpy``. It is meant as a short guide to understand how the package is structured and what are the main modules one can work with.

# Load arrays of events from filenames

With ``raadpy`` you can load events and convert them to a powerful python friendly format simply by using the filename. In this example, we will load a set of TGF's from the *Fermi* mission and then we will examine what we can do with this dataset.

You can do this in a jupyter notebook or in a simple python script. To load the data we will first import ``raadpy`` and then do the following

```python
# Import library
import raadpy as rp

# Define a variable with the filename where the FERMI data is stored
fermi_filename = "PATH-TO/FERMI-data.txt"     # Replace this path with yours

# Load the FERMI data
data = rp.array(filename=fermi_filename,event_type='fermi')
```

And that's it! Now you have created a ``raadpy array`` that contains the data from this filename specially formatted as *Fermi* mission data. 

A ``raadpy array`` can be thought of as a list, it's structure is similar to a ``numpy array``, so you can still access an event by doing ``data[3]``, and perform all the other methods familiar to lists such as ``len(data)``, ``for datum in data``, etc. However, this array has a special constructor that allows it to automatically format certain types of events. You can specify the type of event using the ``event_type`` argument as shown above. The following ``event_types`` are supported

1. ``location``: *(default)* Simply holds a location and timestamp of events over a map.
2. ``fermi``: TGFs from the fermi mission
3. ``light-1``: Events from the *Light-1* mission
4. ``lightning``: Lightnings, usually downloaded from [blitzortung.org](https://www.blitzortung.org/en/live_lightning_maps.php).

You can set up your array to be any of these types, just know that ``event_type`` field is case sensitive, so entering ``LIght-1`` might result in an error.

But what can you do with the events after they are loaded? Well, a bunch of things! First, let's **print** a snapshot of them in order to examine them. This can simply be done by running

```python
# Print the data 
print(data)
```

this produces the following output

```shell
0 TGF: TGF210628068  | Mission: fermi
Timestamp (ISO): 2021-06-28 01:37:54.440
Lat:   13.0000 	 Long:  -87.6833
Detector_id: 100010000000

1 TGF: TGF210627854  | Mission: fermi
Timestamp (ISO): 2021-06-27 20:30:00.815
Lat:   22.6000 	 Long: -100.2500
Detector_id: 101001

2 TGF: TGF210620681  | Mission: fermi
Timestamp (ISO): 2021-06-20 16:20:45.079
Lat:   -3.0167 	 Long:  144.0500
Detector_id: 10010000000010

3 TGF: TGF210617554  | Mission: fermi
Timestamp (ISO): 2021-06-17 13:17:19.041
Lat:   20.2667 	 Long:   78.1833
Detector_id: 11

4 TGF: TGF210617308  | Mission: fermi
Timestamp (ISO): 2021-06-17 07:24:08.879
Lat:   10.2500 	 Long:  -84.0333
Detector_id: 11

...
Lat:    2.7830 	 Long:  -69.9670
Detector_id: 11
```

As you can see the key of the event is printed, followed by its unique ID, the mission time, the timestamp in ISO, then the latitude and longitude, and finally the id of the detector the event was from. 

Let's start using the library now, we can obtain a list of the timestamps of all of the events in any time format like so:

```python
# Get the timestamps in mjd format
timestamps_mjd = data.get_timestamps(format = 'mjd')
print(timestamps_mjd)
```

the output is the following

```
array([59393.0679912, 59392.8541761, 59385.6810773, 59382.5536926,
       59382.3084361, 59379.7080586, 59371.2641016, 59354.7158131,
       59349.5049853, 59348.0465583, 59347.394978 , 59345.8690265,
       59339.3054766, 59338.8064969, 59338.3140316, 59337.4563384,
       59332.6334789, 59331.3091693, 59330.9530484, 59330.4564704,
...
       55635.6609862, 55632.1763637, 55630.7547783, 55629.2279641,
       55614.4684369, 55610.83396  , 55604.8978094], dtype=float64)
```

This actually offers arbitrary conversions to well-known timestamps, here we chose ``mjd`` but you can use anything from ``unix``, ``iso``, and more! A numpy array is returned for easy further manipulation.

Similarly one can obtain tuples with the latitude and longitude of the elements of the arrays like so:

```python
# Get the coordinates of the events in lon-lat
positions = data.get_coords()
print(positions)
```

The output is as follows

```
array([[ -87.6833,   13.    ],
       [-100.25  ,   22.6   ],
       [ 144.05  ,   -3.0167],
       ...,
       [ 143.817 ,  -20.833 ],
       [ 100.667 ,    3.667 ],
       [ -69.967 ,    2.783 ]])
```

still a numpy array is returned with the appropriate entries as described above. 

# Plot events on interactive maps

With ``raadpy`` you can plot ``arrays`` in interactive maps using [``plotly``](https://plotly.com/). In this example, we will load the path of the cubesat and plot it on an interactive javascript map.

First we load the data
```python
# Import the library
import raadpy as rp

# Filename of data
path_filename = 'PATH-TO/LIGHT-1_LOCATIONS.csv'  # Change the path accordingly

# Create raadpy array
data = rp.array(filename=path_filename,event_type='locations')

# Plot the first 10000 events
path = rp.array(data[:10000])   # Get the first 10000 events
rp.map(path,long=-80,lat=20)    # Plot them
```

The output looks like this

<img src="https://user-images.githubusercontent.com/31447975/174157124-390287c3-5efc-405d-85b5-1e5ab33709a3.gif" alt="globe" width="400"/>

But the only difference is that in the python environment this is actually a 3D model that you can move, export into an image, html interactive file, or even animation!


# Automatically obtain lighting strikes near events

To automatically obtain lightning strikes near events one can simply load a set of events, just like the *Fermi* TGFs loaded in the first example, and with a couple more commands the nearest lightnings will show up. This is at the code below

```python
# Pick a TFG from the data in the first example
TGF = data[10]

# Find all the ligtnings within 10s of it
lights = rp.download_lightnings(TGF.timestamp,threshold=10)

# Filter those lightnings to find the ones that are closest in time from the TGF
near = rp.get_nearby_lightning(TGF,lightnings=lights,threshold=1)
print(near)

# Finally plot the outcome on the map
rp.map(TGF,near,name1='TGF',name2='Lightning')
```

The output should look something like this

```
Warning! Threshold: 10.000000 s, is too small to be detected by Blitzortung! Using threshold = 6 * 60 s instead.
Searching for Lightnings between:
	 start-time: 2021-06-28 01:31:54.440
	 end-time:   2021-06-28 01:43:54.440
Found Lightning data at: https://www.blitzortung.org/en/archive_data.php?stations_users=0&selected_numbers=*&end_date=1624838400&end_time=6234&start_date=1624838400&start_time=5514&rawdata_image=0&north=90&west=-180&east=180&south=-90&map=0&width_orig=640&width_result=640&agespan=60&frames=12&delay=100&last_delay=1000&show_result=1
Data Downloaded Successfully
    0 Lightning: -79.891498 | Mission: Blitzurtong
        Timestamp (ISO): 2021-06-28 01:37:54.938
        Lat:   14.9226 	 Long:  -79.8915
        Detector_id: Blitz
        
    1 Lightning: -90.06834 | Mission: Blitzurtong
        Timestamp (ISO): 2021-06-28 01:37:53.891
        Lat:   33.1204 	 Long:  -90.0683
        Detector_id: Blitz
        
    2 Lightning: -90.026664 | Mission: Blitzurtong
        Timestamp (ISO): 2021-06-28 01:37:53.892
        Lat:   33.2297 	 Long:  -90.0267
        Detector_id: Blitz
...
```

<img width="417" alt="Screen Shot 2022-06-16 at 22 17 01" src="https://user-images.githubusercontent.com/31447975/174157153-4dcc75e3-9dc7-41d5-894c-f62ce6d03255.png">

The warning is not a big deal as it is simply saying that the website the data is downloaded from can only get the lightnings at intervals of 5 minutes. Therefore it is rebasing the search of lightnings to a 5-minute interval between them. Then the nearest lightnings are printed, and finally, an interactive map of the lightnings is shown.

# One-line reading of the Light-1 payload buffers

Perhaps one of the most useful features of the ``raadpy`` library is that it can read the buffers of the Light-1 Payload with one-line commands, as well as filter the events accordingly. 

In this example we load the data for the orbit buffer and filter for the PMT signal only, then plot.

```python
# Import the library
import raadpy as rp

# Define the filename of the data
filename = 'PATH-TO-ORBIT/data.dat'  # Change this for your data

# Load the orbit buffer and apply a filter for the PMT data only
data = rp.get_dict(filename,struct=rp.ORBIT_STRUCT,condition="data['id_bit'] == 1")

# Plot the decoded data
fig, axes = rp.plot_buffer(data)
```

Note that the ``get_dict`` function returns a dictionary. Each entry of the dictionary is a numpy array of all the measurements on the file, and the entries of the dictionary are decided by predefined constants, in this case ``rp.ORBIT_STRUCT``. As a result, to read a buffer, one has to specify the structure of the file in a dictionary using the ``struct`` argument. The dictionary looks like the example shown below for the orbit buffer.

```python
ORBIT_STRUCT    = {
    'timestamp'     : 32,
    'temperature'   : 8,
    'rate0'         : 12,
    'rate1'         : 12,
    'rate2'         : 12,
    'rate3'         : 12,
    'ratev'         : 8,
    'hv_level'      : 12,
    'veto_level'    : 12,
    'id_bit'        : 1,
    'pps_active'    : 1,
    'suspended'     : 1,
    'power_on'      : 1,
    'scenario'      : 4,
}
```

The library, however, has three structures predefined these are as follows so that the user doesn't have to do it from scratch:

1. **Orbit Buffer**: ``rp.ORBIT_STRUCT``
2. **Veto Buffer**: ``rp.VETO_STRUCT``
3. **Non-Veto Buffer**: ``rp.NONVETO_STRUCT``

So these can be used directly out of the box. An in-depth application of reading all the buffers is shown [here](https://github.com/nyuad-astroparticle/raad/blob/main/Data_Analysis/Decoders/buffer_reader.ipynb).

The output of the previous code looks like this

![orbit](https://user-images.githubusercontent.com/31447975/174181428-3a06ce0a-7481-4e49-b5ca-0b097685c074.png)

> **_NOTE:_**  There are two different ways that the buffers are encoded. If one wants to decode the Buffers for the VETO and NONVETO they must include ``STUPID=True`` as an argument on ``rp.get_dict()`` to specify the decoding method.


# Easy timestamp correction

As we know the corruption of the timestamp signal poses a major issue for the analysis of the Light-1 data. The algorithm derived to correct the timestamps is included in the library and can be invoked on a set of ``orbit`` data and ``buffer`` data like so

```python
# Filter events and correct timestamp based on orbit rate and buffer order
timestamp, total_cnt, valid_events = rp.correct_time(buffer,orbit,TIME,RANGE_ORBIT,RIZE_TIME,CONST_TIME,TMAX)
```

The arguments to ``rp.correct_time()`` are as follows:
   
1. ``buffer``: The decoded buffer that contains the events we are interested in correcting their timestamp
2. ``orbit``: The equivalent orbit buffer
3. ``TIME``: The Period of the orbit data collection in seconds (normally set to 20s)
4. ``RANGE_ORBIT``: A tuple of indices that mark the beginning and end of the orbit data we want to look at (e.g. (300,5000))
5. ``RIZE_TIME``: The time it takes for the FPGA counter to reach saturation
6. ``CONST_TIME``: The time the FPGA counter is saturated per cycle
7. ``TMAX``: The maximum number reached by the FPGA (999 for VETO and 9999 for NONVETO)

An example of using this function to correct the timestamp is shown [here](https://github.com/nyuad-astroparticle/raad/blob/main/Data_Analysis/Timestamp/rate.ipynb).