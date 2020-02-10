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
                

    

