
#### Note
###### Don't Train with Large Dataset on Client Side , JSinterops are performance costly at the moment.

## Neural Network 

make sure you have added below ``` IJSRuntime ``` on top of your  ``` .razor``` file 

```razor
@inject IJSRuntime JSRuntime
```


1. For Creating Neural Network 
 
 ```C# 
         //inputs and outputs
        NeuralNetwork net = new NeuralNetwork(JSRuntime, 2,3);
 ```
 ```C#
 NeuralNetworkOptions options = new NeuralNetworkOptions()
 {
            inputs=new string[] {"dob","age"},
            outputs=new string[] {"gender"},
            hiddenUnits=3,
            task = NetworkTask.classification
};
NeuralNetwork net = new NeuralNetwork(JSRuntime, options);
 ```
  Custom Network Options

 ```C#
 NeuralNetworkOptions options = new NeuralNetworkOptions()
        {
            activationHidden = Activation.relu,
            activationOutput = Activation.linear,
            inputs = 2,
            outputs = 3,
            task = NetworkTask.regression,
            layers = new NetworkLayer[]
            {
            new NetworkLayer()
            {
                type = "dense", units = 12, activation = Activation.relu
            },
            new NetworkLayer()
            {
                type = "dense", units = 12, activation = Activation.sigmoid
            }
            },
            epochs = 32,
            batchSize = 15,
            dataUrl = "url",
            hiddenUnits = 21,
            debug = true,
            modelOptimizer = Optimizers.rmsprop,
            learningRate=0.001,
            modelLoss="meanSquareError",
            modelMetrics= "accuracy"
        };
        
        //Create Object
        NeuralNetwork net = new NeuralNetwork(JSRuntime, options);


 ```
 
 Events for Prediction,Classification, Load and Save Model and Data
 ```C#
 
 //when option in constructor is specified for dataURL
        net.OnModelLoaded += ModelLoaded;
 //when prediction 
        net.Predict(new double[] { 1, 2 });
        net.OnPredict += (err, Results) => { var s = Results[0].value; };

 //when classfication 
        net.Classify(new double[] { 1, 2 });
        net.OnClassification += (err, Results) => { var s = Results[0].label; };

 //when saving data or loading  data
        net.SaveData("optionalPath");
        net.OnDataSave += () => { };
        net.LoadData("Path");
        net.OnDataLoad += () => { };

  //save,load model
        net.Save();
        net.OnSave += () => { };
        net.Load("path");
        net.Load(new ModelOptions { metadata = "", model = "", weights = "" });
        net.OnLoad += () => { };


 
 ```
Training 
```C#
//training with optional training options 
        net.Train(new TrainingOptions() { batchSize=32,epochs=12},true);
        net.OnTrainingComplete += () => { };
        //work only if the 2nd parameter is Train() is true
        net.WhileTraining += (epochs, loss) => { };
```

Adding Data
```
        net.AddData(inputsArray, outputsArray);

```
