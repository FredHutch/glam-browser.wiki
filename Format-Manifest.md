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