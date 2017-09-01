This part demonstrates the basics of adaptive UI. The result will be a view which shows all available sessions for the Whiteboard in a way it can be used on different devices from Smartphone to normal PC and Surface Hub.

# Creating Project for UWP App

Create new Project with name **MyWhiteboard** with project template **Windows Universal > Blank App (Universal Windows)**. Select at least **Windows 10 Creators Update** as target and minimum platform

![Target Platform](AdaptiveUi/TargetPlatform.png)

To test the development environment edit *MainPage.xaml*. Insert `<TextBlock Text="Hello UWP!" />` in Grid. Start app with debugging to see if app deployment to local machine is working.

Last step to prepare project for further development is updating Nuget Packages

> Update-Package Microsoft.NETCore.UniversalWindowsPlatform

# Testing Adaptive UI

Using **GridView** and **AdaptiveTrigger**s to adapt content on screen size.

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

--- show in Blend

# Show Whiteboard Sessions