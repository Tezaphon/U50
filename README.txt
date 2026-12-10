Bilder til hver sjekkpunkt ligger i mapper med tilsvarende navn

============
Sjekkpunkt A
VVVVVVVVVVVV

WinServer-SV01 sin ip config er visst i tilsvarende bildet.
GPOene til Supports og Admins setter forskjellig backgrunn. De er også "forSupports" og "forAdmins" mapper, med ulike Read/Write rettighetene.
De ble logget inn med "Cossack C S SupportEn"="coss1" og "Cossack C A AdminEn"="cosa1".
Resultatene kan sees i tilsvarende bildene.


============
Sjekkpunkt B
VVVVVVVVVVVV

WinServer-SV01 skal hoste PostgreSQL med databasen som skal inneholde data om:
	1) Kunder, deres navn, epost, telefonnummer
	2) Supportsaker, tittel, beskrtivelse, status, oppretelsesdato og kunden som opprettet den.
	3) En kunde - flere supportsaker
	4) Ansatter; navn, avdeling, epost
	5) Knytte en ansatt til flere supportsaker
	6) Vise alle åpne supportsaker for en kunde
	7) Vise ansatt som behandler en sak
	
Den grunleggende planen for databasen er vist i bildet "ERD Første Plan".
Supportsaker har status. Det er en ENUM type "supportsakstatus" som kan ha verdier: VENT, BEHANDLING, FERDIG og SPESIELL.
Ansatter også har en ENUM type "ansattavdeling". Verdier: SUPPORT, ADMIN, SPESIELL.
SPESIELL verdi er laget for ulike uvanlige situasjoner, den er ikke for daglig, vanlig drift.
Den endelige databasen er vist i "WinServer-SV01 U4950_ERD".
Etter den ble implementert, ble lagt til flere forbedringer:
		1) Flere ansatter (tabell med blå bakgrunn) kan bli koblet til en supportsak (rød tabell), og ansatte kan ta på seg flere saker (Mange til Mange relation).
		For å implementere dette ble det lagt en tabell (den hvite) som kobler en ansatt til en sak. Den kan gjenbruke "id_sak" og "id_ansatt" for å koble flere ansatter til en sak og vice versa.
		2) De ble laget to "kommentar" tabeller: en for ansatter (svart med blå skrift) og en for kunder (svart med grønn skrift). De er også koblet til supportsaker (rød).
		3) Supportsaker nå kan grupperes på kategorier (svart med grønn skrift). Sakskategorier kan ha tittel og beskrivelse.
		
============
Sjekkpunkt D
VVVVVVVVVVVV

De ble utført: insert, select, join.
Resultatene er visst i bildene.
