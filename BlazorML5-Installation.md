## Installation

Install The Nuget Package ``` BlazorML5```
```Nuget
Install-Package BlazorML5
```
### Usage


on top of your  ``` .razor ``` file add always add

```razor
@using BlazorML5
@using BlazorML5.Helpers
@using BlazorML5.Image
@using BlazorML5.Text
@inject IJSRuntime runtime
```
Now on Initialize Lib
```cs
 protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
        await Ml5.InitAsync(runtime);
    }
    //on Server or MAUI Blazor
    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
	if (!firstRender)
		return;
	await Ml5.InitAsync(runtime);	
    }
```
Now create whatever model you want to use eg. 
```cs
var p = await Ml5.PoseNetAsync(video);
```
you are good to go. API Reference follow Ml5 guidelines see [here](https://learn.ml5js.org/#/reference/index) 🥇 