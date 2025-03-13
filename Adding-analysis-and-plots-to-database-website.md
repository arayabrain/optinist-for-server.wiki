# Adding New Visualizations to OptiNiSt Database

This guide walks through the process of adding new visualizations to OptiNiSt Digital Marmoset Database website.

## Complete File Structure Updates

When adding new visualizations, you'll need to modify more files than initially listed. Here's a comprehensive list of files to update:

**New Files:**
- `studio/app/optinist/wrappers/expdb/my_new_analysis.py` - Your analysis implementation
- `studio/app/optinist/wrappers/expdb/params/my_new_analysis.yaml` - Parameters for the analysis

**Modified Files:**
- `studio/app/optinist/dataclass/stat.py` - Add properties and visualization methods
- `studio/app/optinist/core/nwb/oristat.py` - Update NWB schema with new data types
- `studio/app/optinist/core/expdb/batch_unit.py` - Add methods to generate plots during batch processing
- `studio/app/optinist/wrappers/expdb/analyze_stats.py` - Integrate your analysis into the main analysis pipeline
- `studio/app/optinist/wrappers/expdb/__init__.py` - Register your analysis function in the component registry
- `studio/app/config/experiment_graphs.yaml` - Register experiment-level visualizations
- `studio/app/config/cell_graphs.yaml` - Register cell-specific visualizations (if applicable)

**Files You May Need to Modify (Context-Dependent):**
- `studio/app/optinist/core/expdb/batch_runner.py` - If you need to modify the batch execution flow

## Configuration File Locations

The OptiNiSt system loads configuration files from specific locations. Understanding these locations is important for proper integration.

### Parameter Files

Parameter files for analysis functions should be placed in:
```
studio/app/optinist/wrappers/expdb/params/my_new_analysis.yaml
```

The system loads these using the `find_param_filepath()` function, which searches for files in predefined locations. The function first checks if the name is defined in the `CORE_PARAM_PATH` enum, and if not, searches for files matching the pattern.

### Graph Configuration Files

Graph configuration files that determine how visualizations appear in the UI are located in:
```
studio/app/config/experiment_graphs.yaml  # For experiment-level visualizations
studio/app/config/cell_graphs.yaml        # For cell-specific visualizations
```

These files are loaded by the `load_graph_configs()` function in `expdb.py`.

### Output File Organization

When saving visualization files, follow these directory conventions:

- **Main plot directory**: `{output_dir}/plots/`
  - Use for most experiment-level visualizations
  - Referenced as `dir: "plots"` in YAML configuration

- **Cell-specific plots**: `{output_dir}/cellplots/` or similar
  - Use for cell-specific visualizations
  - Create a dedicated directory if needed for organization

Files within these directories should follow these naming conventions:

- Experiment-level plots: `{name}.png`
- Cell-specific plots: `{name}_{cell_index}.png`
- Multi-file collections: `{name}_{component_index}_{type}.png`

Always create thumbnails with the `.thumb.png` suffix for UI performance.

### NWB Configuration

NWB schema definitions are defined in:
```
studio/app/optinist/core/nwb/oristat.py
```

This file defines the data types and shapes for NWB storage.


## 1. Creating Backend Analysis Files

Start by implementing the analysis algorithm that will generate your new visualization data.

### Step 1.1.1: Create Analysis Module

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

### Step 1.3: Add Analysis Module to init file

## Add the following to studio/app/optinist/wrappers/expdb/__init__.py:

```
# Import your new analysis function
from studio.app.optinist.wrappers.expdb.my_new_analysis import my_new_analysis

expdb_wrapper_dict = {
    "expdb": {
        # ... existing entries ...
        
        # Add to existing preset_components or create a new category if needed
        "preset_components": {
            # ... existing components ...
            "my_new_analysis": {
                "function": my_new_analysis,
                "conda_name": "expdb",  # Use appropriate conda environment
            },
        },
        
        # If your visualization should be part of the main analysis workflow:
        "analysis_preset": {
            # ... existing presets ...
            # Only add here if this should run as part of the standard analysis
        },
    },
}
```

### Step 1.4: Update StatData Class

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

### Step 1.5: Update NWB Schema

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

## Analysis Pipeline Flow

Understanding how data flows through the OptiNiSt analysis pipeline is crucial. This section explains the key components and their interactions.

### 2.1 Overview of the Analysis Pipeline

The OptiNiSt analysis pipeline has several key components that work together:

```
[Batch Runner] → [Batch Unit] → [Analysis Functions] → [Data Storage] → [Frontend]
```

### Key Components and Their Roles

A. **Batch Runner** (`batch_runner.py`)
   - Orchestrates the batch processing pipeline
   - Handles locking to prevent concurrent processing
   - Calls methods in Batch Unit for actual processing

B. **Batch Unit** (`batch_unit.py`)
   - Contains methods for each processing step
   - Manages file paths and directory creation
   - Calls individual analysis functions
   - Saves visualization outputs

C. **Analysis Functions** (Your `my_new_analysis.py`)
   - Process data and calculate metrics
   - Update StatData properties
   - Create visualization objects
   - Return results for storage

D. **StatData Class** (`stat.py`)
   - Central data structure for analysis results
   - Stores raw data, metrics, and visualization objects
   - Provides methods for NWB storage

E. **Data Routing** (`__init__.py`, `analyze_stats.py`)
   - `__init__.py` registers functions in component registry
   - `analyze_stats.py` combines results from multiple analyses

F. **Frontend Configuration** (`experiment_graphs.yaml`, `cell_graphs.yaml`)
   - Defines how visualizations appear in the UI
   - Maps file paths to UI components

### How Data Flows Through the Pipeline

When adding a new visualization, here's how data flows through the system:

1. `batch_runner.py` initiates a batch job for an experiment
2. `batch_unit.py` loads data and calls your analysis function
3. Your function processes data and returns results
4. `batch_unit.py` saves visualization files to disk
5. `batch_unit.py` updates the NWB file with your data
6. When the frontend requests experiment data, `expdb.py` creates URLs for your visualizations
7. The frontend displays your visualizations in the UI

### Return Values and Their Usage

The return value from your analysis function is critical:

```python
return {
    "stat": stat,                                 # Updated StatData object
    "my_primary_plot": stat.my_primary_plot,      # Primary visualization
    "my_summary_plot": stat.my_summary_plot,      # Summary visualization
    "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},  # NWB data
}
```

- `stat` is used for further processing in the pipeline
- Named values are used when including your analysis in `analyze_stats.py`
- `nwbfile` is used to update the NWB file with your data

Understanding these relationships helps you integrate your visualization correctly into the pipeline.

### Step 2.2: Add Plot Save Methods to Data Classes

## Data and Visualization Patterns

Understanding the relationship between data properties and visualization objects is important for successful implementation. This section clarifies this relationship.

### Common Data and Visualization Patterns

The OptiNiSt framework uses several patterns for storing and visualizing data:

A. **Raw Data Properties**: Store the raw analysis results
   ```python
   self.my_new_metric = processed_data  # Raw numerical data
   ```

B. **Metric Properties**: Store derived metrics based on raw data
   ```python
   self.my_summary_value = np.mean(self.my_new_metric, axis=1)  # Single value per cell
   ```

C. **Visualization Objects**: Special objects that know how to save themselves as plots
   ```python
   self.my_primary_plot = LineData(data=self.my_new_metric, file_name="my_primary_plot")
   ```

D. **Property Setting Methods**: Methods that calculate metrics and create visualization objects
   ```python
   def set_my_analysis_props(self):
       """Calculate metrics and prepare visualizations"""
       # Calculate metrics
       self.my_summary_value = np.mean(self.my_new_metric, axis=1)
       
       # Create visualization objects
       self.my_primary_plot = LineData(
           data=self.my_new_metric,
           file_name="my_primary_plot"
       )
   ```

### When to Use Different Pattern Types

- **Properties vs. Methods**:
  - Use direct property assignment for raw data storage during analysis
  - Use methods for calculating derived metrics and creating visualization objects
  - Methods provide cleaner organization and can be called at different points

- **NWB Dictionary Methods**:
  - `nwb_dict_all`: Aggregates all data for complete NWB storage
  - `nwb_dict_my_new_analysis`: Provides only your analysis data for selective storage

- **Visualization Objects**:
  - Create during property setting methods
  - Use standard classes like `LineData`, `HistogramData` when possible
  - Implement custom visualization classes if needed

### Example Workflow

Here's how the patterns work together in a typical workflow:

1. Your analysis function processes data and stores raw results as properties
2. Your property setting method calculates metrics and creates visualization objects
3. The batch unit calls your analysis function during processing
4. The batch unit also ensures visualization objects' `save_plot` methods are called
5. Your NWB dictionary methods include your data in the NWB file
6. The frontend configuration connects your saved plots to the UI

This separation of concerns allows for flexible, maintainable code that follows the project's design patterns.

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

## Complete Batch Processing Integration

Adding your method to `batch_unit.py` is only part of the integration. You also need to ensure your method is called during the batch processing workflow. Here's the complete approach:

### Step A: Create the Analysis Method in `batch_unit.py`

```python
def generate_my_new_analysis(self, stat_data, cnmf_info):
    """Run my new analysis and save results"""
    self.logger_.info("process 'generate_my_new_analysis' start.")
    
    # Get default parameters
    params = get_default_params("my_new_analysis")
    
    # Run the analysis
    my_analysis_output = my_new_analysis(
        stat=stat_data,
        cnmf_info=cnmf_info,
        output_dir=self.raw_path.output_dir,
        params=params,
        nwbfile=self.nwbfile,
    )
    
    # Update NWB file with new data
    self.nwbfile.update(my_analysis_output["nwbfile"])
    
    # Save plots for each output path
    for expdb_path in self.expdb_paths:
        dir_path = expdb_path.plot_dir
        create_directory(dir_path)
        
        # Save visualization objects
        stat_data.my_primary_plot.save_plot(dir_path)
        stat_data.my_summary_plot.save_plot(dir_path)
        
    self.logger_.info("process 'generate_my_new_analysis' complete.")
```

### Step B: Call Your Method from the Main Processing Flow

Add a call to your method in the appropriate location within `batch_unit.py`. The exact location depends on when your analysis should run in the workflow:

```python
def generate_plots_using_cnmf_info(self, stat_data: StatData, cnmf_info: dict):
    self.logger_.info("process 'generate_plots_using_cnmf_info' start.")

    # Existing analysis methods
    self.generate_pca_analysis_plots(stat_data, cnmf_info)
    self.generate_kmeans_analysis_plots(stat_data, cnmf_info)
    
    # Add your analysis method here
    self.generate_my_new_analysis(stat_data, cnmf_info)

    # ...rest of the method...
```

Alternatively, if your analysis should be called from `generate_statdata()`, add it there:

```python
def generate_statdata(self) -> StatData:
    self.logger_.info("process 'generate_statdata' start.")

    expdb = ExpDbData(paths=[self.raw_path.tc_file, self.raw_path.ts_file])
    result = analyze_stats(
        expdb, self.raw_path.output_dir, get_default_params("analyze_stats")
    )
    stat = result.get("stat")
    assert isinstance(stat, StatData), "generate statdata failed"

    # If your analysis depends only on stat data, you could call it here
    # self.generate_my_new_analysis(stat, {})
    
    self.nwbfile[NWBDATASET.ORISTATS] = result["nwbfile"][NWBDATASET.ORISTATS]

    return stat
```

### Step C: Update `analyze_stats.py` to Include Your Results

The `analyze_stats.py` file should return your analysis results:

```python
def analyze_stats(
    expdb: ExpDbData, output_dir: str, params: dict = None, **kwargs
) -> dict(stat=StatData):
    stat = stat_file_convert(expdb, output_dir, params).get("stat")
    stat = anova1_mult(stat, output_dir, params).get("stat")
    stat = vector_average(stat, output_dir, params).get("stat")
    stat = curvefit_tuning(stat, output_dir, params).get("stat")
    
    # If your analysis should run as part of the standard workflow, add it here:
    # stat = my_new_analysis(stat, output_dir, params).get("stat")

    return {
        "stat": stat,
        # Include your visualizations in the return dictionary
        "my_primary_plot": stat.my_primary_plot,
        "my_summary_plot": stat.my_summary_plot,
        # ...other returns...
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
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

## Cell-Specific Visualizations

Cell-specific visualizations are handled differently from experiment-level visualizations since they need to be generated for each detected cell.

### Step 4.1: Generate Cell-Specific Plots

In your batch processing class, implement a method to generate individual plots for each cell:

```python
def generate_my_cell_plots(self):
    """Generate plots for each individual cell"""
    self.logger_.info("process 'generate_my_cell_plots' start.")
    
    # Create directories for cell plots
    for expdb_path in self.expdb_paths:
        create_directory(join_filepath([expdb_path.output_dir, "cellplots"]))
    
    # Load cell data
    _, _, ncells = self.load_raw_cellmask_data()
    
    # Generate a plot for each cell
    for i in range(ncells):
        # Get data for this specific cell
        cell_data = get_data_for_cell(i)  # Your function to get cell-specific data
        
        # Create and save the plot with cell index in filename
        for expdb_path in self.expdb_paths:
            # Create matplotlib figure
            plt.figure()
            plt.plot(cell_data)
            plt.title(f"Cell {i} Analysis")
            
            # Save with the required naming pattern: {name}_{cell_index}.png
            plot_path = join_filepath(
                [expdb_path.output_dir, "cellplots", f"my_cell_plot_{i}.png"]
            )
            plt.savefig(plot_path, bbox_inches="tight")
            plt.close()
            
            # Always create thumbnails for UI performance
            save_thumbnail(plot_path)
    
    self.logger_.info("process 'generate_my_cell_plots' complete.")
```

Call this method from your main processing flow in a location where cell data is available:

```python
def generate_plots(self, stat_data: StatData):
    # ... existing code ...
    
    # Generate cell-specific plots
    self.generate_my_cell_plots()
    
    # ... rest of method ...
```

### Step 4.2: Register Cell Plots in Configuration

Register your cell-specific visualization in the cell_graphs.yaml file:

```yaml
# studio/app/config/cell_graphs.yaml
my_cell_plot:
  title: "My Cell Analysis"
  dir: "cellplots"
```

This configuration is used by the `get_cell_urls` function in `expdb.py` to create URLs for the frontend:

```python
def get_cell_urls(source, exp_dir, index: int, params=None):
    """
    Generates URLs for cell-specific visualizations.
    
    This function expects plot files to follow the pattern:
    {name}_{cell_index}.png
    """
    return [
        ImageInfo(urls=[f"{exp_dir}/{v['dir']}/{k}_{index}.png"], params=params)
        for k, v in source.items()
    ]
```

The frontend will display your cell-specific plots in the cell details view, with each plot in its own tab labeled with the `title` from your configuration.

## 5. Frontend Integration

Once your backend implementation is working correctly, you can integrate your plots into the frontend:

## Complete Frontend Integration

The frontend integration requires updates to configuration files and understanding how visualization data flows to the UI.

### Step 5.1: Register Plots in Configuration Files

Your visualizations need to be registered in the YAML configuration files:

#### For Experiment-Level Visualizations:

Update `studio/app/config/experiment_graphs.yaml`:

```yaml
# Add your experiment-level visualizations
my_primary_plot:
  title: "My Primary Visualization"  # Display name in the UI
  dir: "plots"                       # Directory where plot is saved
  type: "single"                     # "single" for one image, "multi" for patterns

my_summary_plot:
  title: "My Summary Statistics"
  dir: "plots"
  type: "single"

# For multi-image components (like multiple PCA components):
my_component_collection:
  title: "My Component Collection"
  dir: "my_component_dir"
  type: "multi"
  pattern: "my_component_*_plot.png"  # Pattern to match multiple files
```

#### For Cell-Level Visualizations:

Update `studio/app/config/cell_graphs.yaml`:

```yaml
# Add your cell-specific visualizations
my_cell_plot:
  title: "My Cell Analysis"         # Display name in the UI
  dir: "cellplots"                  # Directory where plot is saved
```

### Step 5.2: Understanding the Frontend Data Flow

The YAML files you've modified are loaded by the following process:

1. `expdb.py` loads them via the `load_graph_configs()` function
2. When the frontend requests data, `experiment_transformer()` and `expdbcell_transformer()` functions use these configurations to:
   - Create URLs for your plot images
   - Add them to the response as `graph_urls` or `cell_image_urls` properties
3. The frontend React components display these URLs as images

The configuration structure directly affects how visualizations appear in the UI:

- `title`: Controls the tab name in the UI
- `dir`: Must match where your plot is saved in the filesystem
- For cell graphs, the format `{name}_{cell_index}.png` is expected
- For experiment graphs, the format `{name}.png` is expected

### Step 5.3: Testing Your Frontend Integration

To test if your visualization appears correctly:

1. Run a batch job processing an experiment
2. Check that your PNG files are generated in the correct directories
3. Verify that thumbnails (with `.thumb.png` extension) are also created
4. Use the database web UI to view the experiment and confirm your plots appear in the interface

If your visualizations don't appear:
- Check browser developer tools for 404 errors (incorrect paths)
- Verify that your plot names in code match those in the YAML configuration
- Ensure your plots are being saved to the correct directories with correct filenames


**Glossary:**
- **CNMF**: A region of interest (ROI) extraction algorithm included in the main workflow.
- **NWB**: Neuroscience Without Borders, a standardized saving framework for neuroscience data.