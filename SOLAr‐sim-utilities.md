### SOLArUtils Executables Overview

This page describes the main executables provided in the `SOLArUtils` folder:

- `hit_converter`
- `hit_viewer`
- `pixel_map_designer`

These tools are designed to facilitate the conversion, visualization, and design of pixel maps for the SOLAr simulation framework.

---

#### hit_converter

**Purpose:**  
Converts simulated event data from a Monte Carlo ROOT file into a collection of reconstructed hits, applying noise, thresholds, and integration windows.

**Usage:**
```
hit_converter [--input | -i] input_simulation_file
              [--output | -o] output_hit_file
              [--noise | -n] noise_rms_eeV (default: 900)
              [--threshold | -t] hit_threshold_eeV (default: 3800)
              [--window | -w] integration_window_us (default: 1.8)
```

**Description:**  
- Reads a ROOT file containing simulated events.
- Extracts geometry and configuration from the file.
- Applies noise and threshold settings to simulate realistic detector response.
- Outputs a ROOT file with a `HitTree` containing reconstructed hit variables.

---

#### hit_viewer

**Purpose:**  
Displays the reconstructed hits and optionally overlays Monte Carlo truth information for visual inspection.

**Usage:**
```
hit_viewer [--input | -i] hit_file
           [--control | -c] simulation_output_path
```

**Description:**  
- Loads a hit file and a control file with MC truth and geometry.
- Uses ROOT's TEve and GUI to provide interactive visualization of hits and detector geometry.
- Useful for quick event display and debugging.

---

#### pixel_map_designer

**Purpose:**  
Generates JSON files describing the pixel layout for detector unit cells or full pixel maps.

**Description:**  
- Provides two main functions:
  - `unitcell_designer`: Creates a JSON description of a unit cell with pixel positions and SiPMs.
  - `pixel_map_designer`: Generates a JSON file with the geometry of all pixels in a cell, including their edges.
- The output JSON files can be used for simulation input or visualization.

---

### Installation

#### Prerequisites

In order to install most of the executables in `SOLArUtils`, the `SOLAr-sim` simulation must be properly installed on the machine.  

#### Build Instructions

Create a `build` and an `install` directory, then add `SOLAr-sim` to the `CMAKE_PREFIX_PATH` and compile the scripts.
```
mkdir build install
cd build
cmake -DCMAKE_PREFIX_PATH=/path/to/solar-sim/install -DCMAKE_INSTALL_PREFIX=../install /path/to/SOLArUtils/source
cmake --build . && cmake --install . 
```


#### Notes

- Make sure the `bin` directory (or wherever you place the executables) is in your `$PATH`.
- The utilities depend on the SOLAr simulation framework libraries and headers. Ensure all dependencies are built and available.

---

**For more details on each utility, see the source code and in-code documentation.**

