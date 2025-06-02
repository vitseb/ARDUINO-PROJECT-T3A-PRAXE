# Simon Says – Postřehová hra

Jednoduchý Arduino projekt inspirovaný klasickou hrou **Simon Says**, ve které si hráč musí zapamatovat a správně zopakovat sekvenci rozsvícených LED diod a tónů. Projekt rozvíjí postřeh a paměť, a využívá LCD displej, bzučák a čtyři tlačítka.

## Obsah

* [Přehled](#přehled)
* [Funkce](#funkce)
* [Komponenty](#komponenty)
* [Hardwarové zapojení](#hardwarové-zapojení)
* [Schéma zapojení](#schéma-zapojení)
* [Instalace softwaru](#instalace-softwaru)
* [Konfigurace](#konfigurace)
* [Použití](#použití)
* [Řešení problémů](#řešení-problémů)
* [Možná vylepšení](#možná-vylepšení)
* [Licence](#licence)

---

## Přehled

Tento projekt je elektronická verze hry **Simon Says**. Arduino náhodně generuje sekvenci světel a zvuků, které hráč musí zopakovat stiskem odpovídajících tlačítek. Každé kolo se sekvence prodlužuje. Pokud hráč udělá chybu nebo je příliš pomalý, hra končí.

## Funkce

* Náhodné generování sekvencí
* LED a zvuková signalizace každého kroku
* Zobrazení informací na I2C LCD displeji
* Možnost nastavení délky sekvence
* Detekce chyb nebo timeoutu hráče
* Zvuková odezva pro výhru/prohru

## Komponenty

| Komponenta                      | Počet | Poznámka                     |
| ------------------------------- | ----- | ---------------------------- |
| Arduino Uno (nebo kompatibilní) | 1     |                              |
| LED diody (barevné)             | 4     | Indikují kroky sekvence      |
| Tlačítka (push button)          | 4     | Ovládání a zadávání odpovědi |
| Rezistory (220–330 Ω)           | 4–8   | Pro LED diody a tlačítka     |
| Bzučák                          | 1     | Zvuková signalizace          |
| LCD displej (I2C, 16x2)         | 1     | Pro zobrazování stavu hry    |
| Propojovací vodiče              | –     |                              |
| Napájecí zdroj (USB nebo 5V)    | 1     |                              |

## Hardwarové zapojení

| Prvek        | Arduino Pin | Poznámka                            |
| ------------ | ----------- | ----------------------------------- |
| LED1–LED4    | D2–D5       | Přes rezistor na GND                |
| Tlačítka 1–4 | D6–D9       | S vnitřním pull-up odporem          |
| Bzučák       | D10         | Aktivní bzučák, GND na druhé straně |
| LCD (I2C)    | SDA/SCL     | A4 (SDA), A5 (SCL) u Uno            |

> 📌 *Používá se I2C adresa `0x27`. Pokud displej nefunguje, ověř I2C adresu pomocí scanneru.*

## Schéma zapojení

Umísti zapojení do složky `hardware/` jako `hardware/simon_wiring.png` nebo `.pdf`.

## Instalace softwaru

1. Stáhni a nainstaluj Arduino IDE (doporučeno 1.8.13+).
2. Nainstaluj knihovnu:

   * `LiquidCrystal_I2C`
3. Otevři soubor `src/SimonSays.ino` v Arduino IDE.
4. Nahraj kód do desky.

## Konfigurace

V souboru `src/config.h` nebo přímo v `.ino` lze nastavit:

```cpp
#define MAX_DELKA_SEKVENCE 20
#define VYCHOZI_DELKA      5
#define CASOVY_LIMIT_MS    5000
```

## Použití

1. Po zapnutí se na displeji zobrazí menu.
2. Pomocí tlačítek 2 a 3 nastavíš délku sekvence.
3. Tlačítkem 1 hru spustíš.
4. LED a tóny zobrazí sekvenci.
5. Opakuj sekvenci stiskem správných tlačítek.
6. Pokud uděláš chybu nebo překročíš čas → prohra.
7. Po úspěšném zopakování celé sekvence → výhra!

## Řešení problémů

* **LCD neukazuje text**: Zkontroluj napájení, adresu, kabeláž SDA/SCL.
* **Tlačítka nereagují**: Ověř pull-up rezistory (nebo `INPUT_PULLUP`).
* **Zvuky nefungují**: Ověř zapojení bzučáku a správný pin.
* **Hra se nikdy nespustí**: Zkontroluj logiku startovacího tlačítka a debounce.

## Možná vylepšení

* Různé úvrovně obtížnosti (rychlost, barvy, pokročilé tóny)
* Zápis výsledků na SD kartu
* Využití OLED displeje pro lepší vizuální výstup
* Wi-Fi nebo Bluetooth verze (např. ESP32)

## Licence

MIT © \[Vít Šebestýen]
