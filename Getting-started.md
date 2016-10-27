Here's some minimal instructions to get the Chart library up and running.

Follow the [installation instructions][1] for the haskell stack tool.

In an empty directory, create a minimal `stack.yaml` file:

```
resolver: lts-7.5
packages: []
extra-deps: []
```

and run

```
stack setup
stack build Chart-diagrams
```

Then create a script to draw a chart called `mychart.hs`:

```
import Graphics.Rendering.Chart.Easy
import Graphics.Rendering.Chart.Backend.Diagrams(toFile)

signal :: [Double] -> [(Double,Double)]
signal xs = [ (x,(sin (x*3.14159/45) + 1) / 2 * (sin (x*3.14159/5))) | x <- xs ]

main = toFile def "mychart.svg" $ do
    layout_title .= "Amplitude Modulation"
    setColors [opaque blue, opaque red]
    plot (line "am" [signal [0,(0.5)..400]])
    plot (points "am points" (signal [0,7..400]))
```

and generate the output file with

```
stack run-ghci mychart.hs
```

Note that this example uses the [diagrams backend][2]. This backend
is slower than the [cairo][3] one, but doesn't depend on [gtk2hs][4]
(which needs extra installation steps).

[1]:https://docs.haskellstack.org/en/stable/install_and_upgrade/
[2]:https://hackage.haskell.org/package/Chart-diagrams
[3]:https://hackage.haskell.org/package/Chart-cairo
[4]:https://github.com/gtk2hs/gtk2hs