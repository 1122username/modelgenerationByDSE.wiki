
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

                                                                                                                                      
|                                                  |                        |             |             |             |           |            |            |             |             | 
|--------------------------------------------------|------------------------|-------------|-------------|-------------|-----------|------------|------------|-------------|-------------| 
|                                                  | Generált modell mérete |             |             |             |           |            |            |             |             | 
|                                                  | 10                     | 20          | 30          | 60          | 100       | 500        | 1000       | 4000        | 6000        | 
| Komponens alapú növesztés 1                      | 31381503736            | 1924618208  | 571853470   | -           | -         | -          | -          | -           | -           | 
| Komponens alapú növesztés 2                      | 3027866892             | 742956264   | 508333870   | -           | -         | -          | -          | -           | -           | 
| Komponens alapú növesztés 3                      | 686400720              | 2242160744  | 52344257012 | -           | -         | -          | -          | -           | -           | 
| Komponens alapú növesztés 4                      | 1193587283             | 469941107   | 15867524210 | -           | -         | -          | -          | -           | -           | 
| Komponens alapú növesztés 5                      | 663478470              | 657900227   | 12873439520 | -           | -         | -          | -          | -           | -           | 
| Elemenkénti modellnövesztés (helyes modell) 1    | 406095959              | 622525706   | 442916883   | 711984090   | 768812275 | 2415527004 | 1229440098 | 2501566507  | -           | 
| Elemenkénti modellnövesztés (helyes modell) 2    | 322500404              | 51330155    | 312386693   | 351324310   | 172425887 | 942925629  | 911060869  | 1379419895  | -           | 
| Elemenkénti modellnövesztés (helyes modell) 3    | 114628743              | 56276931    | 53455809    | 13164720710 | 224782603 | 1074794698 | 1473906976 | 1188546721  | -           | 
| Elemenkénti modellnövesztés (helyes modell) 4    | 43465405               | 49896981    | 135180431   | 26454413848 | 409924442 | 904729986  | 6150391958 | 1759358618  | -           | 
| Elemenkénti modellnövesztés (helyes modell) 5    | 154341185              | 38507110    | 53402050    | 54375703    | 172277407 | 1496738772 | 1289283537 | 889358459   | -           | 
| Elemenkénti modellnövesztés (Nem helyes) 1       | 39692817               | 49483114    | 57690478    | 508911577   | 726498443 | 2053590636 | 4471806068 | 54488650022 | 73292351698 | 
| Elemenkénti modellnövesztés (Nem helyes) 2       | 31585294               | 46391487    | 52891330    | 123872053   | 148487743 | 1165372230 | 2896678356 | 49100730496 | 68896891689 | 
| Elemenkénti modellnövesztés (Nem helyes) 3       | 38688443               | 59465839    | 65991708    | 116585009   | 180492877 | 1036199269 | 2896678356 | 49930447330 | 71185865893 | 
| Elemenkénti modellnövesztés(Nem helyes) 4        | 38240017               | 56482584    | 80912675    | 76874699    | 144583742 | 1120387465 | 2878018935 | 48092360146 | -           | 
| Elemenkénti modellnövesztés(Nem helyes) 5        | 619608585              | 351700203   | 468470387   | 102629164   | 130079202 | 881465977  | 2846733161 | 49811874053 | -           | 
| Generatív nyelvtannal 1                          | 1127369441             | 11498811477 | 66125076960 | -           | -         | -          | -          | -           | -           | 
| Generatív nyelvtannal 2                          | 376795041              | 7852817858  | 61618663517 | -           | -         | -          | -          | -           | -           | 
| Generatív nyelvtannal 3                          | 304263810              | 7960016196  | 1.16556E+11 | -           | -         | -          | -          | -           | -           | 
| Generatív nyelvtannal 4                          | 220475401              | 11398811477 | 59419634953 | -           | -         | -          | -          | -           | -           | 
| Generatív nyelvtannal 5                          | 312505734              | 11891223420 | 56249714453 | -           | -         | -          | -          | -           | -           | 
|  Generatív nyelvtan helyettesít? objektumokkal 1 | 721317001              | 447232617   | 511797978   | 2412122629  | 226509324 | 2449181632 | 5190798162 | 1053298329  | -           | 
|  Generatív nyelvtan helyettesít? objektumokkal 2 | 336240357              | 519293235   | 560763546   | 201123500   | 369531464 | 1107223939 | 2904941186 | 1243682712  | -           | 
|  Generatív nyelvtan helyettesít? objektumokkal 3 | 419717299              | 471628148   | 738743782   | 739367995   | 890204966 | 1257917977 | 2885324325 | 1189614532  | -           | 
|  Generatív nyelvtan helyettesít? objektumokkal 4 | 338803345              | 494492371   | 535294522   | 141653821   | 936273039 | 868305438  | 4825444619 | 2576287321  | -           | 
|  Generatív nyelvtan helyettesít? objektumokkal 5 | 338819985              | 502962562   | 512755845   | 194987603   | 271951903 | 885544912  | 2926585995 | 1032874932  | -           | 
| Széls? pontokon keresztüli modellnövesztés       | 114688049              | 1648968811  | 6002477654  | -           | -         | -          | -          | -           | -           | 
| Széls? pontokon keresztüli modellnövesztés       | 125647840              | 869464264   | 3196366164  | -           | -         | -          | -          | -           | -           | 
| Széls? pontokon keresztüli modellnövesztés       | 124600800              | 871001545   | 2708144516  | -           | -         | -          | -          | -           | -           | 
| Széls? pontokon keresztüli modellnövesztés       | 127389495              | 650868331   | 2721714228  | -           | -         | -          | -          | -           | -           | 
| Széls? pontokon keresztüli modellnövesztés       | 174259275              | 676739275   | 2295700606  | -           | -         | -          | -          | -           | -           | 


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


 
