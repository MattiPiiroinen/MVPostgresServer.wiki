# Peruskäyttöjärjestelmän asennus Debian 10.2

***
Host name: postgres 
Network: firma.intra 
Super User: root 
Super User password: Q2werty 
User name:  Matti Piiroinen 
User password: mattip 
Password: Q2werty 
Desktop enviroment: KDE Plasma 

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

## Asennus- ja Asennushakemisto
Tietokantapalvelimen asennushakemisto on `"usr/share/postgresql"`

Asetusten hakemista on `/etc/postgresql/11/main/`

Yhteydet paikalliseen lähiverkkoon on sallittu lisäämällä "pg.hba.conf" - tiedostoon seuraavat rivit:

`# Allow local area network connections to all datebases`
``host   all   all   192.168.222.0/24   md5``

Palvelimen varsinainen verkkokortti otetaan käyttöön /etc/postgresql/11/main/postgresql.conf -tiedostosta. Jakelun versiossa ainoastaan loopback - osoite käytössä. Tiedostoon lisättän rivi CONNECTIONS AND AUTHENTICATION , jolla palvelin saadaan kuuntelemaan kaikki verkkokortteja. (webadmin (https://postgres.firma.intra:10000/) valikosta (others) filemanager   /etc/postgresql/11/main
...
`listen_addresses = '*'`
...


## Pääkäyttäjän määrittäminen
Asennus ei luo pääkäyttäjälle ('postgres') salasanaa. 
`su`
`su - postgres`
`sudo su - postgres`
`psql -c "alter user postgres with password 'Q2werty'"`
 Alter


## Haetaan sertifikkaatti avain:
su
apt-get install curl ca-certificate gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -

## Lisäyksen jälkeen muokataan pgdg.list - tiedostoa komenolla:
...
nano /etc/apt/sources.list./pgdg.list
...
## Tiedostoon lisätään rivi:
...
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
...
## Tiedosto suljetaan ja tallennetaan
...
## Päivitä APT- cache paketit ja asenna pgAdmin 4 -paketti
...
`apt-get update`
`# apt-get install pgadmin4  pgadmin4-apache2`
...
user email: postgres@localhost
aseta toivottu salasana (Q2werty)

## Asennettiin Webmin hallintatyökalu (Ohjelma kuuntelee TCP-portti 10000 ja liikenne tapahtuu HTTPS-protokollalla)
APT asennus ohje: http://www.webmin.com/deb.html
`Su` (Super user oikeudet)
`cd /etc/apt/sources.list` (Mene hakemistoon jossa sources.list tiedosta)
### Avattiin tiedosto nano editorilla:
`nano sources.list`
 Lisätään rivi ja tallennettiin:
`deb https://download.webmin.com/download/repository sarge contrib`
### Haettiin ja asennettin GPG- avain
cd /root
`wget https://download.webmin.com/jcameron-key.asc`
`apt-key add jcameron-key.asc`
### Ajettiin komennot:
`apt-get install apt-transport-https`
`apt-get update`
`apt-get install webmin`

# PostGis paikkatietolaajennus
## Paikkatietojenkyselyn ja funktioiden käyttö edellyttää PostGIs-laajennuksen asentamista.
apt-get update
apt install postgis postgresql-11-postgis-2.5


