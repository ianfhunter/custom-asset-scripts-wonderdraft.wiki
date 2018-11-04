
### Performance

Some performance numbers based on symbol mode.

#### Linux

| Raster Engine  | Sample Time |
| -------------  | -------------: |
| `CAIROSVG`     | 22s  |
| `CAIRO + RSVG` | TBD  |
| `SVGLIB`       | 2m44s  |
| `RSVG`         | 20s    |


#### Windows

| Raster Engine  | Sample Time |
| -------------  | -------------: |
| `INKSCAPE`     | 12m19s  |
| `SVGLIB`       | TBD    |
| `IMAGEMAGICK`  | 1m28s  |

### Features

| Raster Engine  | Transparency  | Thresholding Dimensions |
| -------------  | ------------- | ------------- |
| `CAIROSVG`     | Yes           |  ? |
| `CAIRO + RSVG` | ?             |  ? |
| `SVGLIB`       | No            |  ? |
| `INKSCAPE`     | Yes           |  ? |
| `IMAGEMAGICK`  | Yes           | Yes |
| `RSVG`         | Yes             | ?