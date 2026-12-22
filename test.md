%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Arial, sans-serif","fontSize":"16px","lineColor":"#5B6B7F","edgeLabelBackground":"#FFFFFF","clusterBkg":"#FAFCFF","clusterBorder":"#C5D0DE"},"flowchart":{"nodeSpacing":40,"rankSpacing":55}}}%%
flowchart LR
    subgraph DATA["1 · FABRIC prepares the access rights"]
        S1[("<b>Bronze and Silver</b><br/>Cleaned extracts")]
        G2[("<b>Gold: report link</b><br/>Report → right")]
        G1[("<b>Gold: data scope</b><br/>Person + right → DGs")]
        S1 --> G2
        S1 --> G1
    end

    subgraph APP["2 · JAVA APP builds the key"]
        U(["👤 <b>Person Z</b><br/>opens the report"])
        L["<b>Find the right</b><br/>Report → 1235"]
        K["<b>Build the key</b><br/>1235#35;28171"]
        U --> L --> K
    end

    subgraph PBI["3 · POWER BI filters the data"]
        R["🔒 <b>RLS rule</b><br/>Key → DEFIS, REFOR"]
        V(["📊 <b>Z sees only</b><br/>DEFIS and REFOR"])
        R --> V
    end

    G2 -.->|"which right?"| L
    G1 -.->|"which DGs?"| R
    K ==>|"key"| R

    classDef done fill:#E3F4E8,stroke:#2E8B57,stroke-width:2px,color:#12392A
    classDef next fill:#FFF1DC,stroke:#E08A1E,stroke-width:2px,color:#4A2C05
    classDef later fill:#EEF1F5,stroke:#8593A6,stroke-width:2px,color:#2B3644
    class S1,G1,G2 done
    class R,V next
    class U,L,K later
