# HM_water_maze

Plots water maze tracking data: the raw trajectory, an occupancy map and a speed map.

## Requirements

```bash
pip install numpy pandas matplotlib scipy openpyxl
```

## Input

An Excel file with three columns, in this order: time (s), X (cm) and Y (cm). A row with
units under the header is skipped. Missing values can be written as `-`; up to 5 missing
samples in a row are interpolated.

## Usage

From the command line:

```bash
python tracking.py track.xlsx -o tracking_analysis.png --bin-cm 2 --smooth-ms 400
```

Without `-o`, the image is saved as `tracking_analysis.png` next to the input file.

From Python:

```python
from tracking import analyze_tracking

fig, results = analyze_tracking("track.xlsx", spatial_bin_cm=2.0, speed_smooth_ms=400.0)
fig.savefig("tracking_analysis.png", dpi=150, bbox_inches="tight")
```

- `spatial_bin_cm`: bin size of both maps
- `speed_smooth_ms`: width (FWHM) of the Gaussian used to smooth the speed

`results` contains `time`, `x`, `y`, `speed` (cm/s), `occupancy_map` (seconds per bin),
`speed_map` (mean cm/s per bin), `x_edges` and `y_edges`.
