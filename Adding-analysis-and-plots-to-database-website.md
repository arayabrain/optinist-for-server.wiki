# Adding New Visualizations to OptiNiSt Database

This guide walks through the process of adding new visualizations to OptiNiSt Digital Marmoset Database website.

## 1. Complete File Structure Updates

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
- `studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml` - Register experiment-level visualizations
- `studio/app/config/cell_graphs.yaml` - Register cell-specific visualizations (if applicable)

**Files You May Need to Modify (Context-Dependent):**
- `studio/app/optinist/core/expdb/batch_runner.py` - If you need to modify the batch execution flow

## 2. Configuration File Locations

The OptiNiSt system loads configuration files from specific locations. Understanding these locations is important for proper integration.

### 2.1. Parameter Files

Parameter files for analysis functions should be placed in:
```
studio/app/optinist/wrappers/expdb/params/my_new_analysis.yaml
```

### 2.2. Graph Configuration Files

Graph configuration files that determine how visualizations appear in the UI are located in:
```
studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml  # For experiment-level visualizations
studio/app/optinist/wrappers/expdb/params/cell_graphs.yaml        # For cell-specific visualizations
```

### 2.3. Output File Organization

When saving visualization files, follow these directory conventions:

- **Main plot directory**: `{output_dir}/plots/`
  - Use for most experiment-level visualizations
  - Referenced as `dir: "plots"` in YAML configuration

- **Cell-specific plots**: `{output_dir}/cellplots/` or similar
  - Use for cell-specific visualizations
  - Create a dedicated directory if needed for organization

### 2.4. NWB Configuration

NWB schema definitions are defined in:
```
studio/app/optinist/core/nwb/oristat.py
```

## 3. Creating Backend Analysis Files

### 3.1. Implementation Overview

Before creating specific files, you should understand the basic components needed:

1. A Python module containing your analysis algorithm
2. A YAML parameter file defining configurable parameters
3. Registration in the component registry
4. Updates to the StatData class to store and process your data
5. NWB schema updates to ensure proper data storage

### 3.2. Create Analysis Module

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
    
    # Apply threshold
    processed_data[processed_data < threshold] = threshold
    
    return processed_data
```

### 3.3. Create Parameter File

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

### 3.4. Add Analysis Module to Init File

Next, register your analysis function in the component registry by adding it to the `__init__.py` file:

```python
# studio/app/optinist/wrappers/expdb/__init__.py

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
    },
}
```

### 3.5. Update StatData Class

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
```

### 3.6 Calling set_props Methods

The `set_my_analysis_props()` and similar methods you add to the StatData class aren't called automatically. They must be explicitly called in your analysis function:

```python
def my_new_analysis(stat, cnmf_info, output_dir, params=None, **kwargs):
    # Process data and store results in stat object
    stat.my_new_metric = process_my_data(...)
    
    # Now call your set_props method to prepare visualization data
    stat.set_my_analysis_props(params)
    
    return {
        "stat": stat,
        "my_primary_plot": stat.my_primary_plot,
        "my_summary_plot": stat.my_summary_plot,
    }
```
### 3.7. Integrate with analyze_stats.py Pipeline

Your new analysis must be properly integrated into the main analysis pipeline in `analyze_stats.py`. Without this integration, your function will never be called during processing.

```python
# studio/app/optinist/wrappers/expdb/analyze_stats.py

def analyze_stats(expdb: ExpDbData, output_dir: str, params: dict = None, **kwargs) -> dict:
    # The existing analysis chain
    stat = stat_file_convert(expdb, output_dir, params).get("stat")
    stat = anova1_mult(stat, output_dir, params).get("stat")
    stat = vector_average(stat, output_dir, params).get("stat")
    stat = curvefit_tuning(stat, output_dir, params).get("stat")
    
    # ADD YOUR NEW ANALYSIS FUNCTION HERE
    # If your function needs CNMF data or other new data types, you'll need to modify this function 
    # to accept and pass that data
    stat = my_new_analysis(stat, output_dir, params).get("stat")
    
    # Update the return dictionary to include your new properties
    return {
        "stat": stat,
        "tuning_curve": stat.tuning_curve,
        # Add your new visualization properties here
        "my_primary_plot": stat.my_primary_plot,
        "my_summary_plot": stat.my_summary_plot,
        # Update NWB file outputs
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

## 4. Graph Implementations

### 4.1: Generate Experiment-Specific Plots

#### Step 4.1.1: Create Analysis Function
First, create an analysis function that processes experiment-wide data:

```python
# studio/app/optinist/wrappers/expdb/my_experiment_analysis.py

import numpy as np
import matplotlib.pyplot as plt

from studio.app.common.core.utils.filepath_creater import join_filepath
from studio.app.common.dataclass.utils import save_thumbnail
from studio.app.optinist.core.nwb.nwb import NWBDATASET
from studio.app.optinist.dataclass.stat import StatData

def my_experiment_analysis(
    stat,
    cnmf_info,
    output_dir,
    params=None,
    **kwargs,
) -> dict:
    """
    Analyze experiment-wide properties
    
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
    # Get experiment-wide data
    fluorescence = cnmf_info["fluorescence"].data
    
    # Calculate experiment-level metrics
    experiment_metric = np.mean(fluorescence, axis=0)  # Mean across all cells
    
    # Store results in StatData
    stat.experiment_metric = experiment_metric
    
    # Create visualization (return objects instead of saving files directly)
    stat.experiment_summary = LineData(
        data=experiment_metric,
        file_name="experiment_summary"
    )
    
    # Return results dictionary
    return {
        "stat": stat,
        "experiment_summary": stat.experiment_summary,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

#### Step 4.1.2: Update StatData Class
Add properties and methods to the StatData class to handle your experiment-specific data:

```python
# studio/app/optinist/dataclass/stat.py

class StatData(BaseData):
    def __init__(self, data_table=None, **kwargs):
        super().__init__(**kwargs)
        
        # Initialize core properties
        self.data_table = data_table
        self.ncells = len(data_table) if data_table is not None else 0
        
        # Initialize properties for your new analysis
        self.my_new_metric = None
        self.my_new_value = np.full(self.ncells, np.NaN)
        self.my_summary_value = np.full(self.ncells, np.NaN)
        self.index_responsive_cells = None
        self.ncells_responsive = None
        
    def set_my_analysis_props(self, params=None):
        """
        Calculate statistics and prepare visualization data for my new analysis
        
        Parameters
        ----------
        params : dict, optional
            Parameters to control the analysis behavior
        """
        # Set default parameters if needed
        if params is None:
            params = {"threshold": 0.5}
        
        # Ensure we have data to process
        if self.my_new_metric is None:
            return
            
        # Calculate metrics based on raw data
        self.my_summary_value = np.mean(self.my_new_metric, axis=1)
        self.my_summary_value = (self.my_summary_value - np.mean(self.my_summary_value)) / np.std(self.my_summary_value)
        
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
        
        # Only include responsive cells in the summary plot
        if np.any(self.index_responsive_cells):
            histogram_data = self.my_summary_value[self.index_responsive_cells]
        else:
            histogram_data = np.array([0])
            
        self.my_summary_plot = HistogramData(
            data=histogram_data,
            file_name="my_summary_plot",
        )
    
    @property
    def nwb_dict_all(self) -> dict:
        """Return complete NWB dictionary for all properties"""
        nwb_dict = {}
        
        # Add core properties
        # ...existing code here...
        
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
        if hasattr(self, "ncells_responsive") and self.ncells_responsive is not None:
            nwb_dict["ncells_responsive"] = self.ncells_responsive
            
        return nwb_dict
```

#### Step 4.1.3: Update NWB Schema
Add your experiment-specific data types to the NWB schema:

```python
# studio/app/optinist/core/nwb/oristat.py

# Define types for experiment-specific analysis
EXPERIMENT_ANALYSIS_TYPES = {
    "experiment_metric": ("float", (None,)),
    # Add other experiment-level metrics
}

# Define types for visualization properties
EXPERIMENT_ANALYSIS_PROPS = {
    "experiment_summary": ("float", (None,)),
    # Add other visualization properties
}

# Update oristat_ext definition
oristat_ext = NWBGroupSpec(
    datasets=[
        # ... existing datasets ...
        *get_dataset_list(EXPERIMENT_ANALYSIS_TYPES),
        *get_dataset_list(EXPERIMENT_ANALYSIS_PROPS),
    ],
    # ... existing properties ...
)
```

#### Step 4.1.4: Register Analysis in Component Registry
Register your analysis function in the component registry:

```python
# studio/app/optinist/wrappers/expdb/__init__.py

from studio.app.optinist.wrappers.expdb.my_experiment_analysis import my_experiment_analysis

expdb_wrapper_dict = {
    "expdb": {
        # ... existing entries ...
        
        "preset_components": {
            # ... existing components ...
            "my_experiment_analysis": {
                "function": my_experiment_analysis,
                "conda_name": "expdb",
            },
        },
    },
}
```

#### Step 4.1.5: Integrate with Batch Processing
Add a method to generate experiment-specific visualizations in the batch unit:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_experiment_analysis(self, stat_data, cnmf_info):
    """Run experiment-level analysis and save visualizations"""
    self.logger_.info("process 'generate_experiment_analysis' start.")
    
    # Get parameters
    params = get_default_params("my_experiment_analysis")
    
    # Run analysis function
    analysis_result = my_experiment_analysis(
        stat=stat_data,
        cnmf_info=cnmf_info,
        output_dir=self.raw_path.output_dir,
        params=params,
        nwbfile=self.nwbfile,
    )
    
    # Update NWB file with experiment data
    self.nwbfile.update(analysis_result["nwbfile"])
    
    # Save plots for each path
    for expdb_path in self.expdb_paths:
        dir_path = expdb_path.plot_dir
        create_directory(dir_path)
        
        # Save visualization objects
        stat_data.experiment_summary.save_plot(dir_path)
    
    self.logger_.info("process 'generate_experiment_analysis' complete.")
```

Call this method from your main processing flow:

```python
def generate_plots_using_cnmf_info(self, stat_data, cnmf_info):
    # ... existing code ...
    
    # Add experiment-specific analysis
    self.generate_experiment_analysis(stat_data, cnmf_info)
    
    # ... rest of the method ...
```

#### Step 4.1.6: Configure Frontend Visualization
Register your experiment-specific visualization in the experiment_graphs.yaml file:

```yaml
# studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml

experiment_summary:
  title: "Experiment Summary"  # Display name in UI
  dir: "plots"                 # Directory containing visualization
  type: "single"               # Standard single-image visualization
```

### 4.2: Generate Cell-Specific Plots

Cell-specific graphs require special handling as they need to be generated for each cell. Here's how to implement them properly:

#### Step 4.2.1: Cell-Specific Visualizations

Cell-specific visualizations are handled differently from experiment-level visualizations since they need to be generated for each detected cell.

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

#### Step 4.2.2: Register Cell Plots in Configuration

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

### 4.3: Multi-Component Visualizations Guide

Multi-component visualizations are a powerful feature in OptiNiSt that allow you to generate and display a series of related images as a single visualization component. This is especially useful for methods like PCA or clustering analysis that produce multiple output components.

#### When to Use Multi-Component Visualizations

Use the multi-component approach when your analysis produces:

- Multiple related images that should be grouped together (e.g., PCA components)
- A series of visualizations that share the same type but differ in parameters
- Component-wise breakdowns of analysis results
- Time series or sequential data visualizations

#### Step 4.3.1: Generate Multiple Image Files with Consistent Naming

First, modify your analysis function to generate multiple PNG files with a consistent naming pattern:

```python
def generate_multi_component_visualization(self, data, output_dir, n_components=5):
    """Generate multiple component visualizations"""
    
    # For each component, generate a separate visualization
    for i in range(n_components):
        # Process this component (for example, PCA components)
        component_data = data[:, i]
        
        # Generate spatial map
        plt.figure(figsize=(8, 6))
        plt.imshow(component_data.reshape(self.height, self.width), cmap='viridis')
        plt.colorbar(label='Weight')
        plt.title(f"Component {i+1} Spatial Map")
        
        # Save spatial component
        spatial_path = join_filepath(
            [output_dir, f"my_component_{i+1}_spatial.png"]
        )
        plt.savefig(spatial_path, bbox_inches="tight", dpi=100)
        plt.close()
        
        # Create thumbnail
        save_thumbnail(spatial_path)
        
        # Generate time course
        plt.figure(figsize=(10, 4))
        plt.plot(self.time_axis, self.time_courses[i], 'k-')
        plt.title(f"Component {i+1} Time Course")
        plt.xlabel("Time (s)")
        plt.ylabel("Amplitude")
        
        # Save time component
        time_path = join_filepath(
            [output_dir, f"my_component_{i+1}_time.png"]
        )
        plt.savefig(time_path, bbox_inches="tight", dpi=100)
        plt.close()
        
        # Create thumbnail
        save_thumbnail(time_path)
```

#### Step 4.3.2: Register Multi-Component Configuration

In your `experiment_graphs.yaml` file, register your visualization with the special `multi` type and a file pattern:

```yaml
# studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml
my_components:
  title: "My Analysis Components"  # Display name in UI
  dir: "plots"                     # Directory containing images
  type: "multi"                    # Specifies multi-component visualization
  pattern: "my_component_*_plot.png"  # Pattern to match files
```

The `pattern` parameter uses glob syntax to match multiple files. Common patterns include:

- `my_component_*_plot.png` - Matches all files with variable content in the middle
- `my_component_[0-9]_plot.png` - Matches only single-digit components
- `my_component_{type}_*.png` - For categorized components

#### Step 4.3.3: Understanding How Multi-Components Are Processed

In the backend, the `get_experiment_urls` function in `expdb.py` handles multi-component visualizations:

```python
def get_experiment_urls(source, exp_dir, params=None):
    result = []
    for key, value in source.items():
        if value.get("type") == "multi":
            # Handle multi-image components
            component_dir = value["dir"]
            pattern = value["pattern"]
            
            # Construct directory path
            dirs = exp_dir.split("/")
            pub_dir = f"{EXPDB_DIRPATH.PUBLIC_EXPDB_DIR}/{dirs[-2]}/{dirs[-1]}/{component_dir}/"
            
            # Find all matching files using the pattern
            component_files = sorted(
                list(
                    set(glob(f"{pub_dir}/{pattern}"))
                    - set(glob(f"{pub_dir}/*.thumb.png"))
                )
            )
            
            # Create a single ImageInfo with all found files
            if component_files:
                urls = [
                    f"{exp_dir}/{component_dir}/{os.path.basename(file)}"
                    for file in component_files
                ]
                thumb_urls = [url.replace(".png", ".thumb.png") for url in urls]
                
                result.append(
                    ImageInfo(urls=urls, thumb_urls=thumb_urls, params=params)
                )
        else:
            # Standard single-image component
            # ...
```

This code finds all matching files and bundles them into a single `ImageInfo` object with multiple URLs.

### 4.3.4: Thumbnail Generation

When saving visualization files, thumbnail generation is **required**, not optional. Thumbnails are critical for UI performance as they're used for preview and navigation in the interface.

```python
save_thumbnail(plot_path)  # After saving with matplotlib
```

#### Step 4.3.5: Batch Processing Integration

The batch processing system involves two key components:

1. **batch_unit.py**: Defines methods for processing individual experiments
2. **batch_runner.py**: Orchestrates the execution of batch units across multiple experiments

When you add visualization methods to `batch_unit.py`, they must be called from within the execution flow. The most common place is in the `generate_plots_using_cnmf_info` method:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_plots_using_cnmf_info(self, stat_data: StatData, cnmf_info: dict):
    self.logger_.info("process 'generate_plots_using_cnmf_info' start.")

    # Existing methods
    pca_results = pca_analysis(...)
    
    # Call your new visualization methods here
    self.generate_my_experiment_analysis(stat_data, cnmf_info)
    
    # Save plots for each path
    for expdb_path in self.expdb_paths:
        create_directory(expdb_path.plot_dir)
        
        # Save your plot objects
        stat_data.my_primary_plot.save_plot(expdb_path.plot_dir)
        stat_data.my_summary_plot.save_plot(expdb_path.plot_dir)

```

Make sure your analysis function is properly integrated with the batch processing system:

```python
def generate_my_multi_component_analysis(self, stat_data, cnmf_info):
    """Generate multiple component visualizations"""
    self.logger_.info("process 'generate_my_multi_component_analysis' start.")
    
    # Get parameters
    params = get_default_params("my_multi_component_analysis")
    
    # Initialize plot directory
    for expdb_path in self.expdb_paths:
        dir_path = expdb_path.plot_dir
        create_directory(dir_path)
    
    # Process data and generate visualizations
    n_components = params.get("n_components", 5)
    
    # For each component, generate a separate visualization
    for i in range(n_components):
        # Process this component
        component_data = process_component(stat_data.my_data, i)
        
        # Generate visualization for this component
        for expdb_path in self.expdb_paths:
            plt.figure()
            plt.plot(component_data)
            plt.title(f"Component {i+1}")
            
            # Save with consistent naming pattern
            component_path = join_filepath(
                [expdb_path.plot_dir, f"my_component_{i+1}_plot.png"]
            )
            plt.savefig(component_path, bbox_inches="tight")
            plt.close()
            
            # Always create thumbnails
            save_thumbnail(component_path)
    
    self.logger_.info("process 'generate_my_multi_component_analysis' complete.")
```

#### Frontend Configuration Examples

In `experiment_graphs.yaml`:

```yaml
my_components_spatial:
  title: "My Components Spatial"
  dir: "plots"
  type: "multi"
  pattern: "my_component_*_spatial.png"

my_components_time:
  title: "My Components Time"
  dir: "plots"
  type: "multi"
  pattern: "my_component_*_time.png"
```

#### Batch Integration Example

In `batch_unit.py`:

```python
def generate_plots_using_data(self, stat_data, additional_info):
    # ...
    # Save plots for each path
    for expdb_path in self.expdb_paths:
        create_directory(expdb_path.plot_dir)
        
        # Generate visualizations with multiple components
        generate_multi_component_visualization(
            scores=stat_data.component_scores,
            explained_variance=stat_data.explained_variance,
            components=stat_data.components,
            roi_masks=additional_info["roi"].data,
            output_dir=expdb_path.plot_dir
        )
```

## 5. Frontend Integration

Once your backend implementation is working correctly, you can integrate your plots into the frontend:

## Complete Frontend Integration

The frontend integration requires updates to configuration files and understanding how visualization data flows to the UI.

### Step 5.1: Register Plots in Configuration Files

Your visualizations need to be registered in the YAML configuration files:

#### For Experiment-Level Visualizations:

Update `studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml`:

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


### 5.4. Note on the Property-Path-Config Connection

To successfully integrate your visualizations with the frontend, you must understand the crucial connection between:

1. **StatData Properties**: The property names in your StatData class (e.g., `my_primary_plot`)
2. **File System Paths**: The paths and filenames where visualizations are saved (e.g., `plots/my_primary_plot.png`)
3. **YAML Configuration Entries**: The entries in `experiment_graphs.yaml` or `cell_graphs.yaml` (e.g., `my_primary_plot: { title: "My Plot", dir: "plots" }`)

These three elements must align precisely:
- The property name and YAML key should match exactly
- The directory in the YAML must match where your files are saved
- The filename should match the pattern expected by the frontend:
  - Experiment graphs: `{property_name}.png`
  - Cell graphs: `{property_name}_{cell_index}.png`
  - Multi-component: Must match the pattern specified in YAML

Misalignment between these elements is the most common cause of visualizations not appearing in the UI.

**Glossary:**
- **CNMF**: A region of interest (ROI) extraction algorithm included in the main workflow.
- **NWB**: Neuroscience Without Borders, a standardized saving framework for neuroscience data.