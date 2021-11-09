# 三人麻雀用mjai

mjaiを三人麻雀で使用できるように改造する。
- [三人麻雀用mjaiブランチ](https://github.com/yuugata/mjai/tree/3p)

## 方針
- 雀魂と同じルールとする
- 四人麻雀用のロジックは消去する(コードを簡潔にするため)

## TODO
- [x] 三人打ち
- [x] 2-8萬を消去
- [x] 抜きドラ動作(北)
- [x] 抜きドラ役
- [ ] 1萬の次牌を9萬にする(https://github.com/yuugata/mjai/blob/3p/lib/mjai/pai.rb#L150)
- [ ] 点数計算(現状、ツモアガリしたときに和了者の点数が4人麻雀と同じ点数加算されてしまう)
- [ ] 抜きドラ後のツモを嶺上判定させる(https://github.com/yuugata/mjai/blob/master/lib/mjai/player.rb#L116)

## Reference
1. [Suphx: Mastering Mahjong with Deep Reinforcement Learning](https://arxiv.org/abs/2003.13590)
1. [Method for Constructing Artificial Intelligence Player with Abstraction to Markov Decision Processes in Multiplayer Game of Mahjong](https://arxiv.org/abs/1904.07491)
1. [gimite/mjai](https://github.com/gimite/mjai)
1. [gimite/mjai-manue](https://github.com/gimite/mjai-manue)
1. [critter-mj/akochan](https://github.com/critter-mj/akochan)
1. [critter-mj/akochan_ui](https://github.com/critter-mj/akochan_ui)
1. [critter-mj/Mahjong_Supervised_Learning](https://github.com/critter-mj/Mahjong_Supervised_Learning)
1. [Equim-chan/akochan-reviewer](https://github.com/Equim-chan/akochan-reviewer)
1. [MahjongRepository/mahjong](https://github.com/MahjongRepository/mahjong)
1. [Cryolite/kanachan](https://github.com/Cryolite/kanachan)