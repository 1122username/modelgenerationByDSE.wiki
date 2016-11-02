
# VIATRA-DSE segítségével végzett modellgenerálás

A modellgenerálást öt különböző módszer segítségével végeztük. Az FTSRG által használt Train Benchmark metamodellen. A metamodell általunk használt része négy elemet tartalmaz, amelyek a következő részekből állnak: 

1. Régió - region : Tartalmazza a különböző vasúti elemeket
2. Vasúti elem - TrackElement : A váltók és szegmensek közös gyűjtőosztálya
3. Váltó - Switch: Olyan vasúti elem, amelynek 3 szomszédja van
4. Szegmens - Segmnet: Olyan vasúti elem, amelynek 2 szomszédja van
5. Vasúti szakasz vége - RailwayEnd: Olyan vasúti elem, amelynek csak 1 szomszédja van. Az alap metamodellben nem található meg, csak az egyik modell generálása során használjuk. 


![](https://github.com/1122username/modelgenerationByDSE/blob/master/tdkBackgroundColor.png)



A modellgenerálás során a kezdeti kiinduló modellekből:
A megoldások többségét a két régióba tartozó négy váltóval rendelkező modellből generáljuk. 
<img src="https://github.com/1122username/modelgenerationByDSE/blob/master/solutionsize100.png" data-canonical-src="https://github.com/1122username/modelgenerationByDSE/blob/master/solutionsize100.png" width="400"/>

A megoldások maradék részét a két régióba tartozó két szegmensből és két RailwayEnd-ből generáljuk. 
<img src="https://github.com/1122username/modelgenerationByDSE/blob/master/initialModel1.png" data-canonical-src="https://github.com/1122username/modelgenerationByDSE/blob/master/initialModel1.png" width="400"/>


## A generálási módszerek mérési eredményei 

A méréseket végző számítógépben Intel(R) Core(TM) i5-6200 CPU @ 2.30GHz processzor van. A méréseket a nyílt forráskódú eclipse szoftverkeretrendszerben végeztem. Az eclipse indításakor (64 bites gép és eclipse) 4GB memóriát használtam. 
Minden mérést ötször végeztem el, különböző méretű generált modelleken. A legnagyobb sikeresen generált modell több, mint 4000 elemet tartalmaz.

Az alábbi táblázat tartalmazza az egyes mérések eredményeit nanosecundumban mérve. A - jel jelentése, hogy a mérés nem futott le az általunk megadott 3 perces időkereten belül. 

A generált modellek az alábbi linkeken érhetőek el (gml és .railway file-ként). Míg a mérési eredményeket az alábbi táblázatban láthatóak: 

**Komponens alapú növesztés**: 

Legnagyobb generált modell mérete: 30 elem

[mérési eredmények](https://github.com/1122username/modelgenerationByDSE/tree/master/normalGrow)

**Elemenkénti modellnövesztés (helyes modellnövesztéssel)**

A helyes modellnövesztés során figyelembe vesszük, hogy az előre megadott feltételeknek megfeleljen a modell. Ezt különböző incquery minták bevezetésével oldjuk meg. 

Legnagyobb generált modell mérete: 4000 elem

**Elemenkénti modellnövesztés (nem helyes modellnövesztéssel)**

A nem helyes modellnövesztés során nem vesszük figyelembe a generálás során a megadott feltételeket. 
Legnagyobb generált modell mérete: 6000 elem

**Generatív nyelvtannal történő modellnövesztés**

Legnagyobb generált modell mérete: 30 elem

[mérési eredmények](https://github.com/1122username/modelgenerationByDSE/tree/master/abstractGrow)



**Generatív nyelvtan helyettesítő objektumokkal**

Legnagyobb generált modell mérete: 4000 elem

[mérési eredmények](https://github.com/1122username/modelgenerationByDSE/tree/master/abstractGrowWithNullEndpoint)


**Szélső pontokon keresztül történő modellnövesztés**

Legnagyobb generált modell mérete: 30 elem

[mérési eredmények](https://github.com/1122username/modelgenerationByDSE/tree/master/extensionPointGrow)


 
