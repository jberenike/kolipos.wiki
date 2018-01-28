Frage nach der Satzgrenze: 
- Satzgrenze als Punkte, Fragezeiche und Ausrufezeiche, die als $. getaggt wurden, definiert. 
- Das hat aber bei Tokenisierungsfehlern (wie im ersten Beispiel von Bryan) zu Problemen geführt. 
- Wenn uns ein Tokenisierungsfehler aufgefallen ist, haben wir diesen in unseren Tabellen notiert, korrigieren konnten wir den Fehler jedoch nicht. 
- Dazu müsste man den Quelltext bearbeiten, wobei Mathias gesagt hat, dass das dann die POS-Zuweisung zerschießen würde. 
- Ganz genau habe ich das Problem nicht verstanden, wie ich auch nicht verstanden habe, warum man die POS-Tabelle nicht einfach auch bearbeiten kann, aber ich vermute, es hat etwas mit dem Binärformat von eXist zu tun.

 
***

„die Wahl von Satzgrenzen (Leerzeilen) und Tags (VVPP vs. ADJD; ADV vs. spezifischeren funktionalen Kategorien (e.g. KON, KOUS, PTKVZ, usw.))  kann ich nicht immer nachvollziehen -- ich muss das daraus enstehende Modell aber nicht benutzen“
 
Dazu hatte ich gefragt:  bezieht sich Dein Kommentar auf unsere händische Neu-Annotation? Wir nutzen KON, KOUS, PTKVZ auch. Oder geht es um spezifische Entscheidungen? Hast Du mal ein konkretes Beispiel?


***


Bryans Beispiele
 
ist: 
 Diagoras        NE
,         $,
ſ         VVIMP
.         $.
was für ein VVIMP sollte "ſ" sein?  wenn das eine Abkürzung ist, dann gehört das abschliessende "." mittokenisiert -- wenn der Satz damit ended, dann ist der letzte token des Satzes eben ein VVIMP.
 
soll (?):
  Diagoras       NE
,         $,
ſ.        VVIMP

***

1. Die korrigierte Version von Bryan stimmt. Es handelt sich bei dem Fall um ein „siehe“, bei dem der Punkt jedoch falsch tokenisiert wurde. Das und ähnliches war häufig ein Problem.
***

 
~~~
 
ist:
bis     ADV
auf    APPR
einmal             ADV
der    ART
Zusammenbruch         NN
erfolgt            VVFIN
.         $.
 
soll: 
bis     KOUS
auf    APPR
einmal             ADV
der    ART
Zusammenbruch         NN
erfolgt            VVFIN
.         $.

***
2. Ja, das ist korrekt. „bis“ müsste in diesem Fall ein KOUS sein.
***

 
~~~
 
ist:
ich     PPER
warf  VVFIN
,         $,
zur     APPRART
Flucht              NN
bereit              ADJD
,         $,
den   ART
Blick  NN
um    APPR
mich PRF
her    ADV
 
soll:
ich     PPER
warf  VVFIN
,         $,
zur     APPRART
Flucht              NN
bereit              ADJD
,         $,
den   ART
Blick  NN
um    APPR
mich PRF
her    PTKVZ


*** 

3. Wir haben über diesen Fall diskutiert, aber sind zu dem Schluss gekommen, dass es sich bei dem „her“ nicht um eine Verbpartikel handelt. Das Verb „herwerfen“ bedeutet nämlich „hierher in Richtung auf den Sprecher, zum Sprecher werden“ (https://www.duden.de/rechtschreibung/herwerfen). In dem Satz wirft der Sprecher jedoch seinen Blick "um sich her", sodass wir PTKVZ ausgeschlossen haben. In Anlehnung an die Beispiele von Seite 69 („um Ulm herum ADV) haben wir uns für ADV entschieden. 
Tatsächlich ist das aber kein so klarer Fall, denn im STTS wird die Regel nur für „her“ + Präposition aufgestellt. Man kann nun natürlich argumentieren, dass das „her“ in dem Satz ein verkürztes „herum“ sei, aber das würde wieder die Frage aufwerfen, ob es sich nicht doch um eine Verbpartikel handele. Auch hier würde ich aber argumentieren, dass man Blicke nicht „herumwirft", sondern lediglich „wirft" und zwar "auf etwas" oder "um sich herum“. Von daher würde ich auch in diesem Fall das PTKVZ ausschließen.
Schwierig wird der Fall jedoch zusätzlich durch das Problem mit den Zirkumpositionen, das wir bisher noch nicht 100%-ig geklärt haben. Man könnte beispielsweise argumentieren - wie wir es mittlerweile tun - dass es sich bei „um sich her“ um eine Zirkumposition handeln müsste. Das „her“ müsste folglich ein APZR sein. Wir haben das zwar nicht durch eine Literaturrecherche bestätigt und wollten mit dir darüber noch diskutieren, aber wir würden unsere Entscheidung damit begründen, dass man den gesamten Tokenkomplex „um sich her“ (und ähnliche Fälle) in das Vorfeld ziehen kann, ohne dass der Satz ungrammatisch wird ("Um sich herum warf er den Blick"). Würden wir das „her“ gegen ein klares Adverb ersetzen (z.B. „jetzt“) könnten wir das Adverb alleine in das Vorfeld ziehen („Jetzt warf er den Blick um sich.“), jedoch kann man den Komplex nicht ins Vorfeld ziehen, ohne dass der Satz ungrammatisch wird („Um sich jetzt warf er den Blick“). Das würde schließlich auch gegen die Regel verstoßen, dass im Deutschen im Vorfeld nur eine Konstituente stehen darf. Zusätzlich klingt der Satz nicht ganz so sauber, wenn man nur der „her“ ins Vorfeld ziehen würde („Her warf er den Blick um sich.“), was darauf hindeutet, dass es sich nicht um ein eigenständiges Adverb handelt. Aus diesem Grund würden wir gegen das STTS argumentieren und behaupten, es handle sich um eine Zirkumposition (also "um APPR sich PRF her APRZ" und nicht um ein „um APPR sich PRF her ADV“). (Unsere Argumente mit einem anderen Beispiel stehen auch schon im Git.)
Aber wie schon gesagt, das haben wir nicht durch eine Literaturrecherche bestätigt und wollten es mit dir noch diskutieren. Trotzdem würden wird ein PTKVZ ausschließen.

***
 
~~~
ist:
Formschönes               NN
und   KON
inhaltlich        ADJA
Bedeutsames               NN
 
soll (?):
Formschönes               NN
und   KON
inhaltlich        ADJD
Bedeutsames               NN
 
... "inhaltlich" ist nicht flektiert, ADJA wird aber faktisch (in TIGER) nur für flektierte Adjektive eingesetzt, auch wenn das im semantischen Sinne "attributiv" genutzt wird.

***

4. Wir haben darüber zwar auch diskutiert, denn wir fanden es auch anfangs verwirrend, dass das Adjektiv nicht flektiert ist, aber das STTS sagt ganz klar: „Zur Klasse der ADJA zählen alle flektierten Adjektive, sowie nicht-flektierte Formen, die vor einem Nomen stehen…“ Dies macht auch Sinn, denn - wie Bryan auch sagt - wird das Adjektiv wird hier attribuierend gebraucht.
Das Argument, dass das TIGER das anders macht, finde ich selbst nicht überzeugend. Es gilt zwar als Goldstandard, jedoch weiß ich nicht, ob diese Behauptung jemals wirklich intensiv evaluiert wurde. Wir haben das TIGER zwar nicht systematisch durchgeguckt, aber uns sind hin und wieder schon ein paar Fehler aufgefallen: es gibt kein einziges PIDAT, es gibt Abweichungen zu den STTS-Regeln (diese würden wir zwar unterschreiben, aber es bleiben Abweichungen, bei denen wir nicht wissen, ob die irgendwo begründet wurden) und ein Fall von „allein“ war definitiv falsch getaggt (Ich weiß nicht mehr, als war das „allein“ getaggt wurde. Hierzu müsstest du Ronald fragen. Er hat nämlich Zugriff auf das TIGER und hat da immer Problemfälle nachgeschlagen). Hinzu käme dann vielleicht auch der Fall mit den nichtflektierten ADJAs.
***
 
~~~
ist:
Doch ADV
,         $,
kommt            VVFIN
ein     ART
Jaͤger NN
 
soll:
Doch KON
,         $,
kommt            VVFIN
ein     ART
Jaͤger NN

***
5. Da es sich um ein Gedicht handelt, ist der Fall natürlich problematisch. Wir haben haben uns aber für ein ADV entschieden, da das „doch“ nicht "am Anfang des nebengeordneten Satzes“ (S. 61) steht, und für uns als Diskurspartikel verwendet wurde (das Gedicht findest du hier: http://www.deutschestextarchiv.de/book/view/eichendorff_gedichte_1837/?hl=Jaͤger&p=260). Darüber lässt sich natürlich streiten, aber, wie schon gesagt, es handelt sich hierbei um ein Gedicht und diese sind einfach schwierig.
***

annotation errors (8 january 2018)
16: züchtigen	AJDA -> VVIZU
25: als	KOUS -> KOKOM
27: u.	APPR -> KON
29: w.	NN -> ADV
28: wollen	VMFIN -> VMINF
33683: einander	PPER -> PRF
33689: als	KOUS -> KON
85423: aber	ADV -> KON
37503: bis	ADV -> APPR
2898: ende	NN -> VVFIN
2738: nd	FM.xy -> FM
2739: ed.	FM.xy -> FM
2740: 1847	FM.xy -> FM
43765: mich	PRF -> PPER
43770: zufrieden	ADJD -> PTKVZ
43772: lieber	ADV -> ADJA
13620: übernehmen	VVINF -> VVFIN
10948: aus	APPR -> APZR
10965: fortgeblaſen	VVPP -> ADJD
10972: aus	APPR -> APZR
10996: Erlaß	VVFIN -> NN
10998: Preuß.	NN -> NE
86502: vermehrt	ADJD -> VVPP
22694: einkleiden	VVINF -> VVFIN
22699: die	ART -> PRELS
22702: verduͤſtern	VVINF -> VVFIN
22704: aufklaͤren	VVINF -> VVFIN
22766: naͤhern	VVINF -> VVFIN
22769: Klare	ADJA -> NN
22775: gewaltiger	ADJA -> ADJD
22777: einander	ADV -> PRF
20963: mehrere	PIAT -> ADJA
8587: a.	XY -> ADJA

