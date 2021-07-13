# Introduction

Esri ArcGIS Online does not support the concept of a grouped layer as is available in ArcGIS Pro and ArcMap.  The Upper Columbia Prioritization Web Application utilizes a custom grouped layer TOC so that layers in the Web Map can be arranged under categories.  

A limitation of this approach is that each time new layers are added, removed, or rearranged to the Web Map, modifications need to be made to the JavaScript and HTML files which support this functionality.

# Before You Make Changes to the Map Viewer Table of Contents (TOC) You Need to Turn On the Console

* Uncomment line 101 in $APP_HOME\Server\$WEB_APP_BUILDER_APP\Widgets\LayerList\LayerInfo.js.  
```
  init: function() {
      // new section
      // the order of methods below cannot be changed.
      this.newSubLayers = this.obtainNewSubLayers();
      // init _subLayerInfoIndex
      this._initSubLayerInfoIndex();
      //this._resetLayerObjectVisiblityBeforeInit();
      this._initVisible();
      if (this.originOperLayer.popupInfo) {
        this.popupVisible = true;
      }
      // init _oldIsShowInMap, must after _initVisible()
      this._oldIsShowInMap = this.isShowInMap();
      // init _oldFilter
      this._initOldFilter();
      // init _serviceDefinitionBuffer
      this._initServiceDefinitionBuffer();

      this._bindEvent();
      //Turn on this console log to get values for Layer
    console.log(this._layerInfos);**
    },
```

* Open Your Browser Web Developer Tools To View the Console.
* Expand the _layerInfos Array Object to capture the layer ID.

# Adding a new Category the TOC

To add or modify the table of contents values, you will need to open the Widget.html file located in $APP_HOME\Server\$WEB_APP_BUILDER_APP\Widgets\LayerList.

Each group layer category is defined as a new DIV as shown below..

```<div>
  <div class="layers-section" data-dojo-attach-point="layersSection">
    <div class="layer-list-title" data-dojo-attach-point="layerListTitle1">Projects</div>
    <div class="layer-filter-node" data-dojo-attach-point="layerFilterNode"></div>
    <div class="layer-list-body" data-dojo-attach-point="layerListBody1">
    </div>

	<div class="layers-section" data-dojo-attach-point="layersSection">
    <div class="layer-list-title" data-dojo-attach-point="layerListTitle2">Reaches</div>
    <div class="layer-list-body" data-dojo-attach-point="layerListBody2">
    </div>
  </div>
  	<div class="layers-section" data-dojo-attach-point="layersSection">
      <div class="layer-list-title" data-dojo-attach-point="layerListTitle3">Assessment Units</div>
      <div class="layer-list-body" data-dojo-attach-point="layerListBody3">
      </div>
    </div>
</div>
```

If I wanted to add a new category named "My Projects", I would do so using a new DIV tag and a layerListTitle layerListBody CSS class:


```
<div>
  <div class="layers-section" data-dojo-attach-point="layersSection">
    <div class="layer-list-title" data-dojo-attach-point="layerListTitle1">Projects</div>
    <div class="layer-filter-node" data-dojo-attach-point="layerFilterNode"></div>
    <div class="layer-list-body" data-dojo-attach-point="layerListBody1">
    </div>

	<div class="layers-section" data-dojo-attach-point="layersSection">
    <div class="layer-list-title" data-dojo-attach-point="layerListTitle2">Reaches</div>
    <div class="layer-list-body" data-dojo-attach-point="layerListBody2">
    </div>
  </div>
  	<div class="layers-section" data-dojo-attach-point="layersSection">
      <div class="layer-list-title" data-dojo-attach-point="layerListTitle3">Assessment Units</div>
      <div class="layer-list-body" data-dojo-attach-point="layerListBody3">
      </div>
<div class="layers-section" data-dojo-attach-point="layersSection">
      <div class="layer-list-title" data-dojo-attach-point="layerListTitle4">My Projects</div>
      <div class="layer-list-body" data-dojo-attach-point="layerListBody4">
      </div>
    </div>
</div>
```

# Adding Layers and Binding to a Group Layer Name

You can manipulate the layers in TOC via the Widget.js file located in $APP_HOME\Server\$WEB_APP_BUILDER_APP\Widgets\LayerList.

You can add a collection of Layer ID names to the LayerListView module object.

```
       this.layerListView3 = new LayerListView({
          operLayerInfos: this.operLayerInfos,
          layerListWidget: this,
          layerFilter: this.layerFilter,
          config: this.config,
          layerIds: 'VectorTile_9620,Join_Features_to_Life_Stage_Restoration_Prioritization_9926,AUPrioritization_Stage1Tiers_3334_9548_5499_4439_5226,AUPrioritization_Stage1Tiers_3334_9548_5499_4439,AUPrioritization_Stage1Tiers_3334_9548_5499_7519,AUPrioritization_Stage1Tiers_3334_9548_5499,AUPrioritization_Stage1Tiers_3334_9548_7465,AUPrioritization_Stage1Tiers_3334_9548,AUPrioritization_Stage1Tiers_3334'
          }).placeAt(this.layerListBody3);


        if(this.config.expandAllLayersByDefault) {
          this.layerListView1.foldOrUnfoldAllLayers(false);
          this.layerListView2.foldOrUnfoldAllLayers(false);
        }
      },
```

The foldOrUnfoldAllLayers property determines whether or not the group layer is expanded or not.