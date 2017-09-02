Install required Nuget packages

> Install-Package Microsoft.AspNet.SignalR.Client
>
> Install-Package protobuf-portable-net

Include all files from folder [Stroke](https://github.com/artiso-solutions/uwp-demo/tree/master/MyWhiteboard/Stroke) in project.

Edit **DrawingCanvas.xaml.cs**

Add namespace import

```csharp
using MyWhiteboard.Stroke;
```

Add field to class

```csharp
private StrokeSynchronization strokeSynchronization;
```

Add following line at the end of *OnLoadedMainPage*

```csharp
strokeSynchronization = new StrokeSynchronization(InkCanvas, InkToolbar, StrokeChangeBroker.Instance);
```

Change *OnNavigatedTo* to be async

```csharp
protected override async void OnNavigatedTo(NavigationEventArgs e)
```

Add following line at end of *OnNavigatedTo*

```csharp
await StrokeChangeBroker.Instance.StartBrokerAsync(currentSessionUri);
StrokeChangeBroker.Instance.RequestResendAllStrokes();
```

Add method

```csharp
protected override void OnNavigatedFrom(NavigationEventArgs e)
{
	strokeSynchronization.StopSynchronization();
}
```

Now the first version of the whiteboard app is ready to be used. Inking is working and all ink operations of one session are synchronized between all app instances.