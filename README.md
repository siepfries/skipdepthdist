# SKIPDEPTH Boordtool

Openbare distributie van de zelfstandige Boordtool voor Windows x64.
Deze repository bevat alleen vrijgavebestanden en versie-informatie.

**[Download de nieuwste Boordtool](https://github.com/siepfries/skipdepthdist/releases/latest/download/SKIPDEPTH-Boordtool.exe)**

Python is in de download opgenomen; een losse Python-installatie is niet nodig.
Open de exe voor een eerste installatie of de eenmalige overstap vanaf een
oudere versie. Sluit een al draaiende Boordtool eerst normaal af. Gebruik daarna
**Updates → Nu controleren → Bijwerken en opnieuw openen** in de Boordtool.

Vanaf 0.6.14 gebruikt de gewone live-Boordtool deze repository voor de
updatecontrole en download. Een werkende Funnel is daarvoor niet nodig.
De bestaande scheepskoppeling blijft nodig voor meetverzending naar de hoofdserver.

Versie 0.6.15 gebruikt de Windows-certificaatcontrole voor deze verbinding.
Bij `CERTIFICATE_VERIFY_FAILED` in 0.6.14: sluit de Boordtool normaal af en
open de nieuwste exe eenmalig. Kies daarna in Updates **Nu controleren**.
Certificaat- en hostnaamcontrole blijven ingeschakeld.

Iedere release bevat:

- `SKIPDEPTH-Boordtool.exe`: het zelfstandige programma;
- `boordtool-release.json`: versie, grootte, SHA-256 en versiegebonden downloadadres;
- `SHA256SUMS.txt`: de controlehash van de exe.

De updater gebruikt HTTPS naar deze vaste GitHub-bron en controleert grootte,
Windows-bestandsformaat en SHA-256 vóór installatie. Scheepssleutels en
meetgegevens worden niet naar GitHub gestuurd. Instellingen en meetbuffers
horen lokaal bij de installatie en zijn niet opgenomen in deze downloads.
