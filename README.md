# Integrace Zásilkovny pro SimpleShop

Tato integrace přidá do vašeho SimpleShop formuláře možnost výběru pobočky Zásilkovny včetně Z-Boxů. Zákazník klikne na tlačítko, vybere pobočku na mapě a adresa se automaticky vyplní do formuláře.

![Ukázka integrace](https://github.com/mediatoring/simpleshop-zasilkovna/blob/main/ukazka.png?raw=true)

*Vychází z původního projektu [MiliusCZ/simpleshop-zasilkovna](https://github.com/MiliusCZ/simpleshop-zasilkovna) s vylepšeními pro mobilní zařízení a podporou Z-Boxů.*

---

## Co budete potřebovat

1. **SimpleShop účet** – [www.simpleshop.cz](https://www.simpleshop.cz/?utm=dwso3bv)
2. **Zásilkovna účet** – [www.zasilkovna.cz](https://www.zasilkovna.cz) (sekce Klientská sekce → Nastavení → API integrace)
3. **API klíč ze Zásilkovny** – najdete ho v klientské sekci Zásilkovny

---

## Nastavení krok za krokem

### Krok 1: Vytvořte dopravní varianty v SimpleShop

V úpravě produktu přejděte do sekce **Doplňkový prodej** a vytvořte položky pro různé způsoby dopravy. Jedna z nich bude Zásilkovna.

![Nastavení doplňkového prodeje](https://github.com/mediatoring/simpleshop-zasilkovna/blob/main/doplnkovy%20prodej.png?raw=true)

---

### Krok 2: Přidejte dvě formulářová pole

V sekci **Formulář** při úpravě produktu vytvořte dvě nová pole typu **Jednořádkový text**:

| Název pole | Povinné? | Účel |
|------------|----------|------|
| **Adresa zásilkovny** | Ano | Zobrazí se zákazníkovi s názvem vybrané pobočky |
| **IDPacketa** | Ano | Pole pro ID pobočky (potřebné pro export) |

![Vlastní pole ve formuláři](https://github.com/mediatoring/simpleshop-zasilkovna/blob/main/vlastn%C3%AD%20pole.png?raw=true)

---

### Krok 3: Zjistěte hodnoty pro konfiguraci

Toto je nejdůležitější krok. Potřebujete zjistit několik hodnot z HTML kódu vašeho formuláře.

#### Jak na to:

1. **Otevřete náhled** vašeho prodejního formuláře (ne editaci, ale skutečný náhled pro zákazníky)

2. **Otevřete vývojářské nástroje** – klikněte pravým tlačítkem kamkoliv na stránku a zvolte **Prozkoumat** (nebo stiskněte klávesu F12)

3. **Najděte pole "Adresa zásilkovny"**:
   - V nástroji klikněte na ikonku šipky vlevo nahoře (nebo Ctrl+Shift+C)
   - Klikněte na textové pole vedle "Adresa zásilkovny"
   - V kódu uvidíte něco jako:
   ```html
   <input type="text" name="payment[-::gCkPEMAO::value]" ...>
   ```
   - Hodnota v `name="..."` je váš **inputName** → `payment[-::gCkPEMAO::value]`
   - Hned vedle bude skryté pole:
   ```html
   <input type="hidden" name="payment[-::gCkPEMAO::name]" ...>
   ```
   - Toto je váš **hiddenFieldName** → `payment[-::gCkPEMAO::name]`

4. **Najděte pole "IDPacketa"** stejným způsobem:
   - Klikněte na pole IDPacketa
   - Najděte `name="payment[-::xSlAEs7f::value]"` nebo podobné
   - Toto je váš **idPacketaFieldName** → `payment[-::xSlAEs7f::value]`

5. **Najděte selektor dopravy**:
   - Klikněte na přepínač/checkbox u položky "Zásilkovna" v sekci Doprava
   - V kódu najděte něco jako:
   ```html
   <input type="checkbox" name="payment[items::1::input::0::key]" value="0" ...>
   ```
   - Hodnota v `name="..."` je váš **transportSelectorName** → `payment[items::1::input::0::key]`
   - Hodnota v `value="..."` je váš **zasilkovnaValue** → `0`

#### Příklad nalezených hodnot:

```
inputName = 'payment[-::gCkPEMAO::value]'
hiddenFieldName = 'payment[-::gCkPEMAO::name]'
idPacketaFieldName = 'payment[-::xSlAEs7f::value]'
transportSelectorName = 'payment[items::1::input::0::key]'
zasilkovnaValue = '0'
```

> **Důležité:** Vaše hodnoty budou jiné! Ty podivné kódy jako `gCkPEMAO` generuje SimpleShop náhodně pro každé pole.

---

### Krok 4: Vložte kód do SimpleShop

1. V úpravě produktu přejděte do záložky **Ostatní**
2. Najděte pole **JS, CSS a jiné kódy**
3. Vložte následující kód a upravte konfigurační sekci podle vašich hodnot:

```html
<style>
/* Responzivní styly pro mobilní zařízení */
@media (max-width: 768px) {
    #packeta-widget-frame {
        width: 100% !important;
        height: 100% !important;
        position: fixed !important;
        top: 0 !important;
        left: 0 !important;
        bottom: 0 !important;
        right: 0 !important;
        z-index: 9999 !important;
        border-radius: 0 !important;
    }
    
    #packeta-widget-frame iframe {
        width: 100% !important;
        height: 100% !important;
    }
    
    .packeta-widget-search {
        font-size: 16px !important;
        padding: 10px !important;
        margin: 10px !important;
    }
    
    .packeta-widget-button {
        font-size: 16px !important;
        padding: 12px 20px !important;
        margin: 5px !important;
    }
}

/* Styling tlačítka pro výběr pobočky */
.packeta-selector-open {
    background-color: #39b54a;
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    transition: background-color 0.3s ease;
}

.packeta-selector-open:hover {
    background-color: #2d8f3a;
}

/* Skrytí pole IDPacketa - zákazník ho nemusí vidět */
.tr.ssItemID-xSlAEs7f {
    display: none !important;
}
</style>

<script type="text/javascript">
    /* ========================================
       KONFIGURACE - UPRAVTE PODLE VAŠEHO FORMULÁŘE
       ======================================== */
    
    // Pole "Adresa zásilkovny" - najděte v HTML: name="payment[-::XXXXX::value]"
    var inputName = 'payment[-::gCkPEMAO::value]';
    
    // Skryté pole "Adresa zásilkovny" - najděte v HTML: name="payment[-::XXXXX::name]"
    var hiddenFieldName = 'payment[-::gCkPEMAO::name]';
    
    // Pole "IDPacketa" - najděte v HTML: name="payment[-::XXXXX::value]"
    var idPacketaFieldName = 'payment[-::xSlAEs7f::value]';
    
    // Selektor dopravy - najděte v HTML u checkboxu Zásilkovny: name="payment[items::X::input::Y::key]"
    var transportSelectorName = 'payment[items::1::input::0::key]';
    
    // Hodnota pro Zásilkovnu - najděte v HTML u checkboxu Zásilkovny: value="X"
    var zasilkovnaValue = '0';
    
    // Váš API klíč ze Zásilkovny (Klientská sekce → Nastavení → API integrace)
    var apiKey = 'YOURAPIKEY';
    
    /* ========================================
       KONEC KONFIGURACE - ZBYTEK NEMĚŇTE
       ======================================== */

    function initZasilkovna() {
        var zasilkovnaInput = document.querySelector("input[name='" + inputName + "']");
        var zasilkovnaHidden = document.querySelector("input[name='" + hiddenFieldName + "']");
        var idPacketaInput = document.querySelector("input[name='" + idPacketaFieldName + "']");

        // Čekání na načtení formuláře
        if (!zasilkovnaInput || !zasilkovnaHidden || !idPacketaInput) {
            setTimeout(initZasilkovna, 500);
            return;
        }

        var zasilkovnaParent = zasilkovnaInput.parentNode.parentNode;

        // Vytvoření tlačítka pro výběr pobočky
        var selectZasilkovnaButton = document.createElement('button');
        selectZasilkovnaButton.textContent = 'Vybrat pobočku';
        selectZasilkovnaButton.setAttribute('class', 'packeta-selector-open');
        selectZasilkovnaButton.setAttribute('type', 'button');

        // Přidání tlačítka do formuláře
        zasilkovnaInput.parentNode.insertBefore(selectZasilkovnaButton, zasilkovnaInput);
        zasilkovnaInput.setAttribute('class', 'packeta-selector-branch-name');
        idPacketaInput.setAttribute('class', 'packeta-selector-branch-id');
        zasilkovnaInput.setAttribute('readonly', 'readonly');
        zasilkovnaInput.parentNode.style.display = 'flex';

        // Najdeme checkbox "Chci zadat jiné dodací údaje" a jeho rodičovský blok
        var deliveryDifferentCheckbox = document.querySelector("input.deliveryIsDifferent[type='checkbox']");
        var deliveryDifferentWrapper = deliveryDifferentCheckbox ? deliveryDifferentCheckbox.closest('.table-wrapper') : null;

        // Logika zobrazení/skrytí pole podle výběru dopravy
        var showHideZasilkovna = function(value) {
            var isZasilkovna = value === zasilkovnaValue;
            var state = isZasilkovna ? 'block' : 'none';
            zasilkovnaParent.style.display = state;
            zasilkovnaInput.value = isZasilkovna ? '' : 'N/A';
            idPacketaInput.value = isZasilkovna ? '' : 'N/A';
            
            // Skryjeme blok "Chci zadat jiné dodací údaje" pro Zásilkovnu
            if (deliveryDifferentWrapper) {
                deliveryDifferentWrapper.style.display = isZasilkovna ? 'none' : 'block';
                if (isZasilkovna && deliveryDifferentCheckbox.checked) {
                    deliveryDifferentCheckbox.checked = false;
                    deliveryDifferentCheckbox.dispatchEvent(new Event('change'));
                }
            }
        }

        // Přidání event listenerů na výběr dopravy
        var transportSelectors = document.querySelectorAll("input[name='" + transportSelectorName + "']");
        for (var i = 0; i < transportSelectors.length; i++) {
            transportSelectors[i].addEventListener('change', function() {
                showHideZasilkovna(this.value);
            });
            // Počáteční stav při načtení stránky
            if (transportSelectors[i].checked) {
                showHideZasilkovna(transportSelectors[i].value);
            } else if ((transportSelectors[i].value === zasilkovnaValue) && !transportSelectors[i].checked) {
                zasilkovnaParent.style.display = 'none';
            }
        }

        // Inicializace Packeta widgetu
        setTimeout(initPacketaWidget, 500);
    }

    // Spuštění po načtení stránky
    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', function() {
            setTimeout(initZasilkovna, 1000);
        });
    } else {
        setTimeout(initZasilkovna, 1000);
    }
</script>

<script>
    // Konfigurace Packeta Widget v6
    var packetaOptions = {
        language: 'cs',
        country: 'cz',
        vendors: [
            {
                country: 'cz',
                group: ''
            },
            {
                country: 'cz',
                group: 'zbox'
            }
        ]
    };
    
    function initPacketaWidget() {
        var buttons = document.querySelectorAll('.packeta-selector-open');
        var branchNameInput = document.querySelector('.packeta-selector-branch-name');
        var branchIdInput = document.querySelector('.packeta-selector-branch-id');
        
        if (!buttons.length || !branchNameInput || !branchIdInput) {
            setTimeout(initPacketaWidget, 500);
            return;
        }
        
        buttons.forEach(function(button) {
            button.addEventListener('click', function() {
                if (typeof Packeta !== 'undefined' && Packeta.Widget) {
                    Packeta.Widget.pick(apiKey, function(point) {
                        if (point) {
                            branchNameInput.value = point.name;
                            branchIdInput.value = point.id;
                        }
                    }, packetaOptions);
                }
            });
        });
    }
</script>

<script src="https://widget.packeta.com/v6/www/js/library.js"></script>
```

---

### Krok 5: Upravte CSS pro skrytí pole IDPacketa

V CSS části kódu najděte tento řádek:

```css
.tr.ssItemID-xSlAEs7f {
    display: none !important;
}
```

Změňte `xSlAEs7f` na kód vašeho pole IDPacketa. Tento kód najdete v HTML – hledejte `class="... ssItemID-XXXXX ..."` u řádku s polem IDPacketa.

---

### Krok 6: Otestujte

1. Uložte změny v SimpleShop
2. Otevřete náhled formuláře
3. Zkuste vybrat pobočku Zásilkovny
4. Proveďte testovací objednávku
5. Zkontrolujte, že se v objednávce objeví adresa i ID pobočky

---

## Řešení problémů

### Widget se neotevře po kliknutí na tlačítko

- Zkontrolujte, že máte správný API klíč ze Zásilkovny
- Otevřete konzoli prohlížeče (F12 → Console) a hledejte chybové hlášky

### Pole se nezobrazuje / nezobrazuje se tlačítko

- Zkontrolujte, že hodnoty `inputName`, `hiddenFieldName` a `idPacketaFieldName` odpovídají vašemu formuláři
- Ujistěte se, že jste hodnoty zkopírovali včetně apostrofů

### Po výběru pobočky se nevyplní adresa

- Zkontrolujte konzoli prohlížeče pro chyby
- Ověřte, že máte správný `transportSelectorName` a `zasilkovnaValue`

### Pole IDPacketa je stále viditelné

- Upravte CSS selektor `.tr.ssItemID-xSlAEs7f` – nahraďte `xSlAEs7f` kódem vašeho pole

### Jak zjistím, jestli se hodnoty ukládají správně?

V konzoli prohlížeče (F12) po výběru pobočky napište:
```javascript
document.querySelector('.packeta-selector-branch-name').value
document.querySelector('.packeta-selector-branch-id').value
```

---

## Co tato integrace umožňuje a co ne

**Umožňuje:**
- Výběr pobočky Zásilkovny včetně Z-Boxů
- Uložení adresy a ID pobočky do objednávky
- Responzivní zobrazení na mobilních zařízeních

**Neumožňuje:**
- Automatické vytvoření zásilky v systému Zásilkovny

Pro vytvoření zásilky v Zásilkovně máte tyto možnosti:

1. **Ruční zadání** – v administraci Zásilkovny vytvoříte zásilku ručně s použitím ID pobočky z objednávky
2. **CSV import** – exportujete objednávky ze SimpleShop do CSV a importujete do Zásilkovny

### Automatický systém pro přenos zásilek

Pokud máte zájem o **plně automatický systém**, který přenáší data z objednávek do Zásilkovny automaticky v okamžiku vytvoření objednávky, kontaktujte nás na **[podpora@webklient.cz](mailto:podpora@webklient.cz)**.

**Ceník automatického systému:**
- Instalace: **7 000 Kč** (jednorázově)
- Měsíční poplatek: **399 Kč**

---

## Technická podpora

Pokud potřebujete pomoc s nastavením, obraťte se na [www.mediatoring.cz](https://www.mediatoring.cz).

---

## Licence

Tento kód můžete volně používat, upravovat a šířit. Při sdílení prosím uveďte odkaz na původní repozitář.
