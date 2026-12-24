# Mouse Cortical Projection Explorer

![Mouse Cortical Projection Explorer](images/screenshot.png)

[**Open the explorer**](https://jsiegle.github.io/cortical-projection-explorer/)

## How to use

1. **Select sources.** Click a hexagon on the cortical flatmap, or drag from an unselected hexagon to add tiles or from a selected one to erase them. **Add by area** selects every hexagon that overlaps an area, so the selection may include neurons from neighboring areas.
2. **Filter cell types.** Choose any combination of intratelencephalic (IT), extratelencephalic (ET), and corticothalamic (CT) neurons. The **Selection** panel shows the matching neuron count.
3. **Choose a target.** Under **Terminal locations**, search by acronym, name, or Allen Mouse Common Coordinate Framework (CCF) ID. For example, enter `TH`, `Thalamus`, or `549` to select the entire thalamus.
4. **Compare projections.** Each point represents an axon terminal in the sagittal, coronal, and horizontal views. Set **Color by** to **Hexagon ID** on the flatmap to match source colors to terminal colors. The crosshair marks the coordinate-wise median of all matching terminals.
5. **Download coordinates.** Choose a depth in **Source hexagon CCF coordinates**, then click **Download coordinates** in the Selection panel. The file `isocortex-coordinates.json` includes your selection, source coordinates at that depth, terminal counts, and target medians for all terminals together and for each source hexagon.

## Reading the coordinates

Coordinates are rounded to the nearest micrometer. The axes are anterior–posterior (x), dorsal–ventral (y), and medial–lateral (z). Reconstructions are mirrored so that all cell bodies lie in the left hemisphere. Both hemispheres are shown, with the midline at z = 5,700 µm.

Each terminal contributes equally to the pooled median. For bilateral projections, the median can fall between groups of terminals. Missing layers and medians with no matching terminals appear as `null` in the download.

Open **Data sources** in the title bar for dataset counts, links to the original reconstructions, and credits.
