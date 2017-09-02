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