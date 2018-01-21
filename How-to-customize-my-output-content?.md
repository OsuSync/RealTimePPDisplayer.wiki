For customizing your output content,your RealtimePPDisplayer must be 1.2.1 or latest.And then you have to edit settings in config.ini following those steps:

**Warning:those args maybe calculate pp more times,if your CPU not well,don't take a lot. LOL**
PPFormat Available Arguments:
* rtpp 
* rtpp_aim
* rtpp_speed
* rtpp_acc 
* fcpp 
* fcpp_aim 
* fcpp_speed 
* fcpp_acc 
* maxpp 
* maxpp_aim 
* maxpp_speed 
* maxpp_acc

HitCount Format Arguments:
* combo 
* maxcombo 
* fullcombo 
* n300 
* n100 
* n50 
* nmiss

if you want to newline,just type "\n" directly.

e.g
```
PPFormat=RT:${rtpp_acc}+${rtpp_speed}+${rtpp_aim}=${rtpp}pp\nFC:${fcpp_aim}+${fcpp_speed}+${fcpp_acc}=${fcpp}pp\nMAX:${maxpp_aim}+${maxpp_speed}+${maxpp_acc}=${maxpp}pp
HitCountFormat=${n300}x300 ${n100}x100 ${n50}x50 ${nmiss}xDP ${combo}/${maxcombo}/${fullcombo}
```
![](https://puu.sh/z6oD3/f0528015bf.png)
