# Fuzzy Logika pro Prahování Obrazu (Image Thresholding)

Tento semestrální projekt se zabývá aplikací **Fuzzy logiky** k určení optimálního prahu (threshold) pro **segmentaci digitálních obrázků**. Aplikace demonstruje, jak lze využít neostrou logiku k robustnějšímu a flexibilnějšímu rozhodování v systémech rozpoznávání obrazu.

---

## Teoretický Základ: Fuzzy Logika

**Fuzzy logika** je forma mnohočetné logiky, kde pravdivostní hodnoty proměnných mohou být jakékoli reálné číslo v intervalu $\langle 0, 1 \rangle$, nikoli pouze binární (pravda/nepravda). Tato metoda slouží k matematické reprezentaci **neurčitosti a nejistoty** při rozhodování.

* **Základní koncept:** Funkce členství (Membership Function), která definuje stupeň příslušnosti vstupní hodnoty k určité fuzzy množině.
* **Implementace:** Používá se pomocí **Fuzzy pravidel** (if-then výroky), které vyjadřují vztahy mezi vstupními a výstupními proměnnými.
* **Využití:** Široce se používá v řídicích systémech, expertních systémech a v kombinaci s neuronovými sítěmi.

---

## Praktická Část: Segmentace Obrázku

Aplikace slouží k **segmentaci obrázků**, tedy k rozdělení obrazu na různé části (popředí a pozadí) na základě určitých kritérií, což je užitečné pro počítačové vidění a analýzu.

### Princip Fungování

Uživatel načte obrázek a aplikace provede segmentaci pomocí prahování (thresholding). Po načtení se zobrazí **histogram** obrázku, který ukazuje distribuci intenzity pixelů. Následně se aplikuje Fuzzy logika pro doporučení fuzzy prahu.

### Kroky Algoritmu

1.  **Načtení obrázku:** Výběr obrázku ze souborového systému.
2.  **Zobrazení histogramu:** Vizualizace distribuce intenzit pixelů.
3.  **Fuzzy logika - Výpočet fuzzy prahu:**
    * **Definice fuzzy množin:** Nízká, Střední a Vysoká intenzita pixelů.
    * **Fuzzy pravidla:** Definují, jak se práh vypočítá na základě příslušnosti pixelů k fuzzy množinám.
    * **Výpočet:** Fuzzy práh je vypočítán jako **průměr intenzit pixelů** v obraze.
4.  **Zobrazení Fuzzy prahu:** Vypočtená hodnota se zobrazí uživateli.
5.  **Segmentace:** Uživatel zadá (nebo použije navrhovaný) práh. Pixely s intenzitou nad prahem se považují za objekty zájmu (popředí).
6.  **Zobrazení a Uložení:** Zobrazení segmentovaného výsledku a možnost jeho uložení.

### Aplikovaná Fuzzy Logika

#### 1. Definice Fuzzy Množin Intenzity
* **Nízká intenzita:** Tmavé oblasti.
* **Střední intenzita:** Středně světlé oblasti.
* **Vysoká intenzita:** Světlé oblasti.

#### 2. Fuzzy Pravidla (pro nastavení prahu)
* **Pravidlo 1:** Větší podíl nízké intenzity $\implies$ **zvýšení** fuzzy prahu.
* **Pravidlo 2:** Větší podíl vysoké intenzity $\implies$ **snížení** fuzzy prahu.
* **Pravidlo 3:** Vyvážený podíl intenzit $\implies$ fuzzy práh **zůstává stabilní**.

#### 3. Kódování Fuzzy Prahu

V implementaci je fuzzy práh určen jako **průměr intenzit** všech pixelů v obraze.

```python
def calculate_fuzzy_threshold(self, intensity, num_pixels_low, num_pixels_medium,
 num_pixels_high):
 # Celková intenzita všech pixelů
 total_intensity = np.sum(intensity) 
 # Celkový počet pixelů
 total_pixels = len(intensity) 
 # Výpočet fuzzy prahu jako průměr
 fuzzy_threshold = total_intensity / total_pixels 
 return fuzzy_threshold
