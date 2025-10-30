# FHE Crypto Market Simulator

> Simulátor kryptotržnice s plně homomorfním šifrováním (FHE) pro decentralizovaný obchod s daty

## 🎯 O projektu

FHE Crypto Market Simulator je revoluční platforma založená na blockchainu, která umožňuje uživatelům bezpečně prodávat a kupovat šifrované informace přímo v blockchainu. Pomocí technologie plně homomorfního šifrování (FHE) od společnosti Zama zajišťuje tento projekt, že citlivé informace zůstávají šifrované v celém procesu transakce, což poskytuje nebývalé soukromí a bezpečnost pro digitální výměnu informací.

### 🌟 Klíčové funkce

- **🔐 End-to-End Šifrování**: Informace zůstávají šifrované v blockchainu pomocí technologie Zama FHE
- **💰 Decentralizovaný Obchod**: Přímý peer-to-peer obchod s informacemi bez zprostředkovatelů
- **🛡️ Ochrana Soukromí**: Zero-knowledge přístup k šifrovanému obsahu až do udělení oprávnění
- **⚡ Automatické Platby**: Smart kontrakty spravované platby s automatickým rozdělením prostředků
- **🎯 Granulární Řízení Přístupu**: Řízení přístupu kontrolované vlastníkem pro každou položku informace
- **📱 Uživatelsky Přívětivé Rozhraní**: Intuitivní frontend založený na Reactu s integrací peněženky

## 🏗️ Architektura

### Vrstva Smart Kontraktů
- **InfoTrade.sol**: Hlavní kontrakt spravující ukládání informací, žádosti o přístup a platby
- **FHE Integrace**: Zama FHEVM pro ukládání šifrovaných adres a řízení přístupu
- **Access Control Lists (ACL)**: Granulární správa oprávnění pro šifrovaná data

### Frontend Vrstva
- **React + TypeScript**: Moderní vývoj frontendu s typovou kontrolou
- **Vite**: Rychlé vývojové a build nástroje
- **RainbowKit + Wagmi**: Bezproblémové připojení peněženky a Web3 integrace
- **Zama Relayer SDK**: Schopnosti šifrování a dešifrování na straně klienta

### Vrstva Šifrování
- **Zama FHE**: Plně homomorfní šifrování pro soukromí v blockchainu
- **Šifrované Adresy**: Cílové adresy šifrované a uložené v blockchainu
- **Dešifrování na Straně Klienta**: Uživatelsky řízené dešifrování s privátními klíči

## 🛠️ Technologický Stack

### Blockchain & Smart Kontrakty
- **Ethereum**: Hlavní blockchainová síť (podporován Sepolia testnet)
- **Solidity ^0.8.24**: Jazyk pro vývoj smart kontraktů
- **Hardhat**: Vývojové prostředí a testovací framework
- **Zama FHEVM**: Virtuální stroj pro plně homomorfní šifrování
- **OpenZeppelin**: Bezpečné knihovny smart kontraktů

### Vývoj Frontendu
- **React 19.1.1**: Knihovna pro uživatelské rozhraní
- **TypeScript**: Vývoj TypeScriptu s typovou kontrolou
- **Vite**: Nová generace nástrojů pro frontend
- **Ethers.js 6.15.0**: Knihovna Ethereum pro interakci s blockchainem
- **Viem**: Knihovna Ethereum zaměřená na TypeScript
- **RainbowKit**: Rozhraní pro připojení peněženky
- **Wagmi**: React hooky pro Ethereum

### Šifrování & Soukromí
- **Zama FHE**: Technologie plně homomorfního šifrování
- **@zama-fhe/relayer-sdk**: SDK pro šifrování na straně klienta
- **Vlastní XOR Šifrování**: Další vrstva ochrany informací

### Vývojové Nástroje
- **npm**: Správa balíčků
- **ESLint**: Kontrola kvality a kódu
- **Prettier**: Formátování kódu
- **TypeChain**: TypeScript vazby pro smart kontrakty

## 🔧 Instalace & Nastavení

### Požadavky

- **Node.js 20+**: Požadováno pro vývojové prostředí
- **npm 7.0.0+**: Správce balíčků
- **MetaMask**: Rozšíření prohlížeče pro peněženku
- **Git**: Systém pro správu verzí

### 1. Klonování Repozitáře

```bash
git clone https://github.com/your-username/InfoTrade.git
cd InfoTrade
```

### 2. Instalace Závislostí

```bash
# Instalace závislostí kontraktu
npm install

# Instalace závislostí frontendu
cd app
npm install
cd ..
```

### 3. Konfigurace Prostředí

Vytvořte soubor `.env` v kořenovém adresáři:

```env
# Konfigurace Ethereum Sítě
PRIVATE_KEY=your_private_key_here
INFURA_API_KEY=your_infura_api_key
ETHERSCAN_API_KEY=your_etherscan_api_key

# Nasazení Kontraktu
DEPLOYER_PRIVATE_KEY=your_deployer_private_key

# URL Sítě
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_INFURA_KEY
MAINNET_RPC_URL=https://mainnet.infura.io/v3/YOUR_INFURA_KEY
```

### 4. Kompilace Smart Kontraktů

```bash
npm run compile
```

### 5. Spuštění Testů

```bash
# Lokální testy
npm test

# Testy na Sepolia testnetu
npm run test:sepolia
```

### 6. Nasazení Kontraktů

```bash
# Nasazení na Sepolia testnet
npx hardhat deploy --network sepolia

# Nasazení na lokální síť
npx hardhat deploy --network localhost
```

### 7. Spuštění Vývojového Serveru Frontendu

```bash
cd app
npm run dev
```

Aplikace bude k dispozici na `http://localhost:5173`

## 📋 Průvodce Použitím

### Pro Prodávající Informace

1. **Připojení Peněženky**: Použijte MetaMask nebo kompatibilní peněženku pro připojení
2. **Uložení Informací**:
   - Zadejte název a obsah informace
   - Poskytněte cílovou adresu pro šifrované ukládání
   - Odešlete transakci (informace se zašifrují v blockchainu)
3. **Správa Žádostí**:
   - Zkontrolujte žádosti o přístup od kupujících
   - Schvalte nebo odmítněte žádosti
   - Automaticky přijměte platby po schválení

### Pro Kupující Informace

1. **Procházení Tržiště**: Zobrazte dostupné šifrované položky informací
2. **Žádost o Přístup**:
   - Zaplaťte 0.001 ETH za každou žádost o přístup
   - Odešlete žádost vlastníkovi informace
3. **Přístup k Informacím**:
   - Počkejte na schválení vlastníkem
   - Dešifrujte informace pomocí technologie Zama FHE
   - Zobrazte dešifrovaný obsah bezpečně

### Klíčové Workflow

#### Workflow Ukládání Informací
```
Vstup Uživatele → Šifrování Frontendu → Ukládání Smart Kontraktu → Šifrovaná Data v Blockchainu
```

#### Workflow Žádosti o Přístup
```
Platba → Odeslání Žádosti → Kontrola Vlastníkem → Schválení/Odmitnutí → Rozdělení Prostředků
```

#### Workflow Dešifrování Informací
```
Udělený Přístup → Dešifrování Zama FHE → Zpracování na Straně Klienta → Zobrazení Obsahu
```

## 🎯 Hlavní Funkčnost

### Správa Informací
- **Šifrované Ukládání**: Všechny informace uložené s FHE šifrováním
- **Sledování Vlastnictví**: Jasné záznamy vlastnictví pro každou položku informace
- **Řízení Přístupu**: Granulární oprávnění spravované smart kontrakty

### Platební Systém
- **Fixní Ceny**: 0.001 ETH za žádost o přístup
- **Automatické Rozdělení**: Smart kontrakt zpracovává všechny platby
- **Mechanismus Vrácení**: Automatické vrácení prostředků za odmítnuté žádosti

### Funkce Soukromí
- **Procházení Zero-Knowledge**: Zobrazení metadat bez přístupu k obsahu
- **Šifrované Adresy**: Cílové adresy šifrované pomocí FHE
- **Dešifrování na Straně Klienta**: Uživatelsky řízený proces dešifrování

## 🔒 Bezpečnostní Funkce

### Bezpečnost Smart Kontraktů
- **Access Modifiers**: Správné kontrolní mechanismy pro funkce
- **Validace Vstupů**: Komplexní validace parametrů
- **Ochrana před Reentrancy**: Bezpečné mechanismy přenosu prostředků
- **Logování Událostí**: Komplexní auditní záznam

### Bezpečnost Šifrování
- **Technologie FHE**: Kvantově odolné šifrování
- **Správa Klíčů**: Bezpečné generování a ukládání klíčů
- **Access Control Lists**: Oprávnění vynucená blockchainem

### Bezpečnost Frontendu
- **Typová Bezpečnost**: TypeScript pro kontrolu chyb v době kompilace
- **Integrace Peněženky**: Bezpečné protokoly připojení peněženky
- **Sanitizace Vstupů**: Ochrana před škodlivými vstupy

## 🚀 Výhody & Přínosy

### Pro Uživatele
- **Soukromí**: Informace zůstávají šifrované až do explicitního přístupu
- **Bezpečnost**: Bezpečnost založená na blockchainu s automatizací smart kontraktů
- **Transparentnost**: Všechny transakce a oprávnění zaznamenané v blockchainu
- **Decentralizace**: Žádná centrální autorita kontrolující přístup k informacím

### Pro Vývojáře
- **Moderní Stack**: Nejnovější technologie React, TypeScript a Ethereum
- **Integrace FHE**: Implementace pokročilé technologie soukromí
- **Rozšiřitelnost**: Modulární architektura pro snadné přidávání funkcí
- **Dobře Zdokumentováno**: Komplexní dokumentace a komentáře v kódu

### Pro Ekosystém
- **Inovace**: Průkopník v tržištích informací založených na FHE
- **Open Source**: Plně open source pro komunitní vývoj
- **Standardy**: Dodržování osvědčených postupů pro DeFi a soukromí

## 📁 Struktura Projektu

```
InfoTrade/
├── contracts/               # Zdrojové soubory smart kontraktů
│   └── InfoTrade.sol       # Hlavní InfoTrade kontrakt
├── deploy/                 # Skripty pro nasazení
├── tasks/                  # Vlastní Hardhat úlohy
├── test/                   # Testovací soubory
├── app/                    # Frontend React aplikace
│   ├── src/
│   │   ├── components/     # React komponenty
│   │   ├── hooks/          # Vlastní React hooky
│   │   ├── config/         # Konfigurační soubory
│   │   └── styles/         # CSS styly
│   └── package.json        # Závislosti frontendu
├── docs/                   # Dokumentace
├── hardhat.config.ts       # Konfigurace Hardhat
└── package.json            # Závislosti backendu a skripty
```

## 📜 Dostupné Skripty

### Backend (Kořenový Adresář)

| Skript             | Popis                              |
| ------------------ | ---------------------------------- |
| `npm run compile`  | Zkompilovat všechny smart kontrakty|
| `npm run test`     | Spustit testy smart kontraktů      |
| `npm run test:sepolia` | Spustit testy na Sepolia testnetu|
| `npm run coverage` | Vygenerovat zprávu o pokrytí testů|
| `npm run lint`     | Spustit kontrolu kódu              |
| `npm run clean`    | Vyčistit build artefakty           |

### Frontend (Adresář app/)

| Skript             | Popis                          |
| ------------------ | ------------------------------ |
| `npm run dev`      | Spustit vývojový server        |
| `npm run build`    | Sestavit pro produkci          |
| `npm run preview`  | Náhled produkční build         |
| `npm run lint`     | Spustit ESLint kontroly        |

## 📄 Licence

Tento projekt je licencován pod licencí MIT - viz soubor [LICENSE](LICENSE) pro podrobnosti.

## 🙏 Poděkování

- **Tým Zama**: Za revoluční technologii FHE
- **OpenZeppelin**: Za bezpečné standardy smart kontraktů
- **Ethereum Foundation**: Za infrastrukturu blockchainu
- **Tým React**: Za frontend framework
- **Tým Hardhat**: Za vývojové prostředí

## 🔗 Odkazy

- **Web**: [https://infotrade.io](https://infotrade.io)
- **Dokumentace**: [https://docs.infotrade.io](https://docs.infotrade.io)
- **GitHub**: [https://github.com/infotrade/infotrade](https://github.com/infotrade/infotrade)
- **Demo**: [https://demo.infotrade.io](https://demo.infotrade.io)

---

**FHE Crypto Market Simulator** - Demokratizace výměny informací prostřednictvím blockchainové technologie a pokročilé kryptografie.

*Vytvořeno s ❤️ týmem FHE Crypto Market Simulator*

