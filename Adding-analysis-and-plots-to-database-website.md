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

Here's an example of a YAML parameter file for a visualization analysis:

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
# 3. Visualization Types

There are 3 main types of visualization that will be covered:

- Experiment-Level Visualizations
- Cell-Level Visualizations
- Multi-plot Visualizations

## 3.1. Experiment-Level Visualizations

Before creating specific files, you should understand the basic components needed:

1. A Python module containing your analysis algorithm
2. A YAML parameter file defining configurable parameters
3. Registration in the component registry
4. Updates to the StatData class to store and process your data
5. NWB schema updates to ensure proper data storage

Experiment-level visualizations process data from the entire experiment to create summaries, metrics, and insights that apply to the complete dataset.

### 3.1.1. Analysis Function Structure

Create a single analysis function that handles experiment-wide data processing:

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
    stat: StatData,
    cnmf_info: dict,
    output_dir: str,
    params: dict = None,
    **kwargs
) -> dict:
    """
    Implement experiment-level analysis and visualization
    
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
    # Get fluorescence data for entire experiment
    fluorescence = cnmf_info["fluorescence"].data
    
    # Set default parameters if none provided
    if params is None:
        params = {
            "threshold": 0.5,
            "min_value": 0,
            "max_value": 1,
        }
    
    # Process experiment-wide data
    experiment_metric = np.mean(fluorescence, axis=0)  # Mean across all cells
    experiment_metric_normalized = (experiment_metric - np.min(experiment_metric)) / (np.max(experiment_metric) - np.min(experiment_metric))

    
    # Store results in StatData object
    stat.experiment_metric = experiment_metric
    stat.experiment_metric_normalized = experiment_metric_normalized
    
    # Create visualization data structures
    stat.experiment_summary = LineData(
        data=experiment_metric,
        file_name="experiment_summary"
    )
    
    stat.experiment_histogram = HistogramData(
        data=np.ravel(fluorescence[:, ::10]),  # Subsample for histogram
        file_name="experiment_histogram"
    )

    stat.set_experiment_props()  # Must explicitly call this method
    
    # Return results dictionary
    return {
        "stat": stat,
        "experiment_summary": stat.experiment_summary,
        "experiment_histogram": stat.experiment_histogram,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

### 3.1.2. StatData Class Updates

Add properties to StatData class to store experiment-level metrics:

**Important:** The `set_experiment_props()` method is not called automatically. It must be explicitly called in your analysis function.

```python
# studio/app/optinist/dataclass/stat.py

class StatData(BaseData):
    def __init__(self, data_table=None, **kwargs):
        # ... existing code ...
        
        # Initialize properties for experiment-level analysis
        self.experiment_metric = None
        self.experiment_metric_normalized = None
        self.experiment_summary = None
        self.experiment_histogram = None
    
    def set_experiment_props(self):
        """
        Prepare visualization data objects for experiment-level analysis
        """
        if self.experiment_metric is None:
            return
            
        # Create visualization data objects if they don't exist
        if self.experiment_summary is None:
            self.experiment_summary = LineData(
                data=self.experiment_metric,
                file_name="experiment_summary",
            )
        
        if self.experiment_histogram is None:
            self.experiment_histogram = HistogramData(
                data=np.ravel(self.experiment_metric),
                file_name="experiment_histogram",
            )
    
    @property
    def nwb_dict_experiment(self) -> dict:
        """Return NWB dictionary for experiment-level analysis"""
        nwb_dict = {}
        
        if hasattr(self, "experiment_metric") and self.experiment_metric is not None:
            nwb_dict["experiment_metric"] = self.experiment_metric
        if hasattr(self, "experiment_metric_normalized") and self.experiment_metric_normalized is not None:
            nwb_dict["experiment_metric_normalized"] = self.experiment_metric_normalized
            
        return nwb_dict
```

### 3.1.3. NWB Schema Updates

Add experiment-level data types to the NWB schema:

```python
# studio/app/optinist/core/nwb/oristat.py

# Define types for experiment-level analysis
EXPERIMENT_ANALYSIS_TYPES = {
    "experiment_metric": ("float", (None,)),
    "experiment_metric_normalized": ("float", (None,)),
}

# Update the oristat_ext definition
oristat_ext = NWBGroupSpec(
    doc="oristats",
    datasets=[
        # ... existing datasets ...
        *get_dataset_list(EXPERIMENT_ANALYSIS_TYPES),
    ],
    name="oristats",
    neurodata_type_def="Oristats",
    neurodata_type_inc="NWBContainer",
)
```

### 3.1.4. Batch Processing Integration

Integrate your experiment-level visualizations into the batch processing flow:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_plots_using_cnmf_info(self, stat_data: StatData, cnmf_info: dict):
    self.logger_.info("process 'generate_plots_using_cnmf_info' start.")

    # Existing code for other analyses (PCA, etc.)
    
    # Add experiment-level analysis
    experiment_result = my_new_analysis(
        stat=stat_data,
        cnmf_info=cnmf_info,
        output_dir=self.raw_path.output_dir,
        params=get_default_params("my_new_analysis"),
        nwbfile=self.nwbfile,
    )
    
    # Update NWB file
    self.nwbfile.update(experiment_result["nwbfile"])
    
    # Save visualization files for each path
    for expdb_path in self.expdb_paths:
        dir_path = expdb_path.plot_dir
        create_directory(dir_path)
        
        # Save visualization objects
        stat_data.experiment_summary.save_plot(dir_path)
        stat_data.experiment_histogram.save_plot(dir_path)
```

### 3.1.5. Frontend Configuration

Register your experiment-level visualizations in `experiment_graphs.yaml`:

```yaml
# studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml

experiment_summary:
  title: "Experiment Summary"  # Display name in UI
  dir: "plots"                 # Directory containing visualization
  type: "single"               # Standard single-image visualization

experiment_histogram:
  title: "Data Distribution"
  dir: "plots"
  type: "single"
```

### 3.1.6. Key Points for Experiment-Level Visualizations

- Experiment-level visualizations process data from the entire experiment
- They typically produce summary statistics, distributions, or overall metrics
- Always store results in the StatData object using clear property names
- Include NWB schema updates for proper data storage
- Register visualizations in `experiment_graphs.yaml` for frontend display
- Save visualization files to the `plots` directory by default
## 3.2. Cell-Specific Visualizations

Cell-specific visualizations are generated individually for each detected cell, providing detailed analysis of single-cell properties and behavior.

#### 3.1.1. Cell-Specific Analysis Function

Your main analysis function can also process cell-specific data:

```python
# studio/app/optinist/wrappers/expdb/my_new_analysis.py

def my_new_analysis(
    stat: StatData,
    cnmf_info: dict,
    output_dir: str,
    params: dict = None,
    **kwargs
) -> dict:
    """
    Also handle cell-specific metrics and visualizations
    """
    # ... existing experiment-level code ...
    
    # Process individual cell data
    fluorescence = cnmf_info["fluorescence"].data
    ncells = fluorescence.shape[0]
    
    # Initialize arrays for cell-specific metrics
    cell_peak_values = np.zeros(ncells)
    cell_mean_values = np.zeros(ncells)
    
    # Calculate metrics for each cell
    for i in range(ncells):
        cell_data = fluorescence[i, :]
        cell_peak_values[i] = np.max(cell_data)
        cell_mean_values[i] = np.mean(cell_data)
    
    # Store cell-specific metrics in StatData
    stat.cell_peak_values = cell_peak_values
    stat.cell_mean_values = cell_mean_values
    
    # Note: Cell-specific visualizations are typically generated
    # in a separate method in batch_unit.py, not here
    
    # Return updated results
    return {
        "stat": stat,
        # ... other outputs ...
    }
```

## 3.2. Cell-Specific Visualizations

Cell-specific visualizations are generated individually for each detected cell, providing detailed analysis of single-cell properties and behavior.

### 3.2.1. Cell-Specific Analysis Function

Your main analysis function can also process cell-specific data:

```python
# studio/app/optinist/wrappers/expdb/my_new_analysis.py

def my_new_analysis(
    stat: StatData,
    cnmf_info: dict,
    output_dir: str,
    params: dict = None,
    **kwargs
) -> dict:
    """
    Also handle cell-specific metrics and visualizations
    """
    # ... existing experiment-level code ...
    
    # Process individual cell data
    fluorescence = cnmf_info["fluorescence"].data
    ncells = fluorescence.shape[0]
    
    # Initialize arrays for cell-specific metrics
    cell_peak_values = np.zeros(ncells)
    cell_mean_values = np.zeros(ncells)
    
    # Calculate metrics for each cell
    for i in range(ncells):
        cell_data = fluorescence[i, :]
        cell_peak_values[i] = np.max(cell_data)
        cell_mean_values[i] = np.mean(cell_data)
    
    # Store cell-specific metrics in StatData
    stat.cell_peak_values = cell_peak_values
    stat.cell_mean_values = cell_mean_values
    
    # Note: Cell-specific visualizations are typically generated
    # in a separate method in batch_unit.py, not here
    
    # Return updated results
    return {
        "stat": stat,
        # ... other outputs ...
    }
```

### 3.2.2. Specialized Method for Cell Visualizations

For cell-specific visualizations, implement a specialized method in `batch_unit.py`:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_cell_visualizations(self, stat_data: StatData, cnmf_info: dict):
    """Generate visualizations for each individual cell"""
    self.logger_.info("process 'generate_cell_visualizations' start.")
    
    # Create directories for cell plots
    for expdb_path in self.expdb_paths:
        create_directory(join_filepath([expdb_path.output_dir, "cellplots"]))
    
    # Access necessary data
    fluorescence = cnmf_info["fluorescence"].data
    ncells = fluorescence.shape[0]
    
    # Generate a plot for each cell
    for i in range(ncells):
        # Get data for this specific cell
        cell_data = fluorescence[i, :]
        
        # Create and save activity trace plot
        for expdb_path in self.expdb_paths:
            plt.figure(figsize=(10, 4))
            plt.plot(cell_data)
            plt.title(f"Cell {i+1} Activity")
            plt.xlabel("Time")
            plt.ylabel("Fluorescence")
            
            # Save with the required naming pattern: {name}_{cell_index}.png
            plot_path = join_filepath(
                [expdb_path.output_dir, "cellplots", f"cell_activity_{i}.png"]
            )
            plt.savefig(plot_path, bbox_inches="tight")
            plt.close()
            
            # Always create thumbnail for UI performance
            save_thumbnail(plot_path)
            
            # Create another cell-specific visualization (e.g., spectrum)
            plt.figure(figsize=(8, 4))
            spectrum = np.abs(np.fft.fft(cell_data)[:len(cell_data)//2])
            plt.plot(spectrum)
            plt.title(f"Cell {i+1} Spectrum")
            
            spectrum_path = join_filepath(
                [expdb_path.output_dir, "cellplots", f"cell_spectrum_{i}.png"]
            )
            plt.savefig(spectrum_path, bbox_inches="tight")
            plt.close()
            
            # Create thumbnail
            save_thumbnail(spectrum_path)
    
    self.logger_.info("process 'generate_cell_visualizations' complete.")
```

### 3.2.3. StatData Updates for Cell Metrics

Update the StatData class to include cell-specific properties:

```python
# studio/app/optinist/dataclass/stat.py

class StatData(BaseData):
    def __init__(self, data_table=None, **kwargs):
        # ... existing code ...
        
        # Initialize cell-specific metrics
        self.ncells = len(data_table) if data_table is not None else 0
        self.cell_peak_values = np.full(self.ncells, np.NaN)
        self.cell_mean_values = np.full(self.ncells, np.NaN)
        
    @property
    def nwb_dict_cell_metrics(self) -> dict:
        """Return NWB dictionary for cell-specific metrics"""
        nwb_dict = {}
        
        if hasattr(self, "cell_peak_values") and self.cell_peak_values is not None:
            nwb_dict["cell_peak_values"] = self.cell_peak_values
        if hasattr(self, "cell_mean_values") and self.cell_mean_values is not None:
            nwb_dict["cell_mean_values"] = self.cell_mean_values
            
        return nwb_dict
```

### 3.2.4. Integration with Batch Processing

Call your cell visualization method from the main processing flow:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_plots_using_cnmf_info(self, stat_data: StatData, cnmf_info: dict):
    # ... existing experiment-level analysis code ...
    
    # Add cell-specific visualizations
    self.generate_cell_visualizations(stat_data, cnmf_info)
    
    # ... rest of the method ...
```

### 3.2.5. Frontend Configuration

Register your cell-specific visualizations in `cell_graphs.yaml`:

```yaml
# studio/app/config/cell_graphs.yaml

cell_activity:
  title: "Cell Activity Trace"  # Display name in UI
  dir: "cellplots"              # Directory containing cell plots

cell_spectrum:
  title: "Cell Frequency Spectrum"
  dir: "cellplots"
```

### 3.2.6. Important File Naming Convention

For cell-specific visualizations, follow these critical naming conventions:

1. **File naming pattern**: Always use `{name}_{cell_index}.png`
   - Example: `cell_activity_0.png`, `cell_activity_1.png`, etc.
   - The `{name}` part must match the key in `cell_graphs.yaml`
   - The `{cell_index}` is zero-based and matches the cell index in the data

2. **Directory structure**: Save all cell visualizations to the same directory
   - Typically use a dedicated directory like `cellplots/`
   - Must match the `dir` value in the YAML configuration

3. **Thumbnail generation**: Always create thumbnails for all cell visualizations
   - Use: `save_thumbnail(plot_path)`
   - This creates a corresponding `.thumb.png` file

### 3.2.7. Key Points for Cell-Specific Visualizations

- Cell-specific visualizations are generated individually for each cell
- Use a specialized method in `batch_unit.py` to generate cell plots
- Follow strict naming convention: `{name}_{cell_index}.png`
- Always create thumbnails for all cell visualizations
- Save to a dedicated directory (typically `cellplots/`)
- Register in `cell_graphs.yaml` for frontend display



## 3.3. Multi-Component Visualizations

Multi-component visualizations display collections of related images as a single visualization component. This is especially useful for methods like PCA, clustering, or any analysis that produces multiple output components.

### 3.3.1. Multi-Component Analysis Implementation

For multi-component visualizations, your core analysis function remains similar, but the visualization generation is different:

```python
# studio/app/optinist/wrappers/expdb/my_new_analysis.py

def my_new_analysis(
    stat: StatData,
    cnmf_info: dict,
    output_dir: str,
    params: dict = None,
    **kwargs
) -> dict:
    """
    Analysis function with multi-component visualization support
    """
    # ... existing code for general analysis ...
    
    # For multi-component analysis, calculate components
    fluorescence = cnmf_info["fluorescence"].data
    
    # Example: Principal Component Analysis
    from sklearn.decomposition import PCA
    
    # Set default params
    if params is None:
        params = {"n_components": 5}
    
    # Perform component analysis
    n_components = min(params.get("n_components", 5), fluorescence.shape[0])
    pca = PCA(n_components=n_components)
    scores = pca.fit_transform(fluorescence.T)  # time × components
    components = pca.components_  # components × cells
    explained_variance = pca.explained_variance_ratio_ * 100
    
    # Store results in StatData object
    stat.component_scores = scores
    stat.component_weights = components
    stat.component_explained_variance = explained_variance
    
    # Note: Multi-component visualizations are typically generated
    # in a specialized method, not directly here
    
    # Return updated results
    return {
        "stat": stat,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

### 3.3.2. Multi-Component Visualization Generator

Create a specialized method to generate multiple related visualizations with a consistent naming pattern:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_multi_component_visualizations(self, stat_data: StatData, cnmf_info: dict):
    """Generate multiple component visualizations"""
    self.logger_.info("process 'generate_multi_component_visualizations' start.")
    
    # Skip if no component data
    if not hasattr(stat_data, 'component_scores') or stat_data.component_scores is None:
        return
        
    # For each path (raw and public)
    for expdb_path in self.expdb_paths:
        # Initialize plot directory
        dir_path = expdb_path.plot_dir
        create_directory(dir_path)
        
        # Get component data
        scores = stat_data.component_scores
        components = stat_data.component_weights
        explained_variance = stat_data.component_explained_variance
        n_components = min(5, scores.shape[1])  # Limit to 5 components for visualization
        
        # First create summary visualization for explained variance
        plt.figure(figsize=(10, 6))
        plt.bar(range(1, len(explained_variance) + 1), explained_variance)
        plt.xlabel('Component')
        plt.ylabel('Explained Variance (%)')
        plt.title('Component Explained Variance')
        plt.tight_layout()
        
        # Save summary plot
        variance_path = join_filepath([dir_path, "component_variance.png"])
        plt.savefig(variance_path, bbox_inches="tight")
        plt.close()
        save_thumbnail(variance_path)
        
        # Create visualizations for each component
        for i in range(n_components):
            # 1. Generate time course plot for this component
            plt.figure(figsize=(10, 4))
            plt.plot(scores[:, i])
            plt.title(f"Component {i+1} Time Course")
            plt.xlabel("Time")
            plt.ylabel("Score")
            
            # Save with consistent naming pattern for multi-component collection
            time_path = join_filepath([dir_path, f"component_{i+1}_time.png"])
            plt.savefig(time_path, bbox_inches="tight")
            plt.close()
            save_thumbnail(time_path)
            
            # 2. Generate weights/contribution plot for this component
            plt.figure(figsize=(10, 4))
            plt.bar(range(len(components[i])), components[i])
            plt.title(f"Component {i+1} Cell Weights")
            plt.xlabel("Cell Index")
            plt.ylabel("Weight")
            
            # Save with consistent naming pattern
            weights_path = join_filepath([dir_path, f"component_{i+1}_weights.png"])
            plt.savefig(weights_path, bbox_inches="tight")
            plt.close()
            save_thumbnail(weights_path)
            
            # 3. Generate spatial map if ROI data is available
            roi_masks = cnmf_info.get("cell_roi", {}).get("data", None)
            if roi_masks is not None and hasattr(roi_masks, "shape"):
                try:
                    # Create spatial map for this component
                    component_map = np.zeros(roi_masks.shape[:2])
                    
                    # Map component weights to spatial locations
                    for cell_idx, weight in enumerate(components[i]):
                        if cell_idx < roi_masks.shape[2]:
                            mask = roi_masks[:, :, cell_idx] > 0
                            component_map[mask] = weight
                    
                    # Visualize spatial map
                    plt.figure(figsize=(8, 8))
                    plt.imshow(component_map, cmap='coolwarm')
                    plt.colorbar(label='Weight')
                    plt.title(f"Component {i+1} Spatial Map")
                    
                    # Save with consistent naming pattern
                    spatial_path = join_filepath([dir_path, f"component_{i+1}_spatial.png"])
                    plt.savefig(spatial_path, bbox_inches="tight")
                    plt.close()
                    save_thumbnail(spatial_path)
                except Exception as e:
                    self.logger_.warning(f"Failed to create spatial map for component {i+1}: {e}")
    
    self.logger_.info("process 'generate_multi_component_visualizations' complete.")
```

### 3.3.3. StatData Updates for Components

Update the StatData class to include component properties:

```python
# studio/app/optinist/dataclass/stat.py

class StatData(BaseData):
    def __init__(self, data_table=None, **kwargs):
        # ... existing code ...
        
        # Initialize component analysis properties
        self.component_scores = None
        self.component_weights = None
        self.component_explained_variance = None
    
    @property
    def nwb_dict_components(self) -> dict:
        """Return NWB dictionary for component analysis"""
        nwb_dict = {}
        
        if hasattr(self, "component_scores") and self.component_scores is not None:
            nwb_dict["component_scores"] = self.component_scores
        if hasattr(self, "component_weights") and self.component_weights is not None:
            nwb_dict["component_weights"] = self.component_weights
        if hasattr(self, "component_explained_variance") and self.component_explained_variance is not None:
            nwb_dict["component_explained_variance"] = self.component_explained_variance
            
        return nwb_dict
```

### 3.3.4. Integration with Batch Processing

Call your multi-component visualization method from the main processing flow:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_plots_using_cnmf_info(self, stat_data: StatData, cnmf_info: dict):
    # ... existing code for experiment-level and cell-specific analyses ...
    
    # Add multi-component visualizations
    self.generate_multi_component_visualizations(stat_data, cnmf_info)
    
    # ... rest of the method ...
```

### 3.3.5. Frontend Configuration

Register your multi-component visualizations in `experiment_graphs.yaml`:

```yaml
# studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml

component_variance:
  title: "Component Explained Variance"
  dir: "plots"
  type: "single"

component_time_courses:
  title: "Component Time Courses"
  dir: "plots"
  type: "multi"
  pattern: "component_*_time.png"

component_weights:
  title: "Component Cell Weights"
  dir: "plots"
  type: "multi"
  pattern: "component_*_weights.png"

component_spatial_maps:
  title: "Component Spatial Maps"
  dir: "plots"
  type: "multi"
  pattern: "component_*_spatial.png"
```

### 3.3.6. Understanding Multi-Component Pattern Matching

The key to multi-component visualizations is the pattern matching in the configuration:

1. **The `type: "multi"` setting**: Tells the frontend to display multiple related images
2. **The `pattern` parameter**: Uses glob syntax to match multiple files:
   - `component_*_time.png` - Matches all time course files
   - `component_[0-9]_weights.png` - Matches single-digit component weights
   - `component_{1..5}_spatial.png` - For indexed components

The frontend will display all matching files as a carousel or similar interface under a single tab.

### 3.3.7. Consistent Naming Patterns

For multi-component visualizations, use consistent naming patterns:

1. **Prefix + index + type**: Use a structure like `{prefix}_{index}_{type}.png`
   - Example: `component_1_time.png
   - This allows grouping by both component index and visualization type

2. **Match pattern carefully**: Ensure your filenames will match the pattern in YAML
   - Test your patterns with `glob.glob()` if unsure
   - Avoid overlapping patterns that might match the same files

### 3.3.8 Key Points for Multi-Component Visualizations

- Multi-component visualizations display collections of related images
- Use consistent naming patterns with component indices
- Configure with `type: "multi"` and appropriate `pattern` in YAML
- Generate summary visualizations (like explained variance) separately
- Create specialized methods for generating component visualizations
- Always create thumbnails for all visualizations
- Can be applied at both experiment level and cell level


## 4. Integration and Implementation Guide

This section provides guidance on implementing your visualizations into the OptiNiSt system, covering file structure, parameter setup, and the complete workflow.

### 4.1. Complete File Structure

When adding new visualizations, you'll need to modify these files:

#### 4.1.1. New Files to Create

- `studio/app/optinist/wrappers/expdb/my_new_analysis.py` - Your analysis implementation
- `studio/app/optinist/wrappers/expdb/params/my_new_analysis.yaml` - Parameters for your analysis

#### 4.1.2. Existing Files to Modify

- `studio/app/optinist/dataclass/stat.py` - Add properties and visualization methods
- `studio/app/optinist/core/nwb/oristat.py` - Update NWB schema with new data types
- `studio/app/optinist/core/expdb/batch_unit.py` - Add methods to generate visualizations
- `studio/app/optinist/wrappers/expdb/analyze_stats.py` - Integrate your analysis into the pipeline
- `studio/app/optinist/wrappers/expdb/__init__.py` - Register your analysis in the registry
- `studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml` - Register experiment visualizations
- `studio/app/config/cell_graphs.yaml` - Register cell-specific visualizations

### 4.2. NWB Schema Updates

Adding data to the NWB schema allows proper saving and loading of your analysis results.

```python
# studio/app/optinist/core/nwb/oristat.py

# Define your data types with appropriate shapes
MY_NEW_ANALYSIS_TYPES = {
    "experiment_metric": ("float", (None,)),        # 1D array
    "cell_peak_values": ("float", (None,)),         # 1D array of size ncells
    "component_scores": ("float", (None, None)),    # 2D array
}

# Add to the existing schema
oristat_ext = NWBGroupSpec(
    doc="oristats",
    datasets=[
        # ... existing datasets ...
        *get_dataset_list(MY_NEW_ANALYSIS_TYPES),
    ],
    name="oristats",
    neurodata_type_def="Oristats",
    neurodata_type_inc="NWBContainer",
)
```

### 4.3. Single Analysis Function Pattern

Use a single analysis function even if it handles multiple visualization types:

```python
# studio/app/optinist/wrappers/expdb/my_new_analysis.py

def my_new_analysis(
    stat: StatData,
    cnmf_info: dict,
    output_dir: str,
    params: dict = None,
    **kwargs
) -> dict:
    """
    Unified analysis function that handles all visualization types
    
    Parameters
    ----------
    stat : StatData
        The statistics data object to update
    cnmf_info : dict
        Dictionary containing CNMF output data
    output_dir : str
        Output directory for results
    params : dict, optional
        Parameters for the analysis
    
    Returns
    -------
    dict
        Dictionary of outputs including updated stat object
    """
    # Load default parameters if not provided
    if params is None:
        params = {
            "n_components": 5,
            "threshold": 0.5
        }
    
    # Get data from inputs
    fluorescence = cnmf_info["fluorescence"].data
    ncells = fluorescence.shape[0]
    
    # 1. Process experiment-level metrics
    experiment_metric = np.mean(fluorescence, axis=0)
    stat.experiment_metric = experiment_metric
    
    # 2. Process cell-specific metrics
    cell_peak_values = np.zeros(ncells)
    for i in range(ncells):
        cell_peak_values[i] = np.max(fluorescence[i, :])
    stat.cell_peak_values = cell_peak_values
    
    # 3. Multi-component analysis (e.g., PCA)
    from sklearn.decomposition import PCA
    n_components = min(params.get("n_components", 5), ncells)
    pca = PCA(n_components=n_components)
    scores = pca.fit_transform(fluorescence.T)
    components = pca.components_
    explained_variance = pca.explained_variance_ratio_ * 100
    
    stat.component_scores = scores
    stat.component_weights = components
    stat.component_explained_variance = explained_variance
    
    # Return results
    return {
        "stat": stat,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

### 4.4. Complete Integration with analyze_stats.py

Add your analysis to the main pipeline:

```python
# studio/app/optinist/wrappers/expdb/analyze_stats.py

from studio.app.optinist.wrappers.expdb.my_new_analysis import my_new_analysis

def analyze_stats(
    expdb: ExpDbData, output_dir: str, params: dict = None, **kwargs
) -> dict:
    # The existing analysis chain
    stat = stat_file_convert(expdb, output_dir, params).get("stat")
    stat = anova1_mult(stat, output_dir, params).get("stat")
    stat = vector_average(stat, output_dir, params).get("stat")
    stat = curvefit_tuning(stat, output_dir, params).get("stat")
    
    # Add your new analysis
    # Note: You need to pass cnmf_info from kwargs or other source
    cnmf_info = kwargs.get("cnmf_info", {})
    stat = my_new_analysis(stat, cnmf_info, output_dir, params).get("stat")
    
    # Update the return dictionary
    return {
        "stat": stat,
        "tuning_curve": stat.tuning_curve,
        # Add your new properties here
        "experiment_summary": stat.experiment_summary,
        "nwbfile": {NWBDATASET.ORISTATS: stat.nwb_dict_all},
    }
```

### 4.5. Registration in Component Registry

Register your analysis in the component registry:

```python
# studio/app/optinist/wrappers/expdb/__init__.py

from studio.app.optinist.wrappers.expdb.my_new_analysis import my_new_analysis

expdb_wrapper_dict = {
    "expdb": {
        # ... existing entries ...
        
        "preset_components": {
            # ... existing components ...
            "my_new_analysis": {
                "function": my_new_analysis,
                "conda_name": "expdb",
            },
        },
    },
}
```

### 4.6. Complete Batch Unit Implementation

The batch unit class needs methods for generating different visualization types:

```python
# studio/app/optinist/core/expdb/batch_unit.py

def generate_plots_using_cnmf_info(self, stat_data: StatData, cnmf_info: dict):
    """
    Main entrypoint for visualization generation
    """
    self.logger_.info("process 'generate_plots_using_cnmf_info' start.")
    
    # Run your analysis
    my_analysis_results = my_new_analysis(
        stat=stat_data,
        cnmf_info=cnmf_info,
        output_dir=self.raw_path.output_dir,
        params=get_default_params("my_new_analysis"),
        nwbfile=self.nwbfile,
    )
    
    # Update NWB file
    self.nwbfile.update(my_analysis_results["nwbfile"])
    
    # Generate different visualization types
    self.generate_experiment_visualizations(stat_data)
    self.generate_cell_visualizations(stat_data, cnmf_info)
    self.generate_multi_component_visualizations(stat_data, cnmf_info)
    
    self.logger_.info("process 'generate_plots_using_cnmf_info' complete.")

def generate_experiment_visualizations(self, stat_data: StatData):
    """Generate experiment-level visualizations"""
    # ... implementation from previous examples ...

def generate_cell_visualizations(self, stat_data: StatData, cnmf_info: dict):
    """Generate cell-specific visualizations"""
    # ... implementation from previous examples ...

def generate_multi_component_visualizations(self, stat_data: StatData, cnmf_info: dict):
    """Generate multi-component visualizations"""
    # ... implementation from previous examples ...
```

### 4.7. Configuration Files for Frontend Display

Your configuration determines how visualizations appear in the frontend:

#### 4.7.1. Experiment-Level Visualizations

```yaml
# studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml
experiment_summary:
  title: "Experiment Summary"
  dir: "plots"
  type: "single"
```

#### 4.7.2. Cell-Specific Visualizations

```yaml
# studio/app/config/cell_graphs.yaml
cell_activity:
  title: "Cell Activity Trace"
  dir: "cellplots"
```

#### 4.7.3. Multi-Component Visualizations

```yaml
# studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml
component_time_courses:
  title: "Component Time Courses"
  dir: "plots"
  type: "multi"
  pattern: "component_*_time.png"
```

### 4.8. Full Implementation Workflow

1. **Define analysis function**:
   - Create `my_new_analysis.py` with a single analysis function
   - Calculate metrics and store in StatData object

2. **Update StatData class**:
   - Add properties for your metrics
   - Add NWB dictionary methods

3. **Update NWB schema**:
   - Define data types for your metrics

4. **Create visualization methods**:
   - Implement methods for different visualization types in batch_unit.py
   - Generate and save PNG files

5. **Register analysis**:
   - Add to component registry in __init__.py

6. **Configure frontend display**:
   - Add entries to experiment_graphs.yaml and/or cell_graphs.yaml

7. **Integrate with pipeline**:
   - Add to analyze_stats.py

### 4.9. Testing Your Implementation

1. **Run a batch job** processing an experiment
2. **Check output directories** for your PNG files
3. **Verify thumbnails** are created
4. **Check database web UI** to confirm visualizations appear
5. **Troubleshoot** if needed:
   - Check file paths and naming conventions
   - Inspect browser console for 404 errors
   - Verify YAML configuration matches file structure

### 4.10. Property-Path-Config Connection

The critical connection that must be maintained:

1. **StatData Properties**: The property names in your StatData class
2. **File System Paths**: The paths and filenames where visualizations are saved
3. **YAML Configuration**: The entries in YAML configuration files

These three elements must align precisely for successful integration.

### 4.11. Understanding the Frontend Data Flow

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


## 5. Testing Your Frontend Integration

To test if your visualization appears correctly:

1. Run a batch job processing an experiment
2. Check that your PNG files are generated in the correct directories
3. Verify that thumbnails (with `.thumb.png` extension) are also created
4. Use the database web UI to view the experiment and confirm your plots appear in the interface

If your visualizations don't appear:
- Check browser developer tools for 404 errors (incorrect paths)
- Verify that your plot names in code match those in the YAML configuration
- Ensure your plots are being saved to the correct directories with correct filenames


### 5.1. Note on the Property-Path-Config Connection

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