# Tiedoston hallinta komentokehotteilla
| komento | tapahtuma |
|---------|-----------|
| mkdir | luo hakemisto
| rmdir | poista hakemisto
| cp | kopioi tiedosto
| mv | siirrä tiedosto
| rm -R | poista tiedosto
| rm -Rf | pakoitettu poisto
| nano | teksti editori
| vi | teksti editori
| tar -czf *.tar.gz | varmistus
| tar -xzf *.tar.gz | palautus
| gunzip | purkaa pakatun tiedoston
| gzip | pakkaa tiedoston
| dir | hakemiston sisältö
|ls | hakemisto lista
| clear | tyhjentää konsolin
| cd | navigoi 
| cd .. | palaa taaksepäin  
| grep | näytä sisältöä
| grep -v | älä näytä sisältöä

## Super user
`su -l` tai `sudo` **riippuen mitä linuxia käyttää**

## Prosessin hallinta

| komento | tapahtuma |
|---------|-----------|
| top | prosessin käyttö
| ps -a | näyttää prosessit
| reboot | käynnistä kone uudelleen
| sovelluksen nimi | käynnistää ohjelman
| ctrl + z | sammuttaa ohjelman
| fg | siirrä konsolin päälle
| bg | siirrä konsolin alle
| cat .bash_history | näyttää konsolin historian
| systemctl stop | pysäytä palvelu
| systemctl start | käynnistä palvelu
| systemctl status | tarkistaa palvelun tilan
| systemctl restart | uudelleen käynnistää palvelun

## Käyttäjähallinta

| komento | tapahtuma |
|---------|-----------|
| adduser | lisää käyttäjä
| userdel| poista käyttäjä
| groupadd | lisää ryhmä
| cgroupdel | poista ryhmä
| newusers | uusi käyttäjä
| passwd | määritetään salasana
| whoami | tunnistaa millä tunnuksella tehdään asioita
| chmod | käyttö oikeudet

| komento | tapahtuma |
|---------|-----------|
| ifconfig | verkkokortin tiedot
| ping | liikenteen testaus
| route |
| nslookup |



