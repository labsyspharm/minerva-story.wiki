# Infovis Charts
Minerva allows adding interactive charts to story points. These visualizations give the viewer additional data statistics. In the current version, the user can choose between bar charts, matrices, and scatterplots. The charts can be linked to the image space. User interactions within the chart can trigger overlays, panning and zooming, as well as pointing to specific cells and regions in the image browser.

# Scatterplot

The scatterplot chart allows showing any two metric dimensions up to a few thousand data points. Users can define colors, labels, and axes descriptions, as well as an introductory text. The screenshot below shows a U-Map projection where colors and labels are set according to cell phenotypes. Hovering over the data points reveals additional information that can be specified. Clicking on a data point can trigger a zooming/panning event and an arrow glyph to show the cell's position in the image.

![image](https://user-images.githubusercontent.com/31503434/77563097-36661c00-6e97-11ea-9452-79ce506a635a.png)

Chart creation is not yet part of the authoring tool but authors can easily add a chart to the yaml file that contains the story descriptions.

```
- Name: UMAP
    Group: Structural Components    
      Audio: /assets/audio/speech_20190918201156545.mp3
      VisScatterplot:
        data: /assets/visdata/LUNG_3_UMAP_data_20200218.csv
        clusters:
          labels: Tumor,Other,Immune,Stromal
          colors: e41a1c, 377eb8, 4daf4a, 984ea3
          reorder: Tumor,Stromal,Immune,Other
        axes:
          x: UMAP_D1
          y: UMAP_D2
      Description: Description here</code>
```

# Matrix

The matrix chart allows to plot aggregated channel information and groups such as phenotype clusters against each other and to visualize correlations. Charts adapt automatically to the number of rows and columns in the dataset. Click events on a matrix column, e.g., `CD45`, can trigger to show a respective image overlay.

![image](https://user-images.githubusercontent.com/31503434/77568320-d07d9280-6e9e-11ea-82ad-8fb6ae237bd1.png)

Chart creation is not yet part of the authoring tool but authors can easily add a chart to the yaml file that contains the story descriptions.

```
- Name: K-means Clustering
      Group: Structural Components
      Audio: /assets/audio/speech_20190918201156545.mp3
      VisMatrix: /assets/visdata/clust4hpdat_LUNG-3-PR.csv
      VisBarChart: /assets/visdata/cellCounts.csv
      clusters:
        labels: Tumor,Other,Immune,Stromal
        colors: e41a1c,377eb8,4daf4a,984ea3
        reorder: Tumor,Stromal,Immune,Other
      axes:
        x: KERATIN
        y: CD45
      Description: |
        When single cells are clustered based on their expression of `Keratin`, `a-SMA`, and `CD45` 
        using the k-means algorithm, the cells fall into four cardinal clusters `:` 
        1) A cluster of tumor cells with high keratin expression, 
        2) a cluster of stromal cells with high `a-SMA` expression, 
        3) a cluster of immune cells with high `CD45` expression, and 
        4) a cluster of cells with low expression of all three markers.
```
# Barchart

# Extensions