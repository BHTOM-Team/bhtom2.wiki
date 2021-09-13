# Models

## BHTomLogger

Custom logger integrated with Graylog logging.

## ReducedDatumExtra

Extends the TOM Toolkit ReducedDatum by an optional dictionary of extra data, such as the owner of the datapoint or the facility it's been taken in.

The access to the reduced data extras is optimized by introducing a database view.

### Extra data in photometry or spectroscopy files

Extra data can be provided in the file's header if the file is of text format (CSV or ASCII).

* Spectroscopy: observer's name, facility name, observation time
* Photometry: observer's name, facility name

Extra data can be processed using the **ObservationDatapointExtraData** class in **bhtom2.utils** package.