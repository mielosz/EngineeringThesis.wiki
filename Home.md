
# Konspekt pracy inżynierskiej

## Temat: Odbiornik radiowy z eliminacją zakłóceń na bazie radia programowalnego USRP
    autor: Miłosz Nowak
    promotor: dr inż. Zbigniew Jóskiewicz


#### Celem pracy jest opracowanie oprogramowania i jego implementacja w radiu programowalnym USRP, które umożliwi aktywną eliminację co najmniej wąskopasmowych zakłóceń z odbieranego sygnału poprzez jego filtrację.

***


### Układ według poszczególnych rozdziałów

##### 1. Wstęp
+ Motywacja
+ Cel pracy
+ Zakres pracy

##### 2. Filtracja
+ Filtr niezmienny w czasie a zakłócenia w telekomunikacji
+ Oddzielenie sygnału od szumu
+ Algorytm LMS jako filtr adaptacyjny
    - struktura i działanie

##### 3. Radio Programowalne USRP
+ Paramerty sprzętowe jako czynnik determinujący zakres filtracji
    - filtracja szumów pasmowych
+ Proponowane środki implementacyjne i narzędziowe
    - Języki programowania: Python, C++

##### 4. Architektura systemu odbiornika
+ Środowisko symulacyjne:
    - GnuRadio
+ Implementacja źródła szumu i sygnału
    - szum wąskopasmowy i szerokopasmowy
    - sygnał sinusoidalny i szerokopasmowy
    - Modelowanie kanału transmisyjnego
+ Equalizacja zakłóceń
    - Sekwencja treningowa
    - Tryb decyzyjny Decision-directed mode
+ Badanie zdolności śledzenia przez filtry adaptacyjne

##### 5. Wyniki eksperymentów
+ Optymalne ustawienia filtra 
+ Porównanie szybkości zbieżności algorytmu
+ Potencjalne zastosowania wyników pracy

***

## Literatura
1. Lay Teen Ong.: ___An USRP-based Interference Canceller___, Temasek Laboratories, National University of Singapore
2. Haykin S.: ___Adaptive Filter Theory. Englewood Cliffs___, New York: Prentice-Hall, 1991.
3. Clarkson P. M.: ___Optimal and Adaptive Signal Processing___. CRC Press, 1993.

***

## Harmonogram
| Zadanie                          | Termin   |       Status       |
|----------------------------------|----------|:------------------:|
| Przygotowanie konspektu pracy    | 28.11.16 | :white_check_mark: |
| Opracowanie symulacji filtra LMS | 02.12.16 | :white_check_mark: |
| Redakcja rodziału II i IV        | 09.12.16 |                    |
| Redakcja rozdziału I i III       | 16.12.16 |                    |
| Redakcja rozdziału V             | 23.12.16 |                    |
| Złożenie projektu u promotora    | 02.01.17 |                    |

