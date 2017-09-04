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

Starting with real whiteboard the first page will be the selection of an existing session to join. This will load all sessions from the web service and shows a preview image in a *GridView* using the techniques described above.

Create file **Consts.cs**

```csharp
public class Consts
{
	public const string ApiControllerBaseUrl = "<your-service-url>/api/review/";

	public const string SignalRUrl = "<your-service-url>/signalr";
}
```

You have to replace the `<your-service-url>` with an existing service url where you have deployed the service from this project. The source code of the service can be found here: https://github.com/artiso-solutions/uwp-demo/tree/master/MyWhiteboard.Service

Install Nuget Package: 

> Install-Package Microsoft.AspNet.WebApi.Client

Create class **BackgroundImageDescription** in new file

```csharp
namespace MyWhiteboard
{
  public class BackgroundImageDescription
  {
    public int Id { get; set; }
    public string Description { get; set; }
    public string ThumbnailUri { get; set; }
    public string ImageUri { get; set; }
  }
}
```

Create class **SelectImageViewModel** in new file

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Net.Http;
using System.Net.Http.Formatting;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;

namespace MyWhiteboard
{
    public class SelectImageViewModel : INotifyPropertyChanged
    {
        private bool isLoading;

        public SelectImageViewModel()
        {
            Images = new ObservableCollection<BackgroundImageDescription>();

            LoadImages();
        }

        public ObservableCollection<BackgroundImageDescription> Images { get; }

        public bool IsLoading
        {
            get { return isLoading; }
            set
            {
                if (value == isLoading)
                {
                    return;
                }
                isLoading = value;
                OnPropertyChanged();
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        private async void LoadImages()
        {
            IsLoading = true;
            var httpClient = new HttpClient();
            var response = await httpClient.GetAsync(new Uri($"{Consts.ApiControllerBaseUrl}GetImageDescriptions"));
            var backgroundImages = await response.Content.ReadAsAsync<List<BackgroundImageDescription>>();
            foreach (var backgroundImage in backgroundImages)
            {
                Images.Add(backgroundImage);
                await Task.Delay(500);
            }

            IsLoading = false;
        }

        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

Edit **MainPage.xaml.cs**

Add following lines

```csharp
public SelectImageViewModel ViewModel { get; set; }

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    ViewModel = new SelectImageViewModel();
}
```

Edit **MainPage.xaml**

Replace page resources 

```xml
<Page.Resources>
    <DataTemplate x:Key="BackgroundImageTemplateWide"
                  x:DataType="local:BackgroundImageDescription">
        <Border x:Name="ItemBorder"
                Width="300"
                Height="200"
                Margin="8"
                Background="{ThemeResource ButtonBackgroundThemeBrush}">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="1*" />
                    <ColumnDefinition Width="2*" />
                </Grid.ColumnDefinitions>

                <TextBlock Grid.Column="0"
                           Grid.ColumnSpan="2"
                           Margin="8"
                           VerticalAlignment="Bottom"
                           FontWeight="Bold"
                           Foreground="{ThemeResource ButtonForegroundThemeBrush}"
                           Text="{x:Bind Description}" />
                <Image Grid.Column="1"
                       Margin="8"
                       Source="{x:Bind ThumbnailUri}"
                       Stretch="Uniform" />
            </Grid>
        </Border>
    </DataTemplate>

    <DataTemplate x:Key="BackgroundImageTemplateNarrow"
                  x:DataType="local:BackgroundImageDescription">
        <Border x:Name="ItemBorder"
                Width="256"
                Height="80"
                Margin="4"
                Background="{ThemeResource ButtonBackgroundThemeBrush}">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="1*" />
                    <ColumnDefinition Width="2*" />
                </Grid.ColumnDefinitions>

                <TextBlock Grid.Column="0"
                           Grid.ColumnSpan="2"
                           Margin="4"
                           VerticalAlignment="Bottom"
                           FontWeight="Bold"
                           Foreground="{ThemeResource ButtonForegroundThemeBrush}"
                           Text="{x:Bind Description}" />
                <Image Grid.Column="1"
                       Margin="4"
                       Source="{x:Bind ThumbnailUri}"
                       Stretch="Uniform" />
            </Grid>
        </Border>
    </DataTemplate>
</Page.Resources>
```

Replace main grid

```xml
<Grid x:Name="LayoutRoot"
      Margin="24 8"
      Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>

    <TextBlock Grid.Row="0"
               Style="{ThemeResource TitleTextBlockStyle}"
               Text="My Whiteboard" />
    <TextBlock Grid.Row="1"
               Style="{ThemeResource SubtitleTextBlockStyle}"
               Text="Select Image" />

    <ProgressRing Grid.Row="2"
                  Width="50"
                  Height="50"
                  HorizontalAlignment="Center"
                  VerticalAlignment="Center"
                  IsActive="{x:Bind ViewModel.IsLoading, Mode=OneWay}" />

    <GridView x:Name="RoomsGridView"
              Grid.Row="2"
              IsItemClickEnabled="True"
              ItemTemplate="{StaticResource BackgroundImageTemplateWide}"
              ItemsSource="{x:Bind ViewModel.Images}"
              SelectionMode="None" />

    <VisualStateManager.VisualStateGroups>
        <VisualStateGroup x:Name="WindowStates">
            <VisualState x:Name="WideState">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="800" />
                </VisualState.StateTriggers>
                <VisualState.Setters>
                    <Setter Target="LayoutRoot.Margin" Value="24 8" />
                    <Setter Target="RoomsGridView.ItemTemplate" Value="{StaticResource BackgroundImageTemplateWide}" />
                </VisualState.Setters>
            </VisualState>
            <VisualState x:Name="NarrowState">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="0" />
                </VisualState.StateTriggers>
                <VisualState.Setters>
                    <Setter Target="LayoutRoot.Margin" Value="12 8" />
                    <Setter Target="RoomsGridView.ItemTemplate" Value="{StaticResource BackgroundImageTemplateNarrow}" />
                </VisualState.Setters>
            </VisualState>
        </VisualStateGroup>
    </VisualStateManager.VisualStateGroups>
</Grid>
```

At the end of this part the app should look like this:

![Session Viewer](AdaptiveUi/SessionView.gif)


***

Go on with [[Page Navigation|Page-Navigation]].