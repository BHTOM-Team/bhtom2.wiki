Documentation of external archival data brokers

# Gaia Alerts

# Gaia DR3 lightcurves

# NEOWISE and ALLWISE

# CRTS (Catalina)

# FIRST (Radio)
(by LW)

Reads WSDB table: 
sqlfirst=("select f.ep_jd_, f.fint, f.rms from first_2014.main as f where q3c_radial_query(f.raj2000, f.dej2000, %f, %f, %f/3600.);")%(ra, dec, radius)

Problem: only mean epoch JD is stored in that table. 
Returns flux in miliJanskys (ReducedDatumUnit.MILLIJANSKY).
Filter name: FIRST(Flux 1.4GHz)

# ZTF

URL for fetching ZTF data is set in settings: ZTF_DR_PATH: str = 'https://irsa.ipac.caltech.edu/cgi-bin/ZTF/nph_light_curves'

# SDSS 

# PANSTARRS (PS1)

# LINEAR

Uses WSDB table, sqllinear=("select s.mjd,s.mag,s.magerr FROM lineardb.sources as s, lineardb.objects as o where q3c_radial_query(o.ra, o.decl, %f, %f, %f/3600.) and o.objectid=s.objectid;")%(ra, dec, radius)


# AAVSO

URL for fetching AAVSO data is set in settings.py: AAVSO_API_PATH: str = 'https://www.aavso.org/vsx/index.php'

AAVSO name is set as a TargetExtra tag at target create with aavso_name = name by default. Later can be changed. 

# CPCS

# ASASSN (ASAS-SN)
Skypatrol direct link, generated previously is needed, e.g. https://asas-sn.osu.edu/sky-patrol/coordinate/9078bdcd-86ee-4029-8b7d-b7563ed5d740
We use the ugly address as the name.
