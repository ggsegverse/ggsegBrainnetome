# Brainnetome Subcortical Atlas

Brain atlas for the Brainnetome subcortical parcellation with 36
subregions covering amygdala, hippocampus, thalamus, caudate, putamen,
pallidum, and nucleus accumbens.

## Usage

``` r
brainnetome_sub()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (subcortical).

## References

Fan L, Li H, Zhuo J, Zhang Y, Wang J, Chen L, Yang Z, Chu C, Xie S,
Laird AR, Fox PT, Eickhoff SB, Yu C, Jiang T (2016). The Human
Brainnetome Atlas: A New Brain Atlas Based on Connectional Architecture.
*Cerebral Cortex*, 26(8):3508-3526.
[doi:10.1093/cercor/bhw157](https://doi.org/10.1093/cercor/bhw157)

## See also

Other ggseg_atlases:
[`brainnetome()`](https://ggsegverse.github.io/ggsegBrainnetome/reference/brainnetome.md)

## Examples

``` r
brainnetome_sub()
#> 
#> ── brainnetome_sub ggseg atlas ─────────────────────────────────────────────────
#> Type: subcortical
#> Regions: 36
#> Hemispheres: NA
#> Views: axial_2, coronal_1
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (meshes)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region       label     display
#> 1  <NA>   0211 region_0211 Region 0211
#> 2  <NA>   0212 region_0212 Region 0212
#> 3  <NA>   0213 region_0213 Region 0213
#> 4  <NA>   0214 region_0214 Region 0214
#> 5  <NA>   0215 region_0215 Region 0215
#> 6  <NA>   0216 region_0216 Region 0216
#> 7  <NA>   0217 region_0217 Region 0217
#> 8  <NA>   0218 region_0218 Region 0218
#> 9  <NA>   0219 region_0219 Region 0219
#> 10 <NA>   0220 region_0220 Region 0220
#> ... with 26 more rows
if (FALSE) plot(brainnetome_sub()) # \dontrun{}
```
