# Konya Closed Basin boundary (Konya Kapalı Havzası, basin no. 16)

Two versions of the basin boundary. **Use v1 unless you need the detailed outline.**

| | v1 (default) | v2 (detailed) |
|---|---|---|
| Folder | `v1/` | `v2_detailed/` |
| Area (geodesic) | 49,819 km² | 50,220 km² |
| Perimeter | 1,389 km | 1,683 km |
| Vertices | 2,040 | 52,730 |
| Suggested use | Maps, basin averages, clipping | Detailed work near the basin edge |

## Files

- `KKH_v1.shp`, `KKH_v2.shp` (with `.shx`, `.dbf`, `.prj`, `.cpg`): ED50 / UTM zone 36N, EPSG:23036
- `KKH_v1_wgs84.geojson`, `KKH_v2_wgs84.geojson`: WGS 84, EPSG:4326, for web maps, Python and Google Earth Engine

The GeoJSON files were converted from the shapefiles with the "ED50 to WGS 84 (30)" transformation for Türkiye (stated accuracy 2 m).

## Differences between the versions

The boundaries overlap by 98.2% (intersection over union). v2 includes 654 km² that v1 does not, and leaves out 253 km² that v1 includes. The largest single difference, 144 km², is on the southern edge near 32.1° E. Neither version has been checked here against a DEM-derived watershed.

## Notes

- Areas were computed on the International 1924 ellipsoid. `Shape_Area` in the shapefiles is planar and differs slightly.
- Source of the boundaries: to be added.

## Python

```python
import geopandas as gpd

url = "https://raw.githubusercontent.com/Vahdettin-Demir/TurkeyGeoData/main/konya_closed_basin/v1/KKH_v1_wgs84.geojson"
basin = gpd.read_file(url)
```

## Citation

If you use these data in a publication, report or software, please cite:

> Demir, V. (2026). Geometric Polygonal Trend Analysis: A Novel Geometry-Based Framework for Hydroclimatic Trend Detection in the Konya Closed Basin, Türkiye. *Water*, 18(24), 3207. https://doi.org/10.3390/w18243207

```bibtex
@article{demir2026gpta,
  author  = {Demir, Vahdettin},
  title   = {Geometric Polygonal Trend Analysis: A Novel Geometry-Based Framework for Hydroclimatic Trend Detection in the {Konya Closed Basin}, {T{\"u}rkiye}},
  journal = {Water},
  year    = {2026},
  volume  = {18},
  number  = {24},
  pages   = {3207},
  doi     = {10.3390/w18243207}
}
```
