The TOM toolkit (https://github.com/maja-jablonska/bhtom_base) has been forked in order to directly change some minor features.

The same with TOM registrations, which referenced TOM toolkit.

The changes are meant to be minimal, just the ones that would be much harder to implement in the BHTOM app without the tom_base modification (e.g. adding fields to the ReducedDatum model).

# Structure

All modules are renamed from tom_ to bhtom_. Keep that in mind especially when overriding templates!

# Modified models

## tom_dataproducts

### ReducedDatum

Added fields:
- **user**: the BHTOM user that added the datapoint (used mainly to detect whether user can delete the point and trace errors)
- **mjd**: timestamp, but in MJD -- to reduce the timestamp conversions, as MJD is more commonly used. Defaults to the current datetime, like the timestamp field.
- **observer**: the name of the observer (doesn't have to be the BHTOM user! This is also the names stored in surveys such as AAVSO, or name of the observer for whom someone else is uploading the data)
- **facility**: the name of the observatory/telescope that was used to obtain the datum
- **value**: value of the datum. Earlier that was stored in a JSON field, but it was moved to introduce a uniqueness constraint and access this information faster (without the necessity to parse the JSON each time). It can be magnitude, flux, maglimit (in case of non-detections) etc.
- **value_unit**: a char indicating unit of value (e.g. magnitude, mJansky, etc.)
- **error**: Error of the value.
- **filter**: band for the photometry, but also wavelength for spectroscopy -- this name is not perfectly universal, but use it as an indicator of measurement range. This can be empty in case of specific measurements.
- **extra_data**: a dict of extra information, e.g. flux unit

Added constraints:
- unique (**target**, **data_type**, **mjd**, **value**, **filter**)