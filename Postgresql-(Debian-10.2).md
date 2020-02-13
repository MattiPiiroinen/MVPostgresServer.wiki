# Peruskäyttöjärjestelmän asennus Debian 10.2

| Asetus | Arvo |
|---!---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User password | Q2werty |
| User name | Matti Piiroinen |
| User password | mattip |
| Password | Q2werty |
| Desktop enviroment | KDE Plasma |

## VMWare tools
VMWare- tools asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.
...
`apt-get update`
`apt-get install open-vm-tools`
...
## FDB PostgreSQL
Koneeseen asennettiin PostgreSQL versio  11 jakelun virallisesta repositoriosta.
...
`apt-get update`
`apt-get install postgresql-11`
...

## Postgres salananvaihto komentoriviltä, joka jäänyt tyhjäksi käsiasennuksen johdosta.


