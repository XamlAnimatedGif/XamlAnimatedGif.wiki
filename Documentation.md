# XamlAnimatedGif documentation

## Installation

Currently, the only supported way to install XamlAnimatedGif into your project is to use the [NuGet package](https://www.nuget.org/packages/XamlAnimatedGif/). Just use the package manager dialog, or install it from the package manager console:

    PM> Install-Package XamlAnimatedGif

If there is enough demand for it, I will also publish the binaries directly, but now that NuGet has been widely adopted by .NET developers, I doubt it will be necessary.

Alternatively, you can build XamlAnimatedGif from the source, and reference the binaries directly.

## Basic usage

After you have installed XamlAnimatedGif, add an XAML namespace mapping for the library in your `Window`/`Page`/`UserControl`/whatever:

- WPF

        xmlns:gif="https://github.com/XamlAnimatedGif/XamlAnimatedGif"

    or

        xmlns:gif="clr-namespace:XamlAnimatedGif;assembly=XamlAnimatedGif"

- WinRT or Universal Windows Platform

        xmlns:gif="using:XamlAnimatedGif"

To display an animated GIF, place an `Image` control in your XAML, and set the `AnimationBehavior.SourceUri` property to the URI* of the GIF image:

    <Image gif:AnimationBehavior.SourceUri="Images/loading.gif" />

That's it! You can of course set other properties of the `Image` control as usual -- just don't set the `Source` property, as it would conflict with the one set by XamlAnimatedGif.
