# 업데이트 내역 · Updates

계속 테스트하면서 고치고 있습니다. 버전은 타이틀 화면 왼쪽 아래에 보입니다.
The game is still being tested and updated. The version is shown at the bottom left of the title screen.

## v0.16.0 — 2026-12-22

- 시작을 누르면 54초짜리 오프닝 영상이 나옵니다. 오른쪽 아래 '건너뛰기'나 Esc·Enter·스페이스로 언제든 넘길 수 있습니다. 데이터 절약 모드이거나 영상을 받지 못하면 바로 타이틀로 갑니다.
  A 54-second opening video now plays when you press Start. Skip it any time with the Skip button or Esc, Enter or Space. With data saver on, or if the video can't load, the game goes straight to the title.

## v0.15.0 — 2026-12-22

- 쌍검이 느리고 묵직해졌습니다. 왼칼과 오른칼 쿨이 각각 2초라 1초마다 번갈아 베고, 한 대 피해는 3배입니다(왼칼 2.4배, 오른칼 3.6배). 초당 피해는 전과 거의 같고, 베는 범위는 넓어졌습니다.
  The Dual Blades are slower and heavier. Each hand now has a 2-second cooldown, so you swing about once a second, and every hit deals 3× the damage (left 2.4×, right 3.6×). Damage per second is about the same, and both sweeps are wider.
- 박자는 한 대에 2씩 오르고 2초 동안 이어집니다.
  Each hit now builds 2 beats, and beats last 2 seconds.
- 칼 소리를 새로 만들었습니다. 휘두르면 바람 가르는 '훅', 금속 적은 '챙', 나머지 적은 둔탁한 '푹'.
  New blade sounds: a rush of wind on the swing, a steel clang on metal foes, and a dull thud on everything else.
- 쌍검 필살기의 원색 X자를 강철빛과 구리빛 칼자국으로 다시 그렸습니다. 겹박의 X자도 같은 그림으로 바꿨습니다.
  The Dual Blades ultimate has new art: steel and copper slashes replace the bright X. The trance cross uses it too.

## v0.14.4 — 2026-12-22

- 전설 효과 '한 칸 심장'이 최대 체력을 1로 만들던 것을 3분의 1로 줄이도록 바꿨습니다. 1.2초마다 피해 한 번을 막는 막은 그대로입니다.
  The Glass Heart legendary now cuts your max HP to a third instead of dropping it to 1. It still blocks one hit every 1.2 seconds.

## v0.14.3 — 2026-12-20

- 시즌 1 드럼 모드가 처음부터 켜져 있습니다. 끄려면 일시정지 → 옵션에서 누르세요(끈 설정은 기억합니다).
  Season 1 Drum Mode is now on by default. Turn it off from Pause → Options; your choice is remembered.

## v0.14.2 — 2026-12-20

- 마법사가 기술을 쓸 때 나던 호른 같은 '벙' 소리를 바꿨습니다. 이제 공기가 '툭' 터지고 어두운 바람에 수정 가루가 흩어지는 소리가 납니다. 드럼 모드에서는 박자에 맞춘 스플래시 심벌 '치잉'이 납니다.
  The Mage's skill cast no longer sounds like a low horn. It's now a soft burst of air with a dark rush and scattered crystal sparkle — and in Drum Mode, an on-beat splash cymbal.

## v0.14.1 — 2026-12-20

- 시즌 1 드럼 모드를 록 드럼으로 다시 만들었습니다. 펀치 있는 킥, '빡' 하는 스네어, 크게 울리는 탐, 넓은 크래시. 보스전에서는 라이드 벨이 박자를 잡습니다.
  Season 1 Drum Mode is now a rock kit: punchy kick, cracking snare, big toms and wide crashes, with a ride bell keeping time in boss fights.
- 방패는 킥 더블과 플로어탐, 쌍검은 스네어 롤과 플램, 마법사의 저주는 8분·16분 하이햇. 싸움이 이어지는 동안에는 빈 박을 작게 받쳐 리듬이 끊기지 않습니다.
  Shield plays double kicks and floor toms, Dual Blades roll and flam the snare, the Mage's curses tick the hi-hat. While a fight is on, soft fills keep the groove going between hits.

## v0.14.0 — 2026-12-20

- 새 옵션 '시즌 1 드럼 모드'(일시정지 → 옵션, 기본은 꺼짐). 켜면 1~10층에서 적을 치고 쓰러뜨리는 소리가 드럼 연주가 됩니다.
  New option: Season 1 Drum Mode (Pause → Options, off by default). On floors 1–10, every hit and kill becomes part of a drum groove.
  - 박자에 맞춰 1·3박은 킥, 2·4박은 스네어, 그 사이는 하이햇이 나서 아무렇게나 쳐도 비트가 됩니다.
    Hits snap to the beat — kick on 1 and 3, snare on 2 and 4, hi-hats in between — so even wild swings make a groove.
  - 작은 적은 밝은 림, 큰 적일수록 낮은 탐, 레어는 플로어 탐, 보스는 팀파니. 쇠붙이·뼈·가죽 같은 몸에 따라 울림도 다릅니다.
    Small foes ring bright, bigger ones drop to deeper toms, rares to floor toms, bosses to timpani — and metal, bone or hide each sound different.
  - 때리면 작게, 쓰러뜨리면 크게. 4·8킬은 탐 필인, 16킬마다 크래시.
    Hits are soft ghost notes, kills are accents. 4 and 8 kills roll a tom fill; every 16th crashes.
  - 방패는 묵직한 킥과 탐, 쌍검은 스네어 롤, 마법사의 저주는 하이햇과 셰이커.
    The Shield pounds kicks and toms, the Dual Blades roll the snare, the Mage's curses tick on hi-hat and shaker.
  - 드럼 모드에서는 배경음악을 조금 낮춰 영웅이 치는 드럼이 앞에 나옵니다.
    Music sits a little lower in Drum Mode so your drumming leads.

## v0.13.1 — 2026-12-20

- 시즌 2·3 장비의 체력 보너스를 크게 줄였습니다. v0.13.0에서는 가만히 서 있어도 쓰러지지 않을 만큼 단단했는데, 이제 보통 난이도 11층에서 쫄몹에게 여덟 대 안팎을 맞으면 쓰러집니다. 공격력은 그대로라 쫄몹은 여전히 서너 대에 잡힙니다.
  Season 2 and 3 gear gives much less health. In v0.13.0 you could stand still and never fall; now on Normal at floor 11, about eight hits from regular foes will take you down. Attack is unchanged, so regular foes still drop in three or four hits.

## v0.13.0 — 2026-12-20

- 시즌 2·3 장비가 적이 강해진 만큼 함께 강해집니다. 11층·21층에 들어서자마자 쓰러지던 일이 없어지고, 여신이 준 장비만으로도 쫄몹을 서너 대에 잡고 버틸 수 있습니다.
  Season 2 and 3 gear now grows with the enemies. You no longer drop the moment you reach floor 11 or 21 — the Goddess's starter gear takes down regular foes in three or four hits and lets you hold your ground.
- 쉬움 난이도를 시즌마다 같은 흐름으로 다시 맞췄습니다. 시즌의 1~5층은 그 시즌 장비만 걸쳐도 넘길 수 있고, 6~10층은 층마다 조금씩 세져 장비를 잘 맞출수록 유리합니다.
  Easy now follows the same arc in every season: floors 1–5 of a season are fine in any of that season's gear, and floors 6–10 ramp up so a well-chosen loadout pays off.
- 쌍검의 시즌 장비 추가 공격 보너스를 뺐습니다(이미 충분히 빨리 잡습니다).
  Removed the Dual Blades' extra attack bonus on season gear — they already cut through fast enough.

## v0.12.1 — 2026-12-20

- 마법사·쌍검사 필살기 때 화면 왼쪽 절반이 붉게 물들던 것을 고쳤습니다. 이제 화면 둘레에 영웅 색의 얇은 테가 고르게 둘러지고, 켜지는 순간 한 번 번쩍한 뒤 은은해집니다.
  Fixed the left half of the screen turning red during the Mage's and Dual Blades' ultimates. A thin frame in the hero's color now glows evenly around the screen, flashing once as it starts.
- 쌍검사가 적이 아닌 것(함정 등)을 받아치면 게임이 멈출 수 있던 것을 고쳤습니다.
  Fixed a rare freeze when the Dual Blades parried something that wasn't an enemy.

## v0.12.0 — 2026-12-20

- 마법사의 몸 장비에 수호 주문이 하나씩 붙습니다(등급에 따라 1~3번).
  The Mage's body armor now carries a ward, with 1–3 charges depending on its grade.
  - 얼음 갑옷: 붙어서 때리는 공격을 막고, 그 순간 주위로 얼음이 뻗어 적이 얼어붙습니다(보스는 느려지기만). 5초마다 하나씩 다시 찹니다. 투사체는 못 막습니다.
    Frost Armor: blocks a melee hit and freezes everything around you (bosses are only slowed). Recharges one every 5 s. Doesn't stop projectiles.
  - 방벽: 날아오는 투사체를 막아 쏜 적에게 저주 탄으로 되돌려 보냅니다. 10초마다 하나씩 다시 찹니다.
    Barrier: stops a projectile and sends it back at the shooter as a curse bolt. Recharges one every 10 s.
  - 연타나 여러 발이 한꺼번에 와도 한 번만 씁니다.
    A flurry of hits or a volley only uses one charge.
- 얼음 깨기: 얼어붙은 적에게 손짓하면 얼음이 깨지며 남은 저주 피해가 한꺼번에 터집니다.
  Shatter: Hex a frozen enemy to break the ice and deal all its remaining curse damage at once.
- 전투 오토 마법사가 체력이 가득할 때 무리에서 너무 자주 순간이동으로 빠지던 것을 줄였습니다(체력이 닳을수록 잘 빠집니다). 얼음 갑옷이 있으면 버티며 얼리고 깹니다.
  The auto-battling Mage no longer blinks out of every crowd at full health — it escapes more readily as its health drops, and with Frost Armor up it stands its ground, freezes and shatters.

## v0.11.6 — 2026-12-20

- 영구 강화 '날 선 출발'이 시즌 2·3에서도 효과가 있습니다. 11·21층 여신이 주는 장비가 1단계부터 무기, 2단계부터 몸, 3단계부터 장신구까지 한 등급 높은 레어로 나옵니다. 전에는 시즌 1 시작 장비에만 적용됐습니다.
  The Armed Start upgrade now also counts in Seasons 2 and 3: the Goddess's new gear on floors 11 and 21 comes one grade higher (Rare) — weapon from rank 1, armor from rank 2, trinket at rank 3. It used to affect only the Season 1 starting gear.

## v0.11.5 — 2026-12-20

- 쌍검사가 왼칼로 막습니다: 왼손(PC는 D, 모바일은 왼칼 버튼)을 짧게 누르면 왼칼 베기, 꾹 누르면 왼칼을 세워 앞에서 오는 피해를 60% 막습니다(이동 70%). 막는 동안에도 오른칼로 찌를 수 있습니다(조금 느리게).
  The Dual Blades can now guard with the left blade: tap left to slash, hold it to block 60% of frontal damage while moving slower. You can still stab with the right blade while guarding.
- 받아치기: 맞기 직전에 왼칼을 들면 피해를 다 막고 적이 휘청하며 박자가 2 오릅니다. 왼칼 유산(쳐내기 등)도 함께 터집니다.
  Parry: raise the guard just before a hit to block it completely, stagger the attacker and gain 2 beats. Left-blade lessons trigger too.

## v0.11.4 — 2026-12-20

- 한 번에 여러 적을 치면 가까운 적부터 차례로 맞고 쓰러집니다("타다닥"). 뒤로 갈수록 피해가 조금씩 줄어듭니다(최저 65%). 처치 타악기 소리도 그 순서대로 울립니다.
  Hitting several enemies at once now lands from the nearest outward, so packs fall one after another instead of all in one frame. Each enemy further along takes a little less damage (down to 65%), and the kill percussion follows that order.
- 화상·출혈·저주 같은 지속 피해가 적마다 조금씩 어긋난 박자로 들어가, 무리가 한 틱에 한꺼번에 쓰러지지 않습니다.
  Damage over time ticks slightly out of step on each enemy, so a whole pack no longer drops on the same tick.
- 화면 밖에서 영웅과 상관없이 사라지는 적(시간 끝·자폭)은 처치 소리를 내지 않습니다.
  Enemies that vanish off-screen on their own no longer make kill sounds.

## v0.11.3 — 2026-12-20

- 쌍검사의 칼소리가 시즌마다 다릅니다: 시즌 1 거친 쇠칼이 가죽을 베는 "촥", 시즌 2 은빛 칼날이 종 음계로 울리는 "칭"(왼칼 라·오른칼 레, 번갈아 베면 짧은 선율), 시즌 3 무거운 마법 검이 비늘에 부딪혀 불꽃 튀는 "캉". 박자가 오를수록 조금 더 날카롭고 힘 있게.
  The Dual Blades now sound different each season: a rough iron slash, a silvery ringing blade tuned to the bells, and a heavy magic sword sparking off dragon scales.

## v0.11.2 — 2026-12-20

- 쌍검사의 박자 게이지(12칸)가 다시 보입니다. 미니맵을 옮길 때 빠졌던 것을 미니맵 바로 아래에 되살렸고, 10칸부터 붉게 빛납니다.
  The Dual Blades' 12-step beat gauge is back, right under the minimap, glowing from beat 10.

## v0.11.1 — 2026-12-20

- 적을 연달아 잡으면 처치 소리가 박자에 맞춰 하나의 타악기 연주가 됩니다. 시즌마다 장르가 다릅니다: 시즌 1 풍물(꽹과리·장구·북·징), 시즌 2 종 멜로디 아래 탬버린·핸드벨, 시즌 3 판타지 영화 북(팀파니·전쟁 북·공).
  Chained kills now play as one percussion piece on the beat — Korean folk drums in Season 1, bells with tambourine in Season 2, epic fantasy drums in Season 3.
- 작은 적·중간 적·큰 적마다 악기가 다르고, 4·8·16번째 처치에 강세, 8·16·32연쇄에 큰 한 방, 연쇄가 끝나면 마무리 한 소절.
  Each enemy size has its own drum, accents land every 4/8/16 kills, and a long chain ends with a short fill.

## v0.11.0 — 2026-12-20

- 이름과 그림만 있던 적 블록들이 실제로 동작합니다. 난이도에 따라 켜지는 효과가 다릅니다.
  Enemy traits that were only names now really work, and which ones appear depends on the difficulty.
  - 쉬움부터: 둥근 탄막의 틈, 박자 탄, 알 낳기(4초 안에 깨면 막음), 깜빡 이동 도착 예고, 멈췄다 돌진, 내 발자취 따라, 쌍둥이 분열, 황금(달아나다 사라짐), 시한부(10초 자폭, 그 전에 잡으면 보상 세 배), 굳는 시체, 저주 먹보, 저주 떠넘김, 지도 먹는 자 등.
    Easy and up: gaps in bullet rings, egg layers, telegraphed blinks and charges, splitting twins, fleeing golden foes, fused bombs that triple rewards if killed in time, and more.
  - 보통부터: 재생, 막판 발악, 비눗방울 막, 손버릇, 끈적한 꼬리, 꼬마 떼, 죽으면 펑, 정면 방패, 북돋우기, 가시 공, 땅속 잠수, 그림자·빛·균사 상태 이상 등.
    Normal and up: regeneration, last-stand rage, bubble shields, thieves, hazard trails, swarms, death blasts, frontal shields, cheerleaders, burrowers and status-inflicting elements.
  - 어려움: 복수심, 가시 가죽, 거울 껍데기, 깜빡이, 자석 몸, 묵직함, 물드는 몸, 짝꿍, 메아리, 죽은 척, 줄로 묶기, 따라 하기, 떼 지어, 등 뒤로 돌기 등.
    Hard: avengers, thorns, mirror shells, flickering, magnets, heavyweights, element shifters, bonded pairs, echoes, possums, tethers, mimics, flocks and flankers.
- 쉬움은 전과 거의 같은 난이도가 되도록 효과의 세기와 출현을 낮췄습니다.
  Easy stays close to how hard it was before.
- 효과를 만들지 않은 적 블록 10개는 더 이상 나오지 않고, 몸체 설명은 실제와 맞게 고쳤습니다.
  Ten enemy traits without an effect no longer appear, and enemy descriptions now match what they do.
- 새 적 효과음 20개(폭발 예고, 비눗방울, 정면 방패, 돌진, 자폭 째깍 등).
  Twenty new enemy sounds for the new effects.

## v0.10.0 — 2026-12-19

- 이름만 있던 스킬 변형 블록 7개가 실제로 동작합니다: 버틴 만큼·등에도 한 장(방패), 박자 오래·같은 손 한 번 더·열 박자의 분신(쌍검 — 박자 10에서 붉은 분신이 4초 동안 같이 벤다), 유산·도망친 만큼(저주).
  Seven skill modifiers that did nothing now work, including the Dual Blades' shadow twin at beat 10.
- 효과를 만들지 않은 변형 블록 7개는 더 이상 나오지 않습니다.
  Seven modifiers without an effect no longer appear.
- 접사: 축축한(불 피해 -25%), 거인의(몸이 커짐), 깃털 같은(더 멀리 밀려남)이 설명대로 동작하고, 고집 센은 설명을 실제(밀림 저항)대로 고쳤습니다.
  Damp, Giant's and Feather affixes now do everything they say; Stubborn's text now matches its effect.
- 보스 보상 카드: 긴 영어 이름은 두 줄, 앞면엔 수치만.
  Reward cards: long English names wrap, the front shows stats only.

## v0.9.9 — 2026-12-18

- 아이템 카드와 보스 보상 카드에 "끼면 체력 135 → 254 · 공격 10 → 23"처럼 끼었을 때 바뀌는 실제 숫자가 나옵니다. 보상 카드 앞면의 블록 칩은 빼고 능력치를 보여 줍니다(블록 설명은 길게 누르면).
  Item and boss reward cards now show the real change if equipped (e.g. "HP 135 → 254 · ATK 10 → 23"), and reward cards show stats instead of block chips.
- '보물 사냥꾼의' 접사가 설명대로 동작합니다: 금화·물건을 주우면 몇 초 동안 빨라지고 세집니다. 전에는 값이 운 300~600%로 잘못 들어가 점수가 수백 점 부풀었습니다(저장된 물건도 고쳐짐).
  The Bounty affix now works as described (speed and power after picking up loot); it no longer inflates item score with bogus luck. Saved items are fixed on load.
- 운(동전 한 닢·열쇠 목걸이)이 실제로 무작위 드롭 등급을 조금 올립니다.
  Luck now actually raises the rarity of random drops a little.

## v0.9.8 — 2026-12-18

- 저주술사로 싸우는 종지기(시즌 1 마지막 보스) 체력을 절반으로 줄였습니다. 쉬움에서 보스전이 4분 넘게 걸리던 것이 쌍검사와 비슷한 1분 40초 안팎이 됩니다.
  The Bell Keeper now has half the health when fought as the Curse Mage, bringing the fight down from over four minutes to about the same length as with the Dual Blades.

## v0.9.7 — 2026-12-18

- 저주 폭주 소리: 보스에 꽂히는 번개마다 "콰직" 번개 소리와 짧은 천둥이 나고, 폭주 중 손짓은 전기가 터지는 "파직" 소리로 바뀝니다.
  Curse Frenzy now sounds like lightning: each strike on the boss cracks with a short thunder roll, and hexes during the frenzy zap with electric crackle.

## v0.9.6 — 2026-12-18

- 탈출(빛) 문이 시즌마다 5층부터 나옵니다. 화면 층 표기처럼 시즌 2·3도 1~4층은 계단만, 5층부터 탈출 문이 함께 열립니다(시즌 마지막 층 제외).
  The light exit now appears from floor 5 of each season, matching the on-screen floor numbers (not on season finale floors).

## v0.9.5 — 2026-12-18

- 저주술사 기본 공격(손짓) 소리를 가볍고 또렷하게 바꾸고 작게 줄였습니다. 둔탁한 저음을 빼고 "칙" 불꽃과 유리 방울 소리로.
  The Curse Mage's basic hex sound is now lighter, crisper and quieter, with no muddy low end.

## v0.9.4 — 2026-12-18

- 저주 줄기 색이 적에게 쌓인 저주 겹 수에 따라 초록 → 청록 → 보라 → 어두운 자줏빛(8겹)으로 짙어집니다. 저주 폭주 번개도 어두운 자줏빛입니다.
  The hex bolt darkens with the curse stacks on its target: green, teal, violet, then deep purple at 8 stacks.
- 타격음을 시즌마다 다르게: 시즌 1 괴물·요괴는 살·가죽을 패는 "퍽", 시즌 2는 맑은 종, 시즌 3은 용 비늘. 연달아 때리면 음이 계단처럼 오르고 4·8타에 강세가 붙어 연타가 신납니다.
  Hit sounds now depend on the season: fleshy thwacks on Season 1 monsters, clear bells in Season 2, dragon scales in Season 3. Chained hits climb a scale with accents on the 4th and 8th hit.
- 저주 쏘기·걸림 소리, 시즌 2 처치 "타라랑"과 큰 울림을 다시 다듬었습니다.
  Reworked the hex cast and curse sounds, and the Season 2 bell cascade on kills.

## v0.9.3 — 2026-12-18

- 저주술사의 저주 줄기가 몸이 아니라 쭉 뻗은 손끝에서, 손을 뻗는 순간에 나갑니다. 움직여도 손끝과 대상을 따라갑니다.
  The Curse Mage's hex now leaves from the tip of the outstretched finger, right as the hand extends, and follows both hand and target.
- 필살기가 켜지면 한눈에 보이게: 영웅 색 충격파와 번쩍임, 켜져 있는 동안 화면 가장자리가 영웅 색으로 빛납니다.
  Ultimates now announce themselves: a hero-colored shockwave and flash, and the screen edges glow while it lasts.
- 저주 폭주: 키를 넘는 보랏빛 불길과 솟는 불씨, 손끝에서 보스로 굵은 저주 번개가 계속 내리꽂힙니다.
  Curse Frenzy: taller violet flames, rising sparks, and thick curse lightning striking the boss from your fingertip.
- 쌍검 난무: 몸을 도는 파랑·주홍 칼빛과 더 진한 잔상.
  Blade Storm: blue and orange blade light circling the hero and stronger afterimages.

## v0.9.2 — 2026-12-18

**연출·소리 · Effects and sound**
- 저주술사의 손짓이 직선 대신 꼬불꼬불한 번개 같은 저주 줄기로 나갑니다. 쏘는 소리("치직")와 저주가 걸리는 소리("철컥·우웅")도 새로 만들었습니다.
  The Curse Mage's hex now crackles out as a jagged, lightning-like curse. New sounds for casting the hex and for the curse taking hold.
- 시즌 2(종을 인 합창단): 때리면 맑고 작은 종소리가 납니다. 여럿을 한꺼번에 터뜨리면 종이 차례로 올라가며 "타라랑" 울려 퍼집니다.
  Season 2 (the bell-carrying choir): hits ring soft, clear bells. Pop many at once and the bells climb in a ringing cascade.
- 시즌 3(드래곤): 때리면 단단한 비늘을 치는 소리가 납니다. 큰 적과 보스는 묵직하게 울립니다.
  Season 3 (dragons): hits sound like striking hard scales, heavier on big foes and the boss.

## v0.9.1 — 2026-12-18

**키보드 조작 · Keyboard controls**
- 영웅마다 F·D 키를 나눴습니다. 방패전사는 F 방패 던지기·D 누르고 있으면 막기, 저주술사는 F·D 가까운 적에게 저주, 쌍검사는 D 왼칼·F 오른칼입니다.
  F and D now depend on the hero: Shield Warrior F throws the shield and holding D blocks; Curse Mage F or D hexes the nearest foe; Twin Blades D is the left blade and F the right.
- 키로 쓰는 동작(F·D·Q W E R)은 떠 있는 마우스 커서를 보지 않고, 가장 가까운 적 쪽으로, 없으면 영웅이 보는 쪽으로 나갑니다. 커서 방향은 클릭할 때만 씁니다.
  Key actions (F, D, Q W E R) no longer follow a hovering cursor. They aim at the nearest foe, or where the hero faces. The cursor only matters when you click.
- 1층 안내에 키보드 조작 카드를 넣었습니다. 이미 안내를 본 분께도 한 번 보입니다.
  A Keyboard Controls card was added to the first-floor guide, shown once even if you have seen the guide before.

**화면 · Screens**
- 게임을 켜면 먼저 제목과 "Press Start"만 보이는 화면이 나옵니다.
  The game now opens on a simple title screen with Press Start.
- 시즌 2·3 시작 순서를 바로잡았습니다: 내려가기 → 스토리 → 여신상 순서로 한 번만 나옵니다.
  Fixed the season start order: descent, then story, then the goddess, shown once.
- 보스 단계 이름과 "무적" 표시가 겹치던 것을 고쳤습니다.
  The boss phase label no longer overlaps the Immune tag.

## v0.9.0 — 2026-12-17 (itch.io 공개 · itch.io release)

- 영어 지원(깃허브판은 한국어·영어 전환, itch판은 영어). English support (the GitHub build switches between Korean and English; the itch build is English).
- 시즌 마지막 보스의 즉사 공격 경고(붉은 원 밖으로, 초록 띠·장막 안으로). Warnings for each season boss's lethal attacks.
- 난이도 다시 맞춤: 쉬움은 더 쉽게(적 공격력 -15%, 자연 회복 +20%). Difficulty retuned; Easy is easier (foe attack -15%, regen +20%).
- 보스 게이지 100~500, 미니맵은 화면 밖 적만 표시, 이름·문구 다듬기. Boss gauge 100 to 500, the minimap shows only off-screen foes, names and wording polished.
