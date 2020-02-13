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

## Pääkäyttäjän määrittäminen
Asennus ei luo pääkäyttäjälle salasanaa. 
`su`
`su - postgres`
`sudo su - postgres`
`psql -c "alter user postgres with password 'Q2werty'"`
Alter


Haetaan sertifikkaatti avain:
su
apt-get install curl ca-certificate gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -

Lisäyksen jälkeen muokataan pgdg.list - tiedostoa komenolla:
...
nano /etc/apt/sources.list./pgdg.list
...
Tiedostoon lisätään rivi:
...
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
...
Tiedosto suljetaan ja tallennetaan
...
Päivitä APT- cache paketit ja asenna pgAdmin 4 -paketti
...
`apt-get update`
`# apt-get install pgadmin4  pgadmin4-apache2`
...
user email: postgres@localhost
aseta toivottu salasana (Q2werty)









