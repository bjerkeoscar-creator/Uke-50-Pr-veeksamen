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

![alt text](image-5.png)
*Html og CSS filen jeg har hostet på server01 sett fra Klient01. Nettstedet var ikke på en domenebruker, men testet også der og jeg fikk tilgang. Skjermbildet er tatt fra lokalbruker for enkelthetsskyld.*

![alt text](nettstedFraserver01.PNG)
*Samme nettsted sett fra hostingmaskin server01*

Siden oppgaven ønsket et tydelig DNS navn så koblet jeg igjen på nettstedet, etter å ha verifisert at det funket med DNS IP-en.

Jeg lagde en ny binding kalt **hjemmeside.onett.com**, når jeg skrev inn denne URLen så kom jeg til domenesalgsside. Jeg koblet derfor av internettet på ruteren mellom server01, og klienten. Slik at det ikke ble noen avbrytelser som dette.

Uten internett hjalp ikke, jeg fikk istedet en DNS connection feilmelding. Jeg gikk dermed videre på oppgaven, og fikk eventuelt feilsøke dette senere dersom jeg fikk tid.


## Sjekkpunkt D
### Fra ER diagram til database.

Jeg startet med å installere **SQL Server 2025**, og **SQL Server Management Studio**.

Jeg fulgte installasjonen på begge, og jeg ga databasen navnet **OnettDB**.




