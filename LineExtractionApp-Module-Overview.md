The following outline summarizes the various modules that comprise the LineExtractionApp application.


### LineExtractionApp Modules:
- **Utils** *[module]*: General utility classes/methods etc.
  - Generic Helpers *[module]*:
- **Event Dispatcher** *[module]*: Provides methods for subscribing/publishing events. 
- **Data** *[module]*: assist in the instantiation and storage of various data point representations.
  - Sensor Reading *[class]*: An individual data point reading from the sensor. Includes both polar and Cartesian representations.
  - Scan File *[module]*: Read in data points from a json object
  - Data Playback *[module]*: Controls the playback of scan data
- **Perception** *[module]*: assist in perception tasks for 2D lidar scans
  - Primitive Extraction *[module]*: extract primitives from scan data.
    - Line Extractor *[class]*: extracts lines from a set of sensor readings
    - Sensor Reading Pre-Processor *[class]*: 
    - Line Post-Processor *[class]*: 
- **Plotting** *[module]*: Structures relevant ot plotting 2D graphs of sensor data
  - Graph Manager *[class]*: Manages the graphs which display data
- **Processing** *[module]*: assist in processing 2D lidar data
  - Point 2D Utils *[module]*: operations with basic 2D Cartesian point objects
  - Sensor Reading Utils *[module]*: operations with sensor reading objects.
  - Filtering *[module]*: assist in filtering 2D lidar data

---

### File Structure:
- `js`: the source code for the application
  - `components/`: 
    - `example-module-X.js`: the implementation for hypothetical moduleX
    - ...
  - `namespace.js`: defines the application namespace + structure of components/modules