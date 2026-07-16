# Python GIS & OSM Geometry Operations

A Python project demonstrating **fundamental GIS geometry operations** using **OpenStreetMap (OSM)** data. The project uses **OSMnx**, **GeoPandas**, **Shapely**, **Contextily**, and **Matplotlib** to download real-world geographic features and visualize common spatial analysis operations.

Each operation is demonstrated using the **Eiffel Tower (Paris, France)** as the primary study object, making the examples easy to understand and reproduce.

---

## Project Overview

This project illustrates how to perform common geometric operations used in:

- Geographic Information Systems (GIS)
- Spatial Data Science
- Urban Planning
- Remote Sensing
- Geospatial Analysis
- Python GIS Programming

The project automatically downloads building footprints from **OpenStreetMap** and visualizes each spatial operation over a basemap.

---

## Features

This project demonstrates the following GIS operations:

- Buffer
- Centroid
- Convex Hull
- Simplify Geometry
- Envelope (Bounding Box)
- Difference
- Intersection
- Union
- Boundary
- Concave Hull

Each operation includes a visualization over a CartoDB basemap.

---

# Technologies Used

- Python 3.x
- OSMnx
- GeoPandas
- Shapely
- Contextily
- Matplotlib

---

# Python Libraries

```python
osmnx
geopandas
contextily
matplotlib
shapely
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/yourusername/python-gis-geometry-operations.git

cd python-gis-geometry-operations
```

Install the required libraries

```bash
pip install osmnx geopandas contextily matplotlib shapely
```

Or

```bash
pip install -r requirements.txt
```

---

# Project Structure

```
Python-GIS-Geometry-Operations/

│
├── Geometry_Operations.ipynb
├── README.md
├── requirements.txt
└── images/
```

---

# Dataset

The project does **not** require any downloaded datasets.

All spatial data are obtained directly from:

**OpenStreetMap (OSM)**

using the **OSMnx** library.

Example:

```python
eiffel = footprint("Eiffel Tower, Paris, France")
```

---

# Coordinate Reference System

The project uses

```
EPSG:3857
```

(Web Mercator)

This CRS is selected because it is compatible with Contextily basemaps and allows distance-based operations such as buffering.

---

# Geometry Operations

---

## 1. Buffer

Creates a polygon at a specified distance around the original geometry.

Example:

```python
setback = eiffel.buffer(50)
```

Result:

- Creates a 50-meter buffer around the Eiffel Tower footprint.
- Commonly used for setback analysis, proximity analysis, and impact zones.

---

## 2. Centroid

Computes the geometric center of a polygon.

Example

```python
c = eiffel.centroid
```

Applications

- Label placement
- Spatial indexing
- Feature representation

---

## 3. Convex Hull

Creates the smallest convex polygon enclosing all vertices.

Example

```python
hull = convex_hull(pts)
```

Applications

- Home range analysis
- Spatial envelopes
- Bounding geometries

---

## 4. Simplify

Reduces the number of vertices while preserving the general shape.

Example

```python
simple = eiffel.simplify(20)
```

Applications

- Faster rendering
- Reduced storage
- Web mapping

---

## 5. Envelope

Creates the minimum axis-aligned bounding rectangle.

Example

```python
env = eiffel.envelope
```

Applications

- Spatial indexing
- Bounding boxes
- Extent calculations

---

## 6. Difference

Removes one geometry from another.

Example

```python
open_space = park.difference(eiffel)
```

Applications

- Land-use analysis
- Masking
- Spatial subtraction

---

## 7. Intersection

Returns only the overlapping portion of two geometries.

Example

```python
overlap = eiffel.intersection(zone)
```

Applications

- Overlay analysis
- Clipping
- Spatial querying

---

## 8. Union

Combines multiple geometries into one.

Example

```python
merged = park.union(eiffel)
```

Applications

- Parcel merging
- Land-use integration
- Dissolve operations

---

## 9. Boundary

Extracts the outline of a polygon.

Example

```python
edge = eiffel.boundary
```

Applications

- Feature outlines
- Road extraction
- Visualization

---

## 10. Concave Hull

Creates a tighter boundary than a convex hull.

Example

```python
concave = concave_hull(pts, ratio=0.7)
```

Applications

- Accurate shape representation
- Building outlines
- Spatial clustering

---

# Visualization

The project uses:

- GeoPandas
- Matplotlib
- Contextily

to visualize each geometry operation over the **CartoDB Positron** basemap.

---

# Example Workflow

```
Download OSM Data
        │
        ▼
Convert to GeoDataFrame
        │
        ▼
Project to EPSG:3857
        │
        ▼
Perform Geometry Operation
        │
        ▼
Visualize Result
```

---

# Learning Objectives

After completing this project, you will understand:

- Working with OpenStreetMap data
- Downloading GIS data using OSMnx
- Coordinate Reference Systems (CRS)
- Spatial geometry operations
- Polygon analysis
- Geospatial visualization
- GIS programming using Python

---

# Applications

The demonstrated techniques are useful in:

- GIS Analysis
- Urban Planning
- Smart Cities
- Remote Sensing
- Transportation Planning
- Environmental Analysis
- Site Suitability Analysis
- Spatial Data Science
- Geospatial Machine Learning

---

# Future Improvements

Possible future enhancements include:

- Distance analysis
- Spatial Join
- Voronoi polygons
- Thiessen polygons
- Nearest Neighbor Analysis
- Network Analysis
- Route Optimization
- Raster operations
- Spatial Statistics
- Interactive maps using Folium
- Web GIS visualization

---

# References

- OSMnx Documentation
  https://osmnx.readthedocs.io/

- GeoPandas Documentation
  https://geopandas.org/

- Shapely Documentation
  https://shapely.readthedocs.io/

- Contextily Documentation
  https://contextily.readthedocs.io/

- OpenStreetMap
  https://www.openstreetmap.org/

---

# License

This project is intended for educational and learning purposes.

---

# Author

**Zargham Khan**

MS Remote Sensing & GIS

Python | GIS | Remote Sensing | Spatial Data Science | GeoAI