# Arduino Uno Kassi

### Velkominn! Hérna er skýrslan mín um hvernig ég hannaði kassan hér fyrir neðan

Tilgangurinn af þessu verkefni var að verja Arduino brettið sjálft frá þeim litlu hlutum sem geta gerst, til dæmis ef að eitthvað dettur ofan á arduino brettið eða ef að ég ýtti á það þá rispast ekki málmbotninn. Þetta er líka að mínu matti fallegra að hafa brettið í kassa þegar þú ert að sýna það.

Helstu atriðinn voru ekki það mörg, en þau eru mikilvæg
* Fyrsta er að hanna kassan þanig að brettið passar og það passar vel
* Annað atriðið var að vera viss um að allt sé aðgengilegt sem á að vera aðgengilegt, eins og pinnarnir og takkin sem er á brettinu.
* Þriðja og síðasta atriðið var að vera viss um að allar mælingar eru réttar og nákvæmar

Þau vandamál sem komu upp voru nokkur, en þau urðu ekki að stórmál.
1. Fyrsta vandamálið var að sú mynd sem ég fann sem sýndi mælingar á öllum hlutnum á bretinu var ekki í milimetrum, heldur í tommum. Ég lagaði það með því að nota reiknivél sem ég fann á netinu sem breyti tommum yfir í milimetra og skráði það niður á blað. Myndin sem ég fann verður hérna fyrir neðan.
![](http://www.wayneandlayne.com/files/common/arduino_uno_drawing_500x351.png)
2. Annað vandamálið var að þegar ég var að láta veggina tengjast við grunnflöttin þá sá ég að ef ég stækkaði ekki grunnflötinn myndi hann minka um 2 mm. Til að laga það stækkaði ég bara grunnflöttinn um þessa tvo mm. 
_**Ég læt veggina fara innan í grunnflötinn vegna þess að þegar ég prentaði einu sinni úr tinkercad skjalli þá datt hliðinn af ef hún var ekki innan í forminu, ég veit ekki hvort að þetta sé það mikilvægt en ég geri þetta svona bara til öryggis**_
3. Þriðja vandamálið var með lokkið, ég ætlaði fyrst að hafa það jafnstórt ummálið á kassanum en þá fattaði ég að lokkið myndi bara sitja ofan á kassanum í staðin fyrir að vera ágætlega fast ofan í. Þá þurfti ég að gera hole týppuna af kassa sem er minni en ummálið en er samt innan í veggnum, það er hægt að ýminda sér eins og ég gerði skref ofan í kassan eða "L" form. Með því er þrýstingur að halda lokkinu á, síðan bætti ég litlum sívaling ofan á sem haldfang þegar ég tek lokkið af
4. Ég tók eftir þegar kennarinn minn sýndi mér alvöru bretið að það voru lóðpinnar á botninum og ég vill ekki að það liggur ofan á þeim þanig til að hafa þá af botninum bjó ég til standoff-a
5. Síðasta vandamálið sem ég tók eftir var að þegar ég var skoða hæðina á götunum fyrir usb og rafmagnstengin sá ég standoff-ana í geggnum það. Þegar ég skoðaði þetta betur sá ég að hæðin á þeim voru hærri heldur en götin. Til að laga það hækkaði ég bæði götinn og stækkaði hæðina á veggjunum

* ### Í vandamál listanum er smá lísing á hvernig ég bjó til kassann en hérna er nákvæm lýsing á öllu sem ég gerði, ef þú vilt búa til alveg eins kassa og ég gerði.(Þessi lýsing hefur ekki vandmálin sem ég þurfti síðan að leysa, t.d. hér er ekki nefnt ef ég þurfti að hækka vegg eftir að ég bar búinn að búa hann til. Ef ég myndi hafa það með þá myndi þessi lýsing verða miklu lengri en hún er nú þegar.)
1. Ég byrja á því að draga venjulegan kassa út og læt hann verða 59 x 74.45mm. Eftir það dreg ég út einn annan kassa og læt hann verða 4mm á breidd, 82,45mm á lengd og 23mm á hæð. Síðan afrita ég kassan einu sinni þanig að ég mynda báða lengdar veggina. Næst dreg ég aftur út kassa og læt hann vera 4mm á breidd, 67mm á lengd og 23mm á hæð. Síðan afrita ég hann líka og læt alla kassanna vera 2mm inn í hvor öðrum þanig það myndar heildar ummál 67mm x 82,45 ( ég veit ekki alveg afhverju það varð ,45 en það er samt nógu mikið pláss þó að mig langaði að hafa það ,5)
2. Eftir að veggirnir og botninn eru komnir upp mynda ég skrefið niður á toppnum sem hjálpar lokkinu að sitja á kassanum. Þar gerði ég bara afrit af grunnflettinum og breyti því yfir í "Hole" týppuna af kubbunum. síðan hækkaði ég það bara þangað til að bæði veggurinn og "hole" kassinn mætust, semsagt að það var flatt á toppnum, þá myndast þetta "L" form sem ég talaði um áðan.
* Hérna er mynd af "L" forminu sem ég er að tala um.
![](https://imgur.com/4d83OiF.png)
3. Núna byrja ég á lokinu. ég bý til kassa sem er 2mm á hæð, 62 mm á breidd og 77 mm á lengd. Eftir það þá þarf ég eitthvað sem hjálpar mér að taka lokið af kassanum og þá ákvað ég að nota sívaling í það starf. Ég næ í sívaling og læt hann verða 15mm á hæð 10 mm á lengd og breidd. Ég hækka hann þanig hann er 1mm ofan í lokinu og sameina tvö forminn eftir það legg ég lokkið til hliðar og byrja á hlutunum sem hækka kassann af botninum á kassanum.
4. að gera lyftarana(standoff) var frekkar auðvelt. ég dregg fram sívaling og læt hann vera 6mm á lengd og breidd og hef hann síðan 4mm á hæð. Eftir það dreg ég annan sívaling og hækka hann um 4mm þanig hann er ofan á í miðjunni. (það gæti orðið smá erfitt að láta hann í miðjuna en ég reyndi bara að komast eins nálægt og ég gat.) sá sívalingur er 2,3mm á lengd og breidd en hann er bara 1.5 mm í hæð. Eftir það afrita ég lyftarana þanig þeir verða fjórir í heild.
5. Næst gerði ég holur í veggina fyrir usb og rafmagns tenginn. Fyrst byrja ég á því að ná kassa sem munn verða gatið fyrir rafmagnið, breyti honum yfir í hole týpuna og lætt hann verða 11 á breidd, 13 á hæð og nógu langan til að fara alveg í geggnum vegginn(ég létt hann verða 9 mm en í kringum 6 ætti að vera gott.) Ég hækka hann síðan þanig hann er 8mm frá jörðinni og byrja á hinnum kassanum. Ég læt hann líka vera 8mm frá jörðu en þar sem usb tengið er aðeins stærra þurfti ég aðeins að stækka kassann, hann varð 13 x 13mm á lengd og hæð en breiddin var sú sama.
6. Núna þarf ég að færa lyftarana og kassana þanig að allt er rétt. Ég byrja á því að tengja kassana við arduino sýnistykkið þanig að öll götinn eru inn í götunum á arduino stykkinu. Eftir það færi ég stykkið inn í kassan og gíska sirka hvar götin á veggjunum ættu að vera. þegar að arduino inn er kominn á góðan stað í kassanum, sem sagt snertir enga veggi og hefur nóg pláss á öllum hliðum, færi ég veggjagötin þar sem tengin eru. síðan aftengi ég sýnistykkið og færi það að lokinu
7. Það þarf síðan að gera göt á lokið svo að allir pinnarnir eru aðgengilegir, leiðinn sem ég tók var að láta sýnistykkið vera innan í lokinu, þá sérðu akkúrat hvar pinnarnir eru og með því geturðu auðveldlega fært "hole" forminn á réttan stað. Ég byrja á því að gera holu fyrir takkan. Ég dreg út sívaling og læt hann verða 5 x 5mm á lengd og breidd, hæðin skiptir ekki mestu máli en hún þarf að vera stærri en lokið. Síðan færi ég hann þannig að hann er bara í miðjunni á takkanum og hækka hann upp þar sem hann er ekki fyrir. Næsta gatið sem ég geri er fyrir pinnanna sem eru fyrir neðan takkan. Í það notaði ég 2 kassa, fyrsta kassan læt ég vera 15 x 15 mm á lengd og breidd (ég segji þetta aftur en hæðin skiptir ekki máli, bara að hún sé stærri en lokið) og færi hann þar sem bæði venjulegir pinnar eru og röndinn sem drífur frekkar langt og læt hann hafa smá pláss á öllum hliðum, þá er allt mikilvægt í miðjuni. **En þessi kassi nær ekki alla leið**, þá kemur hinn kassinn. Hann er 6mm á breidd en 40 á lengd, síðan færi ég hann líka og er viss um að allt mikilvægt sé í miðjunni. Þetta geri ég við hina tvo kassanna líka, mælingarnar á þeim kössum eru 43 x 5 fyrir lánga stykkið sem er á móti hinu langa stykkinu en 7 x 9 mm á litlu pinnunum á milli báða löngu kassanna.(Þetta er smá rugglingslegt en þetta sést betur á myndinni sem er hérna fyrir neðan.)
![](https://imgur.com/7uSfLTK.png)
8. Eftir að öll götinn á lokkinu eru búinn þá ertu í raunninni búinn. Ég gerði síðastu skoðun á kassanum og lokinu og var bara að gá hvort að ég gleymdi að gera eitthvað, sem ég auðvitað gerði ( það sést í vandamálalistanum) en eftir þessa skoðun var kassinn tilbúinn í prentun.

### Við fórum í framtíðarstofuna 11. september
Hér fengum við aukaupplýsingar og ráð um hvað við þurfum að hafa í huga áður en við prentum kassann. Ég persónulega breyti ekki miklu, eina sem ég breyti var að ég lét tvo stafi úr nafninu mínu á kassann þanig það er hægt auðkenna hann út úr mörgum kössum.
* [Ýttu hér til að niðurhlaða verkefninu](https://github.com/LukasMG/VESM1VS-Verk-1/blob/master/Arduino%20box%20.stl)
* [Ýttu hér til að fara yfir á Tinkercad, þar er hægt að skoða og breytta skjalinu](https://www.tinkercad.com/things/l8OJ1RSAk7g-arduino-box-)
* ### Hérna fyrir neðan eru myndir af mælingum í forritinu, semsagt með "ruler" á hönunninni.
![](https://imgur.com/Jk89yTJ.png)
![](https://imgur.com/AsuWzX6.png)
* ### Hérna eru nokkrar myndir af prentaða stykkinu með og án arduino í honum.
![](https://imgur.com/agRnyhn.png)
![](https://imgur.com/c10pYC6.png)
![](https://imgur.com/XBM5UA6.png)
![](https://imgur.com/0AiAN0o.png)
