#### 1. How do I manually specify the range of a chart?

Each axis has a generator (of type `AxisFn a`) that builds the axis based upon the points plotted against that axis. The default generator is `autoScaledAxis` and automatically scales the axis to have a range large enough to show all of the points. You can override the default generator to use `scaledAxis`, and specify the range explicitly:

```
chart = do
    layout_y_axis . laxis_generate .= scaledAxis def (-10,80)
    ...
```