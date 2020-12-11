# Syngjandi Jólatré

## Kynning

Í þessari skýrslu munn ég fara yfir eftirfarandi

* Hvernig og hvað ég notaði til að búa til kassann sem hýssir verobrettinu
* Hvernig og hvað ég notaði til að búa til jólatréð og láta það virka
* Loka myndir og vandamál sem komu upp á meðan að verkferlið fór fram

***

## Kassinn

Ég þurfti að byrja á því að ákveða úr hverju kassinn átti að vera úr og eftir að ég fékk sýnidæmi um hversu lítið stykkið var (Sjá umfjöllun um stykkið á kafla "Jólatréð" eða á mynd nr. 3) þá ákvað ég að nota 3d prentunn og forritið sem ég notaði heitir Tinkercad. Ég byrjaði á því að draga út 7 kassa og lætt 2 vera 60mm x 30mm x 2, þessir tveir munnu mynda gattið og lokið. Einn kassinn sem myndar botninn er 34mm x 64mm x 2mm, tveir eru 34mm x 22 x 2mm og síðustu tveir eru 64mm x 22mm x 2mm. Kassarnir sem eru 64mm á breidd eru lengri veggirnir og fara á lengri botnins. Þegar allar þessar hliðar eru komnar á réttann stað þá myndar það einfaldann kassa.

Áður en ég gat prentað kassann þá þurfti ég að klára lokið. Ég byrjaði á því að gera gattið á kassann þar sem jólatréð munn standa upp úr (Þetta er hægt að sjá á skýrslunni um Jólatréð sjálft eða í skýrsluni um kassann sem fylgja í botninum á þessum hluta.) Til að mynda þetta gatt tók ég út kassa sem var 20mm x 3.1 mm á breidd og lagði hann í miðjuna. Síðan myndaði ég tvö gott á báðum löngu hliðunum á lokkinu með því að nota sívalingsformið.
Ég létt það vera 33mm x 3mm. Síðustu tvo göttinn eru bara notuð til að tengja arduino uno kassann sem ég bjó til fyrir nokkrum mánuðum við þetta verkefni.

STL skjalið er aðgengilegt [hér](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/J%C3%B3latr%C3%A9%20og%20n%C3%BDtt%20lok.stl).

Mynd af kassanum er í hlutanum Myndir, mynd nr. 1

## Jólatréð

Fyrst þurfti ég að búa til jólatréð, ég opnaði inkscape og byrjaði. Ég byrjaði á því að nota verkfærið sem lítur út eins og stjarna, ég lætt magn horna vera 3 og mynda einn þríhyrning sem er 100mm x 70mm. Undir honum kemur annar þríhyrningur sem er 160mm x 80 og síðan kemur einn annar undir þríhyrning nr. 2 sem er 200mm x 90mm. Síðan innann í öllum þessum þríhyrningum, sem eru hvítir á litinn, koma þríhyrningar sem eru 20mm minni á breidd og 10mm minni á hæð. Síðasta sem ég gerði var að búa til "Fótinn" sem tengir tréð við 3d kassann. Ég byrja á því að mynda kassa, sem er svartur á litinn, 25mm(breidd) x 35mm (hæð). Ég lætt hann á botninn á trénu og lætt hann fara inn í stærsta þríhyrninginn. Síðan mynda ég annan kassa sem er 20mm x 35mm (hæð) og læt hann vera inn í svarta kassanum. Síðan er tréð tilbúið í skerunn. (Mynd af trénu er í kaflanum "Myndir og er mynd nr.2")

Nærst lóða ég "stykkið"(sjá á mynd nr.3). Stykkið tengist við arduino brettið og lættur ljósinn blikka eins og þau eiga að gera.

Hér er listi um hvað þú munt þurfa
* 1stk vero board, 6x6 gött á breidd
* 3stk 220 ohm viðnám
* 1stk 6pin header
* 1 rúlla af vír, mismunandi hversu langt.

### P.S. passið að það fer ekki tin yfir á mismunandi rásir

1. Ég byrja á því að lóða header-inn í gatt eitt þvert yfir brettið þannig að hver pinni samsvarar mismunandi kopparrás. 
2. Síðan lóða ég viðnáminn frá gatti 2 til 5 í þrem rásum, allar við hliðinn á hvor öðrum, sem sagt rás 1,2,3.
3. Rjúfa koppar rássina, ég rauf hana á gatti 4 og það var auðveldast að nota 5mm bor í þetta. Rjúfið bara í rás 1,2,3 eða bara þar í þeirri rás sem viðnámið er
4. Lóðið víra í allar rásir á gati 6. Vírarnir voru hjá mér 15 cm á lengd en ég hefði átt að láta síðasta vírinn, sem var í rás 6, vera 20 cm þar sem ég þurfti að lóða framlengingu á hann

Nærsta skref var að tengja víranna sem komu af brettinu við ljósaperurnar sem eru í jólatrénu. Ég boraði gött fyrir þau eftir að tréð var komið til mín, til að bora þau notaði ég 5mm bor, en aftur að vírunum. Þú verður núna að ákveða hvort að rás 1,2,3 verður jákvæð eða neikvæð. Ég valdi að hafa þær jákvæðar og með því kemur smá krefjandi hlutur. Hér á myndinni fyrir neðan muntu sjá hnita kerfi

![](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/hnitakerfi(J%C3%B3latr%C3%A9%C3%B0).png)

Segjum að þú lættur jákvæðu rásirnar vera eins svörtu línuna, þá fer:
* Rás 1 í 1
* Rás 2 í 2
* Rás 3 í 3

Þá er rás eitt með jákvæða hlutann af perum 1,4,7. Núna máttu ekki láta rás 4 taka neikvæðu gildinn af peru 1,4,7. Afhverju? er kannski eitthvað sem þú hugsar, jæja svarið er frekkar einfalt. Kóðinn virkar ekki rétt ef þú gerir það þanig og með því blikka ljósinn ekki rétt. Til að látta þetta vera rétt þá þarf neikvæða rásinn að fara eftir bláa strikkinu eða í perur 1,2,3.

Ef að þetta er erfitt að skylja þá er eina sem þú þarft að hugsa er að láta jákvæðu rásirnar, eða vírarnir úr rás 1,2,3 fylgja svörtu línunni og láta neikvæðu rásirnar, eða rás 4,5,6 fylgja bláu. Til að tengja á milli ljósa á að nota litla búta af sama vír og þú notaðir í byrjun, ég notaði 9 cm búta.

## Kóðinn

Síðasta sem þarf að gera er að láta kóðann á arduino-inn
* Það er gert með því að tengja arduino við tölvuna þína
* Niðurhala forriti sem heitir einfaldlega **Arduino** og er aðgengilegt [hér](https://www.arduino.cc/en/software).
* Innan í því forriti þarf að sækja *Tone Library* og kóðinn er [hér](https://github.com/VESM1VS/H20/blob/master/Kodi/vesm1_lokaverkefni_h20.ino).

Eftir að þú ert búinn að láta kóðann á brettið þá tengir þú header-inn frá gatti D4 til D9 á arduino og síðan tengir þú líka hátalarann í gatt D10 og GND
og þá ertu búinn.

## Vandamál

Það voru tvö vandamál sem komu upp, eitt stórt og annað lítið. Fyrsta er að hvernig ég bjó til kassann þá þyrfti ég að láta víranna renna í geggnum lokið áður en ég lóðaði þá við brettið. Annað vandamálið var að bláu perunar lýsast ekki, ég veit ekki hvort að þetta sé lóðunar vandamál eða galli í perunum, ég held að þetta sé galli í perunum vegna þess að allar aðrar perur lýsast upp og það þýðir að rafmagn sé að renna í geggnum perurnar. Annars kom ekkert annað upp.

## Myndir

### Nr. 1
![](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/J%C3%B3latr%C3%A9%20kassi.jpg)
### Nr. 2
![](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/J%C3%B3latr%C3%A9%C3%B0(R%C3%89TT).jpg)
### Nr. 3
![](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/Stykki%C3%B0.jpg)
### Myndband af trénu þegar það er tilbúið
Ýttu [hér](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/J%C3%B3latr%C3%A9%20virkandi.mp4) til að niðurhlaða myndbandinu af jólatrénu
