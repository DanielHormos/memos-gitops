# Rapport

## Så fungerar min CD
Efter en git push uppdateras repot på GitHub. Argo CD har koll på Git och
väntar på ändringar. När den märker att Git och klustret skiljer sig åt
synkroniserar den klustret så att det matchar Git. OKD gör sedan det som
behövs, till exempel startar en ny podd.

## Lagring
Lagringen (PVC) är separat från podden som håller appen uppe. Därför finns
datan kvar om en podd försvinner.

Jag testade det genom att ta bort poddarna för PostgreSQL och Memos.
Resultat: FYLL I

## Lösenord
Git är inget säkert ställe för lösenord. Mitt repo är publikt, och ett
lösenord finns kvar i historiken även om jag tar bort det. Därför skapade jag
min Secret direkt i klustret, och manifesten hänvisar bara till den.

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