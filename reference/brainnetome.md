# Brainnetome Atlas

Brain atlas for the Brainnetome cortical parcellation with 105 regions
per hemisphere. Contains 2D polygon geometry for
[`ggseg::geom_brain()`](https://ggsegverse.github.io/ggseg/reference/ggbrain.html).

## Usage

``` r
brainnetome()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Fan L, Li H, Zhuo J, Zhang Y, Wang J, Chen L, Yang Z, Chu C, Xie S,
Laird AR, Fox PT, Eickhoff SB, Yu C, Jiang T (2016). The Human
Brainnetome Atlas: A New Brain Atlas Based on Connectional Architecture.
*Cerebral Cortex*, 26(8):3508-3526.
[doi:10.1093/cercor/bhw157](https://doi.org/10.1093/cercor/bhw157)

## See also

Other ggseg_atlases:
[`brainnetome_sub()`](https://ggsegverse.github.io/ggsegBrainnetome/reference/brainnetome_sub.md)

## Examples

``` r
brainnetome()
#> 
#> ── brainnetome ggseg atlas ─────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 105
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region       label display
#> 1  left    a8m    lh_A8m_L     A8m
#> 2  left   a8dl   lh_A8dl_L    A8dl
#> 3  left    a9l    lh_A9l_L     A9l
#> 4  left   a6dl   lh_A6dl_L    A6dl
#> 5  left    a6m    lh_A6m_L     A6m
#> 6  left    a9m    lh_A9m_L     A9m
#> 7  left   a10m   lh_A10m_L    A10m
#> 8  left a9 46d lh_A9-46d_L  A9-46d
#> 9  left    ifj    lh_IFJ_L     IFJ
#> 10 left    a46    lh_A46_L     A46
#> ... with 200 more rows
if (FALSE) plot(brainnetome()) # \dontrun{}
```
