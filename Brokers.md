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