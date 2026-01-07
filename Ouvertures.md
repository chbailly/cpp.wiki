```mermaid


graph TD
    Start
    e4
    d4
    e5
    Nf3
    Nf3_[Nf3]
    Nf3__[Nf3<br/>Réti]
    Nc6
    Bc4
    Bc5[Bc5<br/>Italienne]
    Bb5
    a6[a6<br/>Espagnole]
    c4__[c4<br>Anglaise]
    d4_[d4]
    d4__[d4]
    d4___[d4]
    d4____[d4]
    a6_[a6<br/>Sicilienne Najdorf]
    d5[d5<br/>defense francaise]
    d5_[d5<br/>Caro-Kann]
    d5__[d5]
    d6_[d6]
    Nf6_[Nf6]
    Nc3_[Nc3]
    Nc3__[Nc3]
    g6[g6<br/>Pirc]
    c4[c4<br/>Gambit Dame]
    c6_[c6<br/>Slave]
    Bg7[Bg7<br/>Indienne du roi]
    Nf6__[Nf6]
    c4_[c4]
    g6_[g6]
    Bb4[Bb4<br/>Indienne Nimzo]
    Nc3___[Nc3]
    e6_[e6]

    Start --> e4
    Start --> d4____
    e4 --> e5
    e5 --> Nf3
    Nf3 --> Nc6
    Nc6 --> Bc4
    Bc4 --> Bc5

    Nc6 --> Bb5
    Bb5 --> a6

    e4 --> c5
    c5 --> Nf3_
    Nf3_ --> d6
    d6 --> d4_
    d4_ --> cxd4
    cxd4 --> Nxd4
    Nxd4 --> Nf6
    Nf6 --> Nc3
    Nc3 --> a6_

    e4 --> e6
    e6 --> d4
    d4 --> d5

    e4 --> c6
    c6 --> d4__
    d4__ --> d5_

    e4 --> d6_
    d6_ --> d4___
    d4___ --> Nf6_
    Nf6_ --> Nc3_
    Nc3_ --> g6

    d4____ --> d5__
    d5__ --> c4

    c4 --> c6_

    d4____ --> Nf6__
    Nf6__ --> c4_
    c4_ --> g6_
    g6_ --> Nc3__
    Nc3__ --> Bg7
    
    c4_ --> e6_
    e6_ --> Nc3___
    Nc3___ --> Bb4

    Start --> c4__
    Start --> Nf3__

classDef black fill:#000000,color:#ffffff,stroke:#ffffff,stroke-width:1px;
class e5,c5,Bg7,d5__,c6_,d6,d6_,Nf6_,Nf6__,g6,g6_,e6,e6_,d5,d5_,c6,cxd4,Nf6,a6_,Nc6,Bc5,a6,Bb4 black;
```