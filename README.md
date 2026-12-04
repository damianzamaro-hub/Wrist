# Wrist

PYTANIE 01/40

Scharakteryzuj i porównaj
elementy triady techniki
obrazowej: przetwarzanie,
analizę/widzenie komputerowe
oraz grafikę. Określ ich dane
wejściowe/wyjściowe, cele oraz
przykłady współdziałania.


PYTANIE 02/40

Opisz matematycznie
próbkowanie obrazu 2D i
twierdzenie Nyquista-Shannona.
Wyjaśnij istotę częstotliwości
Nyquista, zjawisko aliasingu
(np. efekt Moiré) oraz metody
przeciwdziałania mu.


PYTANIE 03/40

Wyjaśnij proces kwantyzacji
jasności, zdefiniuj błąd
kwantyzacji i wzór na jego
maks. wartość. Opisz zjawisko
posterization, jego przyczyny
oraz porównaj typowe
głębokości bitowe (np. 8, 24).


PYTANIE 04/40

Opisz rejestrację barw z maską
Bayera (układ, uzasadnienie
proporcji barw). Wyjaśnij
proces demozaikowania,
stosowane algorytmy i
artefakty (zipper, mora) lub
alternatywny system
trójmatrycowy.


PYTANIE 05/40

Scharakteryzuj i porównaj
przestrzenie CIE XYZ, CIE Lab*
(znaczenie osi), RGB oraz
HSV/HSL. Wyjaśnij zalety HSV w
segmentacji (odporność na
oświetlenie) i podaj wzory
przejścia z RGB do CMYK.


PYTANIE 06/40

Porównaj kompresję bezstratną
i stratną. Opisz nadmiarowość
kodową, przestrzenną i
psychowizualną.


PYTANIE 07/40

Wyjaśnij działanie kodowania
RLE, podaj przykład i warunki
ekspansji danych. Opisz
szczegółowo procedurę budowy
drzewa Huffmana.


PYTANIE 08/40

Przedstaw potok kompresji JPEG
(etapy, odwracalność).
Wyjaśnij proces powstawania
artefaktów blokowych.


PYTANIE 09/40

Opisz ideę 2D-DWT i porównaj
ją z DCT. Wyjaśnij procedurę
wyznaczania subpasm (LL, LH,
HL, HH), piramidę falkową oraz
zalety standardu JPEG 2000.


PYTANIE 10/40

Wyjaśnij redukcję
nadmiarowości czasowej w
wideo. Opisz strukturę GOP,
role klatek I, P, B oraz
estymację ruchu (np. SAD).
Przedstaw koncepcję kompresji
neuronowej opartej na
autoenkoderach VAE.


PYTANIE 11/40

Opisz transformacje
geometryczne (translację,
skalowanie, obrót, odbicie).
Porównaj odwzorowanie w przód
i wsteczne, wyjaśniając
problem dziur i niedopasowania
pikseli w nowej siatce.

PYTANIE 12/40

Porównaj interpolacje:
najbliższego sąsiedztwa,
dwuliniową, bikubiczną i
Lanczos4. Opisz różnice
wizualne (aliasing, rozmycie)
oraz złożoność metod.


PYTANIE 13/40

Zdefiniuj przekształcenie
afiniczne i dwuliniowe. Wskaż
niezmienniki geometryczne obu
metod.


PYTANIE 14/40

Wyjaśnij operacje punktowe.
Zdefiniuj wzór normalizacji
kontrastu oraz nieliniową
korekcję Gamma (wzór, wpływ na
jasność). Opisz tablice LUT
jako metodę optymalizacji
obliczeniowej.


PYTANIE 15/40

Opisz binaryzację i jej cel.
Porównaj metody globalne z
lokalnymi. Szczegółowo
przedstaw algorytm Otsu.


PYTANIE 16/40

Opisz filtry dolnoprzepustowe
(pudełkowy, Gaussowski), ich
właściwości oraz znaczenie
normalizacji wag.


PYTANIE 17/40

Opisz filtry nieliniowe.
Przedstaw działanie filtru
medianowego i wyjaśnij,
dlaczego nie ma on maski.


PYTANIE 18/40

Wyjaśnij ideę nielokalnego
odszumiania NL-Means. Opisz
ocenę podobieństwa płatów
obrazu (patches), sposób
wyznaczania wag pikseli oraz
porównaj metodę z filtrami
lokalnymi.

PYTANIE 19/40

Opisz detekcję krawędzi jako
badanie pierwszej pochodnej.
Przedstaw i porównaj dyskretne
operatory: Robertsa, Prewitta
oraz Sobela (ich jądra).


PYTANIE 20/40

Opisz detekcję krawędzi drugą
pochodną. Przedstaw potok
detektora Canny’ego.


PYTANIE 21/40

Zdefiniuj element strukturalny
i opisz jego kształty w
OpenCV. Opisz operacje erozji,
dylatacji, otwarcia i
zamknięcia oraz ich wpływ na
kształty w obrazie.


PYTANIE 22/40

Opisz mechanizm i zastosowanie
operacji szkieletyzacji.


PYTANIE 23/40

Porównaj segmentację
algorytmami: K-Means, Region
Growing oraz wododziałowym.


PYTANIE 24/40

Wyjaśnij koncepcję macierzy
GLCM i znaczenie parametrów d
i theta. Opisz cztery wybrane
cechy Haralicka oraz ich
interpretację fizyczną.


PYTANIE 25/40

Zdefiniuj pojęcia: deskryptor,
wektor i przestrzeń cech.
Przedstaw wybrane cechy
geometryczne, niezmienniki
momentowe Hu.


PYTANIE 26/40

Opisz i porównaj fizyczne
metody akwizycji 3D:
triangulację laserową,
oświetlenie strukturalne
(projekcję prążków), Time-of-
Flight (ToF) oraz
fotogrametrię SfM pod kątem
zastosowań.


PYTANIE 27/40

Wyjaśnij metodę prążków
sinusoidalnych TPS i kodów
Graya. Opisz powstawanie fazy
modulo 2pi, proces rozwinięcia
fazy (Phase Unwrapping) oraz
kalibrację i mapowanie fazy na
współrzędne 3D.


PYTANIE 28/40

Przedstaw potok SfM/MVS.
Wyjaśnij dopasowanie punktów
kluczowych (SIFT), znaczenie
macierzy podstawowej i
esencjalnej, proces Bundle
Adjustment oraz generowanie
chmury rzadkiej i gęstej.


PYTANIE 29/40

Wyjaśnij cel rejestracji
skanów 3D i rodzaje
transformacji. Opisz algorytm
oraz problem minimów
lokalnych.


PYTANIE 30/40

Opisz konwersję chmury punktów
w siatkę trójkątów. Wyjaśnij
upraszczanie siatki oraz
mapowanie tekstury UV.


PYTANIE 31/40

Opisz sekwencję przestrzeni
współrzędnych w potoku 3D:
lokalną, świata, widoku,
obcinania, NDC i ekranu.
Wyjaśnij ich cele, rolę
macierzy transformacji oraz
test bufora głębokości
(Z-buffer).


PYTANIE 32/40

Scharakteryzuj WebGL i rolę
elementu canvas. Wyjaśnij
różnice między Vertex a
Fragment Shaderem oraz opisz
mechanizmy przekazywania
danych: Attributes, Buffers,
Uniforms i Varyings.


PYTANIE 33/40

Opisz rolę rasteryzatora.
Przedstaw matematyczną
koncepcję współrzędnych
barycentrycznych, ich
wykorzystanie do interpolacji
cech wewnątrz trójkąta oraz
korekcję perspektywiczną.


PYTANIE 34/40

Porównaj renderowanie
bezindeksowe (gl.drawArrays) i
indeksowane (gl.drawElements).
Wyjaśnij oszczędność pamięci
VRAM oraz rolę pamięci
podręcznej wierzchołków
Post-Transform Vertex Cache.


PYTANIE 35/40

Porównaj cieniowanie płaskie
(Flat), Gourauda i Phonga.
Wyjaśnij model oświetlenia
Blinna-Phonga (składowe,
wektor połówkowy) oraz
matematyczny opis reflektora
stożkowego (spotlight).


PYTANIE 36/40

Wyjaśnij zalety opisu
parametrycznego nad opisem
jawnym. Zdefiniuj krzywą
Béziera z użyciem wielomianów
Bernsteina, opisz jej
właściwości (np. wypukła
otoczka) i wpływ punktów
kontrolnych.


PYTANIE 37/40

Przedstaw zasadę i etapy
algorytmu de Casteljau.
Wyjaśnij procedurę wyznaczania
punktu na krzywej dla
parametru t, adaptacyjny
podział krzywej i kryterium
zatrzymania (tolerancja
płaskości).


PYTANIE 38/40

Wyjaśnij ograniczenia krzywych
Béziera i sposób ich
rozwiązania przez krzywe
B-sklejane (właściwość
lokalnej modyfikacji). Opisz
rolę wektora węzłów oraz
rozszerzenie NURBS (wagi,
rzut).


PYTANIE 39/40

Opisz krzywe Hermite’a i
Catmulla-Roma. Wyjaśnij rolę
punktów skrajnych i wektorów
stycznych w segmencie
Hermite’a oraz automatyczne
wyznaczanie stycznych dla
krzywych Catmulla-Roma.


PYTANIE 40/40

Opisz płaty tensorowe Béziera
i powierzchnie obrotowe
(Lathe). Porównaj rzędy
ciągłości parametrycznej
(C0,C1,C2) i geometrycznej
(G0,G1,G2) oraz ich badanie
przy użyciu pasów zebry.
