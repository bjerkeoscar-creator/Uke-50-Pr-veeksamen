# Uke-50-Pr-veeksamen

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

Jeg feilsøkte ved å sette opp nettstedet på nytt i IIS manager, jeg verifiserte også om porten var okkupert, jeg så etterhvert på default website jeg brukte samme windows filsti, og samme port, siden klienten får kommunisert med denne. Jeg flyttet min onett HTML og CSS fil hit, og jeg brukte port 80 slik som default web site, altså HTTP protokollen.

Dette funket, og jeg kunne koble på Nettstedet på server og klient.

Tanken med denne løsningen var at domenebrukerne fikk tilgang til standard siden som er hostet. Jeg tenkte derfor at disse mappene var satt opp rettighetsmessig slik at jeg kunne få tilgang til filene jeg hadde laget der, noe so funket.

![alt text](image-5.png)
*Html og CSS filen jeg har hostet på server01 sett fra Klient01. Nettstedet var ikke på en domenebruker, men testet også der og jeg fikk tilgang. Skjermbildet er tatt fra lokalbruker for enkelthetsskyld.*

![alt text](nettstedFraserver01.PNG)
*Samme nettsted sett fra hostingmaskin server01*

Siden oppgaven ønsket et tydelig DNS navn så koblet jeg igjen på nettstedet, etter å ha verifisert at det funket med DNS IP-en.

Jeg lagde en ny binding kalt **hjemmeside.onett.com**, når jeg skrev inn denne URLen så kom jeg til domenesalgsside. Jeg koblet derfor av internettet på ruteren mellom server01, og klienten. Slik at det ikke ble noen avbrytelser som dette, senere så endret jeg domenenavnet til ** www.123.Onett.com**(For å unngå denne siden.)

Uten internett hjalp ikke, jeg fikk istedet en DNS_probe_started. Siden hostingen i seg selv funket så  gikk jeg videre på oppgaven, og fikk eventuelt feilsøke dette senere dersom jeg fikk mer tid.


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