
-------------------------------------------------------------

# czesc TAKTYCZNA

### mapa 
    mapa ma prowincje i max wymiar to 8x8 = 64 
    zaleznosci od wielkosci landy moga byc 
        tiny    20
        small   30
        average 40
        large   50
        huge    60
    mapa tworzona jest losowo, a cala reszta to BLANK pola
    prowincja ma duzy obaszr jakies 60x60 pixeli bo wiele info trzeba tam dawac 
    zajmuje to wtedy cala karte 480x480

### co to jest w prowincji 
    mapa bitwy na prowincji  
    bogactwo 
    rasa 
    lokacje (max 8) ale trzeba je odkryc
        lokacje maja swoje mapy oddzielne        

### parametry prowincji 
    rodzaj terenu 
    rasa 
    populacja poziom 1-10
    bogactwa (iron, wood, gems)
    budynki (max 3)
    lokacje (max 8)
    bohaterowie 
    straznicy (max 1)

### bogactwa w prowincij 
    iron w hills            
    game w lesie
    oil na pustyni 
    gems w swamp 
    wheat w plains

### province TAX mechanics
    baza jest teren 
    modyfikator za rase 
    modyfikator za poziom rozwoju prowincji
    modyfikator za budynki prowincji (max 3 zbudowane przez ludzi)
    modyfikator za bogactwa w prowincji (aka civ 2)
    modyfikator za technologie gracza
    modyfikator za eventy prowincji
    modyfikator za straznikow w prowcji

### province terrain type and move cost 
    plains      1
    hills       3    
    forest      2
    swamp       4
    desert      2
    tundra      2
    mountains - nie da sie chodzic 
    sea - nie da sie chodzic, ale mozna plywac statkiem

### jak dziala lokacje / eventy z eador 
    na poczatku mapy w kazdej prowincji losowane sa eventy 
    one sie odpalaja jak ktos wchodzi do prowincji 
    eventow moze byc 0 lub 1-2-3
    event to okienko dialogowe z opcjami 

### province levels 
    poziom prowincji jest opisany jako FLOAT np 1.23
    poziomy                 TAX     SIZE    POP
        0   empty           0%      0%      0          
        1   colony          10%     10%     50
        2   small village   20%     20%     125
        3   village         30%     30%     250
        4   large village   40%     40%     500
        5   small town      60%     50%     1k
        6   town            80%     60%     2k
        7   large town      100%    70%     4k
        8   small city      120%    80%     8k
        9   city            150%    90%     16k
        10  large city      180%    100%    32k
        11  metropolis      220%    100%    64k
    
    bazowo przyrost działa w % na ture czyli rosnie o np 0.02
    bazowo jest 2% ale niektore rasy maja wolniej szybciej 
    granary daje +2%
    niektory teren daje +%
    niektore surowce daja +%
    niektore eventy moga dac +%

### province GROWTH mechanics 
    bazowy jest na rase 
    modyfikator za teren 
    budynek moze zmienic 
    event moze zmienic 
    technologia moze zmienic 
    surowiec moze zmienic
    lokacja / event moze zmienic

### global tax level ?
    low         kasa 50%, morale +1
    medium      kasa 100%, morale 0
    high        kasa 150%, morale -2

### co mozna robic w prowincji ? 
    dochod z prowincji 
    populacja rosnie powoli 
    mozna zbudowac 3 budynki 
    moga byc jakies bogactwa 
    moga byc jakies lokacje
    mozna zbudowac straznikow

### surowce w grze na poziomie taktycznym
    GOLD    - podstawowy surowiec
    MANA    - kupowanie jednostek magicznych i uzywanie czarow
    TECH    - kupowanie jednostek technoloficznych i budowanie wynalazkow


### co wplywa na dochod z prowincji ?
    teren prowincji daje bazowy dochod
    bogactwa (moze byc jakies bogactwo w prowincji)
    budynki w prowincji
    wielkosc populacji od 1 do 10 daje modyfikator
    rasa ktora zamieszkuje modyfikator
    lokacje w prowincji 

### hero w grze
    kupujesz HERO ktory jest kontenerem dla armi i przy okazji jednostka
    co ma hero  
        items       3 sloty active + 3 w plecaku        
        units       od 3 do 15 jednostek (w sumie z hero to 16)
        spells      od 0 do 6 czarow, mozna uzywac wielokrotnie
        schemas     od 0 do 6 schematow, mozna uzywac wielokrotnie
        skills      od 0 do 6 umiejetnosci, mozna uzywac wielokrotnie

### jak dzialaja items
    item ma katergori swoja
        MELEE 
        RANGED 
        MAGIC
        LIGHT ARMOUR
        HEAVY ARMOUR
        MISC
        ORDER
        VEHICLE
        GADGET

    hero ma 3 sloty na itemy + 3 itemy w plecaku do noszenia 
    rozni heros maja rozne 3 sloty np 
        WARRIOR    MELEE / HV ARMOUR / MISC
        SCOUT      RANGED / LT ARMOUR / MISC
        MAGE       MAGIC / MISC / MISC
        COMMANDER  ORDER / LT ARMOUR / MISC
        BARBARIAN  MELEE / MELEE / MISC
        CLERIC     MAGIC / HV ARMOUR / MISC
        PILOT      VEHICLE / MISC / MISC 
        ENGINEER   GADGET / GADGET / MISC

### jak dziala magia
    mozna uzywac w trakcie bitwy (battle)
        wybierz jednostke i uzyj czaru
        placisz mana (koszt czaru) i stamina (akcja)
    mozna uzywac na mapie glownej (overall)
        wybierz prowincje i uzyj czaru

### jak dzialaja schematy
    schemat pozwala na budowanie z roznych rzeczy nowych rzeczy
    usprawnienie budynkow, jednostek, przedmiotow
    budowanie budunkow, jednostek, przedmiotow
    projekty cywilnie na mapie glownej

### Building in province 
    granary     przyspiesza przyrost naturalny    
    stable      ??
    farms       dochod z plains 
    mine        dochod z hills
    sawmill     dochod z forest
    temple      poprawia morale w prowincji  
    barracks    budowa jednostek w prowincji 
    store       dostep do przedmiotow w prowincji
    tower       dostep do czarow w prowincji
    fort        zdolnosci obronne 
    marketplace dochod niezaleznie od terenu ale maly
    shipyard    mozliwosc wyplywania z prowincji na morze 
    monument    generuje mane 
    output      pole widzenia z prowincji 2 pola

### budowanie jednostek
    na poziomie strategicznym gracz musi miec technologie
    odpowiednie ilosci surowow w skarcbu (gold, mana, tech)
    wyzsze poziomy jednostek sa odblokowywane technologia
    w prowincji musi byc budynek i HERO 

### jak dziala straznicy (guards)
    w kazdej prowincji mozna kupic straznikow
    w prowincji moze byc tylko jeden straznik
    straznik to grupa jednostek ktore maja bronic prowincji 
    definicja straznikow jest w yamlu i maja staly sklad per straznik
    jesli w prowincji nie ma hero to straznicy sa zawsze na miejscu
    jeli nie ma hero i nie ma straznikow to prowincja jest pusta
    nie ma pojedycznych jednostek w prowincji, tylko straznik
    nie mozna wiec kupowac jednostek w prowincji bez hero

### jak dziala obronnosc prowincji 
    co jest dostepne do obrony prowincji
        straznicy 
        mury (budynek)
            brak 
            palisada 
            mur kamienny
        wieze (budynek)
            brak 
            wieza strzelnicza 
            wieza magii
            wieza artyleryjska
        hero i jego jednostki

### exploracja prowincji jak EADOR 
    czy to jest woogle potrzebne ?
    


### jak dziala action points na poziomie taktycznym
    gracz ma np 5 akcji na ture
        budowa budunku lub jego upgrde          1
        ruch bohatera (dowolna ilosc pol)       1
        rzucanie czarow na mapie                1
        uzywanie schematow na mapie             1
        wynajecie straznikow w prowincji        1
    co nie kosztuje punktow akcji 
        kupowanie przedmiotow bohatera
        kupowanie jednostek bohatera

### cele misji na poziomie taktycznym moze byc
    czy to zawsze musi byc pokonanie przeciwnikow ? 
    domination, kill all enemies
    capture the flag (province) 
    find treasure (item)
    survive for N turns

    jesli cele sa zrealizowane to misja sie konczy, wracamy do glownego ekranu i gracz dostaje nagrode
        WISDOM na wykonanie misji (jednorazowo)
        INCOME staly co ture z danej prowincji

### czy prowincja moze miec wiele terenow ?
    generalnie prowincja jako tako ma jedna mape battle
    lokacje ktore sa w prowincji (do 8) moga miec swoje mapy ze swoimi terenami np lochy
    nie ma przelaczania sie pomiedzy dwoma mapami w trakcie prowincji / w trakcie bitwy 