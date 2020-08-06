Any issues associated with the GLAM Browser which have been identified, but
which do not appear to have an immediate solution are noted and described
here. If you have a new issue to report, we would very much appreciate if
you would submit it [here](https://github.com/FredHutch/glam-browser/issues).

### Hover Text on Annotation Heatmap

For some datasets, the text that appears when hovering the cursor over
the CAG annotation heatmap plot does not match the position shown on the
axes, or the value shown on the color scale (the shading of each rectangle).
After some investigation it seems clear that:

- The value shown on the color scale accurately matches the value associated
with the appropriate axis labels, and
- The value shown in the hover text is an accurate reflection of the CAG
and annotation categories shown in that text box, but
- The position at which the hover text is shown is out of sync with the
position of those CAG or annotation categories on the axis labels.

This issue only occurs sporadically, and it appears to be a bug with the
underlying Plotly library used to render the plot. An issue has been submitted
to that team, and when a fix is implemented we will make sure to include it
in the GLAM Browser to fix this issue.