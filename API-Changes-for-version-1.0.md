Whilst previous versions of the library have had minor API, version 1.0 brings several significant changes.

Separation of backend imports
-----------------------------

Now there is a clean package level separation between the chart core
and the rendering backend, this is reflected in the imports. Typically
two imports are required:

```Haskell
import Graphics.Rendering.Chart
import Graphics.Rendering.Chart.Backend.Cairo
```

Use of Control.Lens
-------------------

The [Control.Lens][lens] package has sufficient community acceptance
to be the prefered record access library for haskell. The chart
library has hence migrated from [Data.Accessor][da] to the lens
library. The lens library is large, with a huge number of operations
(a short overview is [here][lens-info]). However in the context of the
chart library, the two main operators required are `.~` - which purely
updates a value pointed to by a lens, and standard function
composition `.`, which composes lens to "point" at subvalues. A simple
example:

```Haskell
setLinesBlue :: PlotLines a b -> PlotLines a b
setLinesBlue = plot_lines_style  . line_color .~ opaque blue
```

and there are many more examples in the various test and demo charts.

Use of Data.Default
-------------------

The chart library makes available default values of many types to
reduce the code required to draw a chart. In prior versions, defaults
have been provided via a constant value, eg:

```Haskell
defaultPlotLines :: PlotLines x y
```

The library now uses [Data.Default.Class][ddc] to give a consistent
API to defaults. Instances of this typeclass

```Haskell
class Default a where
    def :: a
```

are provided for each value. Hence in user code where one previously
wrote `defaultXXX`, one now just writes `def`.

The old names are still available, but marked as deprecated, and will be removed in a future release.

[lens]: http://hackage.haskell.org/packages/archive/lens/1.2/doc/html/Control-Lens.html
[da]: http://hackage.haskell.org/package/data-accessor
[lens-info]: https://www.fpcomplete.com/school/pick-of-the-week/basic-lensing
[ddc]: http://hackage.haskell.org/package/data-default-class-0.0.1
