CRIPTOGRAFIE

Functia generator_ XORSHIFT32 primeste ca parametrii un intreg fara semn x, care reprezinta
primul numar din cheia secreta (cheie_secreta.txt), Width-ul si Height-ul imaginii. Aceasta functie
creeaza 2*W*H-1 numere aleatoare care vor fi folosite mai tarziu in algoritmul lui Durstenfeld.
Functia dimensiuni_imagine primeste ca parametrii calea imaginii, si doua numere W si H carora
le vor fi atribuite Width-ul si Height-ul imaginii respective. Width-ul este al 18 lea octet din header iar
Heighth-ul este al 22 lea octet din header.

Functia Header_im primeste ca parametru calea imaginii si returneaza un vector de tip unsigned
char de 54 de octeti, acesta fiind header-ul imaginii.

Functia incarcare_im primeste ca parametru calea imaginii. Se deschide imaginea, se apeleaza
functia dimensiuni_imagine pentru a cunoaste dimensiunile imaginii, se aloca dinamic un vector de tip
unsigned char de dimensiune 3*W*H-1, se sare peste cei 54 de octeti din header, se calculeaza
padding-ul, se incepe parcurgerea si atribuirea valorilor in vector tinandu-se cont de numarul octetilor
de padding. La sfarsitul functiei se returneaza vectorul cu continutul imaginii fara octetii de padding.

Functia salvare_mem_ext primeste ca parametrii calea imaginii si numerele W (Width) si H
(Height) .Se apeleaza functia incarcare_im, care returneaza un vector cu continutul imaginii, se apeleaza
functia Header_im care returneaza header-ul imaginii, se deschide o imagine pe nume copie.bmp si
imaginea initiala, se scriu cei 54 de octeti din header, iar apoi se trece la continutul imaginii tinandu se
cont de octetii de padding. La sfarsit se inchid fisierele si se elibereaza memoria vectorilor alocati
dinamici.

Functia creare_fisier primeste ca parametrii calea imaginii initiale, calea imaginii criptate,
numerele W si H (Width si Height) si vectorul de tip unsigned char. Aceasta functie este la fel ca cea de
salvare in memoria externa doar ca lucreaza cu vectorului pixeli, astfel creandu-se imaginea criptata sau
cea decriptata. Vectorului header preia vectorul returnat de functia Header_im. Se scriu cei 54 de octeti
ai header-ului, se scrie continutul din vectorul pixeli, tinandu-se cont de padding, dupa care la final se
elibereaza memoria header-ului si se inchid fisierele.

Functia alg_criptare primeste ca parametrii calea imaginii initiale, calea fisierului unde se afla
cheia secreta, calea imaginii criptate, numerele W si H (Width si Height).In aceasta functie se foloseste
uniunea octeti care ajuta la despartirea unui unsigned int in octeti, pentru a putea indeplini regula de
xorare din enunt. La inceputul functiei se citesc cele 2 numere din cheia secreta (x si SV.x).Vectorul
aleator preia numerele aleatoare din functia generator_XORSHIFT32, vectorul permutare_initiala preia
permutarea din functia alg_Durstenfeld, vectorul pixeli_perm contine continutul imaginii initiale la fel ca
si vectorul pixeli_criptati. Primul while este folosit pentru a permuta pixelii, vectorul pixeli_perm retine
aceasta permutare. Cu cel de al doilea while se schimba valoarea pixelilor ca si in enuntul proiectului.
Sv.octet[j], unde j apartine {0,1,2} reprezinta octetul specific din intregul fara semn, la fel si in cazul
aux_xor.x care retine aleator[W*H]. La final se elibereaza memoria vectorilor si se returneaza vectorul
pixeli_criptati.

Functia alg_decriptare primeste ca parametrii calea imaginii initiale, calea fisierului unde se afla
cheia secreta , calea imaginii criptate, numerele W si H (Width si Height) si vectorul pixeli_criptati. Ca si
in functia de criptare uniunea octeti se va folosi pentru a putea desparti un numar unsigned in octeti si
pentru a se putea xora precum se spune in enuntul proiectului. Vectorul permutare_initiala preia
permutarea returnata de functia alg_Durstenfeld, vectorul aleator preia numerele aleatoare returnate
de generator_XORSHIFT32,vectorul permutare_inversa preia permutarea returnata de functia
alg_Durstenfeld, vectorul pixeli_decriptati1 preia continutul criptat returnat de catre functia
alg_criptare, la fel ca si pixeli_decriptati2. In primul for se calculeaza inversa permutarii care este
retinuta in vectorul permutare_inversa. In primul while se xoreaza dupa regula din enuntul proiectului,
din nou folosindu-se uniunea (SV.octeti,aux_xor.octeti), restabilindu-se valorile initiale ale pixelilor si
retinandu-se in vectorul pixeli_decriptati1. In cel de al doilea while se permuta pixelii. La final se
elibereaza memoria vectorilor si se returneaza vectorul pixeli_decriptati2 care contine informatia
decriptata.

Functia hi_2 primeste ca parametrii calea imaginii, numerele W si H (Width si Height) . Vectorul
continut preia vectorul returnat de catre functia incarcare_im, f reprezinta valoarea lui (W*H)/256, ca si
in formula din enuntul proiectului.Primul for reprezinta octetul i=0 > R, i=1> G, i=2>B. Vectorul de
frecventa se initializeaza mereu cu 0 la inceput, urmand sa retina frecventa valorii, in cel de al doilea for
se calculeaza conform formulei din enunt chi-patrat. La final se elibereaza zona de memorie alocata
vectorului continut.
In main se apeleaza functiile :

incarcare_im,dimensiuni_imagine,salvare_mex_ext,alg_criptare,creare_fisier,alg_
decriptare si hi_2, la final se elibereaza memoria vectorilor pixeli criptati si pixeli
decriptati.
TEMPLATE-MATCHING

Functia img_matrice primeste ca parametrii numele imaginii, numerele W si H (Width si Height).
Vectorul bidimensional matrice_img este de tip pixel, pixel este o structura care contine 3 octeti, adica
R,G,B ceea ce inseamna un pixel. Se aloca memorie de dimensiune W*H ,se calculeaza padding-ul si
incepe sa se citeasca continutul imaginii dupa ce se sare peste cei 54 de octeti ai header-ului.
Functia copie_imagine primeste ca parametrii numele imaginii initiale, numele imaginii noi si
numerele W si H (Width si Height). Functia face o copie a primei imagini, apelandu-se functia
img_matrice si Header_im.

Functia Template_matching primeste ca parametrii numele imaginii, numele sablonului,
numerele W,H (Width-ul si Height-ul imaginii mari),w,h,(width-ul si height-ul sablonului), ps care
reprezinta pragul, care este de 0.5, un numar NRX care tine cont de cifra corespunzatoare a sablonului, o
culoare C care este realizata cu ajutorul structurii contur care prezinta un unsigned char culoare[3],
adica 3 octeti R,G,B, un vector de tip detectii, structura detectii contine un double cor care va tine minte
corelatia, un vector coordinate[2] care tine minte coordonatele coltului din stanga sus (x,y), un numar
intreg cif care tine minte cifra sablonului (0,1,2,…,9), un numar intreg ok care va ajuta la functia de
eliminare a non maximelor. Sunt declarati 2 vectori de tip pixel unul fereastra si unul sablon care retin
imaginea mare intr-o matrice de tip pixel si sablonul sub forma unei matrice de tip pixel. Sunt declarate
mai multe variabile S_medie,corelatie,f_medie… care vor fi prezente in cele de mai jos, acestea sunt de
tip double pentru o mai buna precizie de calcul. In primele 2 for-uri se calculeaza datele din enunt ale
sablonului precum media intensitatilor pixelilor si deviatia sablonului. In cele 2 while vom parcurge
toata imaginea mare cu ajutorul matricei de tip pixel cu sablonul nostru si vom calcula media
intensitatilor pixelilor si deviatia ferestrei, iar dupa corelatia cu ajutorul celor de mai sus. Daca cumva
fereastra noastra ar iesi din imaginea mare vom initializa f_i cu 0 (cum scrie si in enuntul proiectului).
Dupa calculul corelatiei vom testa daca aceasta este mai mare decat pragul ps (0.5), daca conditia este
indeplinita vom retine in vectorul de tip detectii corelatia, coordonatele ferestrei, cifra sablonului si vom
initializa component ok cu 0. La final vom elibera memoria ferestrei si a sablonului.
Functia contur_coloare primeste ca parametrii numele imaginii, numele imaginii modificate,
numerele x si y (care reprezinta coordonatele coltului din stanga sus), w si h (width-ul si height-ul
sablonului), W si H (Width-ul si Height-ul imaginii mari), un numar NRX care ne spune care este cifra, si o
culoare C de tip contur. In cele 10 if-uri vom seta culoarea corespunzatoare depinzand de NRX, care este
cifra sablonului. Vectorul bidimensional de tip pixel imagine_modificata va prelua vectorul
bidimensional returnat de catre functia img_matrice. In for-ul urmator se va incadra cifra intr-un chenar
de culoarea specifica. Dupa colorare se va apela functia Header_im si se va creea poza cu chenarul
construit, tinandu-se cont de padding. La final se va elibera memoria vectorilor.
Functia sortare primestii ca parametrii vectorul de tip detectii D si numarul nr care reprezinta nr de
detectii. Functia sorteaza descrescator detectiile in functie de corelatii cu ajutorul functiei
cmpDescrescator.

Functia colorarev2 primeste ca parametrii numele imaginii, numele imaginii modificate, vectorul
de tip detectii D, numarul nr care reprezinta numarul detectiilor, numerele w,h,W,H care reprezinta
width-ul si height-ul imaginii mari si respective sabloanelor, culoarea de tip contur C. In functie se
apeleaza functia de eliminare a non maximelor. In urmatorul for se coloreaza imaginea cu detectiile
ramase.

Functia eliminare_non_maxime primeste ca parametrii vectorul de tip detectii D si numarul nr
ale detectiilor. Functia calculeaza ariile lui D[i] si D[j] si intersectia acestora si dupa suprapunerea. Daca
suprapunerea este mai mare de 0.2, D[j].ok=1 si devine eliminata.
In main se apeleaza partea de criptare/decriptare si dupa aceea partea de
Template-Matching.