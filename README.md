# Yunnan-Guizhou-Plateau

## Study region:

| ![](figs/loc_ygp.png) | ![](figs/ygp.png) |
| --------------------- | ----------------- |

| ![](figs/select_lakes_rivers.png) | ![](figs/basins_ygp.png) |
| --------------------------------- | ------------------------ |

TODO:
#### deep learning:
1. train the unet     
2. 云贵高原2020影像共享（12.31前上传云盘）     
3. 利用训练好unet模型进行云贵高原2020影像水体提取，获得ygp-2020-water产品    
4. 可尝试hugface平台unet++用于水体提取     
5. 选取验证样本    
6. 用验证样本评估ygp-water-2020精度    
#### satellite altimetry:
1. downloading ygp swot raster data, add code to data-down/2_swot_raster_down.ipynb, and add data to data/swot/raster (xu, ref: https://github.com/xinluo2018/Yunnan-Surface-Water/blob/main/notebooks/1_2_swot_data_down.ipynb)    
2. 完善数据下载程序：data-down/2_,3_,4_, data_down/5_dahiti_down-UNDO.ipynb(xu)    
3. 完善数据预处理(data mask)程序：preproc/4_1_...， proproc/4_2_...(xu)    
4. 完善swot, icesat-2数据处理程序: processing/sat_altimetry/1_swot_raster-TODO.ipynb, processing/sat_altimetry/1_isat2_atl13-TODO.ipynb (xu)        
5. 完善精度验证代码：visual/2_validation_dianchi-UNDO(xu)        
6. 完善特定湖泊遥感影像下载程序：data_down/rsimg_lakes_specific_gee/1_, 2_, 3_.(kaihao完善, xu后续修改并使用)    
7. 
