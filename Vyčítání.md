Umožňuje vyčítat SI čipy.

**Je nutné mít nainstalovaný oficiální SportIdent ovladač pro Reader.**

![](img/readoutwin.png)

## Ovládací prvky

1. **Port SI** - Vybírá port, na kterém je připojen SI reader (na Unix-like systémech `/dev/tty*` na Windows `COM*`).
2. **Konfigurovat tiskárnu** - Otevře okno pro konfiguraci ESC-POS tiskárny pro tisk výčtů (viz kapitola [Konfigurace tiskárny](#konfigurace-tiskárny)).
3. **Dvojtisk** - Zapíná/vypíná tisk druhého výčtu na šňůru při tisku výčtu závodníkovi.
4. **Spustit/vypnout** - Spouští nebo vypíná vyčítání SI čipů. Při spuštění se otevře vyčítací dialog, viz kapitola [Vyčítací dialog](#vyčítací-dialog))
5. **Výstup** - Zde se zobrazuje seznam událostí vyčítání SI čipů (úspěšné i neúspěšné pokusy o vyčtení).

## Vyčítací dialog

![](img/readoutstatewin.png)

Tento dialog by se měl zobrazovat nad všemi ostatními okny, testováno na Windows `dwm.exe` a Linux `X.Org`. Wayland kompozitor toto nepodporuje.

### Ovládací prvky

- **Naposledy vyčtený závodník** - Zobrazuje informace o naposledy vyčteném závodníkovi (jméno, index, kategorie, čas vyčtení).

1. **Stav vyčítání** - Zobrazuje stav posledního vyčtení (viz kapitola [Chyby vyčítání](#chyby-vyčítání)).
2. **Závodníci v lese** (červené číslo) - Zobrazuje počet závodníků, kteří jsou v lese (odstartovali dle startovky, ale nejsou vyčtení).
3. **Celkem vyčteno** (zelené číslo) - Zobrazuje celkový počet vyčtených závodníků.
4. **Čeká na start** (žluté číslo) - Zobrazuje počet závodníků, kteří ještě neodstartovali (dle startovky).

## Chyby vyčítání

Jestliže nastane chyba při vyčítání SI čipu:
1. začne hrát chybový zvuk, který přestane hrát, až bude chyba vyřešena.
2. zobrazí se chybová hláška ve vyčítacím dialogu.
3. vyskočí okénko.

### Seznam chyb

| **Kód chyby v dialogu** | **Co se děje?**                                                                  | **Co dělat?**                                                          |
|-------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------|
| **CHYBA SI**            | Chyba komunikace s SI readerem nebo čipem. Nejspíše byl čip vytažen příliš brzy. | Potvrdit okénko OK, vyčíst čip znovu.                                  |
| **JIŽ VYČTENÝ ČIP**     | Tento SI čip již byl vyčten.                                                     | V okénku vyberte, jestli chcete čip přepsat.                           |
| **NENALEZEN ČIP**       | Tento SI čip není přiřazen žádnému závodníkovi v závodě.                         | Do okénka pomocí našeptávače zadejte jméno závodníka, jemuž patří čip. |

## Konfigurace tiskárny

![](img/printerconfigwin.png)

### Ovládací prvky

- **Přednastavení** - Často používané tiskárny (zatím pouze EPSON TM-T20III).
- **Typy komunikace**:
  - **Netisknout** - Netiskne bez ohledu na další nastavení.
  - **Sériový port** - Připojení přes sériový port (`COM*` na Windows, `/dev/tty*` na Unix-like systémech).
    - _Na systému Windows je většinou potřeba nainstalovat ovladač pro vaši tiskárnu, jinak nejde vytvořit `COM` port. Některé tiskárny potřebují dokonce virtuální seriový port (hledejte v manuálu od výrobce)._
  - **USB (nativní)** - Připojení přes nativní USB ovladač, je potřeba znát USB VID a PID (viz `lsusb(8)`). 
    - _Tento způsob komunikace nelze použít na Windows, protože nepodporuje `libusb`. Lze je [přinutit](https://github.com/libusb/libusb/wiki/Windows#how-to-use-libusb-on-windows), to je ale cesta pouze pro pokročilé uživatele._
    - _Na systémech podporujících `libusb` slouží pouze pro připojení tiskáren s nativním USB kontrolérem, **ne USB to Serial převodníkem** (to je nutno použít Sériový port)._
  - _**Dummy** - Normální uživatel tento typ nepoužije, slouží pouze k testování. Surová data ESC-POS jdou do `stdout`._
- **Šířka papíru** - Šířka papíru v mm. Lze vybrat pouze 58 nebo 80 mm, jiné šířky se nepoužívají. Máte-li ovšem nějakou zvláštní tiskárnu, vyberte tak, aby bylo vybraná šířka užší než váš papír.
- **Feed na konci** - Určuje, kolik prázdných řádků se vytiskne na konci výčtu, aby se lístek lépe odtrhl.
- **Logo do záhlaví** - Umožňuje vybrat obrázek (BMP, PNG, JPG), který se vytiskne v záhlaví výčtu.
  - _Logo se do tiskárny posílá přesně tak, jak ho vy specifikujete. Obrázek by měl být černobílý (1 bit na pixel) a maximální šířka je omezena na šířku papíru tiskárny (mělo by být uvedeno v manuálu tiskárny, jestli ne, experimentujte :smile:). Pro EPSON TM-T20III je ideální šířka 500 px. Neprobíhá žádná kontrola, uděláte-li chybu, budete tisknout metry papíru._
- **Tisknout název závodu** - Máte-li název v logu, můžete vypnout, aby se název netiskl dvakrát.
- **Řezat lístky** - Zapíná/vypíná automatický řezací mechanismus tiskárny (pokud jej tiskárna má). V případě aktivovaného tisku na šňůru ovlivňuje, jestli se tiskne druhý lístek automaticky (odříznutý), nebo jestli se čeká na potvrzení uživatelem.
- **Tisknout odkaz, resp. QR kód na živé výsledky na ROBis** - Na konci výčtu se vytiskne odkaz (nebo QR kód) na živé výsledky závodu na ROBis.

Po potvrzení tlačítkem **OK** se provede testovací tisk (vytiskne se krátký lístek `Zde tisknu!`). Pokud tiskárna neodpovídá, zkontrolujte nastavení a připojení tiskárny.

Konfiguraci je nutno provést po každém restartu programu, nastavení se neukládá.
