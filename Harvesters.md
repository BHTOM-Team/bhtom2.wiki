# Gaia Alerts Harvester

Service URL: http://gsaweb.ast.cam.ac.uk/alerts

## Alerts CSV

URL: /alerts.csv

CSV containing all alerts.
This request is cached as a CSV file- when a term is queried, this file is checked first. If the term can't be found there, then a request is made.

### Alert schema

| Column name    | Example value                                     |
|----------------|---------------------------------------------------|
| #Name          | Gaia21een                                         |
| Date           | 2021-09-07 01:59:33                               |
| RaDeg          | 113.25287                                         |
| DecDeg         | -31.98319                                         |
| AlertMag       | 17.82                                             |
| HistoricMag    | 20.04                                             |
| HistoricStdDev | 0.72                                              |
| Class          | unknown                                           |
| Published      | 2021-09-09 08:19:02                               |
| Comment        | 3 mag outburst in Gaia source, previous events... |
| TNSid          | AT2021yjm                                         |

(Note the '#' sign before Name)

## Lightcurve data

URL: {gaia_name}/lightcurve.csv

Gaia Alerts contains information about target lightcurves. This information is updated only if 'dont_update_me' is set to False for the given target. If the lightcurve containes magnitude measurements done at later JDs, last magnitude value is also updated.

The update_gaia_lc call updates also the sun separation.

### Lightcurve schema

The schema is passed as a multiindex table, where the first level column is just the target name. Example:

> Gaia21een

> #Date JD(TCB) averagemag

> ...

Therefore to get rid of the multiindex, target name is substituted with an empty line when parsing the result of request.

| Column name | Example value       |
|-------------|---------------------|
| #Date       | 2014-10-31 01:40:22 |
| JD(TCB)     | 2456961.56970       |
| averagemag  | 18.91               |

'averagemag' can have non-numeric values (e.g. 'NaN', 'untrusted')- non-numeric values should be removed.

# OGLE EWS Harvester
