# Navigation overview

Using pages and browser like navigation between pages. Back navigation with handling of physical back buttons is provided.
The central point is the *SystemNavigationManager* which provides forward navigation with kind of navigation data and back navigation.

# Add Whiteboard Page

Creating new blank page **DrawingCanvas**

Edit **DrawingCanvas.xaml.cs**

```sharp
using System;
using Windows.UI.Core;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media.Imaging;
using Windows.UI.Xaml.Navigation;
```

...

```csharp
private string currentSessionUri;

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    var systemNavigationManager = SystemNavigationManager.GetForCurrentView();
    systemNavigationManager.AppViewBackButtonVisibility = Frame.CanGoBack ? AppViewBackButtonVisibility.Visible : AppViewBackButtonVisibility.Collapsed;
    systemNavigationManager.BackRequested += SystemNavigationManagerOnBackRequested;

    currentSessionUri = (string)e.Parameter;
    var backImageSource = LoadImage(currentSessionUri);
    BackImage.Source = backImageSource;
}

private void SystemNavigationManagerOnBackRequested(object sender, BackRequestedEventArgs backRequestedEventArgs)
{
    if (Frame.CanGoBack)
    {
        backRequestedEventArgs.Handled = true;
        Frame.GoBack();
    }
}

public static BitmapImage LoadImage(string url)
{
    return new BitmapImage(new Uri(url, UriKind.Absolute));
}

private void OnLoadedMainPage(object sender, RoutedEventArgs e)
{
}
```

Edit **DrawingCanvas.xaml**

```xml
<Page x:Class="MyWhiteboard.DrawingCanvas"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
      xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
      d:DesignHeight="300"
      d:DesignWidth="400"
      Loaded="OnLoadedMainPage"
      mc:Ignorable="d">

    <Grid Background="#FFE6E6E6">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>

        <Viewbox Grid.Row="1">
            <Grid Width="1920"
                  Height="1200"
                  Background="#FFFFFFFF">
                <Image x:Name="BackImage"
                       Stretch="Uniform" />
            </Grid>
        </Viewbox>
    </Grid>
</Page>
```

Edit **MainPage.xaml** adding event handler for *ItemClick*

```xml
<GridView x:Name="RoomsGridView"
             Grid.Row="2"
             IsItemClickEnabled="True"
             ItemClick="GridViewOnItemClick"
             ItemTemplate="{StaticResource BackgroundImageTemplateWide}"
             ItemsSource="{x:Bind ViewModel.Images}"
             SelectionMode="None" />
```

Edit **MainPage.xaml.cs** adding event handler

```csharp
private void GridViewOnItemClick(object sender, ItemClickEventArgs e)
{
    var backgroundImageDescription = (BackgroundImageDescription)e.ClickedItem;
    Frame.Navigate(typeof(DrawingCanvas), backgroundImageDescription.ImageUri);
}
```


***

Go on with [[Inking Basics|Inking-Basics]].