Pagrindinė žaidimo mechanika - kliūčių-kirminų pozicijos keitimas naudojant knygų objektus. Kirminų kitimas įgyvendintas naudojant Unity esančius animacijos įrankius. Jas galima rasti people-in-STEM/Assets/Animations aplanke.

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