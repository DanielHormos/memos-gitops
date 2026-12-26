# Rapport

## Om projektet
Applikationen är Memos, en app för korta anteckningar, som körs med
PostgreSQL som databas. Memos utvecklare har redan en CI. Jag har byggt en CD
som driftsätter appen i OKD med Argo CD.

## Så fungerar min CD
Efter en git push uppdateras repot på GitHub. Argo CD har koll på Git och
väntar på ändringar. När den märker att Git och klustret skiljer sig åt
synkroniserar den klustret så att det matchar Git. OKD gör sedan det som
behövs, till exempel startar en ny podd.

## Lagring
Lagringen (PVC) är separat från podden som håller appen uppe. Därför finns
datan kvar om en podd försvinner.

Jag testade det genom att ta bort poddarna för PostgreSQL och Memos.
Resultat: datan fanns kvar när de nya poddarna hade startat.

## Lösenord
Git är inget säkert ställe för lösenord. Mitt repo är publikt, och ett
lösenord finns kvar i historiken även om jag tar bort det. Därför skapade jag
min Secret direkt i klustret, och manifesten hänvisar bara till den.

Min Secret heter `app-secret` och innehåller `POSTGRES_USER`,
`POSTGRES_PASSWORD` och `POSTGRES_DB`. Den skapas från en fil som ligger
utanför repot:

`oc create secret generic app-secret --from-env-file=../hemligt.env`

## Uppgift 3.1: Ändra konfigurationen
Jag ändrade tidszonen från Europe/Stockholm till UTC i Git. Argo CD märkte
skillnaden och uppdaterade klustret. Eftersom ConfigMapens namn ändras med
innehållet ändrades även Deploymenten, så OKD startade en ny podd med den nya
informationen.

Med ett fast namn hade podden inte startat om, och Memos hade kört vidare med
de gamla värdena.

## Uppgift 3.2: Uppgradera Memos
Jag uppgraderade Memos från 26.11.2 till 26.11.3 genom att ändra versionen i
`kustomization.yaml`. Ändringen gjordes i en egen branch och en pull request:
https://github.com/DanielHormos/memos-gitops/pull/1

Jag använde en pull request eftersom Argo CD rullar ut allt som hamnar på
main. Då kan ändringen granskas och testas innan den når klustret, och det
syns i efterhand vad som ändrades och varför.

Resultat: Den nya versionen startade, Argo CD visade Synced och Healthy, och anteckningen från före uppgraderingen fanns kvar.

## Problem jag stötte på
### openssl hittades inte
- Symptom: PowerShell kände inte igen sökvägen till openssl.
- Orsak: programmet fanns inte på den platsen på min dator.
- Lösning: jag skapade lösenordet med PowerShells egen slumpgenerator.

### Fel när jag testade manifesten
- Symptom: `no matches for kind "Kustomization"`.
- Orsak: jag använde `oc apply -f`, som skickar filen direkt till klustret.
  Klustret vet inte vad en Kustomization är.
- Lösning: `oc apply -k`, som låter Kustomize bygga ihop filerna först.