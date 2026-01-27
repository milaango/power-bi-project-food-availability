# Projekt z Power BI: dostupnost potravin široké veřejnosti

Jedná se o druhý projekt v rámci Datové akademie od ENGETO.

## O projektu

Tento projekt navazuje na projekt z SQL a je zaměřen na vizualizaci datasetu týkajícího se dostupnosti potravin široké veřejnosti pomocí nástroje Power BI.

## Zadání projektu

Úkolem byla vizualizace datasetu z interní databáze obsahující data vycházející z Portálu otevřených dat ČR (případně z vlastních materiálů založených na těchto datech) s následujícími požadavky:
* rozsah 2-5 stran
* minimální počet vizuálů: 5
* filtrování pomocí průřezů
* interaktivní prvky - záložky, navigace po stránkách, odkazy na webové stránky
* propojení alespoň dvou datových tabulek
* vytvoření hierarchie (nepovinné)
* vytvoření alespoň 1 míry a 1 kalkulovaného sloupce
* grafická úprava použitých vizuálů, volba správného typu vizuálu a vizuální atraktivita reportu

## Řešení projektu

Výsledný report `report_ma.pbix` se skládá z
úvodní stránky a tří dashboardů.

### 1. dashboard: Životní úroveň v ČR

Srovnání vybraných ekonomických ukazatelů v rámci sledovaného období (2007-2018).

* Ekonomické trendy: Srovnání vývoje HDP, průměrných mezd a cen potravin v čase.
* Rozdílová analýza: Porovnání tempa růstu mezd vůči růstu cen.

### 2. dashboard: Cena a dostupnost konkrétních potravin

Srovnání cen  a dostupnosti konkrétních potravin za sledované období (2007-2018).

* Ceny: Vývoj cen konkrétních potravin v čase a jak se lišily napříč kraji ČR.
* Dostupnost: Množství dané potraviny zakoupitelné za průměrnou mzdu v konkrétním odvětví a regionu.

### 3. dashboard: Evropský kontext

Socioekonomické srovnání  České republiky v rámci Evropy na základě srovnání bohatství vs. nerovnost.

* Bohatství reprezentováno ukazatelem HDP per capita (HDP / populace)
* Nerovnost vyjádřena GINI koeficientem (čím vyšší GINI, tím vyšší nerovnost).
