# Adding New Visualizations to OptiNiSt Database

This guide walks through the process of adding new visualizations to OptiNiSt Digital Marmoset Database website.

## Files You'll Need to Create or Modify

**New Files:**
- `studio/app/optinist/wrappers/expdb/my_new_analysis.py` - Your analysis implementation
- `studio/app/optinist/wrappers/expdb/params/my_new_analysis.yaml` - Parameters

**Modified Files:**
- `studio/app/optinist/dataclass/stat.py` - Add properties and NWB dict methods
- `studio/app/optinist/core/nwb/oristat.py` - Update NWB schema
- `studio/app/optinist/core/expdb/batch_unit.py` - Add to batch processing
- `studio/app/optinist/wrappers/expdb/analyze_stats.py` - Add to analysis returns
- `studio/app/optinist/routers/expdb.py` - Register plots for UI

## 1. Creating Backend Analysis Files

Start by implementing the analysis algorithm that will generate your new visualization data.

### Step 1.1: Create Analysis Module

Create a new Python file in the studio/app/optinist/wrappers/expdb/ directory:

```python
# studio/app/optinist/wrappers/expdb/my_new_analysis.py

import numpy as np
import matplotlib.pyplot as plt

from studio.app.common.core.utils.filepath_creater import join_filepath
from studio.app.common.dataclass.utils import save_thumbnail
from studio.app.optinist.core.nwb.nwb import NWBDATASET
from studio.app.optinist.dataclass.stat import StatData
from studio.app.common.dataclass.line import LineData
from studio.app.common.dataclass.histogram import HistogramData

def my_new_analysis(
    stat,
    cnmf_info,
    output_dir,
    params=None,
    **kwargs,
) -> dict:
    """
    Implement a new analysis and visualization method
    
    Parameters
    ----------
    stat : StatData
        The statistics data object to update
    cnmf_info : dict
        Dictionary of CNMF output data
    output_dir : str
        Output directory for results
    params : dict, optional
        Parameters for the analysis
    
    Returns
    -------
    dict
        Dictionary of outputs including updated stat object and visualizations
    """
    # Get data from inputs
    fluorescence = cnmf_info["fluorescence"].data
    
    # Set default parameters if none provided
    if params is None:
        params = {
            "threshold": 0.5,
            "min_value": 0,
            "max_value": 1,
        }
    
    # Process data for your analysis
    # This is where your core analysis algorithm goes
    my_result_data = process_my_data(fluorescence, params["threshold"])
    
    # Store results in StatData object
    stat.my_new_metric = my_result_data
    
    # Create visualization data structures
    stat.my_primary_plot = LineData(
        data=my_result_data,
        columns=np.linspace(params["min_value"], params["max_value"], len(my_result_data[0])),
        file_name="my_primary_plot",
    )
    
    stat.my_summary_plot = HistogramData(
        data=np.mean(my_result_data, axis=1),
        file_name="my_summary_plot",
    )
    
    # Return results
    return {
        "stat": stat,
        "my_primary_plot": stat.my_primary_plot,
        "my_summary_plot": stat.my_summary_plot,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }

def process_my_data(data, threshold):
    """
    Process input data for the analysis
    
    This function contains the core algorithm logic separated from the main function
    for better code organization and testability. It takes raw fluorescence data and
    applies normalization and processing steps to prepare it for visualization.
    
    Parameters
    ----------
    data : numpy.ndarray
        Raw input data to process
    threshold : float
        Processing threshold parameter
        
    Returns
    -------
    numpy.ndarray
        Processed data ready for visualization
    """
    # Implement your analysis algorithm
    processed_data = data.copy()
    
    # Example processing
    processed_data = processed_data - np.mean(processed_data, axis=1, keepdims=True)
    processed_data = processed_data / np.std(processed_data, axis=1, keepdims=True)
    
    return processed_data
```

After creating your analysis module, you'll need to update the `stat_file_converter.py` to include your new data in the stat output:

```python
# studio/app/optinist/wrappers/expdb/stat_file_converter.py

def convert_stat_file(stat, **kwargs):
    # ... existing code ...
    
    # Process the new data for each cell
    for i in range(len(stat.my_data)):
        (
            stat.best_index[i],
            stat.max_response[i],
        ) = my_data_stats(stat.my_data[i])
    
    # ... rest of the function ...
```

### Step 1.2: Create Parameter File

Create a YAML parameter file to define default parameters:

```yaml
# studio/app/optinist/wrappers/expdb/params/my_new_analysis.yaml

# Analysis parameters
threshold: 0.5
min_value: 0
max_value: 1
units: "normalized"

# Additional options
use_normalization: true
```

### Step 1.3: Update StatData Class

Add new properties to the StatData class:

```python
# studio/app/optinist/dataclass/stat.py

class StatData(BaseData):
    def __init__(self, data_table=None, **kwargs):
        # ... existing code ...
        
        # Initialize properties for your new analysis
        self.my_new_metric = None
        self.my_new_value = np.full(self.ncells, np.NaN)
        self.my_summary_value = np.full(self.ncells, np.NaN)
        self.index_responsive_cells = None
        self.ncells_responsive = None
        
    # Add a method to calculate statistics and prepare visualization data
    def set_my_analysis_props(self, params=None):
        """
        Calculate statistics and prepare visualization data for my new analysis
        
        This method processes the raw data stored in my_new_metric to derive
        additional metrics and prepare data structures for visualization. It's
        designed to be called after my_new_metric has been populated by
        the my_new_analysis function, typically during the batch processing
        phase or when loading existing data for display.
        
        Parameters
        ----------
        params : dict, optional
            Parameters to control the analysis behavior
        """
        # Set default parameters if needed
        if params is None:
            params = {"threshold": 0.5}
        
        # Calculate metrics based on raw data
        self.my_summary_value = (self.my_new_metric - np.mean(self.my_new_metric)) / np.std(self.my_new_metric)
        
        # Identify responsive cells
        self.index_responsive_cells = np.where(
            (self.my_summary_value >= params["threshold"]) & (~np.isnan(self.my_summary_value)),
            True,
            False
        )
        self.ncells_responsive = np.sum(self.index_responsive_cells)
        
        # Create visualization data structures
        self.my_primary_plot = LineData(
            data=self.my_new_metric,
            columns=np.linspace(0, 1, self.my_new_metric.shape[1]),
            file_name="my_primary_plot",
        )
        
        self.my_summary_plot = HistogramData(
            data=self.my_summary_value[self.index_responsive_cells]
            if np.any(self.index_responsive_cells)
            else np.array([0]),
            file_name="my_summary_plot",
        )
    
    # ... existing methods ...
    
    @property
    def nwb_dict_all(self) -> dict:
        # ... existing code ...
        
        # Add your new properties to the NWB dictionary
        nwb_dict.update(self.nwb_dict_my_new_analysis)
        
        return nwb_dict
    
    @property
    def nwb_dict_my_new_analysis(self) -> dict:
        """Return NWB dictionary for my new analysis"""
        nwb_dict = {}
        
        if hasattr(self, "my_new_metric") and self.my_new_metric is not None:
            nwb_dict["my_new_metric"] = self.my_new_metric
        if hasattr(self, "my_summary_value") and self.my_summary_value is not None:
            nwb_dict["my_summary_value"] = self.my_summary_value
        if hasattr(self, "index_responsive_cells") and self.index_responsive_cells is not None:
            nwb_dict["index_responsive_cells"] = self.index_responsive_cells
            
        return nwb_dict
```

For visualization, you can use existing dataclass plot types. These have save_plot functions. For example:

```python
# studio/app/common/dataclass/histogram.py or other appropriate file

def save_plot(self, output_dir):
    """Save a histogram visualization with thumbnail"""
    plt.figure()
    
    # Create histogram
    plt.hist(self.data, bins=20, alpha=0.7)
    plt.title(self.file_name.replace('_', ' ').title())
    plt.xlabel('Value')
    plt.ylabel('Count')
    plt.grid(True, alpha=0.3)
    
    # Save the plot
    plot_file = join_filepath([output_dir, f"{self.file_name}.png"])
    plt.savefig(plot_file, bbox_inches="tight")
    plt.close()
    
    # Create thumbnail
    save_thumbnail(plot_file)
```

### Step 1.4: Update NWB Schema

Add your new data types to the NWB schema:

```python
# studio/app/optinist/core/nwb/oristat.py

# Define types for your new analysis raw data
MY_NEW_ANALYSIS_TYPES = {
    "my_new_metric": ("float", (None, None)),
    "my_summary_value": ("float", (None,)),
    "index_responsive_cells": ("bool", (None,)),
    "ncells_responsive": "int",
}

# Define types for visualization properties
MY_NEW_ANALYSIS_PROPS = {
    "my_primary_plot": ("float", (None, None)),
    "my_summary_plot": ("float", (None, None)),
}

# Update existing property dictionaries if needed
FILE_CONVERT_PROPS = {
    # ... existing properties ...
    "my_primary_plot": ("float", (None, None)),
    "my_summary_plot": ("float", (None, None)),
}

# Add your types to the oristat_ext definition
oristat_ext = NWBGroupSpec(
    datasets=[
        # ... existing datasets ...
        *get_dataset_list(MY_NEW_ANALYSIS_TYPES),
        *get_dataset_list(MY_NEW_ANALYSIS_PROPS),
    ],
    name="oristats",
    neurodata_type_def="Oristats",
    neurodata_type_inc="NWBDataInterface",
)
```

## 2. Integrate with Batch Processing

Now, let's integrate your new analysis with the batch processing pipeline so that plots are generated automatically.

### Step 2.1: Add Plot Save Methods to Data Classes

If your analysis uses existing data classes like LineData or HistogramData, they likely already have save_plot methods. If not, you may need to add them:

```python
# studio/app/common/dataclass/my_data_class.py

def save_plot(self, output_dir):
    """Save visualization as PNG file with thumbnail"""
    plt.figure()
    
    # Create your plot using matplotlib
    plt.plot(self.data)
    plt.title(self.file_name)
    
    # Save the plot
    plot_file = join_filepath([output_dir, f"{self.file_name}.png"])
    plt.savefig(plot_file, bbox_inches="tight")
    plt.close()
    
    # Create thumbnail (important!)
    save_thumbnail(plot_file)
```

### Step 2.2: Update Batch Unit to Generate Plots

Modify the ExpDbBatch class to run your analysis and save plots during batch processing:

```python
# studio/app/optinist/core/expdb/batch_unit.py

from studio.app.optinist.wrappers.expdb.my_new_analysis import my_new_analysis

class ExpDbBatch:
    # ... existing code ...
    
    def generate_all(self):
        # ... existing code ...
        
        # Add your analysis to the workflow
        self.generate_my_new_analysis(stat_data, cnmf_info)
        
    def generate_my_new_analysis(self, stat_data, cnmf_info):
        """Run my new analysis and save results"""
        self.logger_.info("process 'generate_my_new_analysis' start.")
        
        # Get default parameters using config reader
        params = get_default_params("my_new_analysis")
        
        # Run the analysis
        my_analysis_output = my_new_analysis(
            stat=stat_data,
            cnmf_info=cnmf_info,
            output_dir=self.raw_path.output_dir,
            params=params,
            nwbfile=self.nwbfile,
        )
        
        # Save the analyses to NWB file
        self.nwbfile.update(my_analysis_output["nwbfile"])
        
        # Save plots
        for expdb_path in self.expdb_paths:
            dir_path = expdb_path.plot_dir
            create_directory(dir_path)
            
            # Save all visualization objects
            stat_data.my_primary_plot.save_plot(dir_path)
            stat_data.my_summary_plot.save_plot(dir_path)
            
        self.logger_.info("process 'generate_my_new_analysis' end.")
```

The `get_default_params` function reads configuration from YAML files:

```python
def get_default_params(name: str):
    """
    Load default parameters from a YAML configuration file
    
    Parameters
    ----------
    name : str
        Name of the parameter file without extension
        
    Returns
    -------
    dict
        Dictionary of parameters
    """
    filepath = find_param_filepath(name)
    return ConfigReader.read(filepath)

class ConfigReader:
    @classmethod
    def read(cls, filepath):
        """
        Read YAML configuration file into a dictionary
        
        Parameters
        ----------
        filepath : str
            Path to the YAML configuration file
            
        Returns
        -------
        dict
            Dictionary of configuration parameters
        """
        config = {}
        if filepath is not None and os.path.exists(filepath):
            with open(filepath) as f:
                config = yaml.safe_load(f)
        return config
```

At this point, you can run batch processing and manually check the output directory to see if your plots are being generated correctly.

## 3. Data Storage and Retrieval

To ensure your new metrics and visualizations are properly stored and can be retrieved later, update the following components:

### Step 3.1: Update analyze_stats.py for Data Retrieval

```python
# studio/app/optinist/wrappers/expdb/analyze_stats.py

def analyze_stats(
    stat,
    **kwargs,
) -> dict:
    """Return analysis results for display"""
    return {
        # ... existing returns ...
        "my_primary_plot": stat.my_primary_plot,
        "my_summary_plot": stat.my_summary_plot,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

### Step 3.2: Add Custom Directories (Optional)

If your analysis requires special directories (like component-specific plots), add them to the ExpDbPath class:

```python
# studio/app/optinist/core/expdb/batch_unit.py

class ExpDbPath:
    def __init__(self, ... ):
        # ... existing code ...
        
        # Add custom directories if needed
        self.my_special_dir = join_filepath([self.output_dir, "my_special_plots"])
```

Make sure to create these directories before saving:

```python
def generate_my_new_analysis(self, stat_data, cnmf_info):
    # ... existing code ...
    
    for expdb_path in self.expdb_paths:
        # Create custom directory
        create_directory(expdb_path.my_special_dir)
        
        # Save specialized plots
        # ...
```

## 4. Cell-Specific Graph Implementation

Cell-specific graphs require special handling as they need to be generated for each cell. Here's how to implement them properly:

### Step 4.1: Generate Cell-Specific Plots

In your batch processing, generate individual files for each cell:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_my_cell_plots(self):
    self.logger_.info("process 'generate_my_cell_plots' start.")
    
    # Create directories
    for expdb_path in self.expdb_paths:
        create_directory(join_filepath([expdb_path.output_dir, "cellplots"]))
    
    # Load data
    _, _, ncells = self.load_raw_cellmask_data()
    
    # Generate plots for each cell
    for i in range(ncells):
        # Create plot for this specific cell
        cell_plot = np.zeros((100, 100))  # Example data
        
        # Save the plot with cell index in filename
        for expdb_path in self.expdb_paths:
            save_image_with_thumb(
                join_filepath([expdb_path.output_dir, "cellplots", f"my_cell_plot_{i}.png"]),
                cell_plot,
            )

Step 4.2: Access Cell-Specific Plots in the Frontend
The get_cell_urls function in expdb.py will automatically create URLs for these plots based on the configuration in cell_graphs.yaml:
pythonCopy# This function is already implemented in expdb.py
def get_cell_urls(source, exp_dir, index: int, params=None):
    return [
        ImageInfo(urls=[f"{exp_dir}/{v['dir']}/{k}_{index}.png"], params=params)
        for k, v in source.items()
    ]

Step 4.2: Access Cell-Specific Plots in the Frontend
The get_cell_urls function in expdb.py will automatically create URLs for these plots based on the configuration in cell_graphs.yaml:
pythonCopy# This function is already implemented in expdb.py
def get_cell_urls(source, exp_dir, index: int, params=None):
    return [
        ImageInfo(urls=[f"{exp_dir}/{v['dir']}/{k}_{index}.png"], params=params)
        for k, v in source.items()
    ]

## 5. Frontend Integration

Once your backend implementation is working correctly, you can integrate your plots into the frontend:

### Step 5.1: Register Plots in Configuration Files

Your new visualizations need to be registered in the appropriate YAML configuration files:

#### For Experiment-Level Graphs:

Add your plot to the `experiment_graphs.yaml` file:

```yaml
# studio/app/optinist/routers/params/experiment_graphs.yaml

# Add your new experiment-level plot
my_primary_plot:
  title: "My Primary Visualization"
  dir: "plots"
  type: "single"

my_summary_plot:
  title: "My Summary Statistics"
  dir: "plots"
  type: "single"
```
#### For Cell-Level Graphs:

# studio/app/optinist/routers/params/cell_graphs.yaml

# Add your new cell-specific plot
my_cell_plot:
  title: "My Cell Analysis"
  dir: "cellplots"

**Glossary:**
- **CNMF**: A region of interest (ROI) extraction algorithm included in the main workflow.
- **NWB**: Neuroscience Without Borders, a standardized saving framework for neuroscience data.