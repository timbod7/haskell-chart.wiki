After writing your first chart you want to render it to some output. At the time of writing there are two backends to do so:

 * [Chart-cairo][repo-chart-cairo] - The original backend based on the [cairo][pkg-cairo] library.
 * [Chart-diagrams][repo-chart-diagrams] - A backend based on the [diagrams][pkg-diagrams] library.

To use one of them you have to import their main module and call their rendering function `runBackend`. As a result you will get backend specific rendering instructions to use.

## Examples

### Chart-cairo


### Chart-diagrams

[repo-chart-cairo]: https://github.com/timbod7/haskell-chart/tree/master/chart-cairo
[repo-chart-diagrams]: https://github.com/timbod7/haskell-chart/tree/master/chart-diagrams

[pkg-cairo]: http://hackage.haskell.org/package/cairo
[pkg-diagrams]: http://hackage.haskell.org/package/diagrams-lib