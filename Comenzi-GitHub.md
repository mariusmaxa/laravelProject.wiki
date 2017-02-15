`https://github.com/mariusmaxa/laravelProject/`

Acesta este repositori-ul meu (cel principal pe care se va lucra)

Odata dat accept la invitatia pe care am trimis-o pe mail la noul proiect, putem incepe.


**1. Trebuie dat FORK (butonul din drepta sus) la repositoriul principal**

Aceasta comanda face "o copie identica a repositoriului meu" in contul tau de github. 

Ar trebui sa fie un link de genu: `https://github.com/ispasandrei/laravelProject/`

**2. Descarcam continutul repositoriului de pe Github (repositoriul creat prin FORK adica cel din contul tau)**

Mergem in htdocs, deschidem consola aici (click drepta -> Git Bash Here)

In consola tastam:

`git clone https://github.com/ispasandrei/laravelProject.git`

A fost creat in htdocs un folder laravelProject - folderul proiectului in care vei lucra.

Avand consola deschisa in htdocs trebuie sa intram in folderul proiectului in consola.

`cd laravelProject`

Acum putem face ce modificari dorim. De exemplu: In `resources\views ` adauga un fisier nou `andrei.blade.php`

`git log` ne arata doar fisierele care au fost create sterse sau au avut continutul modifcat, fisiere care sunt diferite fata de ce avem pe github.

`git add .` 

`git commit -m "Aduagare fisier nou in view"` ... Descrierea sa fie cat mai sugestiva.

`git push origin master`  Adaugam ce am lucrat pe repositoriul nostru (nu pe cel principal)

**3. Modifcarile au fost urcate in repositoriul tau, acum urmeaza sa le trimiti mie.**

Trebuie sa apasam `New pull request` 


