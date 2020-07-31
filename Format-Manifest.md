In the simplest version of the manifest, one or more datasets are listed in JSON
format, including top-level keys for:

- `page_title`: The title displayed at the top of the page
- `page_description`: A longer description of all of the datasets found on the page
- `contents`: A list of datasets

Each dataset is summarized with:
- `fp`: The path to the GLAM index HDF5 file in the data folder
- `name`: The short name used to describe the dataset
- `description`: A longer description of the dataset.

Note that all description fields support formatting with [Markdown](https://en.wikipedia.org/wiki/Markdown).

Simple Example:

```json
{
    "page_title": "Title at the top of the page",
    "page_description": "Text with more room to describe the collection of data which is found in this folder.",
    "contents": [
        {
            "fp": "name-of-file-within-folder.hdf5",
            "name": "Short name for dataset",
            "description": "Longer description of this dataset."
        },
        {
            "fp": "name-of-second-file-within-folder.hdf5",
            "name": "Short name for second dataset",
            "description": "Longer description of this second dataset."
        }
    ]
}
```


### Adding multiple pages

To host multiple pages from the same server, you can add a top-level key with the name for each page.
With this multi-page format, the simple manifest listed above becomes:


```json
{
    "main": {
        "page_title": "...",
        "page_description": "...",
        "contents": [
            ...
        ]
    },
    "second_page": {
        "page_title": "...",
        "page_description": "...",
        "contents": [
            ...
        ]
    },
}
```


To access these pages, just add the page name after the URL. For example, 
if the browser is hosted at `http://0.0.0.0:8050/`, that URL will load 
the `main` page and then you can access the second page at 
`http://0.0.0.0:8050/second_page`. 


### Adding password protection

You have the option of setting a password to restrict access to any dataset.
This is done in a rather simple way, by setting a key in the manifest which
must be provided in the URL in order for the page to load. The data is protected
from being accessed via the browser, but the user is responsible for controlling
access to the underlying data and this should not be misconstrued as a comprehensive
data privacy measure.

Here is an example of how to add the `'key'` to the manifest (note that it must start with a `#`).

```json
{
    "main": {
        "page_title": "...",
        "page_description": "...",
        "contents": [
            ...
        ]
    },
    "second_page": {
        "page_title": "...",
        "page_description": "...",
        "contents": [
            ...
        ],
        "key": "#abcdef1234"
    },
}
```


To access the second page, you must use the URL `http://0.0.0.0:8050/second_page#abcdef1234`


### Adding default metadata

It can be helpful to define the metadata which is used as the default for various
fields in the browser. This does not restrict what options are available to the user,
but it does change what plots will be shown to the user when they first load a given
dataset. You can add the default fields for each dataset as follows:


```json
{
    "main": {
        "page_title": "...",
        "page_description": "...",
        "contents": [
            {
                "fp": "glam.index.hdf5",
                "name": "Microbiome Experiment",
                "description": "Description of microbiome experiment",
                "defaults": {
                    "parameter": "treatment",
                    "x": "timepoint",
                    "color": "treatment",
                    "plot_type": "line",
                    "overlay_label": "timepoint",
                }
            }
        ]
    }
}
```


The fields in the `"defaults"` dict are:

- `parameter`: The parameter in the `--formula` (if specified with _geneshot_) which is selected by default in multiple panels in the browser
- `x`: The column of the metadata selected as the X-axis in the single CAG abundance display
- `color`: The column of the metadata selected as the color in the single CAG abundance display
- `plot_type`: The type of plot in the single CAG abundance display (`scatter`, `line`, `boxplot`, or `strip`)
- `overlay_label`: The column of the metadata used to color specimens in the beta diversity ordination panel