This part demonstrates the basics of adaptive UI. The result will be a view which shows all available sessions for the Whiteboard in a way it can be used on different devices from Smartphone to normal PC and Surface Hub.

# Creating Project for UWP App

Create new Project with name **MyWhiteboard** with project template **Windows Universal > Blank App (Universal Windows)**. Select at least **Windows 10 Creators Update** as target and minimum platform version.

![Target Platform](AdaptiveUi/TargetPlatform.png)

To test the development environment edit *MainPage.xaml*. Insert `<TextBlock Text="Hello UWP!" />` in Grid. Start app with debugging to see if app deployment to local machine is working.

Last step to prepare project for further development is updating Nuget Packages

> Update-Package Microsoft.NETCore.UniversalWindowsPlatform

# Testing Adaptive UI

This part shows some first ways of adaptive UI. The usage of good fitting controls is a jump start. We will use the **GridView** as this already supports responsive design in the way it uses the available space to arrange the content in the best way. The second step is to use visual states to go one step further and adapt the visual appearance of content based on the window size.

## Using grid view for responsiveness

Edit *MainPage.xaml* 

Insert Style for **GridViewItem**
 
```xml
<Page.Resources>
  <Style TargetType="GridViewItem">
    <Setter Property="VerticalContentAlignment" Value="Stretch" />
    <Setter Property="HorizontalContentAlignment" Value="Stretch" />
  </Style>
</Page.Resources>
```
Insert **GridView** with some rectangles

```xml
<GridView>
  <Rectangle x:Name="Blue1" Fill="Blue" Width="300"  Height="200" />
  <Rectangle Fill="Red" />
  <Rectangle Fill="Blue" />
  <Rectangle Fill="Red" />
  <Rectangle Fill="Blue" />
  <Rectangle Fill="Red" />
</GridView>
```
Testing the app shows the features of the **GridView** to adapt to the available space. Change size of window to see arrangement of rectangles.

![GridView arranging rectangles](AdaptiveUi/GridView.gif)

## Adding visual states to adapt size of rectangles based on window with

Edit **MainPage.xaml**

Add *VisualStateManager* as last child of main *Grid*.

```xml
<VisualStateManager.VisualStateGroups>
	<VisualStateGroup x:Name="WindowStates">
		<VisualState x:Name="WideState">
			<VisualState.StateTriggers>
				<AdaptiveTrigger MinWindowWidth="800" />
			</VisualState.StateTriggers>
			<VisualState.Setters>
				<Setter Target="Blue1.Width" Value="500" />
				<Setter Target="Blue1.Height" Value="300" />
			</VisualState.Setters>
		</VisualState>
		<VisualState x:Name="NarrowState">
			<VisualState.StateTriggers>
				<AdaptiveTrigger MinWindowWidth="0" />
			</VisualState.StateTriggers>
			<VisualState.Setters>
				<Setter Target="Blue1.Width" Value="300" />
				<Setter Target="Blue1.Height" Value="200" />
			</VisualState.Setters>
		</VisualState>
	</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

When changing the width of the window the visual state manager changes the size of the rectangle if width of page is less than 800px.

![Visual State Manager changes size of rectangle](AdaptiveUi/VisualStateManager.gif)

## Using Microsoft Blend for Visual Studio as Designer

Besides the designer capabilities in Visual Studio one can use Microsoft Blend for an enhanced experience.

> Open project in Microsoft Blend for Visual Studio:
> **Context menu on project > Design in Blend...**

Preview page for specific device:

![Preview page for specific device](AdaptiveUi/BlendDesignerDevice.gif)

View and edit specific state of visual state manager

![Visual State Manager support](AdaptiveUi/BlendVisualStateManager.gif)

# Show Whiteboard Sessions