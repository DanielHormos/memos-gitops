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

![Argo CD visar Synced och Healthy](bilder/argocd-synced-healthy.png)

## Lagring
Lagringen (PVC) är separat från podden som håller appen uppe. Därför finns
datan kvar om en podd försvinner.

Jag testade det genom att ta bort poddarna för PostgreSQL och Memos.
Resultat: datan fanns kvar när de nya poddarna hade startat.

Före omstarten:

![Anteckningen före omstart](bilder/memos-fore-omstart.png)

Efter omstarten finns "Test före omstart" kvar:

![Anteckningen efter omstart](bilder/memos-efter-omstart.png)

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

![Argo CD efter uppgraderingen](bilder/argocd-efter-uppgradering.png)

## Uppgift 3.3: Backa
Jag backade uppgraderingen med `git revert`:
https://github.com/DanielHormos/memos-gitops/commit/4bd5bb6ad05861fcb15cc00221aeb9c5be020479

Memos gick tillbaka till 26.11.2 och Argo CD visade Synced och Healthy. Alla
anteckningar fanns kvar, även den jag skrev i 26.11.3.

`git revert` backar bara inställningarna i Git, inte datan. Datan ligger i
databasen på en PVC.

Om den nya versionen hade ändrat databasens tabeller kunde den gamla
versionen ha kraschat eller visat fel. Därför bör man säkerhetskopiera
databasen före en uppgradering.

![Alla anteckningar finns kvar efter revert](bilder/memos-efter-revert.png)

## Uppgift 3.4: Skapa drift
Jag ändrade antalet poddar från 1 till 2 direkt i klustret med `oc scale`.
Argo CD märkte att klustret inte längre matchade Git och ändrade tillbaka
till 1. Det tog ungefär 2 sekunder.

Det är `selfHeal: true` i `application.yaml` som gör det. Det är bra eftersom
Git alltid är facit och ingen kan ändra klustret i smyg.

![Argo CD ändrar tillbaka till en podd](bilder/drift-selfheal.png)

## Uppgift 3.5: Incidentrapport
**Vad hände:** jag släppte med flit en version som inte finns, 26.11.99.

- Felet infördes 11:51: https://github.com/DanielHormos/memos-gitops/commit/3a299c24939aa7d794d0692a97e4bdd45a72952e
- Felet backades 12:06: https://github.com/DanielHormos/memos-gitops/commit/205664c5d8563772b7391c578151eb51d731bcdd

**Vad märkte användaren?** Memos gick ner. 
I webbläsaren syntes: "Application is not available".

**Varför gick den ner?** Deploymenten använder `Recreate`, så den gamla
podden stoppades innan den nya startade. Jag valde det eftersom lagringen
bara kan monteras på en nod i taget. Med `RollingUpdate` hade den gamla
podden normalt fortsatt köra, men då kan två poddar behöva samma disk.

**Vad visade Argo CD?** Hälsan blev Degraded efter några minuter.
Synkstatusen var Synced, eftersom klustret matchade Git trots att taggen i
Git var fel. Synced betyder alltså inte att appen fungerar.


**Så hittade jag orsaken**
1. `oc get applications.argoproj.io` visade att appen inte mådde bra.
2. `oc get pods` visade ImagePullBackOff på Memos-podden.
3. `oc describe pod` visar under Events vilken image som inte kunde hämtas.

**Lösning:** `git revert` och push. Argo CD rullade ut 26.11.2 igen.

**Så hade det kunnat stoppas:** med en pull request och en automatisk
kontroll av att imagen finns innan ändringen når main.

![Argo CD visar Degraded men Synced](bilder/incident-argocd-degraded.png)

![Det användaren såg i webbläsaren](bilder/incident-webblasare.png)

## Fördjupning 1: NetworkPolicy
Jag skapade en NetworkPolicy som bara släpper in Memos till databasen, på port
5432: [networkpolicy.yaml](k8s/networkpolicy.yaml)

**Före:** jag testade att ansluta till databasen från en annan podd,
`python-app`. Det gick, så porten var öppen för andra poddar i mitt namespace.

![python-app når databasen före NetworkPolicy](bilder/networkpolicy-fore.png)

**Efter:** samma test från `python-app` stoppades:

![python-app stoppas efter NetworkPolicy](bilder/networkpolicy-efter.png)

**Fungerar Memos fortfarande?** Ja. Jag tog bort Memos-podden manuellt, och
allt kom igång igen av sig självt. Den nya podden blev redo, och det blir den
bara om den når databasen, eftersom hälsokontrollen `/healthz` testar det.

**Varför är det bra?** Om någon hackar en annan podd, till exempel
`python-app`, kan den inte ansluta till databasen. Lösenordet skyddar redan
datan, men NetworkPolicyn ger ett extra lager om lösenordet skulle läcka.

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