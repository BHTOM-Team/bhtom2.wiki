# Proposals
- User - many-to-many
- Instrument - many-to-many
- Scheduled time (od kiedy do kiedy valid)
- pewnie jakieś extra data

# User

- User - to co w BHTOMUser

# Target
## Auxillary Data

- Zakładka Reddening

- Link do SIMBADa i TNSa

- Źródło danych (jakaś Gaia czy coś, WSDB, Simbad)
- JSON

# Dataproducts
## ReducedDatum

- user: osoba która ZAŁADOWAŁA DANE (ForeignKey)
- value: array
- error: array
- filter: array
- wywalić timestamp

Każdy wgrany fits tworzy sobie nowy observaton record

- BHTOMFits
Odwołuje się do DataProduct

Dodać obserwatoria!! muszę to przemyśleć :(