Documentation of external archival data brokers

# Gaia Alerts
Webpage: https://gsaweb.ast.cam.ac.uk/alerts

# Gaia DR3 lightcurves
Oficial Gaia DR3 data release. Limited to selected sources only.

# NEOWISE and ALLWISE
ALLWISE is an archival MID-IR WISE data, while NEOWISE is a new on-going scanning mission, providing data every 6 months for targets from all-over the sky

# CRTS (Catalina)

# FIRST (Radio)
(by LW)

Reads WSDB table: 
sqlfirst=("select f.ep_jd_, f.fint, f.rms from first_2014.main as f where q3c_radial_query(f.raj2000, f.dej2000, %f, %f, %f/3600.);")%(ra, dec, radius)

Problem: only mean epoch JD is stored in that table. 
Returns flux in miliJanskys (ReducedDatumUnit.MILLIJANSKY).
Filter name: FIRST(Flux 1.4GHz)

# ZTF/ANTARES

URL for fetching ZTF data is set in settings: ZTF_DR_PATH: str = 'https://irsa.ipac.caltech.edu/cgi-bin/ZTF/nph_light_curves'

Both ZTF Data Release are read for ZTF name as well as ANTARES broker db with the most recent data from alerts. They are coloured in the same way on figures.

# SDSS 

WSDB is read for DR14 of SDSS data, typically 1 observation per filter per epoch, but for targets from Stripe82 there is going to be more epochs. 

# PANSTARRS (PS1)

WSDB is read for typically single epochs in multiple bands.

# LINEAR

Uses WSDB table, sqllinear=("select s.mjd,s.mag,s.magerr FROM lineardb.sources as s, lineardb.objects as o where q3c_radial_query(o.ra, o.decl, %f, %f, %f/3600.) and o.objectid=s.objectid;")%(ra, dec, radius)


# AAVSO

URL for fetching AAVSO data is set in settings.py: AAVSO_API_PATH: str = 'https://www.aavso.org/vsx/index.php'

AAVSO name is set as a TargetExtra tag at target create with aavso_name = name by default. Later can be changed. 

# CPCS

CPCS DB is used as a broker only. 

# ASASSN (ASAS-SN)
As of 2023, there are three sources of ASASSN photometry: variable star catalogue, pre-computed photometry and photometry on request (most fresh data). Because of that, the ASASSN URL for a Target has to be the full path to the URL with the object. First, the user has to manually identify the object in ASASSN SkyPatrol db by entering coordinates (https://asas-sn.osu.edu/), then select one of the three paths there, one the webpage with the object and copy its URL as the ASASSN url, for example, https://asas-sn.osu.edu/photometry/31a0bd00-3b2c-541b-9bb6-1a3bf050da34. The only exception is for variable, where for the name the user has to copy the link to the CSV file, e.g. 
for variable star https://asas-sn.osu.edu/variables/448970 it is going to be https://asas-sn.osu.edu/photometry/31a0bd00-3b2c-541b-9bb6-1a3bf050da34.csv.
For the ASASSN name one can use either the name found in ASASSN archive, or a generic ASASSN+Ra+Dec name.

# ATLAS
Webpage: https://fallingstar-data.com/forcedphot/

There is API, but it only returns differential photometry. So far then, we can request full (non-subtracted) photometry using their New Request form here: https://fallingstar-data.com/forcedphot/queue/, marking **Use reduced (input) instead of difference images.**. Under ATLAS name the user should put the entire link to the photometry, e.g. https://fallingstar-data.com/forcedphot/static/results/job664347.txt
