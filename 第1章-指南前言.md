# 1.1 关于本指南
本指南将介绍Android移动端控件封装中各模块的特点、数据组织与接口的详细内容，并通过简单的示例程序，帮助您了解如何使用地图封装控件进行二次开发及应用。通过本指南，您将了解以下内容：
Android移动地图控件的体系结构；
Android移动地图控件的功能介绍；
如何使用Android移动地图控件创建地图对象和显示图层；
如何使用Android移动地图控件实现矢量、影像、地名等图层的显示和设置管理；
如何使用Android移动地图控件实现地图浏览、标绘等应用服务的查询。
# 1.2 使用对象
本文档的读者对象主要是对Android、GIS等有一定的了解，并希望使用Android移动地图控件二次开发包开发基于移动终端的地理信息应用程序的开发人员和程序设计人员。本文档不会对Android开发技巧作详细介绍，也不会过多的介绍GIS应用理论，而是向您展示如何使用已有的编程技能以及Android移动地图控件二次开发包来开发实际的应用程序。
# 1.3 示例数据环境
为了更好的学习二次开发例程，我们除了提供开发示例以外，还为您准备了相关的数据资源。
示例数据主体分为在线服务资源和离线数据两个部分。
## 在线服务资源
使用的是“天地图”服务中包含影像、矢量、地形等数据服务和地名查询服务，列举如下：
* 	全球影像底图服务：http://t0.tianditu.com/vec_w/wmts
*	全球影像注记服务：http://t0.tianditu.com/cva_w/wmts
*	全国矢量底图服务：http://t0.tianditu.com/img_w/wmts
*	全球矢量注记服务：http://t0.tianditu.com/cia_w/wmts
*	全球地形底图服务：http://t0.tianditu.com/ter_w/wmts
*	全球地形注记服务：http://t0.tianditu.com/cta_w/wmts
*	全球地名查询服务：http://search.tianditu.com/wfsgchina1024/wfs
*	超图发布的OGC标准wmts 服务： http://www.supermap.com.cn:8090/iserver/services/maps/wmts100
*	吉奥内部发布的wfs服务：http://192.168.31.40:9010/wfs/wfs
*	ArcGIS发布的影响服务：http://39.107.103.153:6080/arcgis/rest/services/test/ImageServer
*	ArcGIS发布的动态地图服务：http://39.107.103.153:6080/arcgis/rest/services/%E9%AB%98%E6%96%B0%E5%9B%9B%E8%B7%AF/MapServer
*	ArcGIS发布的要素服务：http://sampleserver3.arcgisonline.com/ArcGIS/rest/services/SanFrancisco/311Incidents/FeatureServer/0
## 离线数据资源
GeoGlobe Mobile SDK支持矢量瓦片数据，使用的是GeoGlobe产品提供的矢量及瓦片文件数据：
*	Fcs数据：line.fcs、point.fcs、ploygon.fcs、new-delhi_osm_buildings.fcs、测试大数据量dltb2.fcs
*	Shp数据：new-delhi_osm_buildings.shp
*	Geopackage数据：world_map.gpkg
*	吉奥瓦片数据：武汉市影像2000地理.tile、清城区3857.tile、浑南影像.tile
*	吉奥地图文件数据：testA.GMAPX
*	Tif文件数据：clip.tif
