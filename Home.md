# 三人麻雀用mjai
mjaiを三人麻雀で使用できるように改造する
## 方針
- 雀魂と同じルールとする
- 四人麻雀用のロジックは消去する(コードを簡潔にするため)

## link
- [三人麻雀用mjaiブランチ](https://github.com/yuugata/mjai/tree/3p)

## TODO
- [x] 三人打ち
- [x] 2-8萬を消去
- [x] 抜きドラ動作(北)
- [x] 抜きドラ役
- [ ] 1萬の次牌を9萬にする(https://github.com/yuugata/mjai/blob/3p/lib/mjai/pai.rb#L150)
- [ ] 点数計算(現状、ツモアガリしたときに和了者の点数が4人麻雀と同じ点数加算されてしまう)
- [ ] 抜きドラ後のツモを嶺上判定させる(https://github.com/yuugata/mjai/blob/master/lib/mjai/player.rb#L116)