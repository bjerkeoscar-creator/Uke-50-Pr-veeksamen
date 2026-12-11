# Uke-50-Prøveeksamen

## Sjekkpunkt A

<img width="643" height="387" alt="{41DAA3F1-C468-47BF-8A00-25F984DCCCA7}" src="https://github.com/user-attachments/assets/987b2304-e406-4060-9124-169cea59f389" />

IP er som forventet den statiske IP-en på server01.

<img width="354" height="245" alt="{3384893A-52A6-4594-B470-382AF172898A}" src="https://github.com/user-attachments/assets/5c3b570d-67a6-4211-a036-fc6045feabf0" />


client01 finner domenet, men server01 er unknown.

<img width="330" height="158" alt="DomeneBrukerLoggetinn" src="https://github.com/user-attachments/assets/1af7353f-fde1-4d36-8cb4-981f4b4d5f1c" />

Domenebruker kan logge inn


<img width="975" height="185" alt="{D89BB581-1371-4581-8691-6E131A49B56A}" src="https://github.com/user-attachments/assets/5e687268-b0c9-41cf-bcae-6228ec36414e" />

Grupperbasert filtilgang fungerer


<img width="547" height="455" alt="GpresultGPO funker" src="https://github.com/user-attachments/assets/b843df06-4285-417d-acd9-645717127052" />

GPO-en fra uke 1 gjelder fortsatt, som jeg også kan se når jeg logger inn der bakgrunnsbilde på bruker er endret til Onett.


## Sjekkpunkt B

### ER-Diagram

Jeg brukte DBdiagram.app med MSSQL

![alt text](image-3.png)

![alt text](image-4.png)

Siden to brukere kan ha samme navn så har jeg  laget en **KundeID** som blir brukt som primary key, da denne skal være unik, også det sammer er gjort for ansatte, dette gjør at ID på indvidiet kan være unik uten at det er en personopplysning slik som personnummer.

Det viktgiste på modellen er **KundeID** og **AnsattID**  som begge knyttes til **Supportsaker**.

Felt på tabellen som er personopplysninger er Epost, navn og telefonnummer.

![alt text](image-6.png)

*Videre så la jeg til  en kategori som kan brukes på mange saker, med en unik KategoriID*

![alt text](image-7.png)
*Slik så syntaksen på tabellen ut*


## Sjekkpunkt C

### Installer IIS på server

La til IIS, og gikk gjennom installasjonsprosessen.

Jeg la til nettsiden onett, og kjørte denne.

Jeg hadde problemer, med å få dette til å funke, bruker var ikke autorisert.

Jeg feilsøkte ved å sette opp nettstedet på nytt i IIS manager, jeg verifiserte også om porten var okkupert, jeg så etterhvert på default website jeg brukte samme windows fil sti, og samme port, siden klienten får kommunisert med denne. Jeg flyttet min onett HTML og CSS fil hit, og jeg brukte port 80 slik som default web site, altså HTTP protokollen.

Dette funket, og jeg kunne koble på Nettstedet på server og klient.

Tanken med denne løsningen var at domene brukerne fikk tilgang til standard siden som er hostet. Jeg tenkte derfor at disse mappene var satt opp rettighetsmessig slik at jeg kunne få tilgang til filene jeg hadde laget der, noe so funket.

![alt text](image-5.png)
*Html og CSS filen jeg har hostet på server01 sett fra Klient01. Nettstedet var ikke på en domenebruker, men testet også der og jeg fikk tilgang. Skjermbildet er tatt fra lokalbruker for enkelthetsskyld.*

![alt text](nettstedFraserver01.PNG)
*Samme nettsted sett fra hostingmaskin server01*

Siden oppgaven ønsket et tydelig DNS navn så koblet jeg igjen på nettstedet, etter å ha verifisert at det funket med DNS IP-en.

Jeg lagde en ny binding kalt **hjemmeside.onett.com**, når jeg skrev inn denne URLen så kom jeg til domene salgsside. Jeg koblet derfor av internettet på ruteren mellom server01, og klienten. Slik at det ikke ble noen avbrytelser som dette, senere så endret jeg domenenavnet til " www.123.Onett.com"(For å unngå denne siden.)

Uten internett hjalp ikke, jeg fikk istedet en DNS_probe_started. Siden hostingen i seg selv funket så  gikk jeg videre på oppgaven, og fikk eventuelt feilsøke dette senere dersom jeg fikk mer tid.

**nettleser → DNS-navn → IP-adresse → port 80 → IIS → nettside**

Dette var ønsket resultat av IIS.

Når bruker taster inn et domenenavn så tar DNS server seg av omdirigeringen til den riktige IP-en koblet til domenet. I mitt tilfelle ville dette vært 192.168.1.10, siden LAB pcen som også fungerer som DNS server. så tar den av seg denne omdirigeringen til seg selv i dette tilfellet.

I tilfellet på min IIS så er ikke trafikken kryptert, og vanlig HTTP blir brukt altså **port 80**. På serveren så venter IIS, på denne spesifikke port 80 requesten, og siden jeg har skrudd av den standarde nettsiden som er på IIS (som også brukte port 80), og plassert min html fil(fjernet den standarde) i mappen, så kunne jeg dermed åpne denne html filen gjennom det lokale domene nettverket.

Siden jeg ikke fikk tilgang til min nettside med domenet så ble min kjede seende slik ut:

**nettleser → IP-adresse → port 80 → IIS → nettside**

I mitt tilfelle så var det noe som ikke fungerte med omdirigeringen av domenet, men om jeg tastet server IP-en direkte så funket det, og med unntak av DNS-navn så fulgte den samme kjede som ovenfor.


## Sjekkpunkt D
### Fra ER diagram til database.

Jeg startet med å installere **SQL Server 2025**, og **SQL Server Management Studio**(SSMS).

Jeg fulgte installasjonen på begge, og jeg ga sql serveren instans navnet: OnettDB og når jeg logget inn under denne instansen så ga jeg databasen navnet **OnettDB**.

![alt text](sqlservermanagementonettDB.PNG)

*Slik så resultatet ut på **SSMS***

Nå skulle jeg bruke [ER-Diagramet](#er-diagram) jeg lagde tidligere, jeg startet med å eksportere diagramet jeg hadde laget på nettsiden til en SQL fil, denne kunne lage tabellene som jeg hadde laget i ER-diagramet.

Uten at jeg manuelt trengte å plotte inn syntaksen igjen.

Når jeg skulle kjøre den eksporterte filen fikk jeg feilmelding.
![alt text](SKJERMSQLFEILMELDING.PNG)

Jeg rettet på dette i DBdiagram før jeg eksporterte det jeg måtte endre var:

```dbml
Ref fk_Supportsaker_AnsattID_Ansatte {
	Supportsaker.AnsattID > Ansatte.AnsattID [ delete: no action, update: no action ]
}
```

Dette var det som stod før:
```dbml
Ref fk_Ansatte_AnsattID_Supportsaker {
    Ansatte.AnsattID > Supportsaker.AnsattID [ delete: no action, update: no action ]
}
```
*Det jeg hadde skrevet funket i DBdiagrammet men under eksporteringen så ble relasjonen ødelagt.*

Når jeg så eksporterte til SQL, og kjørte denne gangen, så ble tabellene mine laget med riktige relajsoner.

**I det visuelle diagram verktøey på SSMS så det da slik ut:**
![alt text](VisueltDiagramFraSSMS.PNG)

*Her ser vi at koblingene er like som ER-diagramet jeg lagde.*

Det som gjenstod nå var å kjøre test data inn i Databasen.

Jeg startet med kunder her skrev jeg inn:

![alt text](KunderDatabase.PNG)
*Som vi ser på dette bildet så kom det opp en feilmelding*

Det viste seg at SQL blokkerer muligheten til å manuelt plotte inn en ID.
Etter litt googling så fant jeg ut at jeg må kjøre

```sql
SET  IDENTITY_INSERT Kunder ON 
```

og så etterpå 

```sql
SET  IDENTITY_INSERT Kunder OFF
```

Resultatet var da dette:

![alt text](idinsertoffon.PNG)

*Jeg kjørte koden, og fikk ingen feilmelding*

![alt text](KunderData.PNG)

*Når jeg så sjekket, så ser jeg at Kunde Dataen har blitt registrert i tabellen.*

*Jeg fant senere ut at jeg ikke trenger å legge til KundeID manuelt, da jeg har increment på. Det var derfor jeg også ble blokkert fra å sette inn identity insert. KundeID ble generert fra 0, jeg la til flere brukere uten å spesifisere kundeID, og de fortatte fra tallet jeg hadde plottet inn manuelt.*


Jeg plottet inn for resten av tabellene:
````sql 
SELECT*
FROM tabellnavn;
````
Denne kommandoen leser dataen, fra en spesifikk tabell. 

tabellnavn i dette tilfellet er en placeholder.

#### Flere Kunder:
![alt text](flerekunder.PNG)

*Resultatet av spørringen ovenfor der tabellnavn er erstattet med Kunder*
#### Flere Ansatte:
![alt text](flereansatte.PNG)

*Resultatet av spørringen ovenfor der tabellnavn er erstattet med Ansatte*

#### Flere Supportsaker og minst én kunde med mer enn én supportsak:
![alt text](<supportsaker og en kunde mer mer enn en support.PNG>)

*Resultatet av spørringen ovenfor der tabellnavn er erstattet med Supportsaker*

Videre så skulle jeg filtrere tabellen.
Her skrev jeg inn 
```sql 
SELECT*
FROM Supportsaker
WHERE Status='Behandles';
```
Denne kommandoen filtrerer dataen i tabellen, hvor de som er under behandling vises.

![alt text](image-8.png)

*Resultatet av spørringen, her ser vi at sakene har blitt filtrert til de som behandles.*

Videre så lagde jeg en sortering der jeg kunne se Kategori navn, Tittel på sak, Status og Kunde Navn.
I denne spørringen så brukte jeg:

```sql 
SELECT Supportsaker.SakID, Kategori.KategoriNavn, Supportsaker.Tittel, Supportsaker.Status, Kunder.KundeNavn
FROM Supportsaker
INNER JOIN Kunder ON Supportsaker.KundeID = Kunder.KundeID
INNER JOIN Kategori on Supportsaker.KategoriID = Kategori.KategoriID;
```
Her ser vi SELECT hvor jeg velger spesifikke rader fra tabellen Supportsaker, de radene som jeg har valgt som ikke er i Supportsaker blir funnet ved at jeg bruker INNER JOIN .

Resultatet av denne spørringen ser slik ut:

![alt text](INNERJOIN.PNG)

*Her ser vi at informasjonen fra de tre forskjellige tabellene kan samles sammne for å gi mer informasjon om en Supportsak*


Supportsaker er brukt som hovedtabellen hvor tabellene kategori, og kunder kobles sammen. 
Det er to primærnøkkeler som brukes i JOIN dette er KundeID og KategoriID, feltene kobles sammen fordi disse primærnøklene er koblet sammen som fremmednøkler i Supportsaker.

SakID er primærnøkkelen i Supportsaker men denne blir ikke brukt i selve JOIN forespørselen.

![alt text](image-9.png)

*Som vi ser på ER-diagrammet så er Kunder, Kategori og Ansatte sin primærnøkkel koblet som fremmed nøkkel til supportsaker.*

Jeg glemte å ta med Ansatte i spørringen jeg la derfor til dette som så slik ut:

![alt text](medansatt.PNG)
*Her ser vi også at Ansatt Navn kan bli filtrert inn i spørringen på grunn av koblingen til Primærnøkell på ansatt tabell til Supportsaker.*

![alt text](SupportsakerSELECT.PNG)


Nå skulle jeg bruke UPDATE på sak fra tabellen Supportasker, Her skulle jeg endre Status på Sak2 fra behandles til Ferdig Behandlet.

Jeg skrev inn først:

![alt text](selectSakBehandles.PNG)

*Jeg sjekket at jeg tastet inn syntaksen riktig, her ser vi at jeg har filtrert med where der jeg har valgt den unike saken med SakID*

Når jeg skal bruke update så ønsker jeg å være spesifik, og derfor bruke WHERE slik at bare den spesifikke raden i tabellen blir valgt, hvis jeg ikke gjør dette så kan alle alle Status verdiene på tabellen endres.

Siden resultatet av denne spørringen var hva jeg ønsket så gikk jeg videre.

Jeg endret spørringen til:

![alt text](image-13.png)

Her la jeg til UPDATE spesifiserte Supportsaker, dette lar meg bruke kommandoen SET Status(referer til raden jeg har laget) her endrer jeg verdien fra "Behandles" til "Ferdig Behandles", UPDATE med SET lar meg endre rader i tabeellen til spesifikke verdier.

![alt text](oppdatertupdate.PNG)

*Når jeg så filtrerte til denne saken igjen, så ser vi at denne supportsaken har blitt endret til Ferdig Behandlet, og at UPDATE fungerte.*
## SQL fra klient

Nå måtte jeg koble klient til SQL server. 
Jeg startet med å åpne en port for klienten ved å åpne SQL server configuration tool og så videre trykket jeg:

**SQL Server Network Configuration - protokoller for OnettDB - TCP/IP properties - IP Adressess**

Jeg brukte samme statiske port **1433**, som jeg hadde gjort tidligere på en annen oppgave, dette er lettere å forholde seg til enn de dynamiske portene som er satt på som standard. Siden de dynamiske portene endrer seg med tid.

Etter å ha åpnet porten så lagde jeg en regel på brannmuren:
![alt text](WindowsDefenderRegel.PNG)


Etter dette så testet jeg fra klient om TCP kan nå port **1433** på server.

![alt text](image-10.png)

Dette funket, her ser vi også at TCP forbindelsen fungerte, dermed vet jeg at klienten skal kunne få kontakt med server01. Dette gjør at dersom et problem oppstår så kan jeg bedre anta hva feilen skulle være.

Nå skulle jeg bruke **SSMS** på klient pcen, for å videre koble til SERVER01 da kan jeg se gjennom databasen fra klient pcen.


![alt text](DLgruppetilgangDB.PNG)

Jeg oppretet to domenelokale ressursgrupper, jeg ga den global gruppen HR, bare tilgang til Readm med: DL-ONETTDB-R.

Til den globale gruppen support ga jeg Read write tilgang.

Ved å trykke:

**Høyreklikk på Logins (under Security) - New Login... - Search (Ved Login name) - object types**

Kom jeg hit:
![alt text](<DLleggetilLogin Gruppetilgang.PNG>)

Her så huket jeg av Groups slik at jeg kunne legge til mine DL grupper.
 
Jeg la først til **DL-ONETTDB-R**, jeg ga så videre Read tilgang i Databasen.

![alt text](readtilgangdbDLHR.PNG)

*Her la jeg til rollen db_datareader, slik at bruker kan lese data.*

![alt text](ServerTilgangFraDatabase.png)
*Her kan Ole Nordmann, lese data fra databasen.*

![alt text](olaingentilgang.png)
*Her prøver å legge seg til i Ansatte, dette har han ikke tillatelse til.*

Nå skulle jeg prøve den domenelokalegruppen, med read write tilgang, jeg gjorde det samme som over:

**Høyreklikk på Logins (under Security) - New Login... - Search (Ved Login name) - object types**

Her la jeg til **DL-ONETTDB-RW** som over.

Videre denne gangen så huket jeg av read og write på user mapping.


Jeg logget på en konto fra support, den globale gruppen support er koblet til den domenelokale gruppen med Read write tilgang på Databasen.

![alt text](<RW TILGANG.PNG>)

*Slik ble rolle medlemskapet på denne domenelokalegruppen.*

Nå skulle jeg teste tilgangene til domenebrukeren i Support, i motsetning til HR så skal support ha mulighet til å legge til Ansatte i tabellen, så jeg startet med å teste dette.

Jeg la til ansatte:

![alt text](SaraTilgangLeggeTilAnsatte.png)
![alt text](OPPDATERTANSATTEsara.png)

Her ser vi at Sara fra Support i den domenelokale gruppen med RW fikk mulighet til å legge til seg selv som ansatt, og når jeg leser de ansatte med 
```sql 
SELECT*
FROM Ansatte;
```
Så dukker Sara nå opp.

Her ser vi at begge brukerene går gjennom autentisering (Logg inn), men bare en bruker har høy nok  autorisasjon(Rettigheter) til å både lese og skrive. Ola Nordmann fra HR blir autentisert og får mulighet til å lese med sitt autorisasjonsnivå.

Sara Lie fra support blir autentistert og med hennes autoriasjonsnivå så får hun også muligheten til å både lese og skrive.

## Feilsøking

Under prosjektet, så brukte jeg localhost på domenet på nettsiden, når jeg skulle ha tilgang til html filen på server.

Jeg hadde uvitende koblet av muligheten for min server01 å gjøre en localhost(loopback), jeg hadde under site bindings fjernet, min binding der IP-adressen er unassigned.

Å bruke IP-adressen til server01 funket, jeg kunne dermed fortsatt nå server01 ved bruk av klient, og dersom jeg skulle sjekke på server01 måtte jeg også her taste inn IP-en.

Løsningen var dermed å legge tilbake en site BInding med unassigned IP.

Etter å ha googlet lærte jeg at å ha unassigned som verdi på site binding, så vil IIS lytte etter alle tilgjengelige nettverks grensesnitt, og dermed ha muligheten til å gjøre en loopback.


## Restart og avslutning.

Nå var jeg ferdig med det jeg hadde tid til.
Jeg gjorde en kjapp undersøkelse av Oppsettet denne uken.

### Jeg kan bekrefte at DNS fungerer

![alt text](image-14.png)

### Domenepålogging fungerer.
[Jeg kan bekrefte at domenepålogging fungerer](#sql-fra-klient)

### GPO-resultat

![alt text](image-15.png)

### IIS 

![alt text](image-16.png)
*Her ser vi at IIS fungerer, men jeg har bare muligheten til å nå nettsiden med Server IP*

### SQL Server
[Jeg kan bekrefe at SQL server fungerer.](#sql-fra-klient)