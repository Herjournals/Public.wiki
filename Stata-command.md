*一回目の演習
cd "G:\マイドライブ\001_WBS\★講義資料\017_イノベーション研究のための定量分析\演習用データ1：学園祭のビジネスアイディア実験データ-20240604"
import excel "ideation_ideas_data.xlsx", sheet("Sheet1") firstrow

*データの形式修正（文字→数字に置き換える）
. destring is_relatives_owner, replace force

*区切り線をなくす
. summarize idea_observe_past idea_neglect_past idea_imitate_booth idea_popularshop idea_favoriteshop 
> idea_commonality_shops idea_commonality_products idea_is_contradict participation_past is_participat
> ion is_setstore, separator(0)

*詳細を見る
. summarize n_team_members n_ideas, detail
*. by n_team_members, sort: summarize n_ideas：人数に対する結果

*チームの人数が１の時の結果
.  summarize n_ideas if n_team_members == 1

*頻度表　/ 頻度表のクロス集計表
. tabulate team_str
. tabulate team_str n_team_members

*ヒストグラムを作る/グループ別のヒストグラム
. histogram n_ideas
. histogram n_ideas, by(n_team_members)
. histogram n_ideas, bin(10)
. hist n_ideas, w(2)

*散布図の作成　ｙ x 散布図行列（メニューバーのグラフィック→散布図行列・軸は数字を見て判断してください
. scatter n_ideas score_uniqueness
. graph matrix n_ideas n_team_members score_uniqueness

*箱ひげ図：グラフィックからでも良い。箱ひげ図の５０％は２５～７５の間に入っています。上限、下限からでたら外れ値の可能性が高い. 以下はそれぞれ、箱ひげ図、人数別の箱ひげ図、外れ値を外す、グループ別で外れ値をなくす
. graph box n_ideas
. graph box n_ideas, over( n_team_members)
. graph box n_ideas, nooutsides
. graph box n_ideas, over( n_team_members) nooutsides

*新しい値をつくる
generate n_ideas_per_member = n_ideas/ n_team_members
. generate ln_n_ideas = ln( n_ideas)
. replace n_ideas = 1 if n_ideas == 0

*ダミー変数をつくる: 新しい変数を作り、そこから置き換え

. generate team_is_alone = 0

. replace team_is_alone = 1 if n_team_memb
> ers <= 1

. generate is_high_transact = 0
. replace is_high_transact = 1 if n_team_members == 3 & team_str == "With Classmates"

*保存
. save "ideation_data.data", replace



