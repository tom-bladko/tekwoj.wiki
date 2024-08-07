# nowe podejscie 

-------------------------------------------------------------

# battlescape to bitwa jak eador 
    plansza zbudowana z 12x12 battle tiles
    tiles sa pogrupowane w bloki o wymiarze 4x4 (map block)
    jedno pole to 40 pixeli
    jednostka zajmuje 1 pole
    mapa generowana jest z 3x3 map blockow, ktore moga byc obracane
    mapa jest FIXED, nie ma przesuwania
    atakujacy zaczyna po lewej, obronca po prawej

### map blocks for battle
    jeden block to 4x4 tiles 
    jest problem z przesuwaniem tego automatyznie z uwagi na HEX

### jak dziala inicjatywa
    # inititiwa bohatera wpywa na to kto zaczyna pierwszy   
    # jesli to samo to zaczyna atakujacy

### jak dziala formacja
    armia gracza ma ustawione jednostki w formacji na panelu 4x4
    max jest 16 jednostek czyli HERO + 15 jednostek
    to pole w bloku 3x3 jest uzyte podczas bitwy z ktorego atakowal grcz

### battle unit stats 
    atak        - damage ataku 
    range       - zasieg ataku, 0 wrecz
    ammo        - ilosc atakow w trakcie jednej bitwy
    defense     - pancerz na fizyka
    resistance  - pancerz na magie
    hit point   - zycie 
    energy      - do specjalnych umiejetnosci, biegania, czarow 
    morale      - do utraty tury lub dodatkowego ruchu 
    sight       - zasieg widzenia na mapie taktycznej bitwy 
    cover       - umiejtnosc ukrywania sie przed sight przeciwnika 

### battle sight / cover  
    jednostka odkrywa pola wkolo siebie na bazie prostego checku SIGHT 
    teren nie wplywa na to 
    jesli przeciwna jednostka nie ma COVER to poprostu ja zobaczysz
    jesli przeciwna jednostka ma cover to Twoje jednostki maja trudniej o COVER ja zobaczyc 
    
    jak teren wplywa na SIGHT COVER 
        forest +1 to cover

    walka z jednostka ktorej nie widziales konczy sie AMBUSH 
        w trakcie ambush jednostka zaskoczona nie walczy 
        traci dodatkowo 5 morale    
    
### battle terrain impact on stats 
    plains 
        1 stamina to move 
    forest 
        3 move cost 
        +2 defense ranged  
        2 stamina to move 
        +1 cover 
    hills 
        2 move cost 
        +1 range 
        +1 sight
        +1 defense
        2 stamina to move 
    swamp 
        4 move cost 
        2 stamina to move 
        -1 defense 

### battle unit energy  
    bazowe per jednostka 
    20% na ture sie odnawia jesli jednostka nic nie robi (REST)
    niektore czynnosci wymagaja staminy np atak, ruch po ciezkim terenie, czary, umiejetnosci
    jednostka bez energi nie wykona tych operacji i musi odpoczac

### battle morale 
    1 na ture sie odnawia 
    jesli dostaje rane to trace -1
    jesli jednostka obok umiera -2
    jesli zniszcze wroga +2
    jesli bohater umiera -5
    bazowe 10 
    wszystko 5 i ponizej to taka szansa na utrate tury 
    wszytstko 15 i powyzej to taka szansa na dodatkowu tuch w tej turze 
    w przypadku morale spada do 0 jednostka zaczyna uciekac w swoja strone 
    nie moze byc ujemne

### battle unit skills  
    large shield        +3 do defense na ranged attack
    heavy attack        uderzenie w przeciwnika na 3 tury zmniejsza jego defense o 1
    first strike        jednostka najpierw pierwsza walczy 
    long range          nie moze walczyc w melee 
    charge              dodatkowy atak za ruch przed atakiem 
    collect ammo        tyle potrafi odzyskac za darmo amunicji na ture 
    heal                potrafi naprawiac sojusznicza jednostke pole obok na N zycia 
    wound               jednostka traci zycie az do wyleczenia 
    poisoned            jednostka jest zatruta i traci 1 punkt zycia przez N tur 
    
### battle melee attack 
    special attacks from attacker 
        thrown attack od rzucanych broni 
        touch attack od czegos tam 
        breath attack od potworow
    standard attack jednoczesnie 
        chyba ze first strike albo negate first strike
    napastnik atakuje z ATAK - DEFENSE obroncy i to zabiera HP
    obronca atakuje z ATAK - DEFENSE napastnika i to zabiera HP 
    gra ma uproszczenie ze kazda jednostka ma JEDEN atak 
    do walki potrzebne jest 
        ammo -> jesli ammo bylo wieksze od zera 
        stamina -> musi byc powyzej 1 
    kazda walka konsumuje 1 staminy 
    
### battle range attack

    jednostki maja generalnie jeden atak
        ammo = 0 -> znaczy jednostka nie ma amunicji, nie skoncza sie jej ataki 
        ammo > 0 -> znaczy jednostka ma forme amunikacji, moga sie skonczyc jej ataki 
        ammo replenish -> skill ktory odnawia ammo jednostki na ture 
    
    attack -> obrazenia jakie jdnostka zadaje 
    defense -> obrona jakie ma na normalne ataki 
    resistance -> obrona jakie ma na czary i magiczne ataki
    range -> zasieg ataku 
        0 -> tylko walka wrecz, obie jednostki walcza rownoczesnie
            chyba ze ktos ma first strike i negate first strike 
            chyba ze ktos ma no retaliation
        > 0 -> zasiegowa, tylko strzela napastnik a obronca nic nie robi 
            chyba ze ktos ma always fire back 
    
### battle fog of war 
    gra ma mgle wojny podczas bitwy 
        nie widac nic 
        widac odkryty teren ale nie jednostki 
        
    jednostki maja standardowe pole widzenie 2 pola, 
    aryleria i takie specjalne maja 1 
    a niektore specjalne jakis scount moge miec 3 
    
    jednostki wroga moga miec ukrywanie sie

### units upgrades    
    system znany z battle of wesnoth
    jednostka zdobywa expa za bitwe i za to ze zyje 1 ture
    dostaje poziom i moze byc upgrdowana do lepszej jednoskti 
    nie ma opcji na jakies pojedyncze upgrady ktore rozrozniaja jednostki
    na wyzszych poziomach mozna kupowac od razu jednostki ktore sa lepsze 
    tierow jest powiedzmy 4-5
        L0 common np pesant
        L1 draft np bowman
        L2 regular np archer
        L3 veteran np master bowman, max klasycznego upgradu jednostek
        L4 elite -> to wyjatkowe jednostki zwykle np GENERAL
    peasant -> bowman -> archer -> master bowman
    poziom potrzeby do upgradu jednostki jest zalezny od typu jednostki
    madre jednostki potrzebuja mniej EXPA na awans
    jednostka moze byc upgradowac do tego co ma w drzewku rozwoju + gracz technologie

### kiedy mozna upgradowac jednostke 
    po bitwie, 
    musi miec odpowiednio XP 
    gracz musi miec technologie odkryta 
    w prowincji jest budynek ? 
    nie kosztuje to złota

### jednostki moga miec specjalne traits losowe  
    slower      -1 speed
    faster      +1 speed
    stupid      +20% XP needed to advnace
    smart       -20% XP needed to advance

### battle unit examples  
    militia 
        10 live, 4 atak, 0 zasieg, 0 pancerz, 0 ammo 
    procman 
        10 live, 4 atak, 3 zasieg, 0 pancerz, 18 ammo 
    lucznik 
        10 live, 5 atak, 5 zasieg, 0 pancerz, 7 ammo
    spearman
        16 live, 6 atak, 2 zasieg, 1 pancerz, 3 ammo 
    barbarian 
        12 live, 8 atak, 1 zasieg, 0 pancerz, 0 ammo, berserk        
    kusznik 
        12 live, 6 atak, 4 zasieg, 2 pancerz, 6 ammo 
    pikeman 
        18 live, 9 atak, 1 zasieg, 2 pancerz, 0 ammo, 1 speed, first strike 
    swordman 
        18 live, 8 atak, 0 zasieg, 3 pancerz, 0 ammo, 1 speed, large shield
    cavaleryman 
        30 live, 8 atak, 0 zasieg, 2 pancerz, 0 ammo, 4 speed, charge 2

### przykldowa mapa     
    mapa jest blokiem 4x4 i jest przesunieta jak HEX MAP
    jest problem z obracaniem takiej mapy
    _ _ F _
     _ F F W
    _ F F W
     _ B F _

### rodzaje terenow podczas bitwy
    water 
    plain 
    forest 
    mountain 
    swamp 
    hill 
    desert 
    snow 
    jungle 
    ------------------------- human made
    road            szybszy ruch ale gorsza obrona
    building        daje defense ale zmniejsza sight
    pallisade       daje bonus do obrony
    wall            daje duzy bonus do obrony
    tower           daje bonus do range duzy i ataku

### specjalne umiejetnosi bohatera przed bitwa
    odkryj cala mape (SIGHT)
    mapy nie odkrywaj ale pokazuj ze w polu jest KTOS (SENSE)
    zobacz wrogie jednostki w postai listy (SCOUT)
    zaskocz przeciwnika (AMBUSH) i traci morale / stamine 
    zatruj wode (POISON) i traci zycie

### poziomy bohaterow 
    to specjalny typ jednoskti ktory ma o wiele wieksze drzewko rozwoju i mozna kupic tylko poziom 1 i musi sie rozwijac np przez 5-6 tierow 
    bohater moze miec wiecej umiejetnosci niz zwykla jednostka 
    bohater zaczyna od poziomu L0
    przelicznik z eadora to mniej wiecej co 6 poziomow => upgrade
    L0 -> adventurer 
    L1 -> warrior, scout, mage, commander, pilot, engineer
    L2 -> veteran + wczesniej
    L3 -> knight, ranger, wizard, general
    L4 -> veteran + wczesniej
