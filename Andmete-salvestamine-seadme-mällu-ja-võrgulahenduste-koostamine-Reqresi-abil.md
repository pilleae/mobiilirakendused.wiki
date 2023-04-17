Et andmed säiliksid ka rakenduse sulgemisel ja taasavamisel, kasutasin @AppStorage property wrapperit andmete UserDefaultsi salvestamiseks. Uue tuju lisamisel kodeeritakse massiiv JSONEncoderit kasutades JSON-iks ja salvestatakse UserDefaultsi set(_:forKey:) meetodi abil. Andmete salvestamiseks kasutatav võti on "moodHistory".

See ülesanne oli igas mõttes keeruline kuna andmete salvestamine põhjustab rakenduse crashimist igas võimalikus kohas ja suvalisel ajal. Proovisin ka andmete salvestamist faili, aga tekkisid igasugused tõrked turvasätetes ja andmete mahuga seotult. Hetkel ka on piiratud arv, mida saab salvestada enne kui rakendust jälle crashib. Kuna Swifti kohta liiga palju adekvaatset infot leida pole, siis sellele hetkel lahendust ei saanud. 


Võrgulahenduste koostamisel kasutasin kahte Reqresi resti otsa. GET ja POST. Get päringuga pärisin kasutajate andmed ja kuvasin need eraldi tabis. POST päringuga fakesin sisselogimist. Kui andmed on õiged, saab isLoggedIn väärtuseks true ja kasutaja näeb rakenduse sisu. 
