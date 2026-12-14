---
title: "Python in Excel"
subtitle: "Najmocniejsza funkcja Excela, z której prawie nikt nie korzysta"
summary: "Python in Excel jest dostępny od 2024 roku, a prawie nikt z niego nie korzysta. Przykłady z codziennej pracy konstruktora: profil gruntu, ława fundamentowa i zbrojenie wg Eurokodu 2 z naprężeń MES."
date: 2026-08-29
draft: false
translationKey: "python-in-excel"
featuredImagePreview: "soil-profile.png"
categories: ["Python"]
tags: ["python", "Excel"]
---

W 2024 roku Microsoft udostępnił funkcję Python in Excel, a mimo to nie widziałem jeszcze nikogo, kto by z niej korzystał, choć jest ogólnie dostępna. Postanowiłem więc sprawdzić ją sam i jest świetna. Pokażę, jak można jej używać w codziennej pracy konstruktora.

Żeby było jasne: nie jestem fanem Excela do obliczeń konstrukcyjnych, ale od rzeczywistości nie ucieknę.

## Wizualizacja

Dla mnie najlepszym zastosowaniem jest wizualizacja. Dzięki bibliotece matplotlib mogę pokazać znacznie więcej niż standardowe wykresy: kształty, wymiary, kolory, siatki elementów skończonych, legendy i tak dalej.

### Profil gruntu

Wiele arkuszy w mojej prywatnej bibliotece dotyczy obliczeń geotechnicznych i wszystkie mają profil gruntu. Wcześniej była to tylko tabela, a z Python in Excel mogę rysować profil dynamicznie.

{{< figure src="soil-profile.png" caption="Profil gruntu rysowany dynamicznie w Python in Excel." alt="Profil gruntu z kolorami i opisami warstw" >}}

### Ława fundamentowa

Inny przykład z praktyki to arkusz do ław fundamentowych, który napisałem jakiś czas temu. Zawsze brakowało mu dobrej grafiki, więc niechętnie używałem go do oficjalnych wydruków. Teraz mogę narysować czytelny, dynamiczny rysunek i dołączyć go bezpośrednio do raportu.

{{< figure src="foundation-pad.png" caption="Geometria ławy fundamentowej rysowana w Python in Excel." alt="Rzut ławy fundamentowej z wymiarami" >}}

## Obliczenia

To już poważna sprawa: do dyspozycji są **pandas**, **numpy** i **scipy**, co otwiera wiele możliwości: rachunek macierzowy, statystykę i inne obliczenia naukowe.

Pełna lista bibliotek dostępnych w Excelu jest na [oficjalnej liście bibliotek](https://support.microsoft.com/en-us/excel/python/open-source-libraries-and-python-in-excel).

### Zbrojenie tarcz w płaskim stanie naprężenia

Pokażę obliczenie zbrojenia rozciąganego dla płaskiego stanu naprężenia wg Eurokodu 2, załącznik F.

Załóżmy, że mamy wyniki MES z programu, który nie wymiaruje powłok wg Eurokodu 2, ale potrafi wyeksportować do Excela węzły, elementy i odpowiadające im naprężenia. Z Python in Excel szybko i przejrzyście policzymy stopień zbrojenia dla każdego elementu.

Standardowe wzory z Eurokodu:

#### Siły rozciągające ($f_{tdx}, f_{tdz}$)

Dla składowych naprężeń $\sigma_{xx}, \sigma_{zz}, \sigma_{xz}$:

* **Przypadek 1: pełne ściskanie** ($\sigma_{xx} < 0$, $\sigma_{zz} \le 0$ i $\sigma_{xx}\sigma_{zz} > \sigma_{xz}^2$)
  $$f_{tdx} = 0, \quad f_{tdz} = 0$$

* **Przypadek 2: rozciąganie lub małe ściskanie** ($\sigma_{xx} \ge -|\sigma_{xz}|$ and $\sigma_{zz} \ge -|\sigma_{xz}|$)
  $$f_{tdx} = \sigma_{xx} + |\sigma_{xz}|, \quad f_{tdz} = \sigma_{zz} + |\sigma_{xz}|$$

* **Przypadek 3: duże ściskanie w kierunku X** ($\sigma_{zz} \ge \sigma_{xx}$ and $\sigma_{xx} \le -|\sigma_{xz}|$)
  $$f_{tdx} = 0, \quad f_{tdz} = \sigma_{zz} + \frac{\sigma_{xz}^2}{\sigma_{xx}}$$

* **Przypadek 4: duże ściskanie w kierunku Z** ($\sigma_{xx} > \sigma_{zz}$ and $\sigma_{zz} \le -|\sigma_{xz}|$)
  $$f_{tdx} = \sigma_{xx} + \frac{\sigma_{xz}^2}{\sigma_{zz}}, \quad f_{tdz} = 0$$

* **Pozostałe przypadki:**
  $$f_{tdx} = 0, \quad f_{tdz} = 0$$

#### Stopnie i pola zbrojenia

Dla obliczeniowej granicy plastyczności $f_{yd}$ i grubości $th$:

* **Stopnie zbrojenia:**
  $$rc_x = \frac{f_{tdx}}{f_{yd}}, \quad rc_z = \frac{f_{tdz}}{f_{yd}}$$

* **Pola zbrojenia:**
  $$arc_x = rc_x \cdot th, \quad arc_z = rc_z \cdot th$$

Przekłada się to na następujący kod w Pythonie:

```python
import pandas as pd

stress = xl("Stress[#All]", headers=True)
stress = stress[stress["layer"] == "mid"]
for col in ["sxx", "syy", "szz", "sxy", "syz", "szx"]:
    stress[col] = pd.to_numeric(stress[col], errors="coerce")

fyd = 434.8e6
th = 0.2  # Thickness and fy can be a dynamic input


def calculate_rc_ratio(stress_tensor, fyd, th):
    sxx = stress_tensor[0]
    szz = stress_tensor[2]
    sxz = stress_tensor[4]
    if -sxx > 0 and -szz >= 0 and sxx * szz > sxz**2:
        f_tdx = 0
        f_tdz = 0
    elif szz >= sxx and sxx >= -1 * abs(sxz):
        f_tdx = sxx + abs(sxz)
        f_tdz = szz + abs(sxz)
    elif szz >= sxx and -1 * abs(sxz) >= sxx:
        f_tdx = 0
        f_tdz = szz + abs(sxz) ** 2 / sxx
    elif sxx > szz and szz > -1 * abs(sxz):
        f_tdx = sxx + abs(sxz)
        f_tdz = szz + abs(sxz)
    elif sxx > szz and -1 * abs(sxz) >= szz:
        f_tdx = sxx + abs(sxz) ** 2 / szz
        f_tdz = 0
    else:
        f_tdx = 0
        f_tdz = 0
    rc_x = f_tdx / fyd
    rc_z = f_tdz / fyd
    arc_x = rc_x * th
    arc_z = rc_z * th
    return rc_x, rc_z, arc_x, arc_z


out = stress[["element_id", "local_index", "node_id"]].reset_index(drop=True)
res = stress.apply(
    lambda r: calculate_rc_ratio(
        [r["sxx"], r["syy"], r["szz"], r["sxy"], r["szx"], r["syz"]], fyd, th
    ),
    axis=1,
    result_type="expand",
)
res.columns = ["rc_x", "rc_z", "arc_x", "arc_z"]
pd.concat([out, res], axis=1)
```

Wynik trafia do komórek, a Python można potem znowu użyć do wizualizacji.

{{< figure src="reinforcement-results.png" caption="Stopnie zbrojenia pokazane w Excelu za pomocą Pythona." alt="Zrzut ekranu z wykresem stopnia zbrojenia w Excelu" >}}

To tylko kilka przykładów z mojej prywatnej biblioteki. W podobny sposób używałem tej funkcji do wizualizacji w pracy komercyjnej, na przykład w kalkulatorze współczynnika podłoża liczonym z danych MES wyeksportowanych z programu obliczeniowego.

## Nie musisz umieć programować

Poproś AI o napisanie kodu. Pamiętaj tylko, żeby w poleceniu wprost napisać „Python in Excel”.

Sprawdziłem **Copilota w Excelu** i **Claude w Excelu** i oba działają świetnie. Można też korzystać z modeli AI poza Excelem, ale te wbudowane mają pełny dostęp do danych w skoroszycie, co oszczędza czas.

## Dlaczego to się przydaje

Nie każdy zna Pythona, a ludzie niechętnie sięgają po rzeczy, które wyglądają na skomplikowane. Interfejs Excela zmniejsza ten dystans: można zbudować małe rzeczy, które realnie pomagają zespołowi, a raporty wyglądają dobrze.

## Jak zacząć

Na wstążce przejdź do zakładki „Formuły” i sprawdź, czy widzisz narzędzia Pythona. Jeśli tak, wszystko gotowe, wystarczy zapytać AI. Kod wpisuje się do komórki po **=PY**, a zatwierdza skrótem **Ctrl+Enter**.

## Ograniczenia

Rozwiązanie nie jest idealne. Ograniczenia, na które trafiłem:

- Excel ma limit 8 192 znaków na formułę, a kod jest traktowany jak formuła. Kod powinien być krótki, bez zbędnych komentarzy, najlepiej z jednolinijkowcami tam, gdzie się da.
- Są limity obliczeniowe. Nie polecam tego do bardzo dużych danych, ale sprawdź granicę sam.
- Excel czasem odmawia współpracy i pokazuje `#CONNECT!`. Zwykle pomaga **Reset Runtime**.
- Komunikaty o błędach są dość ogólne, ale AI zazwyczaj sobie z nimi radzi.
- Jesteś ograniczony do preinstalowanych bibliotek. To zamknięte środowisko: nie można doinstalować pakietów ani importować i eksportować plików poza samym skoroszytem.

Więcej w [oficjalnej dokumentacji](https://support.microsoft.com/en-us/excel/python/introduction-to-python-in-excel) tej funkcji.
