#### Creem una carpeta amb el nom Diari Marta

Tot ho faré mitjançant la terminal.
Obrim la terminal:
1. Triem la ubicació desitjada.
2. *Teclejem la següent comanda:*
`mkdir diariMarta`

![](https://i.imgur.com/bgkXokz.png)

#### Iniciem el repositori buit

Un cop tenim la carpeta creada...

1. Entrem dintre de la carpeta diariMarta:
2. *Teclejem la següent comanda:*
`cd diariMarta`
3. Inicialitzem el repositori git:
`git init` 

*RECORDA: has de tenir el git instal·lat al teu S.O!* Del contrari donarà error al intentar inicialitzar el repositori local.

![](https://i.imgur.com/5jvnka7.png)

#### Creem el fitxer index.html

Ho farem amb la comanda `sudo gedit index.html` 

![](https://i.imgur.com/lo6a1PN.png)

#### Inserim la estructura bàsica de HTML

![](https://i.imgur.com/yx1yw4D.png)

#### Crear un commit indicant que es crea l'esquelet bàsic del index.html

Un cop hem editat el fitxer en el repositori git hem de fer una serie de comprovacions:

1. Fer un `git status`, per saber el que cal fer (en aquest cas, ens dirà que hi ha un fitxer no seguit).
2. Fer un `git add index.html`, per que el git segeuixi el fitxer nou.
3. Fer un altre cop `git status`, ens dirà que hi ha un fitxer nou.
4. Fem un commit `git commit -m "Afegeixo l'esquelet bàsic del index.html"`

![](https://i.imgur.com/fLxYjQi.png)

#### Afegir el contingut al head, entre <head> i </head>.

> He utilitzat el gedit per error, d'aquí en endevant faig servir el programa Atom.
> 
![](https://i.imgur.com/HhiY3kx.png)

#### Crear un commit indicant que s'afegeix la capçalera del index.html

![](https://i.imgur.com/IiiJwRF.png)

#### Afegir el contingut al body, entre <body> i </body>

![](https://i.imgur.com/sDDaHsN.png)

#### Crear un commit indicant que s'afegeix l'estructura bàsica del body.

![](https://i.imgur.com/5HKa8hx.png)

#### Crear un repositori en GitHub que s’anomeni RemoteDiariMarta

Anem a [GitHub](https://www.github.com).

Creem un nou repositori:

![](https://i.imgur.com/1TQdrmW.png)

#### Assignar al vostre repostiorio global el remot

Per a que el nostre repositori local pugui contactar amb el del nùvol (GitHub) hem de assignar el remote origin (l'adreça del nostre repositori de GitHub).

1. Ens trobem dintre de la nostra carpeta git.
2. Escrivim: `git remote`.
3. Tot seguit: `git remote add origin https://github.com/mmontoy4/RemoteDiariMarta.git`

Si tot va bé, li haurem assignat a el nostre repositori local el repositori remot on fer el pull i push.

![](https://i.imgur.com/w4MepLF.png)

Faig el git push (pujo les dades locals al nùvol):

![](https://i.imgur.com/yFeHyWH.png)

Torno a posar una captura del git push amb la comanda del PDF, per error he posat un altra que fa un git push de la branca master.

![](https://i.imgur.com/0jFtoFl.png)

Vaig al meu Github:

![](https://i.imgur.com/tTZA4mH.png)

![](https://i.imgur.com/c2TOdOY.png)

Vaig el GitHub i està completament igual.

#### Afegir el contingut de section.

![](https://i.imgur.com/dNR5gBf.png)

#### Crear un commit indicant que s'afegeix tota l'estructura de la zona de posts.

![](https://i.imgur.com/B6kQjhh.png)

#### Crear un arxiu style.css.
>Afegim les següents instruccions:

![](https://i.imgur.com/XvrAWYl.png)

#### Crear un commit indicant que s'afegeixen les CSS d'html i de body.

![](https://i.imgur.com/kBax0WB.png)

#### Afegim les següents instruccions:

![](https://i.imgur.com/TmWC1x1.png)

#### Crear un commit indicant que s'afegeixen les CSS de diversos elements HTML5: header, section, article, aside i footer.

![](https://i.imgur.com/3whoULy.png)

#### Afegir en el directori arrel de projecte el logotip que apareixerà en la barra lateral esquerra: logo.png

![](https://i.imgur.com/pgWYPdc.png)

#### Crear un commit indicant que s'afegeix el logotip del Vostre Diari.

![](https://i.imgur.com/Zem6aLr.png)

#### Afegir la següent informació:

![](https://i.imgur.com/dyENqCm.png)

#### Afegir commit indicant que a'afegit el CSS del section

![](https://i.imgur.com/yHZKzJa.png)

#### Afegir la següent informació:
![](https://i.imgur.com/p2JPlf8.png)

#### Afegir commit indicant que a'afegit el CSS del footer

![](https://i.imgur.com/7vrlngT.png)

#### Afegir la següent informació:

![](https://i.imgur.com/OBwF7O2.png)

#### Afegir commit indicant que a'afegit el CSS del H1 i els links

![](https://i.imgur.com/wtnr1vp.png)

#### Actualitzar la pàgina remota de forma regular fent amb l'ordre push. git push [nom-remot][nomeni-branca]:

![](https://i.imgur.com/yv7BHx1.png)

#### Crear git tag v1.0

Els tags serveixen per definir, per posar un exemple, la nova versió d'un programa en desenvolupament. En aquest cas estem indicant que la web li estem assignant la versió 1.0.

![](https://i.imgur.com/a6MIS7N.png)

#### Crear la branca "develop"

Per crear una branca fem la comanda `git branch develop`

![](https://i.imgur.com/XLIkjSU.png)

#### Crear un directori de images i moure allí el logotip logo.png.

![](https://i.imgur.com/OwqhBcf.png)

#### Crear un commit indicant que es mou el logotip a la carpeta images.

![](https://i.imgur.com/OLSrqkx.png)

#### Crear un directori de CSS, moure allí les CSS style.css i crear un commit indicant que es mou la CSS a la carpeta CSS..

![](https://i.imgur.com/nmSpa24.png)

#### Canviar les referències a la CSS en el index.htm i al logotip logo.png en la CSS.

![](https://i.imgur.com/5sHLLis.png)

![](https://i.imgur.com/kyT3btp.png)

#### Crear un commit indicant que es canvien les referències a les CSS i a les imatges al reorga-nitzar-les en directoris.

![](https://i.imgur.com/ThJxlnP.png)

#### Fer ordre push

![](https://i.imgur.com/iCoOPjZ.png)

#### Anar al vostre repositori en Github.com i comprovar que ho teniu idèntic al vostre repositori local.

![](https://i.imgur.com/eAlFRjk.png)