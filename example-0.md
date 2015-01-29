This chart:

![](https://github.com/timbod7/haskell-chart/wiki/images/example0.png)

was produced by these ghci commands:

```
$ ghci -package Chart-gtk
...
Prelude> :m Graphics.Rendering.Chart.Gtk.Simple
Prelude Graphics.Rendering.Chart.Gtk.Simple> plotWindow [0,0.1..2.9] sin
```
