The TOM toolkit (https://github.com/maja-jablonska/bhtom_base) has been forked in order to directly change some minor features.

The changes are meant to be minimal, just the ones that would be much harder to implement in the BHTOM app without the tom_base modification (e.g. adding fields to the ReducedDatum model).

# Structure

All modules are renamed from tom_ to bhtom_. Keep that in mind especially when overriding templates!

You might notice that tomtoolkit is in the requirements nevertheless -- this is for other modules such as tom_registration.

# Modified models

## tom_dataproducts

### ReducedDatum

Added fields:
- **user**: the BHTOM user that added the datapoint (used mainly to detect whether user can delete the point and trace errors)
- **mjd**: timestamp, but in MJD -- to reduce the timestamp conversions, as MJD is more commonly used. Defaults to the current datetime, like the timestamp field.
- **observer**: the name of the observer (doesn't have to be the BHTOM user! This is also the names stored in surveys such as AAVSO, or name of the observer for whom someone else is uploading the data)
- **facility**: the name of the observatory/telescope that was used to obtain the datum

Added constraints:
- unique (**target**, **data_type**, **mjd**, **timestamp**): in principle, value and filter should also be considered, but these values may vary for different datatypes, so additional fields weren't added and the JSON value format was left. It is very unlikely that the exact same MJD would occur for several measurements, even for a series of measurements in different filters.