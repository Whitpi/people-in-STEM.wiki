Pagrindinė žaidimo mechanika - kliūčių-kirminų pozicijos keitimas naudojant knygų objektus. Kirminų kitimas įgyvendintas naudojant Unity esančius animacijos įrankius. Jas galima rasti people-in-STEM/Assets/Animations aplanke.

Kirminų animacijos buvo kuriamos naudojant karkaso principą. Kaulais (angl. bone) buvo sukuriamas pats karkasas, kurį judinant buvo galima judinti ir kirmino sprite'o geometriją. Tada kiekvienam kaului buvo suteikiamas svoris (angl. weight) - t.y. kurią kirmino geometriją, kiek stipriai kiekvienas kaulas paveiks, kai jis bus judinamas.<br>
Kaulai su svoriais atrodė taip:<br><br>
![image](https://github.com/Whitpi/people-in-STEM/assets/126417431/8149d681-0d60-4ed5-8732-8b1e0736f0c8)
<br><br>
Turint karkasą buvo galima animuoti. Su animacijos įrankiu buvo suanimuotos 3 kirminų animacijos kadrų principu. Tada kiekviena animacija buvo priskirta skirtingų spalvų knygoms.

Visos animacijos padarytos taip, kad jas būtų galima pritaikyti visiems kirminams. Norint, kad animacija teisingai veiktų, nepriklausant nuo kirmino pozicijos ar pasisukimo scenoje, suanimuotą kirmino elementą ("žalias kirminas") reikėtų padėti po tuščiu elementu ("kirminas") ir erdvėje transformuoti ne suanimuotą kirminą, bet tą tuščią elementą. Taip išsprendžiama lokalių ir globalių koordinačių problema taikant animacijas.
<br><br>
![image](https://github.com/Whitpi/people-in-STEM/assets/126417431/2833d264-f30f-462f-94cf-5e29881e3e48)

Visos kirminų animacijos taikomos tiesios formos kirminams. Kirminams duodant atitinkamą knygą aktyvuojama atitinkama animacija.

# worm_move_up.anim
Ši kirminų animacija pajudina kirminą į priekį tiek, kad veikėjas galėtų praeiti. Ši animacija aktyvuojama geltona knyga.

# worm_tail_left.anim
Ši kirminų animacija pajudina kirmino uodegą į kairę pusę. Ši animacija aktyvuojama mėlyna knyga.

# worm_tail_right.anim
Ši kirminų animacija pajudina kirmino uodegą į dešinę pusę. Ši animacija aktyvuojama žalia knyga.