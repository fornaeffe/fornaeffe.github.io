---
layout: post
title: 'Scegliere tra proposte multiple'
date: 2026-08-25
draft: false
tags: 
- I Care - A me importa
---

Immaginate un'assemblea democratica. Può essere un collegio docenti, un'assemblea condominiale, un'assemblea di zona scout...

Se c'è una sola proposta da approvare o respingere, votarla non dovrebbe essere difficile: se la maggioranza la approva, passa, altrimenti no.

Ma se ci sono più proposte alternative e non compatibili (ad esempio, in una assemblea condominiale, lasciare tutto com'è, oppure pitturarlo di bianco, oppure di rosa) scegliere l'alternativa "migliore" può essere molto più complicato: per il [teorema di Gibbard-Satterthwaite](https://en.wikipedia.org/wiki/Gibbard%E2%80%93Satterthwaite_theorem) non esiste un modo non dittatoriale e non manipolabile per decidere tra tre o più opzioni usando un sistema ordinale di voti.

Voglio però proporre un sistema di voto che rimane abbastanza semplice nella maggior parte dei casi, permettendo comunque di risolvere i casi più difficili con uno dei sistemi di voto migliori di cui disponiamo (il [Ranked Pairs](https://en.wikipedia.org/wiki/Ranked_pairs)).

Queste sono le regole:

> Quando l'assemblea vota tra proposte alternative:
> 1. Le proposte vengono ordinate casualmente (ma vedi oltre per un criterio alternativo più efficiente)
> 2. L'assemblea vota tra la prima e la seconda proposta. Il risultato comprensivo del numero di voti pro e contro viene annotato.
> 3. L'assemblea vota tra la vincente del precedente confronto e la terza proposta nell'elenco. Come sopra il risultato viene annotato.
> 4. Si ripete il punto precedente confrontando la vincente dell'ultimo confronto con la quarta, quinta e così via fino a terminare l'elenco.
> 5. La vincente dell'ultimo confronto è la vincitrice provvisoria. L'assemblea vota confrontando la vincitrice provvisoria con ogni proposta con la quale non è mai stata confrontata direttamente (se ne esistono). Anche in questi casi si annota il risultato.
> 6. Se in tutti i confronti del punto 5 la vincitrice provvisoria ottiene la maggioranza, diventa la proposta vincitrice definitiva.
> 7. Se in almeno uno dei confronti la vincitrice provvisoria perde contro una proposta alternativa, l'assemblea vota confrontando ogni proposta che ha vinto un confronto sulla vincitrice provvisoria con ogni altra proposta con cui non sia stata ancora direttamente confrontata, e così via fino ad individuare il [set di Smith](https://en.wikipedia.org/wiki/Smith_set), annotando il risultato di ogni confronto.
> 8. Una volta individuato il set di Smith, si applica il metodo [Ranked Pairs](https://en.wikipedia.org/wiki/Ranked_pairs) usando i risultati dei confronti già effettuati.

Perché usare questo sistema?

- Ogni singola votazione è molto semplice: "preferite la proposta che ha vinto la votazione precedente, o questa nuova proposta?"
- Nella maggior parte dei casi esiste una proposta che ottiene la maggioranza in ogni confronto con ciascuna delle altre proposte (un [vincitore di Condorcet](https://en.wikipedia.org/wiki/Condorcet_winner)), e in questi casi il processo si chiude al punto 5, con un numero di votazioni che è, al massimo, 2 n - 3 dove n è il numero di proposte: per 3 proposte, al massimo 3 votazioni; per 4 proposte, al massimo 5 votazioni; per 5 proposte, al massimo 7 votazioni e così via.
- Solo nei casi in cui esiste un ciclo (es A > B > C > A) tra le proposte più apprezzate, si ricorre al metodo Ranked Pairs, aggiungendo soltanto gli ulteriori confronti necessari ad individuare il set di Smith e riutilizzando i risultati dei confronti già svolti.


