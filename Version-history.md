# 1.2.1

- Fixed #114: animation runs after image was unloaded when it's unloaded before the animation has finished loading

# 1.2.0

- Fixed #68: Expose the AnimationCompleted event on AnimationBehavior (thanks to @alexbereznikov!)

# 1.1.10

- Fixed #105: a false `EndOfStreamException` was sometimes thrown during rendering.

# 1.1.9

- Fixed #98: support for corrupted GIFs with extraneous bytes between blocks.
- Minor performance improvements (allocate byte buffers less often)

# 1.1.8

- Fixed #62: seek to beginning of stream before loading GIF; ensure stream is seekable.

# 1.1.7

- Fixed #91: fallback to a static image wasn't working on UWP

# 1.1.6

- Fixed #77
  - changing `RepeatBehavior` was causing the animation to be reinitialized
  - `Animator` was incorrectly disposing the stream provided by the user

# 1.1.5

- Fixed #78: crash due to a `NullReferenceException` on the finalizer thread

# 1.1.4

- Fixed #74: designer crash when the image doesn't exist

# 1.1.3

- Fixed #71: rendering error when frame has an invalid size

# 1.1.2

- Fixed #66: source files were kept open for non-GIF images even after they were unloaded

# 1.1.1

- Implemented #54: add support for animated brush

# 1.1.0

- Added support for Silverlight (thanks @tpola!)

# 1.0.9

- Implemented #28: add `DownloadProgress` event to `AnimationBehavior` class

# 1.0.8

- Implemented #33: add `Rewind()` method to `Animator` class

# 1.0.7

- Fixed #37: fix error when `AutoStart` is false and animation is started manually from the `Loaded` event handler

# 1.0.6

- Fixed #27: wrong dependency version for .NET 4.0

# 1.0.5

- Fixed #27: leaked `Animator` instances when the `Image` is unloaded or never loaded

# 1.0.4

- Fixed #29: handling of unknown frame disposal method

# 1.0.3

- Fixed memory leak when animation source is changed before previous animation is completely loaded

# 1.0.2

- Fixed bug in `Animator.Dispose` where `Cancel` was called on the wrong `CancellationTokenSource`

# 1.0.1

- Fixed LZW decoding issue in some optimized images when the code table is full (#19)  
- Fixed bug in error reporting (failed to raise the Error event)

# 1.0.0

First stable release