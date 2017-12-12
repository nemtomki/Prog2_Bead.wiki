Welcome to the Prog2_Bead wiki!
This is the task, we were asked for: 


***
Nagybeadandó 2017

A feladat egy egyszerűsített fordítóprogram, ami tetszőleges számú és méretű aritmetikai kifejezést gépi kód szintű egyszerű lépésekre lebont. A beadandó bemenete egy Aritmetika nyelven írt program és egy vagy két egész szám, ami a használható regiszterek száma és a maximálisan használható párhuzamos értékadások száma (ha csak egy számot adnak meg, akkor a két mennyiség azonos), a kimenete pedig egy Gépikód nyelvű program.

Az Aritmetika nyelvű program egy sora egy output értékhez tartozó képlet, amiben a [+=*/] műveletek szerepelnek, és tetszőleges helyes zárójelezés.

példa:

KERULET=2*r*pi
TERULET=r*r*pi

Ebben a példában két eredmény van. Az eredményeket arról lehet felismerni, hogy nagybetűsek. A kisbetűs szavak input értékek nevei.

Ebből kell létrehozni egy programot, ami Gépikód nyelven van: példa:

reg[0]=2*r;
reg[1]=reg[0]*pi;
KERULET=reg[1];
reg[2]=r*r;
reg[3]=reg[2]*pi;
TERULET=reg[3];

A Gépikód nyelvű program minden művelete olyan értékadás, aminek a jobb oldalán egy vagy két operandus van, és az operandusok vagy konstansok, vagy reg[], vagy mem[], vagy input, vagy output nevek. Output csak baloldalon szerepelhet, input és konstans csak jobboldalon. Memória és regiszter bárhol. Minden értékadás pontosvesszővel lezárt.

Egy sorba egy fajta művelet kerülhet, de akár több darab. Ezzel a SIMD utasításkészletet modellezzük (lásd MMX, SSE, AVX), amik egy lépésben 4/8 azonos műveletet végeznek más-más adatokon. Fontos, hogy ez a program NEM ekvivalens a fentivel, noha az eredeti program egymást követő azonos szorzás műveletei vannak összeolvasztva:

reg[0]=2*r; reg[1]=reg[0]*pi;
KERULET=reg[1];
reg[2]=r*r; reg[3]=reg[2]*pi;
TERULET=reg[3];

-> Hiba: kezdeti érték nélküli regiszter olvasása (reg[0]), mivel az értékadások párhuzamosan, egy lépésben történnek. A programban a maximális számú párhuzamosan elvégzett műveletek száma a futásnál adott lesz, ez az egyik bemenete a feladatra adandó fordítóprogramnak.

A Gépikód nyelv tartalmaz egy speciális műveletet is, az FMA3 műveletet, ami egy érték összeadása egy szorzás eredményével egyetlen lépésben. Ennek a jelölése:

reg[2] += a*b;

FMA művelet csak regiszteren végezhető, a szorzat operandusaira az általános értékadás szabályai érvényesek.

A feladat lényege, hogy minden Aritmetikában megadott programot lefordítsátok Gépkód nyelvű programmá, méghozzá minél kevesebb lépésből állóvá. A fordítás akkor helyes, ha tetszőleges bemenetre a generált program által adott eredmények megegyeznek (lebegőpontos számítási pontatlanság mellett) az Aritmetika nyelvű programban kódolt képletek eredményével (tehát a precedencia szabályok érvényesülnek, zárójelezés helyesen kiértékelt, és csak akkor nincs eredmény, ha az eredeti képletnek sincs, például az "a" input értéke épp nulla, és a programok tartalmaznak osztást "a"-val)

példa optimalizált megoldásra:

reg[0]=r*pi;
KERULET=2*reg[0];TERULET=r*reg[0];

A regiszter és a memória között két fontos különbség van: a regiszterek száma korlátozott, a memória nem, és hogy hatékonysági megfontolásból törekedni érdemes a regiszterek használatára a valóságban, bár a beadandó kereteibe ez már nem fért bele.

Néhány egyéb példa sor:

mem[13]=reg[8]+3.2;
reg[4]=a/b;
<-verbatim>

Foglalt szavak nincsenek, a memória és regiszter értékek a szögletes zárójellel azonosítottak, az alábbi sor két input, reg és mem nevű input értékek összegét teszi egy regiszterbe:
<verbatim>
reg[7]=reg+mem
</verbatim>

Az input és output nevek csak az angol ábécé 26 karakterét tartalmazhatják.

Tudnivalók a Gépikód nyelvű programokról

A Gépikód nyelvű program szintaktikai hibával leáll, ha

   * szögletes zárójel van nem "reg" vagy "mem" szó mellett
   * a reg[] vagy mem[] indexe nem egész szám
   * általános nem megengedett elem van a programban, például nagy- és kisbetűk vegyesen egy szóban 
   * hiányzik a lezáró pontosvessző
   * egy sorban több művelet esetén nem egyformák a műveletek
   * egy sorban több művelet van mint a megadott maximális párhuzamos műveletek száma
   * sérül a output|mem|reg = mem|reg|konst|input ( [+=*/] mem|reg|konst|input ); szerkezet (kivéve FMA)

A Gépikód nyelvű program futásidőben leáll hibával, ha

   * kezdeti érték nélküli regiszter vagy memória olvasás utasításra fut
   * nullával oszt
   * regiszterszámon túli regisztercímzésre fut
   * ugyanazon output másodszor is értéket kap 
