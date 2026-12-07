## Gitar Hero tehtävä

# a) Kohta
Loin uuden repositoryn githubiin ja nimesin sen nimellä "Sunshine-git-harjoitus".
Kuvaukseen kirjoitin sunshine tehtävä.
Repositorion luomisen yhteydessä laitoin rastin kohtaan "Add a README file" ja lisenssi kohtaan valitsin vaihtoehdoksi kohdan "GNU General Public License v3.0". Ja repositoryn laitoin julkiseksi-

# b) kohta 
Tässä kohdassa kopioin repositoryn osoitteen githubiin. Painoin vihreää "code"-nappia ja sieltä valitsin HTTPS ja kopioin siellä olevan osoitteen. 
Seuraavaksi siirryin debianin terminaaliin ja sinne kloonasin repositroyn komennolla "git clone" ja siihen perään kopioimani osoite. 

<img width="966" height="394" alt="image" src="https://github.com/user-attachments/assets/4f098b1e-88ca-4af5-83cd-0f2a83b2e075" />

Sitten avasin terminaalissa "nano README.md" ja sinne kirjoitin uudelle riville "testaus". 
Tässä välissä kävin lisäämässä oman SSH-avaimeni githubin asetuksiin.
Kun se oli lisätty ajoin komennon "ssh -T git@github.com" terminalissa ja tarkistin tällä tavoin, että SSH-yhteys toimi. 

<img width="1062" height="171" alt="image" src="https://github.com/user-attachments/assets/117b1455-531f-4a89-a649-1486d47ed17a" />

Tässä vaiheessa ongelmaksi ilmeni, että koska repository oltiin kloonattu HTTPS-osoitteella, niin git push komento yrittää käyttää salasanaa, joten repository piti vaihtaa käyttämään SSH-yhteyttä.
Tämän tein komennolla "git remote set-url origin git@github.com:AleksiSiltakoski/Sunshine-git-harjoitus.git". 
Git remote -v komennolla tarkistin sen. 

Tämän jälkeen ajoin vielä komennon "git push" 

<img width="942" height="237" alt="image" src="https://github.com/user-attachments/assets/cdb5b80d-6112-4739-80fc-c51d1098d846" />

# c) kohta
Avasin aluksi terminalissa "nano README.md". Sinne kirjoitin alimmalle riville "tämä on huono muutos". 
Tämän jälkeen tarkistin, että muutos tapahtui komennolla "git status". 

<img width="927" height="256" alt="image" src="https://github.com/user-attachments/assets/5deb4e54-11df-45f0-a7f8-3e53c67dbd94" />

Kun muutos on tehty, mutta committia ei ole, suoritin komennon "git reset --hard". Tämän jälkeen tarkistin tilanteen jälleen komennolla "git status".

<img width="742" height="210" alt="image" src="https://github.com/user-attachments/assets/0de65a2d-e761-4f2b-987d-734660f1c3cc" />








