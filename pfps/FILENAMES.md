filename spec for the pfp images

## vector
`/^(?:pfp_)?(([a-z]+)\.svg$/i` where:
- group 1: variant name
- group 2: resolution (perfectly square)
- group 3: image has transparent background
## raster
`/^pfp_(?:([a-z]+)_)?(\d+)(tp)?\.png$/i` where:
- group 1: variant name
- group 2: resolution (perfectly square)
- group 3: image has transparent background
