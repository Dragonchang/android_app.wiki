
1.sw(smalliest width)计算：    
adb shell getprop ro.sf.lcd_density：640（这个值是会变化的，通过调整display 中的size）   
DENSITY_DEFAULT = 160   
640／160 = 4  
代码获取 density：  
float desity = getResources().getDisplayMetrics().density;

width x height   
1080x1920 sw = 1080/4 = sw270   