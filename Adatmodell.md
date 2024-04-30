# Adatmodell

[Adatmodell](https://github.com/KovacsBalazs-Lefti/EandBPodcastStudio-main/blob/main/Adatmodell.png)

##Adattáblák

## Users

- **felhasznaloid**: A felhasználó azonosítója
- **nev**: A felhasználó teljes neve
- **email**: A felhasználó emailcíme, bejelentkezéshez használja
- **jelszo**: A felhasználó jelszava, hashelve
- **role**: admin, user megkülönböztetésére szolgáló oszlop
- **telefonszam**: a felhasználó telefonszámát rögzíti
- **szemelyi_szam**:  a felhasználó személyi számát rögzíti
- **szuletesi_datum**:  a felhasználó születési dátumát rögzíti, 18 év feletti lehet csak
- **ceg**: a felhasználó ha cégként regisztrál 
- **cegnev**: a felhasználó cégnevét rögzíti
- **ceg_tipus**: a felhasználó cég típusát rögzíti
- **ado_szam**: a felhasználó adószámát rögzíti
- **bankszamlaszam**: a felhasználó bankszámlaszámát rögzíti
- **orszag**: a felhasználó országát rögzíti
- **iranyitoszam**: a felhasználó irányítószámát rögzíti
- **varos**: a felhasználó tartozkodását(város) rögzíti
- **utca**: a felhasználó utcáját rögzíti
- **utca_jellege**: a felhasználó utca jellegét rögzíti
- **hazszam**: a felhasználó házszámát rögzíti
- **epulet**: a felhasználó épületét, amelyben lakik, rögzíti
- **lepcsohaz**: a felhasználó lépcsőházának elnevezését rögzíti
- **emelet**: a felhasználó emeletét rögzíti
- **ajto**: a felhasználó ajtaját rögzíti

## foglalas tabla
- **foglalasid**: a foglalások tábla elsődleges kulcsa,
- **user_felhasznaloid*: a felhasználó ajtaját rögzíti
- **szolgaltatasnev**: a foglaláskor igénybevett szolgáltatás nevét rögzíti
- **letszam**: a foglaláskor érkező fők számát rögzíti
- **foglalaskezdete**: a felhasználó foglaláshoz kapcsolódó részvételi időpontját rögzíti
- **foglalashossza**: a felhasználó foglaláson való tartozkodási idejét rögzíti
- **megjegyzés**: egyéb igények rögzítése

## Szolgaltatasok tábla
- **szolgaltatasid**: a szolgáltatások azonosítója
- **szolgaltatasnev**: a szolgaltatasok nevét rögzíti
- **leiras**: a szolgáltatás tartalmát rögzíti,
- **ar**: a szolgáltatás árát rögzíti
-








