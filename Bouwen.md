# Bouwen
Het bouwen van de filter en sorteer functionaliteit bleek een stuk extensiever dan gedacht. Ik begon met het werken aan de filter functionaliteit omdat het nu mogelijk was na het veranderen van de manier waarop de elementen content kregen. Dit was eerst vooral handmatig gedaan maar dit had ik eind vorige sprint verandert naar het gebruiken van een JSON bestand waarin data stond die vervolgens in de HTML geladen werdt en de elementen van content voorziet via JS. De bestaande filter functionaliteit bestaat namelijk uit een filter voor arrays, in mijn hoofd betekende dit dat mijn ingeladen content uit een array moest komen om visueel gefilterd te kunnen worden. Uiteraard heeft een filter ook een manier nodig om filters te selecteren dus heb ik in HTML met gebruik van `<input type="checkbox">` en `<label for="">` een checkbox menu opgezet waarin je verschillende filters kan kiezen.

![image](https://user-images.githubusercontent.com/45001009/209238931-030cd0f0-fe9c-4887-b2f5-afe1cb3f799c.png)

Ik ben vervolgens begonnen met het bouwen van de functionaliteit in JS maar liep al snel tegen problemen aan. Om mee te beginnen zijn er niet veel soortgelijke implementatie met pure JS online te vinden en het was de eerste keer dat ik met filter of sort werkte. De eerste implementatie bestond uit het invoeren van alle aangevinkte checkboxes in een nodeList doormiddel van queryselectorAll vervolgens loopte ik over alle checkboxes heen om alle vinkjes te kunnen meten. Dit werkte zoals verwacht maar op deze manier werden veranderingen niet gemeten nadat de pagina was geladen.

![image](https://user-images.githubusercontent.com/45001009/209240258-971d4b29-819f-4a0a-98c1-46e093e925a1.png)

Om dit op te lossen voegde ik een eventlistener toe aan de verschillende checkboxes die specifiek luisterde naar veranderingen in de checkbox. Vervolgens probeerde ik de toegewezen value van de checkboxes te lezen nadat deze gechecked waren en dit verliep zoals verwacht. Hier maakte ik veel gebruik van `console.log();` om verschillende functies te testen en de waardes van variabele terug te krijgen. Ik probeerde vervolgens een specifiek filter te lezen door gebruik te maken van een if statement, namelijk `if(!listInformation[i].classList.contains("utrecht")){}` en `listInformation[i].style.display = "none";`. Dit verliep niet zoals verwacht en nadat ik hier tegen aanliep begon ik terug te kijken op mijn gemaakte werk.

![image](https://user-images.githubusercontent.com/45001009/209244649-c3a630cb-d0a6-49fe-9476-04763f28f47a.png)

Ik realiseerde me al snel dat ik geen gebruik aan het maken was van de bestaande `Array.prototype.filter()` en ik eigenlijk mijn eigen filter functionaliteit probeerde te maken. Ik leesde me wat meer in over het gebruik van .filter en begreep dat deze eigenlijk een kopie maakt van een bestaande array zonder de gefilterde informatie. Dit betekende dus dat ik het array waarmee de huidige content ingeladen werd moest vervangen nadat deze gefilterd was. Dit zorgde ervoor dat ik terug ging naar mijn eerder gemaakte `populate()` functie om hier een parameter aan toe te voegen. Vervolgens kon ik deze functie dus aanroepen na een verandering in de checkboxes en als parameter het nieuwe array meegeven als vervanging voor de huidige.

![image](https://user-images.githubusercontent.com/45001009/209246781-fe6871ae-fa9c-4503-a039-4fece22ff8f3.png)

![image](https://user-images.githubusercontent.com/45001009/209246758-5ef554de-6766-4667-a92d-ebf6ef7c7175.png)

Hiermee was de core functionaliteit van de functie werkend en bestond de rest van het werk uit het uitbreiden en implementeren van de verschillende filters. Ik liep tegen het feit aan dat de  content niet correct werd weergeven na het veranderen van de array dus heb ik een depopulate() functie geschreven die alle content in de element verwijdert. Deze wordt hand in hand gebruikt met de populate functie om het filter te laten werken. Ik heb de filters vervolgens verdeelt in 4 categorieëen en met behulp van de value van de checkboxes en data uit het JSON bestand heb ik de filter functie volledig laten werken voor individuele filters.

![image](https://user-images.githubusercontent.com/45001009/209248208-39c4141d-b0e2-40de-9a64-ef8925ce8aa2.png)

![image](https://user-images.githubusercontent.com/45001009/209248222-1a5815d2-a75c-446f-95c5-4dcf6b83c432.png)

De sorteer functie was een stuk makkelijker te maken nadat ik het filter systeem af had. De sort() functie werkt door 2 variabele te vergelijken en deze te sorteren gebaseerd op een meegegeven logica. In dit geval maak ik 2 variabele, a en b aan die de elementen in het array vertegenwoordigen. Vervolgens check ik welke er groter is en wordt de positie in het array hierop aangepast. Hier wordt nogmaals gebruik gemaakt van de populate() en depopulate() functies om deze visueel te veranderen. De functies zijn toegewezen aan 4 verschillende knoppen die elk een ander deel van het array sorteren.

![image](https://user-images.githubusercontent.com/45001009/209253639-e156b53b-aa49-49f1-ab9f-d75121fba7d3.png)

![image](https://user-images.githubusercontent.com/45001009/209253654-0726c12c-7cba-4168-a997-2b665af26ee4.png)
