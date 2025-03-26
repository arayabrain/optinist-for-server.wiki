## 1. Adding plots to Database website.

Add new plots to the database website through simply updating the website configuration files 
* experiment_graphs.yaml
* cell_graphs.yaml

## 2. Website Configuration files
The website configuration files should be placed in the Public Experiments folder (default name: experiments_public)

To update the Experiments page, update this file:
- `experiments_public/view_configs/experiment_graphs.yaml`

To update the Cells page, update this file:
- `experiments_public/view_configs/cell_graphs.yaml`

**Note:** Within the source code there is a separate version of experiment_graphs.yaml and cell_graphs.yaml. If no website configuration files are found at `experiments_public/view_configs/`, then the Database website will use the default values found at:
- `studio/app/optinist/wrappers/expdb/params/experiment_graphs.yaml`  
- `studio/app/optinist/wrappers/expdb/params/cell_graphs.yaml` 

Updates to the website configuration files in the folder `experiments_public/view_configs/` take precedent over the default values.

## 3. Website configuration files syntax

The website configuration files are saved in the `.yaml` format. These can be edited in any text editor.
There are two types of pages on the database website Experiments and Cells. The naming convention differs slightly between these. 

### 3.1. Experiments graphs
Add your experiment-level visualizations using this syntax
```yaml
# For the single file saved at experiments_public/plots/my_primary_plot.png
my_primary_plot:                     # Must match the name of the saved files (my_primary_plot.png)
  title: "My Primary Visualization"  # Display name in the UI
  dir: "plots"                       # Directory where plot is saved (`experiments_public/plots/`)
  type: "single"                     # "single" for one image, "multi" for multiple images

# For the multiple files saved at:
# experiments_public/my_experiments_folder/my_multi_plot_1.png
# experiments_public/my_experiments_folder/my_multi_plot_2.png
my_multi_plot:                      # Must match the name of the saved files (my_multi_plot.png)
  title: "My multi-plots"           # Display name in the UI
  dir: "my_experiments_folder"      # Directory where plot is saved (`experiments_public/my_experiments_folder/`)
  type: "multi"                     # "single" for one image, "multi" for multiple images
  pattern: "my_multi_plot_*.png"    # In the case of multiple images, give the name saving pattern where * is a number

```

### 3.2. Cells graphs
Add your cell-level visualizations using this syntax

```yaml
# For cell plots there is only a single method, which automatically adds all files of a specific pattern:
# experiments_public/cellplots/my_cell_plot_1.png
my_cell_plot:                       # Plots must be saved using the pattern my_cell_plot_*.png
  title: "My Cell Analysis"         # Display name in the UI
  dir: "cellplots"                  # Directory where plot is saved (`experiments_public/cellplots/`)
```

- The saving directory can be freely updated (adding new files) and the website will display these upon refresh
- The saving directory can renamed. If the directory is in `experiments_public` and the name matches the yaml `dir:`, then the images should be found. 
- If images are not displayed on the website, check for naming mismatches in the file name, file naming pattern, directory name. 

## 4. Plot image format

Images are expected to be in .png format

## 5. Thumbnail images
Thumbnails are used for preview and navigation in the interface, therefore are **required** for plots to be uploaded to the Database website. 

Thumbnail images must be saved using the naming pattern
- my_plot.png             # Original image
- my_plot.thumb.png       # Thumbnail image. Saved in the same folder

Thumbnail images produced by batch processing are 128 pixel width images. It is possible to create a thumbnail sized image by simply adjusting the size.
- Mac: Preview > Tools > Adjust Size
- Windows: Photos > Resize image

In batch processing thumbnails are generated using this function
```python
# Where THUMBNAIL_HEIGHT = 128
def save_thumbnail(plot_file):
    with Image.open(plot_file) as img:
        # Calculate new dimensions
        w, h = img.size
        new_width = int(w * (THUMBNAIL_HEIGHT / h))
        # LANCZOS is high-quality downsampling filter
        thumb_img = img.resize((new_width, THUMBNAIL_HEIGHT), Image.Resampling.LANCZOS)
        thumb_img.save(plot_file.replace(".png", ".thumb.png"))
```
