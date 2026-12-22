---
title: "Kalkulator k_z"
htmlTitle: "Kalkulator k<sub>z</sub>"
subtitle: "Współczynnik podłoża pod płytą fundamentową z wyników MES, w Excelu"
description: "Kalkulator k_z: współczynnik podłoża Winklera w węzłach płyty fundamentowej z naprężeń kontaktowych z RFEM, Robota, AxisVM i innych programów MES. Strefa aktywna wg PN-EN 1997-1, mapa wyników, eksport DXF. Jawna cena."
comment: false
---

{{< image src="/images/kalkulator-kz.png" alt="Kalkulator k_z: arkusz danych, mapa współczynnika podłoża i metodyka" >}}

Płyta fundamentowa często jest liczona na podłożu sprężystym z jedną wartością k<sub>z</sub> pod całą płytą. W rzeczywistości podłoże pod narożnikami i krawędziami jest sztywniejsze niż pod środkiem, a różnice bywają kilkukrotne. To wpływa na momenty w płycie i na rozkład nacisków.

**Kalkulator k<sub>z</sub>** liczy współczynnik podłoża w każdym węźle siatki MES, z naprężeń kontaktowych z Twojego modelu i z warstw gruntu z dokumentacji geotechnicznej. Podejście obliczeniowe to tak zwany model podłoża uwarstwionego. Wynik wprowadzasz z powrotem do programu jako zmienne podparcie sprężyste i powtarzasz obliczenia, aż wartości się ustabilizują.

## Jak to działa

### 1. Eksport z programu MES

Wklejasz do arkusza tabelę węzłów z naprężeniami kontaktowymi: numer węzła, współrzędne, nacisk. Tabela może być wklejona dokładnie tak, jak wyszła z programu, łącznie z nagłówkami i pustymi wierszami. Tabela elementów skończonych jest opcjonalna. Bez niej kalkulator sam buduje siatkę z węzłów.

{{< image src="kz-wezly.png" caption="Arkusz Węzły: tabela naprężeń kontaktowych z RFEM 6 wklejona bez zmian." alt="Arkusz Węzły z wklejoną tabelą z RFEM" >}}

### 2. Ustawienia i podłoże

Na arkuszu **Dane** wskazujesz kolumny i jednostki eksportu, głębokość posadowienia i poziom wody. Warstwy gruntu wpisujesz z dokumentacji geotechnicznej: spąg, ciężar objętościowy, moduły ściśliwości pierwotnej i wtórnej. Przekrój gruntu rysuje się sam.

{{< image src="kz-dane.png" caption="Arkusz Dane: ustawienia eksportu, posadowienie i warstwy gruntu." alt="Arkusz Dane kalkulatora k_z" >}}

{{< image src="kz-grunt.png" caption="Przekrój gruntu z tabeli warstw, z poziomem wody i posadowienia." alt="Przekrój gruntu w arkuszu Dane" >}}

### 3. Obliczenie

Jeden przycisk "Oblicz". Kalkulator sprawdza dane, liczy osiadanie w każdym węźle i k<sub>z</sub> = q / s. Przykład z 5000 węzłów liczy się w mniej niż minutę.

#### Wyniki w tabeli
{{< image src="kz-wyniki.png" caption="Arkusz Wyniki: nacisk, osiadanie, głębokość strefy aktywnej, k<sub>z</sub> i sztywność sprężyny w każdym węźle." alt="Arkusz Wyniki kalkulatora k_z" >}}

#### Mapa sztywności
{{< image src="kz-mapa.png" caption="Arkusz Mapa: rozkład k<sub>z</sub> na płycie (do wyboru także q, s i z<sub>max</sub>), z eksportem do DXF." alt="Mapa współczynnika podłoża k_z na płycie" >}}

#### Eksport do DXF
{{< image src="dxf-export.png" caption="Eksport do DXF: strefy k<sub>z</sub>, wartości w węzłach i legenda, gotowe do pomiarów i do wstawienia w raporcie." alt="Mapa k_z wyeksportowana do pliku DXF, otwarta w programie CAD" >}}

#### Wynik szczegółowy w dowolnym węźle
{{< image src="kz-profil.png" caption="Arkusz Profil: naprężenia w gruncie i osiadanie pod wybranym węzłem." alt="Profil naprężeń pod węzłem płyty" >}}

### 4. Eksport do modelu

Dostajesz k<sub>z</sub> i sztywność sprężyny w węzłach, wprowadzasz to do programu MES. Powtarzasz cykl MES → Excel, aż wyniki się ustabilizują. Kolumny „k<sub>z</sub> poprzednio” i „Zmiana [%]” na arkuszu Wyniki pokazują, czy zbieżność jest akceptowalna (5-10%). Zwykle wystarczy kilka iteracji.

## Funkcje

- **Metoda:** osiadanie warstwowe w półprzestrzeni sprężystej (metoda naprężeniowa), uwzględnione osiadanie pierwotne i wtórne.
- **Strefa aktywna** wg PN-EN 1997-1, p. 6.6.2, liczona osobno w każdym węźle, z uwzględnieniem warstw słabych.
- **Dowolny kształt płyty:** płyty o dowolnym kształcie, otwory, siatki trójkątne, czworokątne i mieszane.
- **Dane z dowolnego programu MES**, który eksportuje wyniki z siatki MES (RFEM, Robot, AxisVM, SOFiSTiK, SCIA i inne). Kolumny, jednostki i znak naprężeń ustawiasz w arkuszu.
- **Kontrola danych:** program ostrzeże jeżeli wykryje zły znak lub jednostki, przecinek dziesiętny, powtórzone lub zagubione węzły, wklejony cały model 3D, zbyt płytki profil gruntu. Komunikaty są po polsku i mówią, co poprawić.
- **Wyniki w węzłach:** k<sub>z</sub>, nacisk q, osiadanie s, głębokość strefy aktywnej z<sub>max</sub>, sztywność sprężyny K = k<sub>z</sub>·A.
- **Mapa wyników** na płycie (k<sub>z</sub>, q, s lub z<sub>max</sub>) i **profil naprężeń** pod wybranym węzłem.
- **Eksport mapy do DXF** zapisuje wyniki (warstwy stref, obrys, wartości, legenda), pozwala na pomiary i jest gotowy do wstawienia do raportu.
- **k<sub>max</sub> przy zerowym osiadaniu** dla węzłów, w których strefa aktywna jest pusta.
- **Szybkość:** około 2 500 węzłów w kilka sekund, 10 000 węzłów w około półtorej minuty. Pomiar na średnim laptopie z procesorem Intel Core i5, 11 gen.

## Weryfikacja i 100% przejrzystości

Wyniki sprawdziłem na przykładach z rozwiązaniami zamkniętymi i porównałem z dokładnym algorytmem referencyjnym. Różnice w osiadaniu wynoszą poniżej 1.0 %. Pełną metodykę z opisem metody i siedmioma przykładami weryfikacyjnymi udostępniam razem z kalkulatorem. Spis treści i pierwsze strony możesz przejrzeć tutaj:

{{< przycisk url="/pobierz/kz-metodyka/" >}}Metodyka obliczeń – fragment (PDF){{< /przycisk >}}

## Wymagania

- Microsoft Excel 2016 lub nowszy albo Microsoft 365, **na Windows** (wersja na Maca nie jest obsługiwana).
- Włączone makra. Plik pobrany z internetu trzeba odblokować: prawy przycisk myszy → Właściwości → Odblokuj.
- Arkusz działa offline, bez instalacji i bez dodatkowych licencji.
- Interfejs i komunikaty są po polsku.

## Cena

{{< cena kwota="300 zł" >}}
- Cena końcowa: wystawiam fakturę bez VAT.
- Licencja jednostanowiskowa.
- Aktualizacje: bezpłatne.
- Integracja z programem Autodesk Robot: + 100 zł
- Integracja z programem AxisVM: + 100 zł

{{< /cena >}}

## Jak kupić

1. Wyślij maila na **marcin@mwolinski.com** z informacją w jakim programie pracujesz i danymi do faktury (imię, nazwisko, adres lub nazwa firmy, NIP, adres).
2. Przesyłam ofertę do akceptacji, wyjaśniam jak działa program, informuję o licencji.
3. Dalsze kroki ustalamy mailowo.

{{< przycisk url="mailto:marcin@mwolinski.com?subject=Zakup%20-%20Kalkulator%20kz" primary="true" >}}Zamów: marcin@mwolinski.com{{< /przycisk >}}

## Opcje dodatkowe

Jeżeli interesuje cię adaptacja arkusza pod Twój program na przykład poprzez automatyzację importu i eksportu danych - napisz. 

## Pytania

### Czy kalkulator działa z moim programem MES?

Tak, jeśli program eksportuje tabelę węzłów ze współrzędnymi i naprężeniami kontaktowymi, to tak. Możesz napisać jakiego programu używasz, do niektórych mam gotowe przykłady eksportu, możesz też przesłać eksport ze swojego programu, sprawdzę czy działa przed zakupem.

### Czy kalkulator sprawdza parametry gruntu?

Nie. Parametry warstw przyjmujesz z dokumentacji geotechnicznej i odpowiadasz za nie jako projektant. Wszystko zależy od przyjętych parametrów gruntu, dokładność metody ma marginalne znaczenie jeżeli dane wejściowe są złe.

