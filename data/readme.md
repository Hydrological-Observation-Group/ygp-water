# 数据目录说明

本目录存放云贵高原（YGP）水体制图和湖泊水位分析所需的数据。

## 当前目录结构

下图列出各级目录及前两层的文件，省略隐藏文件和更深层的单个数据文件。

```text
data/
├── basemap/
│   ├── HYP_50M_SR.tif
│   ├── HYP_50M_SR_W.tif
│   └── natural-earth-1_large4096px.png
├── dahiti/
├── dem/
│   ├── tiles/
│   ├── SRTMGL3.tif
│   ├── SRTMGL3_005deg.tif
│   └── SRTMGL3_005deg_ygp.tif
├── isat2/
│   ├── caohai/
│   ├── chenghai/
│   ├── datunhai/
│   ├── dianchi/
│   ├── erhai/
│   ├── fuxianhu/
│   ├── lugu/
│   ├── qilu/
│   ├── qionghai/
│   ├── results/
│   ├── xingyun/
│   ├── yangzonghai/
│   └── yilonghu/
├── lakes_boundray/
│   ├── from_hydrolake/
│   ├── from_rsimg/
│   ├── HydroLAKES_ygp_clip.gpkg
│   └── HydroLAKES_ygp_wide.gpkg
├── reference/
│   └── WR(2020)_Analysis on driving factors of lake surface water temperature for major lakes in Yunnan-Guizhou Plateau.pdf
├── region_boundary/
│   ├── china_province.geojson
│   ├── hydro_basin_lev04_ygp_clip.gpkg
│   ├── hydro_basin_lev04_ygp_wide.gpkg
│   ├── hydro_basin_lev05_ygp_clip.gpkg
│   ├── hydro_basin_lev05_ygp_wide.gpkg
│   ├── ygp_region-del.gpkg
│   ├── ygp_region.gpkg
│   ├── ygp_tiles_100km_buf10km.gpkg
│   ├── ygp_tiles_1deg_buf01deg.gpkg
│   └── yunnan_guizhou_sichuan_provinces.gpkg
├── river/
│   ├── sword_reaches_ygp_clip.gpkg
│   └── sword_reaches_ygp_wide.gpkg
├── rsimg/
│   ├── specific_lakes/
│   └── ygp_region/
├── swot/
│   ├── pixc/
│   │   ├── chenghai/
│   │   ├── datunhai/
│   │   ├── dianchi/
│   │   ├── erhai/
│   │   ├── lugu/
│   │   ├── qilu/
│   │   ├── qionghai/
│   │   ├── results/
│   │   ├── xingyun/
│   │   ├── yangzonghai/
│   │   └── yilonghu/
│   └── raster/
│       ├── caohai/
│       │   └── result/
│       ├── chenghai/
│       ├── datunhai/
│       ├── dianchi/
│       ├── erhai/
│       ├── lugu/
│       ├── qilu/
│       ├── qionghai/
│       ├── results/
│       ├── xingyun/
│       ├── yangzonghai/
│       └── yilonghu/
└── readme.md
```

## 数据用途说明

- `basemap/` 底图、背景图和参考影像，用于区划、可视化和地图配图。
- `region_boundary/` 研究区边界、流域边界、省份边界及区块分割图层，常用于裁剪和掩膜。
- `dahiti/` 预留给 DAHITI 水位数据。
- `isat2/` 按湖泊存放 ICESat-2 ATL13 数据，处理结果放在 `isat2/results/`。
- `lakes_boundray/` 存放湖泊边界。`from_hydrolake/` 存放 HydroLAKES 边界，`from_rsimg/` 存放遥感影像提取的边界。
- `dem/` DEM / 高程数据，用于地形分析、地表特征提取和辅助水体识别。
- `rsimg/` 遥感影像数据，按湖泊和研究区进行组织，适合影像处理与模型输入。
- `swot/` 按产品分为 `pixc/` 和 `raster/`，各自按湖泊存放数据，并用各自的 `results/` 保存处理结果。
- `reference/` 参考文献和辅助资料，用于方法对照、研究支撑和结果解释。
- `river/` 河网和水系矢量数据，用于水文分析和水体边界辅助判断。

## 使用建议

- 本目录主要存放原始数据、中间处理结果和大文件地理数据，通常不适合全部提交到 Git。
- 若需要版本控制，建议保留说明文件、少量元数据及关键样例数据，而将大文件放在本地或云端存储。

## 典型应用

该数据目录主要用于：

- 研究区裁剪和边界掩膜
- DEM 与遥感影像预处理
- 湖泊/河流信息提取
- ICESat-2 与 SWOT 湖泊水位提取
