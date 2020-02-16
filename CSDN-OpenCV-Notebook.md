https://blog.csdn.net/qq_19408097/article/details/101100432                   

### 使用库：           
pip install opencv-python               
pip install numpy               

### 图片概念：                    
彩色图：图片每个像素都由Blue，Green，Red三种通过颜色的搭配获得，每个颜色的取值都在[0-255]内，如(0,255,0)就是纯绿色。    
灰度图：图片每个像素只有一个灰度值决定，取值在[0-255]，当灰度值为0时为黑色，为255时为白色。     

### 常用函数：          
1. cv2.imread(文件名，标记) / cv2.imread(filepath, flags)              
读入图像，常用标记：                 
cv2.IMREAD_COLOR: 读入彩色图像，忽略alpha通道（等价于cv2.imread中标记为1或者不填）      
cv2.IMREAD_GRAYSCALE: 以灰度模式读入图像（等价于cv2.imread中标记为0）          
cv2.IMREAD_UNCHANGED: 读入完整图像，包括alpha通道   
2. cv2.imshow(窗口名称，图片)            
显示图像      
3. cv2.waitKey(时间) / cv2.waitKey(time)            
等待键盘输入，时间以毫秒为单位，0为保留窗口   
4. cv2.destroyAllWindows()       
删除任何建立的窗口       
5. cv2.imwrite(保存到哪的文件名, img)                
保存img            
如: cv2.imwrite('messigray.png', img)            
第一个参数和文件操作一致，都是相对地址（也可以是绝对地址）            
6. cv2.namedWindow(窗口的名字, 窗口的大小)                          
如：cv2.namedWindow('image', cv2.WINDOW_NORMAL)                     
    cv2.namedWIndow('image', cv2.AUTO_SIZE)                 
    第二个参数默认的就是cv2.AUTO_SIZE，这样就可以控制窗口大小，避免因为加载的图像太大，然后窗口也太大的问题       
#### 示例：       
加载一个灰度图，显示图片，按下's'键保存后退出，或者按下ESC键退出不保存     
```python
import numpy as np
import cv2

img = cv2.imread('45.jpg', 0) //以灰度图的形式读取
cv2.imshow('image', img) //将读取到的img展示到名字叫image的窗口上

```           
                

    

