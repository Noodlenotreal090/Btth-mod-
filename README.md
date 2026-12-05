# Dou Qi: Battle Through the Heavens (Forge 1.20.1)

Build with GitHub Actions: push this folder to a repo, open Actions > "Build mod jar", download the `douqi-jar` artifact.
Local build: `gradle build` with JDK 17 (jar lands in build/libs/).

Optional: install KosmX "Player Animator" (CurseForge/Modrinth) to see the cultivation pose.

## Gameplay
- Cultivation Manual (right click): gain Dou Qi xp, 10s cooldown, costs hunger.
- 10 ranks: Dou Zhe, Dou Shi, Da Dou Shi, Dou Ling, Dou Wang, Dou Huang, Dou Zong, Dou Zun, Dou Sheng, Dou Di; 9 stars each.
- At Star 9 with full xp: eat a Breakthrough Pill (success chance falls with rank; Supreme pill +20%).
- Dou Zun and above: hold SNEAK to show glowing rings behind your back (2 / 3 / 4 rings).
- Heavenly Flames (creative tab or /give): right click to toggle an aura that burns/freezes nearby hostiles using Dou Qi.
  Green Lotus needs Dou Shi, Bone Spirit Cold Fire needs Dou Ling, Purifying Lotus Demon Flame needs Dou Huang.
- Rank gives bonus max health, attack damage and speed.
- Commands: /douqi info, /douqi set <rank 0-9> <stage 1-9> (op).

## Overpowered commands (anyone can use them; set ALLOW_ALL=false in ServerEvents.java to require op)
- /douqi max - instantly Dou Di Star 9 + all flames + manual
- /douqi godmode - max rank + god rule + safe pills + infinite Dou Qi
- /douqi rule god|safepills|infiniteqi <true|false>
- /douqi xp <amount>, /douqi flames, /douqi set <rank> <stage>, /douqi info
God rule = flight, +100 attack, +60 health, strong buffs, no fall damage, instant manual gains.

## Recommended optional mods (runtime only, not required): JEI, Better Combat, Epic Fight, Player Animator.
