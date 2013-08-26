After writing your first chart you want to render it to some output. At the time of writing there are two backends to do so:

 * [Chart-cairo][repo-chart-cairo] - The original backend based on the [Cairo][pkg-cairo] library.
 * [Chart-diagrams][repo-chart-diagrams] - A backend based on the [Diagrams][pkg-diagrams] library.

To use one of them you have to import their main module and call their rendering function `runBackend`. As a result you will get backend specific rendering instructions to use.

Usually `runBackend` function has two parameters. The first is a backend specific environment to configure the backend and the second is a `ChartBackend` instance that contains the rendering instructions to execute. 
The backend will provide a way to construct a environment for your needs. Cairo and Diagrams both offer a `defaultEnv` function for this purpose.

The environments usually needs to be configured with a `AlignmentFns`. They are used to realign lines and fills in a diagrams to pixels boundaries in case you render to a bitmap. Charts provides the two instances `bitmapAlignmentFns` and `vectorAlignmentFns`. Use the first when rendering to bitmaps (e.g. PNGs) and the second when rendering vector based graphics (e.g. SVG, EPS, PDF).

## Examples

### Chart-cairo

To use the Cairo backend use the following import:

```haskell
import Graphics.Rendering.Chart.Backend.Cairo 
```

A configuration environment can be created using `defaultEnv` function. Afterwards you can call `runBackend` to create a Cairo `Render` instance from your `ChartBackend`.

```haskell
defaultEnv :: AlignmentFns -> CEnv
runBackend :: CEnv -> ChartBackend a -> Graphics.Rendering.Cairo.Render a
```

As a convenience the module also offers some utilities to get started quickly:

```haskell
data CairoBackend = CairoPNG | CairoSVG | CairoPS | CairoPDF
renderToFile :: ChartBackend a -> CairoBackend -> Int -> Int -> FilePath -> IO ()

renderableToPNGFile :: Renderable a -> Int -> Int -> FilePath -> IO (PickFn a)
renderableToPDFFile :: Renderable a -> Int -> Int -> FilePath -> IO ()
renderableToPSFile  :: Renderable a -> Int -> Int -> FilePath -> IO ()
renderableToSVGFile :: Renderable a -> Int -> Int -> FilePath -> IO ()
```

`renderToFile` offers to render a `ChartBackend` instance to a file of `CairoBackend` type with the given width and height. Most of the time charts are produced in form of `Renderable`s. This is why the other four functions are also offered to write a `Renderable` to a file directly. They also handle creating the environment themselves.

Have a look at [this example](https://github.com/timbod7/haskell-chart/wiki/example-5) to see how this works in action.

### Chart-diagrams

To use the Diagrams backend use the following import:

```haskell
import Graphics.Rendering.Chart.Backend.Diagrams
```

A configuration environment can be created using `defaultEnv` function. Afterwards you can call `runBackend` to create a Cairo `Diagram b R2` instance from your `ChartBackend`.

```haskell
defaultEnv :: AlignmentFns -> Double -> Double -> IO (DEnv b)
runBackend :: (...) => DEnv b -> ChartBackend a -> (Diagram b R2, a)
```

The width and height of the final output has to be supplied to `defaultEnv`. Creating an environment is a `IO` operation since this caches the available fonts for latter (pure) use inside the produces diagram.

As a convenience the module also offers some utilities to get started quickly:

```haskell
runBackendR :: (...) => DEnv b -> Renderable a -> (Diagram b R2, PickFn a)

renderableToSVG       :: Renderable a -> Double -> Double -> IO (Text.Blaze.Svg11.Svg, PickFn a)
renderableToSVGString :: Renderable a -> Double -> Double -> IO (Data.ByteString.Lazy.ByteString, PickFn a)
renderableToSVGFile   :: Renderable a -> Double -> Double -> FilePath -> IO (PickFn a)
renderableToEPSFile   :: Renderable a -> Double -> Double -> FilePath -> IO (PickFn a)
```

Most of the time charts are produced in form of `Renderable`s. This is why the utilities take a `Renderable` instead of a `ChartBackend`. `runBackendR` does the same a `runBackend` but takes a `Renderable` instead of a `ChartBackend`. The `renderableToSVG` and `renderableToSVGString` produce a SVG, either as `Svg` or as `ByteString`. Like this the diagrams can be embedded into other SVG documents. The last two function write the result to a SVG or EPS file directly.

There are also primed versions of the last four function that take a custom `DEnv` instead of width and height as arguments. This is useful to share the environment between multiple call to prevent loading the fonts more then once.

Here is a complete example of how to use this backend:

```haskell
import Graphics.Rendering.Chart 
import Graphics.Rendering.Chart.Backend.Diagrams
import Data.Default.Class
import Control.Lens
import System.Environment(getArgs)

chart = toRenderable layout 
  where
    values = [ ("Mexico City",19.2,e), ("Mumbai",12.9,e)
             , ("Sydney",4.3,e), ("London",8.3,e), ("New York",8.2,e1) ]
    e = 0
    e1 = 25
    pitem (s,v,o) = pitem_value .~ v
                  $ pitem_label .~ s
                  $ pitem_offset .~ o
                  $ def

    layout = pie_title .~ "Relative Population"
           $ pie_plot . pie_data .~ map pitem values
           $ def

main1 ["svg"] = renderableToSVGFile chart 800 600 "example5.svg"
main1 ["eps"] = renderableToEPSFile chart 800 600 "example5.eps"

main = getArgs >>= main1
```

[repo-chart-cairo]: https://github.com/timbod7/haskell-chart/tree/master/chart-cairo
[repo-chart-diagrams]: https://github.com/timbod7/haskell-chart/tree/master/chart-diagrams

[pkg-cairo]: http://hackage.haskell.org/package/cairo
[pkg-diagrams]: http://hackage.haskell.org/package/diagrams-lib