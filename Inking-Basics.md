# Adding ink canvas

Edit **DrawingCanvas.xaml**

Insert following tag after *Image* inside the *ViewBox*

```xml
<InkCanvas x:Name="InkCanvas" />
```

Edit **DrawingCanvas.xaml.cs**

Update *OnLoadedMainPage*

```csharp
private void OnLoadedMainPage(object sender, RoutedEventArgs e)
{
    InkCanvas.InkPresenter.InputDeviceTypes = CoreInputDeviceTypes.Mouse | CoreInputDeviceTypes.Pen | CoreInputDeviceTypes.Touch;
}
```

This allows to draw with mouse, pen and touch on the ink canvas. Starting the application allows to navigate to the drawing image page and drawing with the default pen on the image. The next step will add a toolbar to select the desired pen and color.

Edit **DrawingCanvas.xaml**

Insert the toolbar directly before the *ViewBox*

```csharp
<InkToolbar x:Name="InkToolbar"
                    Grid.Row="0"
                    TargetInkCanvas="{Binding ElementName=InkCanvas}" />
```

The app can now be used to annotate images using one of pen input, mouse or touch. Synchronization of the drawing will be added in the next part.

![Working inking](AdaptiveUi/Inking.gif)

***

Go on with [[Synchronization of Inking|Synchronization-of-Inking]].