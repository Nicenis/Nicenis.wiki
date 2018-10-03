# Introduction

Localization with Resx files in XAML is usually coded with the x:Static markup extension like this:

```xaml
xmlns:p="clr-namespace:NicenisTestGui.Properties"
...
<TextBlock Text="{x:Static p:MainStrings.Welcome}" />
```

It is simple, but the x:Static does not support runtime langauge change.
If user wants to change display language, restarting app is required.

# Using the LocalStringExtension

The LocalStringExtension is a markup extension that supports runtime langauge change.
It also supports WPF UI designer. It can be used like this:

```xaml
xmlns:p="clr-namespace:NicenisTestGui.Properties"
xmlns:n="clr-namespace:Nicenis.Windows.Data;assembly=Nicenis"
...
<TextBlock Text="{n:LocalString Welcome, {x:Static p:MainStrings.ResourceManager}}" />
```

And when user wants to change display language, just run the code like this:

```C#
// Changes the current culture.
Thread.CurrentThread.CurrentCulture
    = Thread.CurrentThread.CurrentUICulture
    = new CultureInfo("ko");

// Refreshes resource strings in the current UI thread.
LocalStringExtension.RefreshAsync();
```

That's it.

# Multiple UI threads

The LocalStringExtension is designed with multiple UI threads in mind.
If multiple UI threads are used in your app, you can refresh resource strings in all UI threads like this:

```C#
// Refreshes resource strings in all UI threads.
// This method is thread-safe.
LocalStringExtension.RefreshAllAsync();
```

# References

The LocalStringExtension is inspired by:

https://codinginfinity.me/post/2015-05-10/localization_of_a_wpf_app_the_simple_approach

