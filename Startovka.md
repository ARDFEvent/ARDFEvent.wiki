Zobrazuje startovku.

![](img/startlistwin.png)

## Ovládací prvky

1. **Exportovat** - Exportuje startovku do vybraného formátu. Při výběru formátu HTML se otevře náhledové okno (viz [[Náhled HTML]]).
2. **Losovat startovku** - Losuje startovku. (viz kapitola [Losování startovky](#losování-startovky))
3. **Startovní čísla** - Přiřazuje startovní čísla vybraným kategoriím. (viz kapitola [Startovní čísla](#startovní-čísla))

- **Tabulka startovky** - Hlavní zobrazení startovky, lze řadit podle sloupců podobně jako v Windows Průzkumníku souborů.

## Losování startovky

**TENTO SYSTÉM LOSOVÁNÍ JE POUZE DOČASNÝ, V PŘÍPRAVĚ JE SYSTÉM S PODOBNÝM OVLÁDÁNÍM JAKO GOOGLE KALENDÁŘ.**

Po kliknutí na tlačítko **Losovat startovku** se otevře dialog pro nastavení losování startovky. V něm se nastavují tzv. losovací řádky.

**Losovací řádek** je skupina kategorií, které nemohou startovat současně (např. stejná rozběhovka). V rámci losovacího řádku se může měnit pořadí kategorií. Jsou číslované 1, 2, ... Kategorii nelze přesouvat mezi losovacími řádky. Je nutné losování ukončit a znovu nastavit řádky.
_Já vím, je to debilní systém, vznikl za jeden večer kvůli Poháru Přátelství 2025. Na nápravě se pracuje._

![](img/drawsetup.png)

Když máte nastavené losovací řádky, klikněte na tlačítko **Otevřít losování**. Otevře se okno, kde budete upravovat pořadí kategorií.

![](img/drawwin.png)

V rámci jednoho losovacího řádku můžete měnit pořadí kategorií přetažením myší. Kategorie nelze přetahovat mezi řádky.
Také nelze vkládat mezery (viz komentář výše). Šířka kategorií odpovídá počtu závodníků.

**Nezapomeňte nastavit interval!** Ten je bohužel pro všechny kategorie stejný (taky bude opraveno).

Losovací algoritmus respektuje, že nestartují dva lidé ze stejného klubu v kategorii za sebou. Lze to ale zajistit pouze v případě, když $n_{klub.max}\le \frac{n_{celk}}{2}$, kde $n_{klub.max}$ je počet závodníků nejpočetnějšího klubu v kategorii a $n_{celk}$ je celkový počet závodníků v kategorii.

Když jste spokojeni, klikněte na **Losovat!**. Startovka se nalosuje, ale okno se nezavře. Lze přepnout na okno startovky v pozadí a zkontrolovat si, jestli se vám losování líbi, nebo jestli budete losovat znovu (např. s přehozenými kategoriemi). Potom můžete okno losování zavřít.

## Startovní čísla

Po kliknutí na tlačítko **Startovní čísla** se otevře dialog pro přiřazení startovních čísel vybraným kategoriím.

![](img/startnosetup.png)

Zaškrtněte kategorie, kterým chcete přiřadit startovní čísla. Klikněte na tlačítko **Přiřadit startovní čísla**. Startovní čísla se přiřadí všem závodníkům v zaškrtnutých kategoriích.

Startovní čísla se přiřazují abecedně nejdříve podle kategorií, potom podle jména.

Výsledek nastavení výše:

![](img/startnoresult.png)