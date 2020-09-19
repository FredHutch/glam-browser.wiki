(This page describes the architecture being used for the refactor on the `cleansheet` branch)

### Frontend

The app is set up as a single page which uses the URI to drive callbacks filling in the
appropriate elements in the page.

- `/login`: Login page. Supports `?next=` to customize the redirect address triggered upon 
username / password submission.
- `/datasets`: Page with list of datasets available to the user (requires login).
- `/public`: Page listing public datasets (does not require login).
- `/d/<dataset-id>`: Page with results from a single dataset. Requires login with account 
authorized to access the dataset. Without `?display=` it shows a list of available display 
elements. With the appropriate `?display=` tag it will show each one of those elements. That 
suffix is used to drive a callback for a `div` inside this page, and does not trigger reload 
of the entire page. Each of the display elements has a status bar across the top which 
includes a 'Back' button (driven by `?back=`), 'Menu' (removing `?display=`), as well as a 
summary of the number of specimens in the dataset and options to filter those specimens by 
metadata.

The major piece of information being stored in the browser is the manifest for each dataset. 
This is stored in a `div` on the `/d/<dataset-id>` page and preserves any of the filtering 
done by the user as they navigate among the display elements. For that reason, the 
'Show/Filter Manifest' panel should be preserved in a hidden `div` populated by a callback 
driven by `href`, but not any tag updates.


### Backend

The code used for the backend is broken into modules for io, layout, callbacks, and plotting. 
Each general category will be encoded with a class (e.g. `GLAM_LAYOUT`) which is initiated
in `app.py`, with a dedicated method to add the appropriate decorators (redis cache for
io and @app for callbacks). 

Data will be read by the backend from two sources, a database and object storage. Information
on dataset configuration and access control will be kept in the database, while the results
from each dataset will be stored in object storage. The format of object storage will exactly
mirror that of the HDF5 used originally, with each table serialized in `feather` format for
efficient deserialization. The redis cache will be used to prevent duplicate reading.