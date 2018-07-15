NN-SVG can draw three kinds of Neural Networks: 
- Fully Connected Neural Networks (FCNN.js)
- Convolutional Neural Networks in the "LeNet" style (LeNet.js)
- Deep Convolutional Neural Networks in the "AlexNet" style (AlexNet.js)

## I. Initialize the Object

In order to draw a Neural Network, include the script in your project HTML: 
```
    <script type="text/javascript" src="FCNN.js"></script>
```
And then create a neural network: 
```
    <script type="text/javascript">

        fcnn = FCNN();  // or lenet = LeNet(); or alexnet = AlexNet();
```
**Note:** FCNN.js and LeNet.js depend on D3v5: 
```
    <script type="text/javascript" src="https://d3js.org/d3.v5.min.js"></script>
```
And AlexNet depends on Three.js and some extra libraries from Three.js not included by default: 
```
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/91/three.min.js"></script>
    <script src="OrbitControls.js"></script>
    <script src="SVGRenderer.js"></script>
    <script src="Projector.js"></script>
```

## II. Draw the Network: 

1. FCNN: 

```
    fcnn.redraw({'architecture_':architecture, 'showBias_':bool, 'showLabels_':bool});
    fcnn.redistribute({'betweenNodesInLayer_':int, 'betweenLayers_':int, 'nnDirection_':'right' or 'down'});
```

2. LeNet:
```
    lenet.redraw({'architecture_':architecture, 'architecture2_':architecture2});
    lenet.redistribute({betweenLayers_=array<int>, betweenSquares_=int});
```

3. AlexNet:
```
     alexnet.redraw({'scene_': scene,
                     'architecture_': architecture,
                     'architecture2_': architecture2,
                     'betweenLayers_': betweenLayers,
                     'logDepth_': logDepth,
                     'depthScale_': depthScale,
                     'logWidth_': logWidth,
                     'widthScale_': widthScale,
                     'logConvSize_': logConvSize,
                     'convScale_': convScale,
                     'showDims_': showDims});
```

## III. Style the network: 
1. FCNN: 

```
    fcnn.style({'edgeWidthProportional_': edgeWidthProportional,
                'edgeWidth_': edgeWidth,
                'edgeOpacityProportional_': edgeOpacityProportional,
                'edgeOpacity_': edgeOpacity,
                'negativeEdgeColor_': negativeEdgeColor,
                'positiveEdgeColor_': positiveEdgeColor,
                'edgeColorProportional_': edgeColorProportional,
                'defaultEdgeColor_': defaultEdgeColor,
                'nodeDiameter_': nodeDiameter,
                'nodeColor_': nodeColor,
                'nodeBorderColor_': nodeBorderColor});
```

2. LeNet:
```
    lenet.style({'color1_': color1,
                 'color2_ ':color2,
                 'borderWidth_': borderWidth,
                 'rectOpacity_': rectOpacity,
                 'showLabels_': showLabels});
```

3. AlexNet:
```
    alexnet.style({'color1_': color1,
                   'color2_ ':color2,
                   'color3_ ':color3,
                   'rectOpacity_': rectOpacity,
                   'strideOpacity_': strideOpacity});
```






