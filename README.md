# Philadelphia 3D Sightlines & Viewshed Model

Interactive WebGL2 3D cutout prism of Philadelphia (**3,402 LiDAR-derived buildings** from City of Philadelphia GIS `LI_BUILDING_FOOTPRINTS`) georeferencing two photographs to test whether they shared a line of sight.

- **Photo 1**: 3400 block of Walnut St (University City / Penn, ~18 m ASL, heading 95.8° ESE)
- **Photo 2**: 1700 Market St, SE corner (~30th floor, ~134 m ASL, heading 179.5° S)
- **Result**: **No line of sight** — 2.08 km (1.29 mi) apart, Photo 2 faces 94° away from Photo 1, and 5 intervening buildings (led by 2400 Chestnut St by +26.1 m) block the direct 3D ray.

Live site (once GitHub Pages is enabled): https://apboatworks.github.io/philly-sightlines/
