# Installation

Currently, the only supported way to install XamlAnimatedGif into your project is to use the [NuGet package](https://www.nuget.org/packages/XamlAnimatedGif/). Just use the package manager dialog, or install it from the package manager console:

    PM> Install-Package XamlAnimatedGif

If there is enough demand for it, I will also publish the binaries directly, but now that NuGet has been widely adopted by .NET developers, I doubt it will be necessary.

Alternatively, you can build XamlAnimatedGif from the source, and reference the binaries directly.

# Basic usage

After you have installed XamlAnimatedGif, add an XAML namespace mapping for the library in your `Window`/`Page`/`UserControl`/whatever:

- WPF

    ```xaml
    xmlns:gif="https://github.com/XamlAnimatedGif/XamlAnimatedGif"
    ```
    or
    ```xaml
    xmlns:gif="clr-namespace:XamlAnimatedGif;assembly=XamlAnimatedGif"
    ```

- WinRT or Universal Windows Platform

    ```xaml
    xmlns:gif="using:XamlAnimatedGif"
    ```

To display an animated GIF, place an `Image` control in your XAML, and set the `AnimationBehavior.SourceUri` property to the URI* of the GIF image:

```xaml
<Image gif:AnimationBehavior.SourceUri="Images/loading.gif" />
```

That's it! You can of course set other properties of the `Image` control as usual -- just don't set the `Source` property, as it would conflict with the one set by XamlAnimatedGif.

# Choosing the GIF image to display

There are two ways of setting a GIF image:

- The `SourceUri` property accepts the following URI schemes:

    | URI scheme            | WPF                | WinRT/UWP          | Comments                    |
    |:----------------------|:------------------:|:------------------:|:----------------------------|
    | `http://`, `https://` | :white_check_mark: | :white_check_mark: | Images will first be downloaded to a local temporary file |
    | `file://`             | :white_check_mark: | :white_check_mark: |                             |
    | `pack://`             | :white_check_mark: |                    |                             |
    | `ms-appx:`            |                    | :white_check_mark: |                             |
    | `ms-appdata:`         |                    | :white_check_mark: |                             |
    | `ms-resource:`        |                    | :white_check_mark: |                             |

    Note that relative URIs are supported, provided that the `BaseUri` is available (virtually always for `Image` controls declared in XAML, but not for e.g. an `Image` created from code-behind).

    You can set the `SourceUri` property from XAML with a hard-coded value (as shown in the first example), or by binding it to a property of the `DataContext`. You can also set it from code:

```csharp
AnimationBehavior.SetSourceUri(imageControl, uri);
```

- The `SourceStream` property accepts any **seekable** stream. In other words, you can use e.g. a file or memory stream, but not a network stream, because it doesn't support seeking to a specific position.

# Setting the repeat behavior

By default, XamlAnimatedGif uses the repeat count specified in the image, if any; if the image doesn't have a repeat count, the default is to run the animation only once.

You can force a specific repeat count by setting the `RepeatBehavior` property. Valid values are the same as for standard XAML animations:

```xaml
<Image gif:AnimationBehavior.SourceUri="Images/loading.gif"
       gif:AnimationBehavior.RepeatBehavior="3x" /> <!-- repeat 3 times -->

<Image gif:AnimationBehavior.SourceUri="Images/loading.gif"
       gif:AnimationBehavior.RepeatBehavior="0:0:10" /> <!-- repeat for 10 seconds -->

<Image gif:AnimationBehavior.SourceUri="Images/loading.gif"
       gif:AnimationBehavior.RepeatBehavior="Forever" /> <!-- repeat forever -->
```

You can also set the repeat behavior from code:

```csharp
AnimationBehavior.SetRepeatBehavior(imageControl, new RepeatBehavior(3));
AnimationBehavior.SetRepeatBehavior(imageControl, new RepeatBehavior(TimeSpan.FromSeconds(10)));
AnimationBehavior.SetRepeatBehavior(imageControl, RepeatBehavior.Forever);
```
