# Creating Project for UWP App

Create new Project with name **MyWhiteboard** with project template **Windows Universal > Blank App (Universal Windows)**. Select at least **Windows 10 Creators Update** as target and minimum platform
![Target Platform](AdaptiveUi/TargetPlatform.png)

# Testing Adaptive UI

<TextBlock Text="Hello UWP!" />

---> Update NuGetPackage UniversalWindowsPlatform

-------------------------------------
--- MainPage.xaml

<Page.Resources>
	<Style TargetType="GridViewItem">
		<Setter Property="VerticalContentAlignment" Value="Stretch" />
		<Setter Property="HorizontalContentAlignment" Value="Stretch" />
	</Style>
</Page.Resources>

---

<Grid.RowDefinitions>
	<RowDefinition Height="Auto" />
	<RowDefinition Height="*" />
</Grid.RowDefinitions>

---

<GridView Grid.Row="1">
	<Rectangle x:Name="Blue1" Fill="Blue" Width="300"  Height="200" />
	<Rectangle Fill="Red" />
	<Rectangle Fill="Blue" />
	<Rectangle Fill="Red" />
	<Rectangle Fill="Blue" />
	<Rectangle Fill="Red" />
</GridView>

---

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