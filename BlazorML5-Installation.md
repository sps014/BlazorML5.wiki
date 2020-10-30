## Installation

Install The Nuget Package ``` BlazorML5```
```Nuget
Install-Package BlazorML5 -Version 1.0.6
```

### Usage

in your ``` index.html ``` in ``` wwwroot ``` folder of your blazor client app or ``` index.cshtml ``` in server

import this library in head section 

import ml5
```html
    <script src="https://unpkg.com/ml5@latest/dist/ml5.min.js"></script>
```

import parts you need
```js
    <script src="_content/BlazorML5/WebCam.js"></script>
    <script src="_content/BlazorML5/ml5ImageClassifier.js"></script>
    <script src="_content/BlazorML5/ml5NeuralNetwork.js"></script>
    <script src="_content/BlazorML5/ml5SoundClassifier.js"></script>
    <script src="_content/BlazorML5/ml5ObjectDetector.js"></script>
    <script src="_content/BlazorML5/ml5PoseNet.js"></script>

```

In Blazor WASM goto ``` program.cs ``` file and in  ``` Main() ``` add
```cs
  builder.Services.AddSingleton(serviceProvider => (IJSInProcessRuntime)serviceProvider.GetRequiredService<IJSRuntime>());
```
or if you are on Blazor Server goto ``` Startup.cs ``` file and in ``` ConfigureServices() ``` add
```cs
  builder.Services.AddSingleton(serviceProvider => (IJSInProcessRuntime)serviceProvider.GetRequiredService<IJSRuntime>());
```

on top of your  ``` .razor ``` file add always add

```razor
@inject IJSInProcessRuntime Runtime
```

you are good to go. 🥇 