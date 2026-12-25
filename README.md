# memos-gitops

I det här projektet bygger jag en CD till en CI som redan finns. Applikationen
är Memos, en app för korta anteckningar, som körs med PostgreSQL som databas.

Jag analyserar först hur Memos befintliga CI fungerar. Sedan bygger jag
driftsättningen: allt som ska köras beskrivs i det här repot, och Argo CD ser
till att OKD-klustret matchar det.

Målet är att lära mig mer om hur CI och CD fungerar i praktiken.