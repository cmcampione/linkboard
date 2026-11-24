# Architettura dei service

Per ogni service sono mostrati separatamente i **consumer** che lo utilizzano e le **dipendenze** che utilizza.

## LinkStore

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Home["HomePage"]
        Settings["SettingsPage"]
        Backup["LinkBackupService"]
    end

    Store["LinkStore\nNgRx SignalStore"]

    subgraph Dependencies["Dipendenze"]
        Repository["LINK_REPOSITORY"]
        RxInterop["toObservable"]
        NgRx["@ngrx/signals"]
        RxJS["RxJS"]
    end

    Home -->|"legge/modifica link"| Store
    Settings -->|"salva/rimuove/sposta link"| Store
    Backup -->|"replaceAll/legge link"| Store

    Store --> Repository
    Store --> RxInterop
    Store --> NgRx
    Store --> RxJS

    subgraph External["Effetti esterni"]
        Persistence["Repository configurato"]
    end

    Repository --> Persistence
```

**Responsabilita:** stato reattivo dei link, revisioni di persistenza, serializzazione delle modifiche e gestione degli errori.

## LocalStorageLinkRepository

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Store["LinkStore"]
        Bootstrap["main.ts\nselezione locale"]
    end

    Local["LocalStorageLinkRepository"]

    subgraph Dependencies["Dipendenze"]
        SavedLink["SavedLink"]
        TuyaTypes["isTuyaConfiguration"]
        JSON["JSON"]
    end

    subgraph External["Dipendenza esterna"]
        Storage["browser localStorage"]
    end

    Bootstrap -->|"provider predefinito"| Local
    Store -->|"load/save"| Local
    Local --> SavedLink
    Local --> TuyaTypes
    Local --> JSON
    Local -->|"chiave linkboard.links"| Storage
```

**Responsabilita:** caricamento e salvataggio dei link in `localStorage`.

## RestLinkRepository

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Store["LinkStore"]
        Bootstrap["main.ts\nlinkPersistence = rest"]
    end

    Rest["RestLinkRepository"]

    subgraph Dependencies["Dipendenze"]
        Http["HttpClient"]
        ApiUrl["LINKS_API_URL"]
        TuyaTypes["isTuyaConfiguration"]
        RxJS["firstValueFrom"]
    end

    subgraph External["Servizio esterno"]
        Backend["Backend REST"]
    end

    Bootstrap -->|"useClass RestLinkRepository"| Rest
    Bootstrap -->|"fornisce URL API"| ApiUrl
    Store -->|"load/save"| Rest
    Rest --> Http
    Rest --> ApiUrl
    Rest --> TuyaTypes
    Rest --> RxJS
    Rest -->|"GET /api/links"| Backend
    Rest -->|"PUT /api/links"| Backend
```

**Responsabilita:** persistenza remota dei link con `GET` e `PUT`.

## LinkBackupService

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Settings["SettingsPage"]
    end

    Backup["LinkBackupService"]

    subgraph Dependencies["Dipendenze"]
        Store["LinkStore"]
        TuyaTypes["isTuyaConfiguration"]
        TextEncoder["TextEncoder"]
    end

    subgraph External["Dipendenze esterne"]
        JsonFile["File JSON 10 MB"]
        CryptoApi["atob"]
    end

    Settings -->|"create/serialize/import"| Backup
    Backup --> Store
    Backup --> TuyaTypes
    Backup --> TextEncoder
    Backup -->|"unione/sostituzione"| JsonFile
    Backup -->|"validazione immagine"| CryptoApi
```

**Responsabilita:** creazione, validazione, serializzazione e importazione/esportazione dei backup.

## DetailedDiagnosticsSettingsService

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Home["HomePage"]
        Settings["SettingsPage"]
        Tuya["TuyaService"]
    end

    Diagnostics["DetailedDiagnosticsSettingsService"]

    subgraph Dependencies["Dipendenze"]
        AngularSignal["Angular signal"]
    end

    subgraph External["Dipendenza esterna"]
        Storage["browser localStorage"]
    end

    Home -->|"legge/usa enabled()"| Diagnostics
    Settings -->|"setEnabled()"| Diagnostics
    Tuya -->|"abilita raccolta diagnostica"| Diagnostics
    Diagnostics --> AngularSignal
    Diagnostics -->|"linkboard.detailedDiagnosticsEnabled"| Storage
```

**Responsabilita:** preferenza persistente per la diagnostica HTTP/Tuya.

## LinkNfcService

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Home["HomePage"]
        Settings["SettingsPage"]
    end

    Nfc["LinkNfcService"]

    subgraph Dependencies["Dipendenze"]
        Native["NativeNfcLaunchService"]
        WebApi["NDEFReader Web API"]
        TextCodec["TextEncoder/TextDecoder"]
        Capacitor["Capacitor.getPlatform"]
    end

    subgraph External["Sistemi esterni"]
        Browser["Browser PWA HTTPS"]
        Tag["Tag NDEF"]
    end

    Home -->|"startScanning/isSupported"| Nfc
    Settings -->|"associateLink/isSupported"| Nfc
    Nfc --> Native
    Nfc --> WebApi
    Nfc --> TextCodec
    Nfc --> Capacitor
    WebApi --> Browser
    Browser --> Tag
    Native -->|"Android nativo"| Tag
```

**Responsabilita:** astrazione dell'associazione e lettura NFC tra PWA Web NFC e app Android.

## NativeNfcLaunchService

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Home["HomePage"]
        LinkNfc["LinkNfcService"]
        Tuya["TuyaService"]
    end

    Native["NativeNfcLaunchService"]

    subgraph Dependencies["Dipendenze"]
        Capacitor["Capacitor"]
        CapHttp["CapacitorHttp"]
        PluginRegistry["registerPlugin"]
    end

    subgraph External["Dipendenze native"]
        NfcPlugin["NfcLaunchPlugin Android"]
        AndroidOS["Android NFC/Intent"]
        HttpTransport["Trasporto HTTP Android"]
    end

    Home -->|"ascolta NFC/GET HTTP"| Native
    LinkNfc -->|"scrittura NFC"| Native
    Tuya -->|"HTTP Tuya nativo"| Native
    Native --> Capacitor
    Native --> CapHttp
    Native --> PluginRegistry
    PluginRegistry --> NfcPlugin
    NfcPlugin --> AndroidOS
    CapHttp --> HttpTransport
```

**Responsabilita:** bridge verso NFC nativo Android e chiamate HTTP senza CORS browser.

## TuyaService

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Home["HomePage"]
    end

    Tuya["TuyaService"]

    subgraph Dependencies["Dipendenze"]
        Http["HttpClient"]
        Native["NativeNfcLaunchService"]
        Diagnostics["DetailedDiagnosticsSettingsService"]
        TuyaTypes["TUYA_REGIONS"]
        Crypto["Web Crypto HMAC-SHA256"]
        RxJS["firstValueFrom/timeout"]
    end

    subgraph External["Servizi esterni"]
        TuyaApi["API regionali Tuya"]
    end

    Home -->|"execute(link, timeout)"| Tuya
    Tuya --> Http
    Tuya --> Native
    Tuya --> Diagnostics
    Tuya --> TuyaTypes
    Tuya --> Crypto
    Tuya --> RxJS
    Tuya -->|"GET token"| TuyaApi
    Tuya -->|"POST comando firmato"| TuyaApi
```

**Responsabilita:** autenticazione Tuya, firma delle richieste, invio comando e raccolta diagnostica.

## HomePage

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Router["Angular Router"]
    end

    Home["HomePage"]

    subgraph Dependencies["Dipendenze"]
        Store["LinkStore"]
        Http["HttpClient"]
        Nfc["LinkNfcService"]
        Native["NativeNfcLaunchService"]
        Tuya["TuyaService"]
        Diagnostics["DetailedDiagnosticsSettingsService"]
        Ionic["Ionic/ionicons"]
    end

    subgraph External["Sistemi esterni"]
        Endpoints["Endpoint HTTP"]
        TuyaApi["API Tuya"]
        NfcReader["Web NFC/Android NFC"]
    end

    Router -->|"route / e /home"| Home
    Home --> Store
    Home --> Http
    Home --> Nfc
    Home --> Native
    Home --> Tuya
    Home --> Diagnostics
    Home --> Ionic
    Http --> Endpoints
    Tuya --> TuyaApi
    Nfc --> NfcReader
    Native --> NfcReader
```

**Responsabilita:** elenco e ricerca link, chiamate HTTP/Tuya, NFC, esiti e diagnostica.

## SettingsPage

```mermaid
flowchart LR
    subgraph Consumers["Consumer"]
        Router["Angular Router"]
    end

    Settings["SettingsPage"]

    subgraph Dependencies["Dipendenze"]
        Store["LinkStore"]
        Nfc["LinkNfcService"]
        Backup["LinkBackupService"]
        Diagnostics["DetailedDiagnosticsSettingsService"]
        Capacitor["Capacitor/Filesystem/Share"]
        Ionic["Ionic/ionicons"]
    end

    subgraph External["Sistemi esterni"]
        Storage["localStorage"]
        BackupFile["File JSON"]
        Tag["Tag NFC"]
    end

    Router -->|"route /settings"| Settings
    Settings --> Store
    Settings --> Nfc
    Settings --> Backup
    Settings --> Diagnostics
    Settings --> Capacitor
    Settings --> Ionic
    Store --> Storage
    Backup --> BackupFile
    Nfc --> Tag
```

**Responsabilita:** configurazione dei link, immagini, Tuya, NFC, backup, import/export e diagnostica.
