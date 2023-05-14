Žaidimo kūrimo metu parašyti script'ai valdantys žaidimo veikimą.

# Knygų script'ai

Patalpinti: people-in-STEM/Assets/Scripts/BookPickup/

## Book.cs

Scriptas naudojamas saugoti knygos informacija. Saugoma knygos tipas, pavadinimas, sprite zaidime, sprite UI.
Pagal jį yra sukurti knygų tipai, kurie keičiami ant vieno prefabo(scenoje neesančio gameObject) knygos.

## BookSpawn.cs

Scriptas naudojamas saugoti, išmesti ir gauti žaidejo paimtą knygą, bei jos informaciją.

## Item.cs

Scriptas reikalingas atnaujinti saugomos knygos prefabo(scenoje neesančio gameObject) informaciją į tokią kokia yra saugojama Book.cs scripte sukurtame scriptableObjekte.

## BookSound.cs

Script'u paleidžiamas garsas, kuomet žaidimo eigoje peliuko objektas susiduria su paimama knyga.

# Meniu script'ai

Patalpinti: people-in-STEM/Assets/Scripts/Menus/

## Finish.cs

Script'as nurodo, kad paspaudus bet kurį mygtuką iš pasveikinančio finišo lango grįžtama į pagrindinį meniu.

## MenuButtonFunctions.cs

Scriptas saugo įvairias funkcijas skirtas meniu mygtukams: žaidimo pradžią (StartGame()), žaidimo išjungimą (Exit()), about ekrano įjungimą (AboutScreen()), grįžimą į pagrindinį meniu (BackToMainMenu()), žaidimo pratęsima (Continue()). Taip pat, scriptu valdomi garsai grojantys pasirenkant kurį nors mygtuką.

## PauseMenu.sc

Scriptas valdo įvairias pauzės meniu mygtukų funkcijas: pratęsti žaidimą (Resume()), grįžti į pagrindinį meniu (BackToMainMenu()), perkrauti lygį (Reset()). Taip pat numato pauzės meniu įjungimo mygtuką ("Escape" klavišas), ir jo efektą žaidimui veikiant (įjungiamas pauzės meniu) ir jau esant pauzės būsenoje (grįžtama į žaidimą). Funkcijose keičiant Unity Time.timeScale kintamajį sustabdomas arba pratęsiamas žaidimo veikimas. 

# Judėjimo script'ai

Patalpinti: people-in-STEM/Assets/Scripts/Movements/

## NextLevel.cs
Šis script'as skirtas veikėjo perėjimui į kitą lygį, jam pasiekus einamojo lygio finišo laiptus. Šiam script'ui reikia įvesti elementą, su kuriuo susidūrus veikėjus būtų pereinama į kitą lygį bei kito lygio pavadinimas.

## WallAppear.cs
Šis script'as skirtas tam, kad įėjus į lygį, atsirastų nematoma siena, kuri neleistų išeiti už lygio ribų.

## playerWormMove.cs

Pagrindinis žaidėjo veikėjo peliuko script'as. Valdo įvairias jo interakcijas su žaidimo aplinka. Pagrindinės funkcijos:
* Resume() skirta bet kuriuo žaidimo metu atidaromo infolango "Continue" mygtuko valdymui.
* GameStart() Numato, kad pradėjus naują lygį peliukas be žaidėjo įvesties iš kairio ekrano šono pro lygio duris įeis į lygi. Numatyta, kad pačiame pirmame lygyje taip pat automatiškai atsidarys informacijos langas su nuorodomis apie peliuko valdyma. 
* GetHeldBookIcon() grąžina peliuko laikomos knygos ikonos spraitą rodymui žaidmo UI.
* GetHeldBook() grąžina peliuko laikomos knygos informaciją reikalingą numatyti kirmino judėjimo animaciją.
* DropBook() valdo knygos išmetimo mechaniką, kuomet peliuko laikoma knygą nulinama ir žaidimo erdvėje sukuriamas naujas tokios knygos egzempliorius.
* TakeBook() valdo knygos paėmimo mechaniką, sunaikinant knygą žaidimo erdvėje ir užregistruojant knygos paėmimą peliuko objekte.
* TikrintSprite(Vector2 direction) tikrina peliuko ėjimo kryptį ir pagal tai parenka vaizduojamą sprait'ą taip atvaizduojant peliuko pasisukimą judėjimo kryptimi.

# Ne žaidėjo valdomų veikėjų (NPC) script'ai

Patalpinti: people-in-STEM/Assets/Scripts/NPC/

## NPC.cs
Šis script'as skirtas sąveikai su NPC (nevaldomu veikėju), kuris mūsų atveju yra vaiduokliukas. Šis script'as tikrina ar žaidėjas yra arti NPC, jei taip atidaroma dialogo dėžė. Dialoge tekstas rašomas po vieną raidę naudojant metodą IEnumerator Typing().
# Kirminų script'ai

Patalpinti: people-in-STEM/Assets/Scripts/worms/

## WormBehaviour.cs

Script'as aprašantis kirminų objektų elgesį. Lygio pradžioje nustato animacijas valdantį Animator komponentą. Žaidėjo objektui susidūrus su kirmino objektu tikrina, ar žaidėjo peliukas su savimi turi knygą, nustatydamas knygos objektą į _heldBook_ kintamajį:

```      
if (collision.gameObject.TryGetComponent(out playerWormMove foundPWM))
        {
            heldBook = foundPWM.GetHeldBook();
            playerBookIcon = foundPWM.GetHeldBookIcon();
            bookSpawnScript = foundPWM.GetComponent<BookSpawn>();

            if (heldBook != null)
                move = true;
            else
                move = false;
        }
```

Vėliau naudojant switch-case operatorių tikrinama kokios spalvos yra veikėjo laikoma knyga ir atitinkamai parenkama kirmino kitimo animacija, pvz.:

```
switch (heldBook.BookType)
            {
                case Book.BookTypes.Blue:
                    wormAnimator.SetTrigger("worm_tail_left");
                    break;
            }
```