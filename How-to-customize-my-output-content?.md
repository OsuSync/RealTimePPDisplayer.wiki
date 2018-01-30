For customizing your output content,your RealtimePPDisplayer must be 1.2.1 or latest.And then you have to edit some settings in config.ini following those steps:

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
![](https://puu.sh/zcXtL/907f37449e.png)
![](https://puu.sh/zcXww/8d554933f1.png)
![](https://puu.sh/zcXzw/09ac23272a.png)

HitCount Format Arguments:
* combo 
* maxcombo 
* fullcombo 
* n300 
* n100 
* n50 
* nmiss
![](https://puu.sh/zcXFe/d3d1604d83.png)

if you want to newline,just type "\n" directly.

e.g
```
PPFormat=RT:${rtpp_acc}+${rtpp_speed}+${rtpp_aim}=${rtpp}pp\nFC:${fcpp_aim}+${fcpp_speed}+${fcpp_acc}=${fcpp}pp\nMAX:${maxpp_aim}+${maxpp_speed}+${maxpp_acc}=${maxpp}pp
HitCountFormat=${n300}x300 ${n100}x100 ${n50}x50 ${nmiss}xDP ${combo}/${maxcombo}/${fullcombo}
```
![](https://puu.sh/z6oD3/f0528015bf.png)
