```mermaid

flowchart TB
    subgraph "User Wallet"
        BW["Bitcoin Wallet<br/>LaserEyesUnisat/etc"]
    end

    subgraph "SSR"
        FE["SSR"]
        SI["SIWB Identity Library<br/>Needs rewrite in rust"]
    end

    subgraph "Internet Computer"
        SIWB["IC-SIWB Provider Canister</br>(Need to deploy this on mainnet)"]
        YI["Yral Identity Canister"]
    end

    subgraph "Metadata Server"
        API["API Endpoints"]
        AUTH["Auth Module"]
        BTC_AUTH["Bitcoin Auth Handler"]
        JWT["JWT Verification"]
        RS["Redis Storage"]
    end

    BW -->|"Connect (1)"| FE
    FE -->|"Request Message (2)"| SIWB
    SIWB -->|"Return SIWB Message (3)"| FE
    FE -->|"Sign Message (4)"| BW
    BW -->|"Return Signature (5)"| FE
    FE -->|"Login with Signature (6)"| SIWB
    SIWB -->|"Generate Delegation (7)"| FE
    FE -->|"Request BTC JWT (8)<br/>NEW"| BTC_AUTH
    BTC_AUTH -->|"Verify with SIWB (9)"| SIWB
    BTC_AUTH -->|"Issue JWT (10)"| FE
    FE -->|"API Calls with JWT (11)"| API
    API -->|"Verify JWT (12)"| JWT
    JWT -->|"Authorize (13)"| RS
    FE -->|"Connects to"| YI
```