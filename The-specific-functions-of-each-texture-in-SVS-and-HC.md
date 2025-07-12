*The following (r,g,b) are RGB, and (r,g,b,a) includes the alpha channel.

## BO_Hair part

1. mc[color_mask] map (RGBA)
> (0,0,0)-mark the hair main color area
> 
> (0,0,b)-mark the middle area of ​​the hair main color
> 
> (0,g,0)-mark the end area of ​​the hair main color
> 
> (r,0,0)-mark the area of ​​hair highlights(spec color)
> 
> (0,0,0,a)-mark the hair inner area color

2. md01[detail_mask01] map (GB)
> (0,g,0)-mark the hard shadow area
> 
> (0,0,b)-mark the area where the normal calculation edge line is not displayed-this color is applied to the shader calculation of lif_main_hair_outline, not calculated in lif_main_hair

3. md02[detail_mask02]  map (RB)
> (r,0,0)-mark the area where highlights are not displayed, which is equal to (0,g,0) in md01 in principle
> 
> (0,0,b)-mark the area where add_skin (main_color01 of body01) is called. To be precise, it is the area where the skin color is superimposed

***

## AO&CO part

1. mc[color_mask] map (RGB)-mark the areas controlled by different main_color (up to four)
> R-1 G-2 B-3 Black-4

2. md01[detail_mask01] map (RGB)
> (r,0,0)-mark the extra edge line
> 
> (0,g,0)-mark the area where extra shadows are generated->The light surface still does not generate shadows, but it will affect the judgment angle during transition and the degree of aggravation of the dark surface shadow, in a similar way to Rim
> 
> (0,0,b)-mark the luminous area, and needs to set ShaderKeywords(_EMISSIONTYPE_COLORBASE) to use

3. md02[detail_mask02] map (RB)
> (r,0,0)-mark the area using mat_cap
> 
> (0,0,b)-mark the area where the normal calculation edge line is not displayed

4. mm[matcap_mask] map (RGB)-mark the area using mat_cap texture, and needs to set ShaderKeywords(_MATCAPONOFF_ON)
> R-1 G-2 B-3

5. liquid_mask map (RGB)-divides the  liquid to be displayed in different parts
> R front chest B back G lower body Y(R&G) buttocks