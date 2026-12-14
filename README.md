# Nástroje OSVČ

Poradce pro české OSVČ (živnostníky) v Claude. Pomáhá vybrat fakturační program, daně, podnikatelský účet, automatizaci nebo AI nástroj. Vychází ze srovnání a návodů na [nastrojeosvc.cz](https://www.nastrojeosvc.cz), uvádí ceny v korunách a vždy odkáže na konkrétní článek. **Není daňový poradce.**

A Czech guide for sole traders: invoicing tools, taxes, business bank accounts, automation and AI, based on comparisons published at nastrojeosvc.cz. Always cites the source article. This is a practical overview, not tax or legal advice.

## Co plugin dělá

Po instalaci Claude použije skill **nastroje-osvc**, když se ptáte na nástroje nebo termíny pro české OSVČ. Znalosti jsou statické soubory ve složce `skills/nastroje-osvc/references/` (snímek webu z 7. 12. 2026). Plugin neobsahuje server, účet ani konektor.

## Partnerské (affiliate) odkazy

**Odpovědi tohoto pluginu obsahují partnerské (affiliate) odkazy.** Když Claude doporučí vyzkoušet nástroj, použije stejný odkaz jako web nastrojeosvc.cz. U těchto nástrojů jde o affiliate odkaz: Vyfakturuj, iDoklad, Taxorio, Make, Claude, Živnostník.art a SimpleShop. Pokud se přes takový odkaz zaregistrujete nebo nakoupíte, provozovatel webu Nástroje OSVČ může dostat provizi. Cena pro vás se nemění. Odkazy na Fakturoid, FakturaGo a Doklad.ai partnerské nejsou.

Kde se odkazy objevují: v odpovědích Claude, když doporučuje konkrétní nástroj. Claude u takového odkazu v odpovědi krátce uvede, že jde o partnerský odkaz webu Nástroje OSVČ. Affiliate vztah neovlivňuje hodnocení ani pořadí nástrojů a za umístění v odpovědích nikdo neplatí: doporučení se řídí jen vaší situací. Celé prohlášení: https://www.nastrojeosvc.cz/affiliate-prohlaseni

**Affiliate links (English):** Answers from this plugin contain affiliate links. When Claude recommends trying a tool, it uses the same link as nastrojeosvc.cz: affiliate links for Vyfakturuj, iDoklad, Taxorio, Make, Claude, Živnostník.art and SimpleShop. If you sign up or buy through them, the site owner may earn a commission; your price does not change. Links to Fakturoid, FakturaGo and Doklad.ai are not affiliate links. No position in the answers is paid for: recommendations depend only on your situation. Claude states in the answer when a link is a partner link. Disclosure: https://www.nastrojeosvc.cz/affiliate-prohlaseni

## Jak ho použít

Nainstalujte plugin z [adresáře Claude](https://claude.ai/directory) (účty Pro, Max, Ultra, Team nebo Enterprise) a zeptejte se například:

1. Jaký fakturační program se mi hodí jako začínající OSVČ?
2. Kolik je paušální daň na rok 2027 a do kdy se přihlásit?
3. ChatGPT, Gemini, nebo Claude — co se vyplatí v korunách?
4. Musím mít podnikatelský účet a která banka je zdarma?

Funguje v chatu na claude.ai, v Cowork i v Claude Code.

Zatímco čekáte na zařazení do adresáře, nebo pokud používáte jen Claude Code, můžete si přidat tento repozitář jako vlastní marketplace a nainstalovat plugin příkazy:

```text
/plugin marketplace add Priba14/nastroje-osvc
/plugin install nastroje-osvc@nastroje-osvc
```

## Data

Plugin **neodesílá žádná data** na servery Nástroje OSVČ ani na jiné služby. Nesbírá účty, neukládá konverzace a nemá vzdálený MCP server. Znalosti jsou jen soubory uvnitř pluginu. Pokud Claude pro ověření otevře aktuální článek na nastrojeosvc.cz, jde o běžné prohlížení webu v rámci konverzace, ne o odesílání dat tímto pluginem.

Zásady ochrany osobních údajů webu: https://www.nastrojeosvc.cz/zasady-ochrany-osobnich-udaju

## Údržba znalostí

Ceny a termíny ve složce `references/` je potřeba aktualizovat, když se změní na webu. Po úpravě zvýšte `version` v `.claude-plugin/plugin.json` a změny pushněte na sledovanou větev.

## Podpora

Provozovatel: David Příbaň, info@nastrojeosvc.cz  
O webu: https://www.nastrojeosvc.cz/o-webu
