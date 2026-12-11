# Wii 端 CPS-1 街机游戏 ROM 文件整理


## Arcade (FB Alpha 2012 CPS-2) 核心支持的游戏列表

1G1R 是 one Game one ROM 的缩写，意思是一个游戏只选取一个最佳版本的 ROM 文件。

下面表格里的 ROM 文件，是按照 1G1R 的策略筛选整理的：

|序号|ROM 文件|CRC32|英文名|中文名|
|-|-|-|-|-|
|1|1944.zip|BF48AE9D|1944 - The Loop Master|1944 征服世界|
|2|19xx.zip|6BB6455B|19XX - The War Against Destiny|19XX 命运否决战|
|3|armwar.zip|E4CA3E59|Armored Warriors|装甲战士|
|4|avsp.zip|0537D847|Alien vs. Predator|异形对铁血战士|
|5|batcir.zip|B402FA51|Battle Circuit|战斗回路|
|6|choko.zip|A406029A|Janpai Puzzle Choukou|益智麻将牌 长江|
|7|csclub.zip|3CC73D20|Capcom Sports Club|卡普空运动俱乐部|
|8|cybots.zip|7665466C|Cyberbots - Fullmetal Madness|机甲战士 全金属狂潮|
|9|ddsom.zip|8546133B|Dungeons & Dragons - Shadow over Mystara|龙与地下城 暗黑秘影|
|10|ddtod.zip|3480C0E8|Dungeons & Dragons - Tower of Doom|龙与地下城 毁灭之塔|
|11|dimahoo.zip|72E0E27A|Dimahoo|超级魔法大作战|
|12|dstlk.zip|C31741E5|Darkstalkers - The Night Warriors|恶魔战士 午夜斗士|
|13|ecofghtr.zip|F7967835|Eco Fighters|环保战士|
|14|gigawing.zip|AB0228A7|Giga Wing|千兆之翼|
|15|hsf2.zip|673346FD|Hyper Street Fighter II - The Anniversary Edition|超级街头霸王2 周年纪念版|
|16|jyangoku.zip|FD11BC92|Jyangokushi - Haoh no Saihai|雀国志 霸王的采牌|
|17|megaman2.zip|F0DD6874|Mega Man 2 - The Power Fighters|洛克人2 力量对决|
|18|mmatrix.zip|D7C6AB6C|Mars Matrix - Hyper Solid Shooting|火星矩阵 超固体射击|
|19|mpang.zip|87EFFC38|Mighty! Pang|超强魔法气泡|
|20|msh.zip|52F31C17|Marvel Super Heroes|漫威超级英雄|
|21|mshvsf.zip|5E897C84|Marvel Super Heroes vs. Street Fighter|漫威超级英雄对街头霸王|
|22|mvsc.zip|9302942E|Marvel vs. Capcom - Clash of Super Heroes|漫威对卡普空 超级英雄乱斗|
|23|nwarr.zip|6A9DBB19|Night Warriors - Darkstalkers' Revenge|吸血鬼猎人 恶魔的复仇|
|24|progear.zip|705FF2B3|Progear|能源之岚|
|25|pzloop2.zip|1CC2DB97|Puzz Loop 2|智力循环2|
|26|qndream.zip|34D21FCF|Quiz Nanairo Dreams - Nijiirochou no Kiseki|问答七彩梦 虹色町的奇迹|
|27|ringdest.zip|10660821|Ring of Destruction - Slam Masters II|摔角霸王2 连环爆裂|
|28|sfa.zip|1BF4890D|Street Fighter Alpha - Warriors' Dreams|少年街霸 斗士之梦|
|29|sfa2.zip|0C8733F2|Street Fighter Alpha 2|少年街霸2|
|30|sfa3.zip|4492FC52|Street Fighter Alpha 3|少年街霸3|
|31|sfz2al.zip|DD9434D2|Street Fighter Zero 2 Alpha|少年街霸2 Alpha|
|32|sgemf.zip|3D5EB900|Super Gem Fighter - Mini Mix|超级口袋战士|
|33|spf2t.zip|F0DEA86D|Super Puzzle Fighter II Turbo|街霸方块|
|34|ssf2.zip|E437B912|Super Street Fighter II - The New Challengers|超级街头霸王2 新挑战者|
|35|ssf2t.zip|92B67A50|Super Street Fighter II Turbo|超级街头霸王2 漩涡|
|36|vhunt2.zip|024088A4|Vampire Hunter 2 - Darkstalkers' Revenge|吸血鬼猎人2 恶魔的复仇|
|37|vsav.zip|AB46F0EE|Vampire Savior - The Lord of Vampire|恶魔救世主 吸血鬼之王|
|38|vsav2.zip|FFED36BB|Vampire Savior 2 - The Lord of Vampire|恶魔救世主2 吸血鬼之王|
|39|xmcota.zip|24DE20B9|X-Men - Children of the Atom|X战警 磁场原子人|
|40|xmvsf.zip|F1A75536|X-Men vs. Street Fighter|X战警对街头霸王|

Wii 端最新版的 RetroArch 存在较明显的兼容性和稳定性问题，测试表明，1.22.2 版本的核心文件 fbalpha2012_cps2_libretro_wii.dol 在访问 USB 设备的时候经常出错，频繁读写存档会造成程序崩溃甚至死机。因此大部分情况下，更推荐使用 **SS‑Hexaeco** 里的核心文件 Arcade CPS2.dol 来加载以上的 ROM 文件。

> **SS‑Hexaeco**（又称 RA‑Hexaeco），其中 SS = SuperrSonic，是这个改版作者的网名，Hexaeco 是项目名。它是专门给破解 Wii 主机定制的 RetroArch 民间改版，是 Wii 复古模拟器圈很有名的整合包。


## Arcade (FB Alpha 2012 CPS-2) 核心不支持的游戏列表

|序号|ROM 文件|英文名|中文名|问题描述|
|-|-|-|-|-|
|1|mmancp2u.zip|Mega Man - The Power Battle|洛克人 力量之战|无法运行|
