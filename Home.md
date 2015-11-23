Tehnikalije
===========

Od vrste analize je odvisno, kako natančno drevo hočeš. Na primer, razlikuješ med return True in return False, ali gledaš samo, da je return.

Podatki
-------

- Ročno napisani programi, ki delajo isto ("inteligentno plonkanje"), ki delajo na različne načine, ne delajo, tipične napake...
- Programi študentov

Programi točno definirane funkcije - poznamo imena in argumente, kaj delajo... Če vidiš, da delajo dodatne funkcije, tega programa ne uporabiš. (Možna rešitev, vendar nočemo: porineš drevo "nezaželene funkcije" v "pravo".) Med pravimi in dodatnimi (nepredpisanimi, pomožnimi) funkcijami razlikuješ po tem, da so "prave" funkcije klicane iz testov.

Primeri:

- Ali je število praštevilo
- So vsi elementi sodi



Statična analiza
================

Poskušamo avtomatsko odkriti "koncepte", ki jih zaznamo z nekim delom AST, ki se pogosto pojavlja v funkcijah, ki implementirajo določeno reč. Funkcije, ki jih imamo, so programi, ki so jih napisali študenti.

1. Funkcije, ki delajo.
2. Funkcije, ki ne delajo.
3. Funckije, ki delajo nekaj drugega.

1 vs. 3: avtomatsko odkrivanje konceptov. Npr. vidiš, kaj je skupnega funkcijam, ki implementirajo "any" (npr. določanje praštevilskosti, vsi elementi seznama so sodi), za razliko od tistih, ki delajo nekaj drugega.

1 vs. 2: kakšne napake pogosto delajo. To primerjavo lahko delaš na zaporednih posnetkih študentskih izdelkov, ker lahko vidiš, kdo preživi teste in kdo ne.

1 vs. 1: isto funkcijo se da napisati na različne načine: lahko avtomatsko razvrstimo študentske izdelke glede na način reševanja. Torej: če bi asistent rekel, nekateri ste rešili tako, nekateri pa tako ... lahko te skupine dobimo tudi avtomatsko. Znotraj skupine so seveda razlike, ideja pa je za vso skupino ista. (Lahko se zgodi, da eni uporabijo for, eni while, v bistvu pa je isto...) Nenadzorovano (unsupervised) - program sam najde skupine.

Varianti 1 vs 3 in 1 vs 1 je mogoče delati tudi, če imamo same pravilne rešitve.

Pri 1 vs 1 je lahko izziv iskati različne načine reševanja nekoliko daljše funkcije. Npr. "Prvi skupni prednik" (oz. česa podobno zahtevnega, za kar imaš dovolj primerov na FRI). Če se da rešiti na dva načina in ima funkcija 15 vrstic in vzamemo petnajst primerov reševanja na en in 15 na drug način: se lahko naučiš razlike med načinoma. Test: vzamemo še deset rešitev: lahko program ugotovi, katera rešitev je na kateri način. Supervised: program sestavi model za razlikovanje med skupinama. Kako? gSpan ti pove, kaj se pojavlja v programih. Kaj se pojavlja, so atributi -> strojno učenje. Problem: veliko atributov. Ne odkrivamo tople vode: obstajajo algoritmi za klasifikacijo grafov oz. dreves.

1. Primerjaš lahko zadnjo nedelujočo in prvo delujočo verzijo - vidiš, kje mu je kliknilo. Tu se lahko zgodi, da je bil koncept že pravi (naredil je "any"), je pa pozabil neko drobnarijo, npr. zatipkal se je pri nekem imenu.
2. Lahko gledaš, kdaj se v rešitvi pojavi pravilno implementiran koncept (če ni sintaktične napake).

Dinamična analiza
=================

Kaj se z AST dogaja v času - kako raste z vsakim shranjevanjem/poganjanjem testa? Razlika v primerjavi s Timom: (a) on gleda nize, mi AST, (b) pravzaprav ne gledamo AST, temveč razvoj koncepta v AST-ju. Npr. s kakšnimi koraki študent pride do "any" -- se vsem zaplete na isti način, delajo isto napako, jo odpravijo z enakimi poskusi in koraki. Torej: mi se zavedamo semantike.


Dnevnik
=======

22. april
---------

- ponovno analiza ugotavljanja praštevilskosti na "umetnih programih"
- kaj je uporabnega v domačih nalogah Programiranja 1 na PeF - obetavna je "Govorice"
- literatura: Kelly Rivers, http://www.krivers.net/. Razmisliti, kaj bo novega, kako dopolniti to kar obstaja.


3. junij
--------

- Vzorca P in Q, pri čemer je P podgraf Q. Če imata enako število pojavitev, P ni zanimiv - vedno, ko imaš P, imaš tudi Q.
- Modul lahko izpustiš.

- najt funkcijo, pri kateri dobim zanimive vzorce in pri trenutni natančnosti vidim podobnosti/različnosti med rešitvami

23. november
------------

- CodeQ
