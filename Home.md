A library for rendering 2D charts from Haskell.

# Features

### Plot Types
A variety of plot types are supported, including line, point, error
bars and area fills. Drawing traditional bar charts and pie
charts is also straightforward. By default, axis scaling and labelling
is fully automatic, though can be manually overridden. Logarithmic axes
are also supported.

Layouts can be stacked to display multiple charts in a single image.

New plot types can be easily defined, either directly in user code, or
contributed as additions to the library.

### Strongly Typed
A layout is parametrised in the API by the types of its axes. Numeric
types are supported, of course, but also `DateTime` and indexed
values. Lenses are used to simplify access to the data model.

### Abstract Backend
Thanks to a successful Google Summer of Code project, rendering is now
done through an abstracted backend API. Currently
supported are Cairo and Diagrams, though implementing additional
backends is straightforward. The cairo backend can render to
PNG, PS, SVG and PDF files, as well as directly to GTK windows. The
diagrams backend can render to SVG and PS files.

### Picking Support
Although the library doesn't support interactivity directly, it
produces "pick functions" which map from device coordinates back to
model coordinates and chart elements. These functions can be used to
create simple interactivity.

# Gallery

Click on the example below to enlarge and view its Haskell source.

[[Example 1|example 1]]<br>
![Example 1](https://github.com/timbod7/haskell-chart/wiki/images/example1_small.png)

[[Example 2|example 2]]<br>
![Example 2](https://github.com/timbod7/haskell-chart/wiki/images/example2_small.png)

[[Example 3|example 3]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example3_small.png)

[[Example 4|example 4]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example4_small.png)

[[Example 5|example 5]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example5_small.png)

[[Example 6|example 6]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example6_small.png)

[[Example 7|example 7]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example7_small.png)

[[Example 8|example 8]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example8_small.png)

[[Example 9|example 9]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example9_small.png)

[[Example 10|example 10]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example10_small.png)

[[Example 11|example 11]]<br>
Complete working project of this example: https://github.com/chrissound/HaskellChartBarGraphExample
![](https://github.com/timbod7/haskell-chart/wiki/images/example11_small.png)

[[Example 12|example 12]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example12_small.png)

[[Example 13|example 13]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example13_small.png)

[[Example 14|example 14]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example14_small.png)

[[Example 15|example 15]]<br>
![](https://github.com/timbod7/haskell-chart/wiki/images/example15_small.png)

# Documentation

There are some [basic instructions](wiki/Getting-started) on getting up and running using the stack tool.

The haddock API documentation is available from Hackage:

* [Chart](http://hackage.haskell.org/package/Chart). 
* [Chart-cairo](http://hackage.haskell.org/package/Chart-cairo)
* [Chart-diagrams](http://hackage.haskell.org/package/Chart-diagrams)

A [FAQ](wiki/Frequently-Asked-Questions) is under construction, and there is [a page](wiki/How-to-use-backends) on configuring and using the various backend combinations.

# Release Notes

* [V1.0- V1.3](wiki/Release-notes)

# Download and Installation

The stable version of the library is available from Hackage. To
install the core library and the diagrams backend:

    cabal update
    cabal install chart-diagrams

For the cairo backend, it is recommended to install and test gtk2hs
first.  There are
[instructions](http://www.haskell.org/haskellwiki/Gtk2Hs/Installation)
on the Haskell wiki. Once that is done, installation of the chart
library and cairo backend is also straightforward:

    cabal update
    cabal install chart-cairo

The development version of the library is available via git from [the
GitHub repository](https://github.com/timbod7/haskell-chart).

# Credits

Thanks to following for contributing patches:

  * David Roundy
  * Francisco Jerez
  * Russell O'Connor
  * Eugene Kirpichov
  * Malcolm Wallace
  * Bradford Larsen
  * John Lato
  * Khudyakov Alexey
  * Dimitris Karangelos 
  * Jan Bracker
  * Ben Gamari
  * Douglas Burke
  * Anton Vorontsov

# Contact

The [Mailing List](http://projects.haskell.org/cgi-bin/mailman/listinfo/chart) sees little traffic now. Most communications happens via the GitHub issue tracker. Feel free to use either.

Pull requests welcome! 