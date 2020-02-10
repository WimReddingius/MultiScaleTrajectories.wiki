For context on the algorithms and techniques described below, see [our paper](https://www.sciencedirect.com/science/article/pii/S0925772120300146).

# Algorithm types and implementations

- `Single Trajectory Multi-Scale Simplification`: simplifying an input curve at various levels of details using a given set of error criteria.
  - `H - Optimal - Cubic`. progressive. Optimal progressive simplification algorithm using weighted Imai-Iri simplification.
  - `H - Optimal - Quartic`. progressive. A slower version of the optimal progressive simplification algorithm, which uses a separate run of Dijkstra's algorithm for computing the shortcut weight of every shortcut on every scale, as opposed to running Dijkstra only once for every shortcut sharing the same source node.
  - `H - Imai Iri Bottom Up`. Progressive simplification heuristic using Imai-Iri which starts at the finest scale, and restricts simplification of the next (coarser) scale to strictly contain a subset of the resulting simplification to ensure the resulting simplification is progressive.
  - `H - Imai Iri Bottom Up - Cao`. The same simplification heuristic, but ensures that the resulting simplification is progressive by re-using the simplification of the previous (finer) scale as input for the simplification of the next (coarser) scale (as proposed by Cao et al.). Faster, but will not guarantee that the simplification holds to the error criterion.
  - `H - Imai Iri Top Down`. A similar heuristic which instead starts at the coarsest scale, and for each edge `(pi, pj)` in the resulting simplification, recursively computes a simplification on the next (finer) scale between `pi` and `pj` which are then concatenated together.
  - `H - Douglas Peucker Bottom Up`. Similar bottom-up heuristic as with Imai-Iri, but replaces the simplification sub-routine with the heuristic by Douglas and Peucker. This algorithm also re-uses the resulting simplifications as input for simplifying at the next scale (Cao et al.), but unlike `H - Imai Iri Bottom Up - Cao`, this algorithm does not drop compliance with the error criterion due to the nature of the Douglas-Peucker heuristic.
  - `H - Douglas Peucker Top Down`. Similar top-down heuristic as with Imai-Iri, but replaces the simplification sub-routine with the heuristic by Douglas and Peucker.
  - `Imai-Iri`. Non-progressive simplification using Imai-Iri, where each scale is simplified independently. Acts as a baseline.

  For each of these algorithms except for the ones using Douglas-Peucker, it is possible to configure how the shortcut graphs are computed and how shortest paths are found in them. The configuration options are in line with the configuration options outlined below.
  
- `Shortcut finding - Multi Scale`: finding all sets of shortcuts given a set of errors. All algorithms listed below use the Hausdorff distance as error measure.
  - `Brute force`. Naive implementation which explicitly calculates the Hausdorff distance for each shortcut independently.
  - `Chin Chan`. Chin and Chan's algorithm for constructing the shortcut graph. Commonly used in unison with Imai-Iri when simplifying for the Hausdorff distance.
  - `Convex Hulls`. Uses convex hulls of contiguous sequences of the input curve to incrementally determine the exact Hausdorff distance of every shortcut with a common source node `pi`. This is done using extreme point queries on a left-leaning red-black trees annotated with the point furthest from `pi`.
  - `Convex Hulls - Optimized`. Same algorithm as above, but optimized for construction of an explicit shortcut graph representation per scale. Therefore, the shortcut set builder configuration (see below) is ignored. The same output is generated as a `Simple` shortcut set builder.
   
   The following options are available for each of these algorithms:
     - `Shortcut Set Builder`. This is the means of representing the shortcuts over the various scales.
        - `Simple`. A simple representation which explicitly stores a shortcut graph representation for each scale.
        - `Compact - min level`. Compact representation for reducing memory pressure when simplifying for many scales. For this representation, we use the fact that if a shortcut occurs on scale `x`, it must also occur in all scales `y` where `y > x`, since these scales will allow for a higher error. This representation takes advantage of this by simply maintaining a dictionary which maps each shortcut to the first scale it occurs in.
        - `Compact - min error`. Compact representation which uses a dictionary to map every shortcut to its associated error. This representation is useful if you have many scales, such that for every scale you can trivially determine whether a shortcut is present by checking if the shortcut error stored in the dictionary is smaller than the maximum allowed error of that scale. 

          However, computing the exact error of a shortcut is typically more expensive than determining whether a shortcut is valid for a pre-defined error. Of the shortcut finding algorithms listed above, only `Convex Hulls` allows for computing the exact Hausdorff distance of every shortcut, so only that algorithm can take advantage of this representation.

    - `Shortcut Representation`. The shortcut graph representation that is provided when an interfacing algorithm requests all shortcuts on a given scale.
        - `Graph`. Explicit graph representation with nodes and edges.
        - `Intervals`. Implicit graph representation with a set of intervals `[px, py]` for every point `pi`, such that for any `x <= j <= y`, `(pi, pj)` is a shortcut.
- `Shortcut path finding`: finding the shortest path in a pre-computed set of shortcuts, either represented using a graph:
  - `Graph - BFS.` Breadth-first search.
  - `Graph - Dijkstra`. Dijkstra's algorithm. For the priority queue, the following heap types can be used:
    - `Binomial Heap`
    - `Fibonacci Heap`
    - `Automatic D-ary heap`
    - `4-ary Heap`
    - `Pairing Heap`

  or a set of shortcut intervals:
  
  - `Intervals - BFS`. Breadth-first search.
  - `Intervals - Range Queries`. This algorithm constructs a left-leaning red-black tree where each node `p` is annotated with the next node in a shortest path from `p` to the target node. We then use the shorcut intervals to perform range queries on this tree to find shortest path in expected `O(n log n)` time.

# Input editors

## Trajectory editor
The main input editor used by all algorithm types is the trajectory editor called `Canvas`. This editor allows you to:

- Insert a point into the trajectory by left clicking anywhere on the canvas. Note that the position in the trajectory at which the point is inserted is determined by the 'selected' point. You select a point by left-clicking on it, after which it turns blue. Furthermore, when creating a point it is automatically selected, allowing you to easily construct trajectories by doing a sequence of clicks on the canvas.
- Move a point by holding the left mouse button down on it and moving your mouse.
- Remove a point by right clicking on it.
- Pan the camera over the canvas by holding the right mouse button and moving the mouse.
- Zoom out by scrolling down.
- Zoom in by scrolling up.

If the trajectory coordinates are longitude and latitude coordinates, you can superimpose the trajectory on a map of earth by selecting `Geo` in the top-right.

## Trajectory importer
You can also import a trajectory from a `.csv` file by clicking on the `Import` button. Each row in the `.csv` file is a trajectory coordinate, and the order of the rows determines the order of the points. The columns should be named as follows:

 - `location-long`: longitude coordinate.
 - `location-lat`: latitude coordinate.
 - `individual-local-identifier`: a unique identifier for the trajectory. Useful for having a group of trajectories in the same dataset.

 This format is typically found on [Movebank](https://www.movebank.org), a database containing many animal trajectory datasets.

 After the file is imported, you can select which trajectory you want to import and the following post-processing options:

 - `From: s to: e`: Allows for extracting a range from the imported curve. Defaults to the full extent of the trajectory (`s` = 1 and `e` = curve length).
 - `Downsampling: d`: Lower the granularity of the chosen range. We select the j'th point from the original curve to be the i'th point in the new curve, such that `j = s + floor(((i - 1) * (e - s)) / (d - 1))`.

## Error samplers

### Zoom Aware

The first error sampler focuses on cartographic application, by trying to match every simplification scale to a specific zoom level. We do this by choosing a detail factor `d` between 0 and 1, which is multiplied with the diagonal length `diag` of the bounding box of the input curve to get a baseline. We then take this baseline, and sample errors by scaling back proportional to a zooming factor `z`. The effect is that if we use a zoomable map with the same zooming factor and position the viewport to fit the input curve, we can zoom in and have a separate simplification available at each zooming level. The amount of detail will grow proportional to the zooming factor, such that you will never have too many/few points. We use the following formula to compute each error sample eps_i when simplifying for `m` zoom levels:

`eps_i = (d * diag) / z^{m - i}`

### Shortcut Error
It is also possible to generate a linear distribution of Haudorff distances, that is, a sequence of Hausdorff distances such that the associated amount of shortcuts increases linearly over the scales. This is useful for analysis, because the algorithms using Imai Iri are bounded by both the amount and distribution of the shortcuts.

The Hausdorff error distribution is created by selecting a shortcut error percentile range you wish and clicking `Compute`. The number of errors generated depends on how many are in the error criteria list. To illustrate what this means, let's say you pick a shortcut error percentile range from 25% to 60% and 10 error samples. When you click `Compute`, the Hausdorff distance of all shortcuts of the input trajectory are calculated. These distances are then ordered and the first 25% and last 40% of this list are discarded to obtain the ordered list of shortcut errors from the 25th to the 60th percentile. Then, we extract 10 errors by means of linear sampling, that is, we pick 10 equally spaced items from the start until the end of this list. This ensures a steady increase in the amount of shortcuts for each scale.

Note that `Compute` computes all shortcut errors (which can take a long time) before creating the distribution. If you have already computed a distribution before and you only want to tweak the distribution options, you can click `Redistribute` to quickly recalculate the distribution without recomputing all shortcut errors. Furthermore, after `Compute` is finished, the complete distribution is automatically saved to disk in the same folder as the executable with the name `Error list - [INPUT NAME].json`. This file can be imported at a later point in time using the `Open` button to prevent fully recomputing all shortcut errors.


## Cumulative shortcut graphs
For algorithm type `Shortcut finding - Multi-Scale`, there is an additional checkbox called `Cumulative`. This checkbox determines whether we don't report shortcuts in the output on scale `y` if the same shortcut was already present on scale `x < y`. Checking this box basically renders the output invalid, but is useful for determining how many 'new' shortcuts are introduced at each scale.

## Shortcut graph generator
For algorithm type `Shortcut Path Finding`, you can generate the input shortcuts for a trajectory by specifying an error and clicking `Compute Shortcuts`. You can specify whether you want to compute all shortcuts (`Start to end`) or for a contiguous subsequence of the trajectory (`From x to y`).

# Output Visualization

## Simplifications
There are three different visualization types for visualizing a progressive simplification:

- `Level Trajectory - Canvas`. Basic visualization for showing progressive simplifications which only shows a single simplification at a time. By default, the first simplification shown is that of the lowest scale and thus has the highest detail. You can go to the next (coarser) scale by hitting the up-arrow key, and go the previous (finer) scale by hitting the down-arrow key.
- `Level Trajectory - Geo`. Same as `Level Trajectory - Canvas`, but we superimpose the trajectory on a map of earth. Useful if the trajectory is a real-world movement trajectory.
- `Level Trajectory - Geo - Auto`. Same as `Level Trajectory - Geo`, but instead of manually switching between the scales, this visualization tries to match the simplification scale to the zoom level, given a predefined `Detail` factor. More specifically, this `Detail` factor can be changed to specify how many times you want the simplification error to fit on screen diagonally. For instance, if my detail factor is set to 10 and the map uses a viewport with a diagonal of 80, then it will show the simplification with the lowest detail but with a maximum error of 80 / 10 = 8.

## Shortcut graphs
For algorithm type `Shortcut finding - Multi-Scale`, you can visualize the shortcuts for a trajectory on a grid using the `Colored Grid` visualization type. This shows a grid where each cell at position `(x, y)` shows the color black if shortcut `(px, py)` is a shortcut, and white if it is not. Note that the origin of the grid is at the top-left, and that the grid is mirrored diagonally. Similar to simplification visualizations, you can use the arrow keys to switch between scales.

## Shortcut graph weights

For algorithms `H - Optimal - Cubic` and `H - Optimal - Quartic`, you can visualize the shortcut graph weights using visualization type `Imai Iri Hierarchical - Graph Weights`. This shows the same colored grid as described above, but instead we use colors as a heat map to show the weight of the associated shortcut. The colors are as follows from low to high weight: black, red, yellow, white.
