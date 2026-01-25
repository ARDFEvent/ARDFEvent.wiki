Zobrazuje výsledky.

![](img/results.png)

## Ovládací prvky

1. **Exportovat** - Exportuje výsledky do vybraného formátu. Při výběru formátu HTML se otevře náhledové okno (viz [[Náhled HTML]]).
2. **Spustit webový server** - Spouští webový server. (viz kapitola [Webový server](#webový-server))
3. **Změna hlášení** - Změní hlášení na webovém serveru. (viz kapitola [Webový server](#webový-server))

- **Tabulka výsledků** - Hlavní zobrazení výsledků.

## Výsledky

Řídí se pravidly ROB.

Kódy statusů (pracuje se na sjednocení v rámci AROB, zatím není implementováno):

| Kód ARDFEvent | Kód návrh AROB | Význam                 |
|---------------|----------------|------------------------|
| OK            | OK             | V pořádku, hodnocen    |
| OVT           | PL             | Po limitě              |
| DNF           | ND             | Nevycíloval/nedokončil |
| DSQ           | DSK            | Diskvalifikován        |
| MP            | NH             | Chybějící ražení       |
| DNS           | NS             | Nevystartoval          |


## Webový server

Funkcionalitu webového serveru použijete když:
- chcete umožnit závodníkům sledovat výsledky online přes webový prohlížeč, ale nemáte v cíli přístup k internetu (ROBisu),
- chcete zobrazovat výsledky na velké obrazovce v cíli.

Pro spuštění webového serveru musíte nejprve zjistit lokální IP adresu rozhraní, přes které budou přistupovat závodníci.

Linux/macOS:
```shell
ip addr # je nutné zvolit správné rozhraní (např. wlan0, eth0, en0, ...), určitě ne lo
```

Windows:
1. Otevřete **Nastavení**.
2. Přejděte do **Síť a Internet**.
3. Vyberte Wi-Fi nebo Ethernet (podle toho, jestli budou závodníci přistupovat přes Wi-Fi nebo Ethernet).
4. Vyberte připojenou síť.
5. Klepněte na část Vlastnosti.
6. V seznamu naleznete IP adresu.

Po zjištění IP adresy klikněte na tlačítko **Spustit webový server**. Otevře se dialog, kde zadáte zjištěnou IP adresu. Jestliže je adresa správná, zobrazí se zeleně `Status: Aktivní`, je-li neplatná zůstane červěně `Status: Neaktivní`.

Samozřejmě je nutné povolit ARDFEvent ve firewallu. To najdete v dokumentaci vašeho firewallu. Používá se port 8000 TCP.

### Závodníci

Po spuštění webového serveru mohou pořadatelé (resp. displeje s výsledky) přistupovat k výsledkům přes webový prohlížeč na adrese `http://<IP_ADRESA>:8000`, kde `<IP_ADRESA>` je IP adresa, kterou jste zadali při spuštění serveru.

Takto vypadá rozhraní pro závodníky:

![](img/online_runner.png)
![](img/online_runner2.png)

### Pořadatelé

Po spuštění webového serveru mohou závodníci přistupovat k výsledkům přes webový prohlížeč na adrese `http://<IP_ADRESA>:8000/org/setup.html`, kde `<IP_ADRESA>` je IP adresa, kterou jste zadali při spuštění serveru.

Po otevření vyberete kategorie, které chcete zobrazit a klikněte na **Nastartovat**. _Více kategorií vyberete stlačením a klikáním Ctrl._

Takto vypadá rozhraní pro pořadatele:

![](img/online_org.png)

### Hlášení

Webový server umožňuje měnit hlášení, které se zobrazuje závodníkům. Může sloužit například pro oznámení odjezdů autobusů.

Po kliknutí na tlačítko **Změna hlášení** se otevře dialog pro změnu hlášení na webovém serveru.

![](img/ann_change.png)

Hlášení zrušíte tím, že necháte pole prázdné.

Hlášení se zobrazuje takto:

![](img/ann_org.png)
Zobrazuje se vždy po zobrazení všech kategorií.

![](img/ann_pub_1.png)
![](img/ann_pub_2.png)


### Příklad použití
![](img/webserverdia.png)

Vzorový diagram použití webového serveru.

Do pole IP adresa v tomto případě zadáte IP Ethernetu (192.168.1.23).


