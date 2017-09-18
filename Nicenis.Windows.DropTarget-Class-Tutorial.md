# Introduction
DropTarget is a static class that provides a little functionalities for a drop target. 

# Requirements
You have to reference the Nicenis.dll.

# Basic Usage
The AllowDrop attached property is required to be set to true. This property also updates the UIElement.AllowDrop property.
* **AllowDrop**: Indicating whether the element can be used as the target of a drag-and-drop operation.
This is an example.

```xml
<Window x:Class="DropTargetSample.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:n="clr-namespace:Nicenis.Windows;assembly=Nicenis"
        Title="MainWindow" Height="200" Width="200">

    <!-- This border acts as a drop target.-->
    <Border
        n:DropTarget.AllowDrop="True"
        Margin="30"
        Background="LightGray"
        />
</Window>
```

You can use the following attached properties to react when a dragged item enters or hovers.
* **IsDragOver**: Indicating whether a dragged item is in the drop target.
* **IsDragHover**: Indicating whether a dragged item is hovering in the drop target.
The following is an example.

```xml
<Window x:Class="DropTargetSample.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:n="clr-namespace:Nicenis.Windows;assembly=Nicenis"
        Title="MainWindow" Height="200" Width="200">

    <!-- This border acts as a drop target.-->
    <Border n:DropTarget.AllowDrop="True" Margin="30">
        <Border.Style>
            <Style TargetType="Border">
                <Style.Triggers>
                    <!-- If a dragged item is in the drop target. -->
                    <Trigger Property="n:DropTarget.IsDragOver" Value="True">
                        <Setter Property="Background" Value="Green" />
                    </Trigger>

                    <!-- If a dragged item is hovering. -->
                    <Trigger Property="n:DropTarget.IsDragHover" Value="True">
                        <Setter Property="Background" Value="LightGreen" />
                    </Trigger>
                </Style.Triggers>

                <Setter Property="Background" Value="LightGray" />
            </Style>
        </Border.Style>
    </Border>
</Window>
```

It looks like this image if you hover a dragged item.

![Sample Image](https://github.com/Nicenis/Nicenis-Documentation-Files/blob/master/Nicenis.Windows.DropTarget%20Tutorial/Sample%20Image.png)

[Download the ](https://github.com/Nicenis/Nicenis-Documentation-Files/raw/master/Nicenis.Windows.DropTarget%20Tutorial/DropTargetSample.zip)
[file:Download the sample project|DropTargetSample.zip]