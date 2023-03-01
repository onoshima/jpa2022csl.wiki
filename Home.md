# jpa2022.csl用のCSL JSONファイルの作り方

ここではjpa2022.cslで適切な表示を得るために必要な情報をZoteroに入力する方法を説明します（後半は引用例する文献とその入力例で注意が必要な箇所を列挙したのみです。そのうち整備します）。

## 外国語文献

英語文献についてはZoteroの入力欄を埋めていけばほとんど適切な表示が得られますが，一部入力に注意が必要な箇所や追加で入力が必要な箇所があります。

### 数巻にわたる書籍の特定の1巻（手びきp.40）

シリーズ編集者はZoteroの叢書編集者として追加してください。例えば，

> Lamb, M. E. (Ed.). (2015). _Socioemotional Processes_ (R. M. Lerner, Series Ed.). _Handbook of child psychology and developmental science. Vol.3._ Wiley.

を引用したい場合には

![叢書編集者の入力](wiki/images/serieseditor.png)

のように入力します。

### 翻訳書（手びきp.41）

翻訳書の翻訳者については翻訳者名にして追加してください。編集者名にも同じ名前を入力するとEd., & Trans.のようになります。

また，出版年月日には翻訳書の刊行年を入れ，原著刊行年はその他の欄に`original data: xxxx`のように入力します。例えば

> von Helmholtz, H. (1925). Treatise on physiological Optics (Vol. 3; J. P. C. Southall, Ed., & Trans.). Optical Society of America. (Original work published 1910)

を引用したい場合には翻訳者と編集者を

![翻訳者と編集者の入力](wiki/images/foregin-translation.png)

のように入力して，その他の欄には

```
original date: 1910
```

と入力します。

### 再販（手びきp.41）

原著刊行年はその他の欄に`original date: xxxx`と入力し，原著出版社は`original publisher: XYZ publishing`のように入力します。例えば

> Adler, A. (1970). _The education of children. Gateway_. (Original work published 1930, George Allen & Unwin)

を引用したい場合にはその他の欄に

```
original date: 1930
original publisher: George Allen & Unwin
```

のように入力します。

### 刊行が確定して早期公開されている文献（手びきp.41）

その他の欄に`status: Advance online publication`と入力します。

### プレプリントされている文献（手びきp.41）

アイテムの種類は**文書**にします。

アップロードサイト名は**アーカイブ**の欄に入力します。DOIについては入力欄がないのでその他の欄に
`doi: DOI`と入力します。例えば

> Yoshimura, N., Morimoto, K., Murai, M., Kihara, Y., Marmolejo-Ramos, F., Kubik, V., & Yamada, Y. (2020). _Age of smile: A cross-cultural replication report of Ganel and Goodale (2018)_. PsyArXiv. https://doi.org/10.31234/osf.io/dtx6j

を引用したい場合には**アーカイブ**の欄に`PsyArXiv`と入力してその他の欄に

```
doi: 10.31234/osf.io/dtx6j
```

と入力します。

### 学位論文など（手びきp.42）

**アイテムの種類**は学位論文にしてください。

学位論文の種類（unpublished master's thesis, doctoral dissertation）は**種類**の欄に入力します。
例えば，

> Tsukamoto, S. (2015). _The Role of Psychological Essentialism in Intergroup Attitude Formation_ (Unpublished master’s thesis). Kyoto University.

を引用したい場合には種類の欄に`Unpublished master's thesis`と入力します。

### オンライン上でのみ閲覧できる資料でDOIがないもの（ウェブサイト等，手びきp.42）

**アイテムの種類**はウェブページにしてください

### 学会などでの発表（手びきp.42）

**アイテムの種類**は学会発表にしてください。

学会発表の大会名は**学会名**の欄に入力してください。また発表形式はその他の欄に`genre: 発表形式`のように入力します。例えば

> Oe, T., Aoki, R., & Numazaki, M. (2016). _Perceived causal attributions of body temperature increase as a moderator of the effects of physical warmth on implicit associations of social warmth_ [Poster presentation]. The 17th annual meeting of the society for personality and social psychology, San Diego, CA.

を引用したい場合にはその他の欄に

```
genre: poster presentation
```

のように入力します。

### 印刷中の論文（手びきp.42）

**出版年月日**の欄に`in press`と入力します。

### 新聞記事（手びきp.42）

**アイテムの種類**は新聞記事にします。

## 日本語文献

### 日本語文献全体に共通すること

文献のソートに文献の読みについての情報が必要となります。
読みについての情報はその他の欄に

```
yomi: Shinri, Ichiro and  Shinri, Jiro and Shinri, Saburo
```

のように入力します。
ここに入力した内容に基づきソートが行われるので，文献に監修者と編集者がいて，ソートは監修者で行われてほしい場合には監修者について，編集者で行われてほしい場合には編集者について入力するようにしてください。

なお，yomiに何も入力されていないとその文献は日本語文献として扱われません。

### 編集書・監修書（手びきp.43）

監修者についてはその他の欄に`kanshu: 監修者性, 名`のように入力します。例えば「堀 洋道（監修）吉田 富二雄・松井 豊・宮本 聡介（編）（2009）．新編 社会心理学 改訂版　福村出版」を引用したい場合には

```
kanshu: 堀, 洋道
yomi: Hori, Hiromichi
```
のように入力します。

### 編集書・監修書の特定章（手びきp.43）

アイテムの種類は**書籍の章**にしてください。あとは著者と編集者の欄にそれぞれ必要な情報を入力してください。

### 数巻にわたる書籍（手びきp.43）

アイテムの種類は**書籍**にします。
`（全xx巻）`は題名の欄に含めてください。
監修者はその他の欄に`kanshu: 監修者性, 監修者名`のように入力します。

### 数巻にわたる書籍の特定の1巻（手びきp.43）

アイテムの種類は書籍にします。
**叢書**の欄にシリーズ名を入力します。
監修者はその他の欄に`kanshu: 監修者性, 監修者名`のように入力します。

### 翻訳書（手びきp.43）
その他の欄に必要な情報を入力します。例えば，「Lopez-Corvo, R. E. (2009). The Woman Within: A Psychoanalytic Essay on Femininity. Routledge. （ロペス-コルヴォ，R. E.　井上 果子（監訳）飯野 晴子・赤木 里奈・山田 一子（訳）（2014）．内なる女性 ── 女性性に関する精神分析的小論 ── 　星和書店）」を引用したい場合は

```
Jkanyaku: 井上, 果子
Jauthor: 飯野, 晴子 and 赤木, 里奈 and 山田, 一子
Jyear: 2014
Jtitle: 内なる女性──女性性に関する精神分析的小論──
Jpublisher: 星和書店
genchoKANA: ロペス-コルヴォ, R. E.
```

と入力します。

### 早期公開されているもの（手びきp.45）

引用する文献の例：

> 金政 祐司・古村 健太郎・浅野 良輔・荒井 崇史（2021）．愛着不安は親密な関係内の暴力の先行要因となり得るのか？─恋愛関係と夫婦関係の縦断調査から─　心理学研究　Advance online publication. https://doi.org/10.4992/jjpsy.92.20013

その他の欄に入力する内容：
```
yomi: Kanemasa, Yuji and Furumura, Kentaro and Asano, Ryosuke and Arai, Takashi
status: Advance online publication
```

### オンライン上でのみ閲覧できる資料で，DOI がない場合（手びきp.45）

引用する文献の例：
> 日本心理学会（2022）．執筆・投稿の手びき2022 年版　日本心理学会　Retrieved October 25, 2022 from https://psych.or.jp/manual/

アイテムの種類はウェブページにします。
アクセス年月日に`2022/10/25`のように入力します。

### 学位論文など（手びきp.46）

> 向田 久美子（2009）．語りに見るライフ・スクリプトの文化心理学的研究─文化圏間比較と世代間比較を通して─　白百合女子大学大学院博士論文

- アイテムの種類：学位論文
- 大学名：白百合女子大学大学院博士論文

### 学会などでの発表（手びきp.46）

> 都築 誉史・武田 裕司・千葉 元気（2018）．認知資源が多肢選択意思決定における魅力効果に及ぼす影響─聴覚プローブ法を用いた実験的検討─　日本心理学会第82回大会発表論文集，493．

- アイテムの種類：学会発表
- 紀要名：日本心理学会第82回大会発表論文集
- ページ数：493

### 印刷中の論文（手びきp.46）

> 長谷川 龍樹・多田 奏恵・米満 文哉・池田 鮎美・山田 祐樹・高橋 康介・近藤 洋史（印刷中）．実証的研究の事前登録の現状と実践─ OSF 事前登録チュートリアル─　心理学研究

- 出版年月日: 印刷中

### 新聞記事および雑誌記事の引用（手びきp.46）

> サトウ タツヤ（2013）．ちょっとココロ学─悩み事 どうやって打開？─　読売新聞　7月8日夕刊，7．

- アイテムの種類：新聞記事
- 雑誌：読売新聞　7月8日夕刊
- 出版年月日：2013
- ページ数：7
