# jpa2022.csl用のCSL JSONファイルの作り方

ここではjpa2022.cslで適切な表示を得るために必要な情報をZoteroに入力する方法を説明します。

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
