# Ügyféllemorzsolódás előrejelzése

## A projekt célja

A projekt a NAV DST felvételi folyamata során készült.

Egy telekommunikációs vállalat lemorzsolódással veszélyeztetett ügyfeleinek azonosítása a fő célja. A feladat során egyaránt használtam adatelemzési és gépi tanulásos módszereket.

A megoldás során figyelembe kellett venni az üzleti megfontolásokat. Az adatbázis alapján megállapításokat kellett tennem a vállalat ügyfeleiről és döntés-előkészítő mutatókat kellett keresnem.

## Adatforrás

Az elemzés alapja a Kaggle felületén elérhető adathalmaz: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn/data).

Az állomány 7043 ügyfél adatait tartalmazza, 21 változóval. Az adatbázisban megtalálhatóak:

* Demográfiai adatok  
* Információk az  igénybe vett szolgáltatásokról  
* Pénzügyi és szerződéssel kapcsolatos adatok  
* A célváltozó: lemorzsolódás

A célváltozó kiegyensúlyozatlan.

## Használt technológiák

A projektet a Google Colab felületén valósítottam meg, itt készítettem el a notebook filet. A kódokat Python nyelven implementáltam. Használt külső könyvtárak:

* pandas  
* numpy  
* matplotlib  
* seaborn  
* sklearn  
* scipy  
* KaggleHub

## Telepítés és futtatás

A notebook futtatható Google Colab és helyi Jupyter Notebook környezetben is. Az adatforrás nyílt, a betöltése automatikusan történik a KaggleHub segítségével, manuális betöltésre nincs szükség.

A futtatásához elegendő a notebook file (.ipynb) letöltése és megnyitása a preferált környezetben. A futtatáshoz telepítendő könyvtárak listája megtalálható a Használt technológiák fejezetben.

Az adatállomány betöltéséhez internetkapcsolat szükséges.

## Legfontosabb eredmények, feltárt ismeretek

* A célváltozó eloszlása kiegyensúlyozatlan  
* A hosszú távú szerződést kötők között jobb megmaradási arány figyelhető meg  
* A havi költségeknél jelentős tömörülés van az alacsony régióban  
* Ennek oka egy meghatározó ügyfélréteg, akik a vásárlók 17 százalékát teszik ki. Csak telefonos előfizetésük van, nagyon alacsony a lemorzsolódási arányuk, de a havi bevétel csak kis hányadáért felelősek.  
* Ettől a csoporttól eltekintve minél több szolgáltatással rendelkezik valaki, annál kisebb eséllyel morzsolódik le  
* Nem találtunk természetes termékcsoportokat, amiket az ügyfelek kifejezetten gyakran vásárolnának együtt.

A véglegesített prediktív modellem egy osztálysúlyozott logisztikus regresszió. Súlyozásánál figyelembe vettem, hogy az üzleti logika alapján a legfontosabb értékelő tényező a Recall. A modell végül a teszhalmazon 76%-os Recall értéket ért el, az F1-score-ja 62%.

## Korlátok

* Az alacsony Precision érték jelentős téves pozitív eredménnyel jár  
* Az egymással erősen összefüggő változók megnehezítik az együtthatók értelmezését  
* Nem ismertek az adott intézkedések üzleti költségei, ami meghatározó tényező lehetne a modell súlyozásánál

## Továbbfejlesztési lehetőségek

* Hiperparaméter-optimalizálás  
* A klasszifikációs küszöbérték optimalizálása  
* Költség-haszon elemzés  
* Ügyfélmegtartási intézkedések hatékonyságának vizsgálata

## Használt AI-eszközök

A projekt során ChatGPT-t használtam. Elsősorban kódok generálásához és finomhangolásához.
