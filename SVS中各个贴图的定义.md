*以下的（r,g,b）均为RGB表示，如果(r,g,b,a)的话则包含alpha通道。

***

## BO_Hair部分

1. mc贴图(RGBA)
> (0,0,0)-标记主色区域
>
> (0,0,b)-标记主色的中段区域
>
> (0,g,0)-标记主色的末端区域
>
> (r,0,0)-标记头发挑染的区域
>
> (r,g,0)-标记头发挑染的末端区域
>
> (0,0,0,a)-标记的是内侧的区域

2. md01贴图(GB)
> (0,g,0)-标记硬阴影区域
> 
> (0,0,b)-标记不显示法线计算边缘线的区域-此颜色应用于hair_outline的shader计算，不在hair中计算
> 

3. md02贴图(RB)

> (r,0,0)-标记不显示高光的区域，原则等于md01中的(0,g,0)
> 
> (0,0,b)-标记调用add_skin（body01的main_color01）的区域，准确说是划分叠加肤色的区域

***

## AO与CO部分

1. mc贴图(RGB)-用来划分不同main_color控制变色的区域（最多四个）
> R-1 G-2 B-3 Black-4

2. md01贴图(RGB)
> (r,0,0)-标记额外产生的边缘线
> 
> (0,g,0)-标记额外产生阴影的区域->光面依旧不产生阴影，但是会影响过渡时的判定角度和加重暗面阴影的程度，方式类似于Rim
> 
> (0,0,b)-标记发光区域，需要设定ShaderKeywords(_EMISSIONTYPE_COLORBASE)使用

3. md02贴图(RB)
> (r,0,0)-标记使用matcap的区域
> 
> (0,0,b)-标记不显示法线计算边缘线的区域

4. mm贴图(RGB)-用来划分使用matcap材质球的区域，需要设定ShaderKeywords(_MATCAPONOFF_ON)
> R-1 G-2 B-3 Black-4

5. liquidmask贴图(RGB)-划分神秘液体显示在不同地方

> R 前胸 B后背 G下半身 Y(R&G)屁股

***

# The specific functions of each texture in SVS and HC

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