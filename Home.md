# 三人麻雀用mjai開発
mjaiを三人麻雀で使用できるように改造する
## 方針
- 雀魂と同じルールとする
- 四人麻雀用のロジックは消去する(コードを簡潔にするため)

## link
- [三人麻雀用mjai開発ブランチ](https://github.com/yuugata/mjai/tree/3p)

## TODO
- [x] 三人打ち
- [x] 2-8萬を消去
- [x] 抜きドラ動作(北)
- [x] 抜きドラ役
- [ ] 1萬の次牌を9萬にする
- [ ] 点数計算(ツモ損など)
- [ ] 抜きドラ後のツモを嶺上判定させる(https://github.com/yuugata/mjai/blob/master/lib/mjai/player.rb#L116)