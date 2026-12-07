## Gitar Hero tehtävä

# x) tiivistykset
Chacon & Straub: What is Git? 
- Git on hajautettu versionhallintajärjestelmä, jossa jokaisella kehittäjällä on oma kopio projektin historiasta
- Moni Git toiminnoista voidaan tehdä paikallisesti ilman verkkoyhteyttä
- Git on suunniteltu nopeaksi ja luotettavaksi
- Git tallentaa snapshots eikä pelkkiä tiedostojen välisiä eroja.

- "git add --all" = Lisää kaikki uudet muokatut ja poistetut tiedostot seuraavaa committia varten
- "git commit" = Tallentaa staging-alueella olevat muutokset paikkalliseen Git-historiaan uutena versiona.
- "git pull" = Hakee etäpalvelimen uusimmat muutokset ja yhdistää ne paikalliseen repositorioon.
- "git push" = Lähettää paikalliset commitit etäpalvelimelle , esim. githubiin.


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

# d) kohta
Ajoin terminaalissa komennon "git log --oneline". Tämä komento näyttää tehdyt commitit lyhyessä muodossa. Lisäksi ajoin myös komennon "git show", ja tämä puolestaan näytti viimeisemmän commitin muutokset. 

<img width="1063" height="384" alt="image" src="https://github.com/user-attachments/assets/1a1ac4ad-6fc1-4dee-abc1-66d640a40e69" />

Lisäksi tarkistin vielä, että nimi ja sähköposti ovat oikein merkattu. 

<img width="392" height="69" alt="image" src="https://github.com/user-attachments/assets/bfb38fe3-27a3-466f-9ff7-b8514208e9d4" />

# e) kohta
Aloitin tämän tehtävän siirtymällä ansible kansioon komennolla "cd ~/ansible". 
Ansible kansiossa ajoin komennon "git init", mikä alustaa git:in ja tarkistin sen tilan komennolla "git status". 

<img width="1027" height="538" alt="image" src="https://github.com/user-attachments/assets/0a3e7eec-0293-45c0-af49-af17d8204135" />

Nyt ansible-kansio on laitettu versionhallintaan ja Git tunnisti kaikki Ansible-tiedostot. 

Seuraavaksi tehtiin muutos host.ini tiedostoon, avasin terminalissa "nano hosts.ini" ja sinne kirjoitin alimmalle riville  "# Git exercise change". ja taas tarkistin tilan kommennolla "git status".

<img width="873" height="333" alt="image" src="https://github.com/user-attachments/assets/c26a458d-1cb4-4426-a42a-585bbe705577" />

Tämän jälkeen ajoin ansible playbookin komennolla "ansible-playbook -i hosts.ini site.yml --connection=local --ask-become-pass". 


<img width="1569" height="355" alt="image" src="https://github.com/user-attachments/assets/1250aa33-f1da-4833-96f4-79c7ce57268e" />

Tässä virhe on nginxin käynnistys, mutta se ei voi edes toimia, koska se on kytketty pois käytöstä aiemmin ja se ei ole edes tämän tehtävän teon kanssa oleellista. 

Lopuksi vielä tallennettiin projekti versionhallintaa commitilla komennolla "git add .
git commit -m "Add Ansible project to Git". 

# Lähteet

Chacon & Straub 2014 https://git-scm.com/book/en/v2 luettu 7.12.2026
Chacon & Straub 2014 https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F luettu 7.12.2026









