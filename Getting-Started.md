To launch the GLAM Browser with your own data, you need to:

- [Index your _geneshot_ results file(s)](#1-indexing-geneshot-results-files)
- [Set up your local environment](#2-setting-up-your-local-environment)
- [Launch the browser](#3-launching-the-browser)

### 1. Indexing _geneshot_ results file(s)

In order to view a set of `geneshot` results, you must first generate a GLAM index
file using the `index.nf` utility in this repository. That `*.index.hdf5` file may
then be viewed in the GLAM Browser. To process a single `geneshot` output file to 
produce the GLAM index file, use the `index.nf` utility as follows
(e.g., on `geneshot.results.hdf5`):

```#!/bin/bash
Usage:

nextflow run FredHutch/glam-browser <ARGUMENTS>
    
Arguments:
  --input               Geneshot results (".hdf5") file to process
  --output_folder       Folder for output GLAM index
  --output_prefix       Prefix used to name the GLAM index (".index.hdf5" will be appended)
```


### 2. Setting up your local environment

While it is straightforward to load a single experiment, the GLAM Browser is set
up with the option to display the results of multiple experiments. In the simplest
approach, all of the index files that you wish to display will be placed in a local
folder (e.g. `data/`) and then the GLAM Browser is launched pointing at that folder.

To allow the user to describe and name a group of datasets in a flexible manner,
the user can add a `manifest.json` file to the data directory (right next to the
index HDF5 files) which contains some descriptions they might find useful.
The format of that manifest is as follows:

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

### 3. Launching the browser

The most straightforward for a user to run the GLAM Browser is to run a set of
Docker containers on your local computer. We will use Docker Compose, which will
start GLAM and redis each in their own container and network them together.

1. Clone this GitHub repository to your computer and navigate to that folder. The only files from the repository which are strictly needed for running the browser are `public-docker-compose.yml`, `redis.conf`, and the contents of `data/`.
2. Make a folder called `data/` and place your input data files (and optional `manifest.json`) in that folder.
3. Set up [Docker Desktop](https://www.docker.com/products/docker-desktop) on your computer
4. Run the Docker containers as follows:

```#!/bin/bash
docker-compose -f public-docker-compose.yml up
```

Once the app loads (usually takes <1min) you can access the app at `0.0.0.0:8050` in your browser.