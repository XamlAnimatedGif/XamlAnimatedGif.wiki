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

There are two way of setting a GIF image:

- The `SourceUri` property accepts the following URI schemes:

    | URI scheme            | WPF                | WinRT/UWP          | Comments                    |
    |:----------------------|:------------------:|:------------------:|:----------------------------|
    | `http://`, `https://` | :white_check_mark: | :white_check_mark: | Images first will be downloaded to a local temporary file |
    | `file://'             | :white_check_mark: | :white_check_mark: |                             |
    | `pack://`             | :white_check_mark: |                    |                             |
    | `ms-appx:`            |                    | :white_check_mark: |                             |
    | `ms-appdata:`         |                    | :white_check_mark: |                             |
    | `ms-resource:`        |                    | :white_check_mark: |                             |

    Note that relative URI are supported, provided that the `BaseUri` is available (virtually always for in XAML, but not for e.g. an image created from code-behind).

- The `SourceStream` property accepts any **seekable** stream. In other words, you can use e.g. a file or memory stream, but not a network stream, because it doesn't support seeking to a specific position.

