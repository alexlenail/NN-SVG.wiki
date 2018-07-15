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
Note: FCNN.js and LeNet.js depend on D3v5: 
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

