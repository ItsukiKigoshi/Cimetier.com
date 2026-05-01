# Cimetier.com
- お気に入りの/訪問済みの美術館を保存, 共有できる.
- 少なくとも私1人が熱狂的なユーザであるような．

- 世界中の美術館/博物館+展覧会を巡った記録/訪れたい場所を保存できるWebサイト.  
   - 作品の墓場 (cimetière) と揶揄されてきた世界中のmuseumを巡ることができる.  
      - Paul Valéry ["Le problème des musées"](https://classiques.uqam.ca/classiques/Valery%5Fpaul/probleme%5Fdes%5Fmusees/probleme%5Fdes%5Fmusees.html) (1923)  
      - Filippo Tommaso Marinetti [« Manifeste du Futurisme »](https://pierre-lamble2.eu/resources/Expos%C3%A9s%5FBTS/Manifeste%20du%20Futurisme.pdf) (1909)  
   - 地球儀+タイムラインの美しいサイト?  
   - とりあえずはテキストのみで記録.  
   - 博物館/美術館/ギャラリーなどでカテゴライズ.  
   - teamLabのようなアミューズメントパークまで取り込むかは要議論

- 敢えて非動的な（jQueryっぽい？）UIにしたいかも．気の散らない．
  - カルーセルは動かないし動画も表示されない
  - そのためには，あえて書き慣れていないSvelteやDjangoに挑戦してみても良いだろう
    - SvelteKit+Hono
  - 古き良きインターネットと，人間性への回帰
  - 近頃のWebは動的が過ぎる
  - https://www.allmusic.com/
  - rateyourmusic
  - https://musicbrainz.org/
  - Loadingアイコンやスケルトンがベストプラクティスとされているが本当にそうか？別に何も表示されなくても良くないか？
  - AIに任せるとそんな静的なサイトは出ないだろうから自分で書かないとだな
- No AI Code Writing Policy
  - LLM is only used for Quality and Security Management (Not for Design and Creativity)

## 対象

- 美術館  
   - 地方美術館を盛り上げられたら最高だね
- ギャラリー？？  
   - 購入した商品をどこに展示しているか使用者が申請できるなどしてアート市場で作品の価値を高める工夫も出来そう  
   - 小規模なアーティストも支援したい
- （博物館?）: 作品単位で扱うなら博物館は含まない方が一貫性ある
- 芸術祭も
- 行きたいのは美術館自体の時もあるしある展示だったりもするのでどちらも取り込みたい
- このサービスの対象として演劇も隣接領域ではあるがそこまで含めるか？？
- 作品リスト?  
   - "この作品を実際に見たい"という需要に対しては有効か?, 作品がどこで転じされてきたかとこれからどこで展示されるか見られる  
   - あまりにも数が膨大なので, どこまでカバーするかは要検討  
   - 最初の段階で要らないだろう  
   - 展覧会の作品リストから所蔵元が公開しているデータベースにリンク (サイトで画像は保持しない)

## 設計
- [ ] Show Globe
   - [ ] OSM
- [ ] Add 1 Museum with 1 Exhibit
- [ ] Add Search
- [ ] Add /api/checkins, /api/favorites
- [ ] Login
   - [ ] Passkey
   - [ ] Google OAuth?
- [ ] Multiple Language?
- [ ] 決済をつける
  - [ ] 運用費がサービス内で生み出される仕組みを作る

- まずはHTML+JS+RESTでMVP
- 展覧会単位でミュージアムの訪問歴を記録できる: 世界対応 , ログイン，美しいデザイン，個人開発ではなく法人で  
   - ページ: 各美術館, 各展覧会のページ  
   - 行きたい, 行った,
- OSMから地球儀?: radio garden; 自己満. ユーザ体験が下がれば元も子もない.  
   - earth.cimetie.orgという裏ページにしてどこか隠しボタンみたいなところから見える, とかがちょうどいいかも.
- 訪問日+美術館名を入れれば会期中の候補の展覧会が出てくる
- ソーシャル機能よりも，データベースとして機能するものを. ソーシャルではなく個人の体験で完結しつつ，他人も覗ける, くらいの距離感.  
   - レビューサイトではない
- ブクログなど日本のサービスにありがちなごちゃごちゃを廃し，AI味ではなく人の美しさを
- (批評家の)批評へもアクセスできる? 美術手帳, artforum, tokyoartbeat?
- 連携
  - [Google Arts&Culture](https://artsandculture.google.com/)
  - 美術手帖
  - 各美術館のDB
  - ジャパンサーチ
  - artsy
  - [artplatform.go.jp](http://artplatform.go.jp)
  - [二次利用がしやすいデジタルアーカイブ（美術館）](https://ndlsearch.ndl.go.jp/rnavi/plan/post_1142)
  - [全国美術館収蔵品サーチ「SHŪZŌ」](https://artplatform.go.jp/ja/collections)
  - [美術館ナビ](https://artexhibition.jp/exhibitions/)
  - [internet museum](https://www.museum.or.jp/)
  - [artscape](https://artscape.jp/)
  - [The Metropolitan Museum of Art to Publish Over 100 Three-Dimensional Models of Iconic Works from Across Its Collection](https://www.metmuseum.org/ja/press-releases/3-d-models-announcement-2026)
  - 
- Check-inは  
   - {日付}  
         - {美術館}  
                  - {展覧会}  
                  - {展覧会}  
         - {美術館}  
                  - {展覧会}  
   - みたいな構造で必ず展覧会と美術館を結びつけておけると綺麗では?
- ログインはメールOTP認証(お金かかる?)+Passkeyだったら自分がユーザだった時に一番考えることがなくてシンプル.  
   - 登録とログインの入り口を分けない!
---
# Development
## 検討
- Frontend: 仮にSvelte+Astro?
- DB: Timetable.icuでCloudflareを使い倒したので，今度はVercel (+Neon), さくら，Oracle, GCP, AWS当たりに挑戦してみたい
- CapacitorでiOSとAndroidネイティブアプリ
  - 一般社団でDUNS(?)番号もらえるかな
- GitLab

---

# 私の
## 行きたい
- 金沢21世紀
- 瀬戸内国際
- あいちトリエンナーレ
- 土門拳記念館
- 植田正治写真美術館
- 地中美術館
- 丸亀市猪熊弦一郎現代美術館
- 星と森と絵本の家
- すみだパークシアター倉
- ラビットホール
- The Design Museum London
- ヨックモック
- ワタリウム
- 神奈川近代美術館
- （横浜みなと博物館）
- （三菱みなとみらい技術館）
- （日本新聞博物館）
- （[みやぎ東日本大震災津波伝承館](https://www.pref.miyagi.jp/site/denshokan/index.html)）

## 行った
## 2026

### 1/12

- MIT: めっちゃよかった  
   - <https://mitmuseum.mit.edu/exhibitions/lighten-up-on-biology-and-time>  
   - <https://mitmuseum.mit.edu/exhibitions/remembering-the-future>  
   - <https://mitmuseum.mit.edu/exhibitions/future-type>  
   - <https://mitmuseum.mit.edu/exhibitions/ai-mind-the-gap>  
   - <https://mitmuseum.mit.edu/exhibitions/radical-atoms>: 体験は出来てない  
   - <https://mitmuseum.mit.edu/exhibitions/ganson>  
   - <https://mitmuseum.mit.edu/exhibitions/cosmograph-2>  
   - <https://mitmuseum.mit.edu/exhibitions/essential-mit>  
   - <https://mitmuseum.mit.edu/exhibitions/freezing-time-edgerton-and-the-beauty-of-the-machine-age>
- Harvard内けんびきょうとか 望遠鏡のあるところ

### 1/11

- MIT Media Lab内

### 1/10

- Ellis Island

### 1/9

- MET

### 1/8

- Whiteney

### 1/7

- Guggenheim
- American Museum of Natural History

### 1/5

- MoMA

### 1/3

- 9/11 Memorial & Museum  
   - ビル建設の反対運動: 六本木ヒルズが建つ時みたい  
	 - 東京都心と比べても明らかにマンハッタンは土地が少なすぎるけどな  
   - 高いビルや真っ直ぐな道路は人間の欲望  
   - 人がいっぱいいる高層ビルって格好の標的でしかない．自分が働くなら疎なところで．  
   - 9/11が起きた遠因にアメリカのイスラエル支援があるなら，いつまでこの国はユダヤ人に対する複雑さで問題を抱えているんだ．ずっとやってるなこれ

## 2025

### いつか

- BAMPFA

### いつか

- SFMoMA

### 7/6

- 森美術館 - 板橋くんともうひとり建築学科の人と  
   - [藤本壮介の建築:原初・未来・森](https://www.mori.art.museum/jp/exhibitions/soufujimoto/index.html)
- 21\_21 Design Sight  
   - [そのとき、どうする？ 展 -防災のこれからを見渡す-](https://www.2121designsight.jp/program/bosai/)

### 7/5 - みゆうと

- 東京都現代美術館  
   - [岡 乾二郎](https://www.mot-art-museum.jp/exhibitions/kenjiro/)  
   - MOTコレクション

### 4/2 - 板橋くんと白木さんと

- 森美術館  
   - マシーン・ラブ

### 2/23

- 東京ステーションギャラリー
- インターメディアテク
- Brillia Gallery
- 警視庁博物館
- Pola Museum Annex
- Sony Imaging Gallery
- Sony Park (?)  
   - 実質行ってないようなもの．
- 森美術館  
   - マシーン・ラブ

## 2024

### 11/26 - with Kham

- 東京都写真美術館

### Germany

- Neue Nationalgalarie
- 楽器博物館
- Old Museum
- New Old Museum
- C/O Berlin with Yoko

### 8/22

- Musee de l'Olangerie
- Cartir Centre
- Luxemblug

### 8/21

- Louvre  
   - 権威的な絵画を並べているだけで激つまらん．昔のお金持ち（個人や協会，国）の権威を示すために作られたポートレート，風景画，宗教画等はつまらない．メッセージが無い．勿論技法などに詳しかったり自身が絵を描くのであれば参考になるだろうが，そうでは無いのであまり楽しめなかった  
   - ストレスは，人が多かったのが原因かも

### 8/20

- Orsay  
   - 疲れてあまり見ていない．ゴッホとか色々いた．絵画ってどう見て良いんか分からん．多分友達と一緒に絵画技法や自身の体験についてディスカッションするのが楽しい

### 8/19

- Centre Pompidou  
   - めちゃ色々置いてあって楽しかった．小さな小屋のような大きめの作品が多く、視覚的なインパクトが大きい．が，やはり作品数が多すぎて疲れる．減らしてくれ  
   - Giuseppe Penone « Respirare l’omble »が良かった．あと，謎の大きい木製の中に入れそうな二階建ての小屋は何だったんだろう．気になる． もう一回訪れてもいいかも．

### 8/18

- musée de l'imprimerie et de la communication graphique

### 7/6

- 東京都写真美術館  
   - 時間旅行

### 6/30

- アーティゾン美術館  
   - ブランクーシ 本質を象る | アーティゾン美術館  
   - 石橋財団コレクション選 特集コーナー展示 清水多嘉示 | アーティゾン美術館

### 6/25? - 関根怜香と

- 東京都現代美術館  
   - ホー・ツーニェン エージェントのA | 展覧会 | 東京都現代美術館｜MUSEUM OF CONTEMPORARY ART TOKYO

### 6/2 - 科子と

- 国立新美術館  
   - 遠距離現在 Universal / Remote | 企画展 | 国立新美術館 THE NATIONAL ART CENTER, TOKYO

### 5/23 - 大学の授業(博物館教育論)で

- 天命反転住宅

### 5/12 - 木村史恩と

- 国立近代美術館  
   - 新収蔵＆特別公開｜ジェルメーヌ・リシエ《蟻》 インターナショナル編 - 東京国立近代美術館  
   - 所蔵作品展 MOMATコレクション（2024.4.16–8.25） - 東京国立近代美術館

### 5/5

- 国立西洋美術館  
   - ここは未来のアーティストたちが眠る部屋となりえてきたか？――国立西洋美術館65年目の自問｜現代美術家たちへの問いかけ｜国立西洋美術館

### 5/4 - 家族と

- 福島県立博物館

### 4/2 - 梨紗子と

- 日本科学未来館  
   - 常設展示  
	 - 環境やエネルギー，災害対策などの分野に関する展示が以前よりも多くなっていた印象．梨紗子は海洋生物が好きで，そうした話を聴けたのもとても良かった．未来館をデートスポットにできる相手ってあまりいないと思うので，とても素敵．

### 4/3 - パパと

- 国立近代美術館  
   - 中平卓馬 火―氾濫  
	 - iPhoneで撮った写真では再現できない．美術展で感じる「これらは私のものにはなりきらない」  
   - 常設展

### 3/16 - w/ Manaka

- The Fitzwilliam Museum

### 3/14

- Science Museum  
   - 常設展示
- Victoria and Albert Museum  
   - Tropical Modernism: Architecture and Independence

### 3/13

- Victoria and Albert Museum  
   - 常設展示

### 3/12

- National Gallery  
   - 常設展示  
         - 私でも見たことのあるような作品がたくさん置いてあったことに興奮した．また，U.K.旅行全体の感想として，やはりキリスト教絵画が多かったため，聖書について勉強してより楽しめるようになりたいと感じた．
- The Courtauld Gallery  
   - 常設展示  
   - Frank Auerbach. The Charcoal Heads

### 3/11

- Tate Modern  
   - 常設展示

### 2/17 - 関根怜香と

- パナソニック汐留美術館  
   - フランク・ロイド・ライト 世界を結ぶ建築  
         - いつか行ってみたい美術館だったので，怜香に誘ってもらえて良かった．

### 1/3- 海斗と

- 国立西洋美術館  
   - パリ ポンピドゥーセンター キュビスム展―美の革命 ピカソ、ブラックからドローネー、シャガールへ

## 2023

### 12/16 - ゆきこと

- NTT ICC  
   - Tribute to RYUICHI SAKAMOTO: Music / Art / Media  
   - ICC Annual 2023: Shapes of Things  
   - Research Complex NTT R＆D @ICC ‘Social Wellbeing with Haptics’  
   - TACHI Tomohiro Laboratory, the University of Tokyo × TOKOLO Asao × \[ \] ‘CONNECTING ARTIFACTS 2.5’  
   - 卒論やら何やら色々な話をしながらでとても楽しかった．

### 12/10 - のがみと

- 森美術館  
   - 森美術館開館20周年記念展 私たちのエコロジー：地球という惑星を生きるために

### 12/5-しほと

- 東京都写真美術館  
   - 即興 ホンマタカシ 東京都写真美術館  
   - 見るまえに跳べ 東京都写真美術館  
         - 個性的な写真が多くて楽しかった．写真を文章で語るのは野暮なので特には語らないが，かなり満足度高かった．

### 9/30

- 東京都写真美術館  
   - TOPコレクション 何が見える？「覗き見る」まなざしの系譜 東京都写真美術館  
   - 風景論以後 東京都写真美術館

### 9/8

- 国立近代美術館  
   - ガウディとサグラダファミリア展 ガウディとサグラダ・ファミリア展  
         - 決して人工物であるだけではない，自然の侵食を伴うような造形逆さ吊り実験，地球の重力「ガチ修z旅行」双曲線面多分に宗教的バベルの塔  
   - 常設

### 8/16 - 青島百花と

- 国立新美術館  
   - 蔡國強 宇宙遊 ―〈原初火球〉から始まる <https://www.nact.jp/exhibition%5Fspecial/2023/cai/index.html>  
	 - 百花と行った．とても楽しかった．百花は全体像を掴むのが得意なようで，説明文同士をつなげ合わせて解釈していた．素敵．事前に百花に予告していた通り，自分の中で特にお気に入りの一作品を選ぶゲームをした．私のベストは，「闇に帰る」．曼荼羅を爆発して無に帰す，即ち万物斉同的な東洋思想に加え，さらに「死んでしまえば皆同じ」とする，輪廻転生にも繋がる東洋思想の概念が爆発という創作形態にマッチしており，何より完成品が魅力的だった．百花の一番は「神話—太陽を射る：外星人のためのプロジェクト No.20」．樹木を根っこからひっくり返して火を付け，その様子を，まさに地球誕生の瞬間（地球にとっての「原初火球」）の状態と重ねた百花の類推が見事で単純に惚れ惚れとした．とても素敵な体験だった

### 8/6

- 大阪中之島美術館  
   - ParallelLives 平行人生 — 新宮 晋＋レンゾ・ピアノ展 <https://nakka-art.jp/exhibition-post/parallel-lives/>  
         - 建築家と風車職人．イタリア語での対談で，80歳になっても未来を語る二人の姿が印象的だった．
- 国立国際美術館  
   - ホーム・スイート・ホーム  
         - <https://www.nmao.go.jp/events/event/20230624%5Fhomesweethome/>  
   - コレクション１ 80/90/00/10  
         - <https://www.nmao.go.jp/events/event/collection20230624/>

### 8/3

- 国立新美術館  
   - テート美術館展 光 ― ターナー、印象派から現代へ <https://www.nact.jp/exhibition%5Fspecial/2023/tate/index.html>  
         - バナナマンライブの前に一人で．今回のベストは，海斗にも送った[この絵](https://www.tate.org.uk/art/artworks/turner-light-and-colour-goethes-theory-the-morning-after-the-deluge-moses-writing-the-book-n00532)．

### 7/22 - パパと

- 東京都国立博物館  
   - 総合文化展 <https://www.tnm.jp/modules/r%5Fexhibition/index.php?controller=hall&hid=13>  
         - カンボジアの友達が出来たので，特にクメール文化のところを見た．ゆいちゃんの東大フィルコンサートの帰り．

### 6/24 - 関根怜香と

- 森美術館  
   - ワールド・クラスルーム：現代アートの国語・算数・理科・社会 <https://www.mori.art.museum/jp/exhibitions/classroom/index.html>  
         - 田村友一郎「見えざる手」がとても印象的だった．

### 3/21 - パパと

- 永青文庫

### 3/8 - ママとパパと

- 東京都美術館  
   - レオポルド美術館 エゴン・シーレ展 ウィーンが生んだ若き天才 <https://www.egonschiele2023.jp>

## 2022

### 10/29

- 東京都美術館  
   - 展覧会 岡本太郎 <http://taro2022.jp>

### 9/19

- 日本科学未来館  
   - 第25回文化庁メディア芸術祭 受賞作品展 <https://j-mediaarts.jp/festival/>  
   - 常設展（アナグラのうた，計算機と自然、計算機の自然） <https://www.miraikan.jst.go.jp/exhibitions/future/anagura/>  
   - 計算機と自然、計算機の自然 <https://www.miraikan.jst.go.jp/exhibitions/future/digitallynatural/>

### 8/6

- 森美術館  
   - 地球がまわる音を聴く：パンデミック以降のウェルビーイング <https://www.mori.art.museum/jp/exhibitions/earth/index.html>

### 6/25-岸本葵と

- 国立西洋美術館  
   - 自然と人のダイアローグ <https://www.nmwa.go.jp/jp/exhibitions/2022nature.html>

### 4/25-路凪と

- 森美術館  
   - Chim↑Pom展：ハッピースプリング <https://www.mori.art.museum/jp/exhibitions/chimpom/index.html>

### 3/21-彩巴先輩と

- Bunkamura ザ・ミュージアム  
   - ミロ展―日本を夢みて <https://www.bunkamura.co.jp/museum/exhibition/22\%5Fmiro/>

### 2/6-パパと

- 府中市美術館  
   - 池内晶子 あるいは、地のちからをあつめて <https://www.city.fuchu.tokyo.jp/art/tenrankai/kikakutenkaisai/2021%5F4%5Fikeuchi.html>  
   - 常設展 <https://www.city.fuchu.tokyo.jp/art/tenrankai/jyosetu/index.html> <https://www.city.fuchu.tokyo.jp/art/tenrankai/jyosetu/index.files/list202112.pdf>

### 1/26 - 小倉遥花と

- 東京都現代美術館  
   - ユージーン・スタジオ 新しい海 <https://mot-solo-aftertherainbow.the-eugene-studio.com>

## 2021

### 12/12 - 清原彩巴と

- 東京都写真美術館  
   - 記憶は地に沁み、風を越え 日本の新進作家 vol. 18 <https://topmuseum.jp/contents/exhibition/index-4033.html>  
   - 松江泰治 マキエタCC <https://topmuseum.jp/contents/exhibition/index-4031.html>  
   - プリピクテ 東京展「FIRE / 火」 <https://topmuseum.jp/contents/exhibition/index-4035.html>

### 12/3

- 森美術館  
   - アナザーエナジー展 <https://www.mori.art.museum/jp/exhibitions/anotherenergy/index.html>  
         - 映像作品の見せ方ってもうちょっとバリエーションあっても良いんと違う？

### 11/13-もっかんのみんなで

- 21\_21 DESIGN SIGHT  
   - ルール？展 <http://www.2121designsight.jp/program/rule/>

### 7/25-関根怜香と

- 国立近代美術館  
   - 隈研吾展新しい公共性をつくるためのネコの５原則 <https://www.momat.go.jp/am/exhibition/kumakengo/>  
	 - 人間がそこにいてこその「建築」みたいなところある  
	 - たてもので溶け合う  
	 - 住む都  
	 - 建物って役割が決まりきっていて、例えば公園のように、寝っ転がってもいいし喋ってもいいし食べてもいいし演劇してもいいし踊ってもいいみたいなとこってなかなかにない。役割が決まってから建物をつくるからかな。  
	 - お金払わないと使えなかったり。  
	 - 待ち合わせるって良いなあ  
	 - 映像で見る建物、実際に建物、暮らしの中にある建物、全部同じ建物でも見え方が変わってくると思う。  
	 - 音と音との隔たり。美術館って映像を展示したりするけど、これから行くはずのところから音が流れてきたりするの、無くせるなら無くしてみてもいいと思う。ネタバレになるし。壁一面にスピーカーを埋め込んで逆位相の音を出して、反対側から聞こえないようにしたりできないかな。  
	 - 音のカーテンとか作り出したりできない？  
	 - 音と音とを隔てる壁。  
	 - 21えもんの中で、無菌空間があるが、その中から音は漏れ出なかったような気がする。それをヒントにしたい。  
	 - →ドラえもんの音を吸い取るやつも探してきたい  
	 - 美術館とかでWiFiが飛ばないのはどういう技術？波に関係している？  
	 - 首にかけるハンディファンのような形で、自分の周りの音を消してくれるデバイス  
	 - ほどよい距離感とは  
	 - 解説文多すぎ。ヨコハマトリエンナーレでも思った。もっと少なくていいよお。  
	 - 映像をループ再生するのいいけど、途中から見始めた人が見にくいから、ループ再生でどこからでも見られる映像にできないのかなあ。見始める場所によって見方が変わる、とかね。

### 7/17-関根怜香と

- GINZA MAISON HERMÈS  
   - エキシビジョン・カッティングス <https://www.hermes.com/jp/ja/story/maison-ginza/forum/210423/>

### 7/8-三塚文佳と

- 国立新美術館  
   - ファッション イン ジャパン 1945-2020―流行と社会 <https://fij2020.jp/>

### 6/20-清原いろは先輩と

- アーティゾン美術館  
   - STEPS AHEAD <https://www.artizon.museum/exhibition\%5Fsp/steps\%5Fahead/>

### 6/6-小倉遥花と

- 東京都現代美術館  
   - ライゾマティクス\_マルティプレックス <https://www.mot-art-museum.jp/exhibitions/rhizomatiks/>  
   - マーク・マンダース—マーク・マンダースの不在 <https://www.mot-art-museum.jp/exhibitions/mark-manders/>  
   - Tokyo Contemporary Art Award 2019-2021 受賞記念展 <https://www.mot-art-museum.jp/exhibitions/TCAA%5F2019%5F2021/>  
   - MOTコレクション コレクションを巻き戻す <https://www.mot-art-museum.jp/exhibitions/mot-collection-210320/>

### 6/3-三塚文佳と

- 東京シティビュー（六本木ヒルズ森タワー52階）  
   - MediaAmbitionTokyo2021 <https://mediaambitiontokyo.jp/>

### 4/11-家族4人で

- 角川武蔵野ミュージアム  
   - だから私は救われたい <https://kadcul.com/event/26>  
   - チームラボ どんぐりの森の呼応する生命 <https://www.teamlab.art/jp/e/acornforest/>  
         - 昼間に行って特に綺麗な訳でもなく。

### 4/3-関根怜香と

- SOMPO美術館  
   - モンドリアン展 純粋な絵画をもとめて <https://www.sompo-museum.org/exhibitions/2021/mondrian/>  
         - SOMPO美術館。作品よりもまずタイトルが目に入るようになっている。  
         - 文字って、その文字が形としてどうかという部分を人々に無視させて、文字情報を与えるのみになってしまう気がする。よほど変な字でない限り、「文字は言語に吸い取られる」  
         - 文字を用いたモンドリアンの数少ない作品だそう  
                  - [色面の楕円 コンポジション2](https://www.artsy.net/artwork/piet-mondrian-composition-in-oval-with-colour-planes-2)

### 3/18 - パパと

- 町田市立国際版画美術館  
   - アーティストたちの室内画 ─見慣れない日常 <http://hanga-museum.jp/exhibition/schedule/2021-454>

### 3/14 - 小倉遥花と

- 国立新美術館  
   - 佐藤可士和展 <https://kashiwasato2020.com>  
         - 美術館では、解説を作品をじっくり見た後に読みたい。だから、忍者屋敷の回転する床（あれなんていうんだろう）の表に作品、裏に解説をつけて、解説という行為（言葉による作品へのアプローチ）を分けて体験させたい。

### 3/8-せきねれいかと

- 東京都庭園美術館  
   - 20世紀のポスター［図像と文字の風景］――ビジュアルコミュニケーションは可能か？ <https://www.teien-art-museum.ne.jp/exhibition/210130-0411%5FConstructivePostersOfThe20th.html>  
	 - なんか、美術館でポスターをまじまじと見るって変な感じ。  
	 - 全体として、一点に集中していたり、目が流れる方向が自然（？）  
	 - いつの日か、今流れてるCMも、美術館で見るようになるのかな。  
	 - その時に、美術としての鑑賞に値するものは、どのくらいなんだろう。  
	 - どうでもいいけど、この展示会のポスターが黒いものが多いからか、めちゃくちゃ反射して自分の顔が見える。  
	 - なんか、若い男の人が、指を刺してるポスターを見ながら、自分で自分に指を刺している。変なの。  
	 - なんか、この手のポスターを実際に今の市場に送り込んでも、「戦後のポスター感」をわざと出しているように見えてしまいそう。  
	 - ショッキングピンクってなんでこんなに目が痛くなるんだろ  
	 - スイスの言語わからないけど、乗っている情報がそもそも、めちゃくちゃ必要最低限な気がする。  
	 - ソ連のポスターは、共産主義なのもあってか赤が印象的に用いられているけど、とっても可愛くて素敵。  
	 - なにげに、紙が褪せて茶色っぽくなってるのも、味を出しているのかもしれない。  
	 - 立体的なデザインも、CGでできるような本当にリアルなものではなくて、奥行きだけが小さくなってる感じがする。  
	 - 日本語って、情報に対する文字数が少なかったり、単語で区切ったりできないから改行しにくそう。デザイン的には扱いづらい文字なのかな。  
	 - フレデリックカンター写真展のポスター→ShotOniPhone感。くみ

### 3/6

- POLA MUSEUM ANNEX  
   - 柏原由佳「1:1」  
         - <https://www.po-holdings.co.jp/m-annex/exhibition/index.html>
- 国立新美術館  
   - DOMANI・明日展 2021文化庁新進芸術家海外研修制度の作家たち <https://www.nact.jp/exhibition\%5Fspecial/2020/domani2021>

### 1/10

- 原美術館  
   - 光-呼吸 時をすくう5人 / Time Flows: Reflections by 5 Artists <https://www.haramuseum.or.jp/jp/hara/exhibition/897>

## 2020

### 12/12

- 21\_21 DESIGN SIGHT トランスレーションズ展 <http://www.2121designsight.jp/program/translations>
- 東京都庭園美術館 生命の庭ー8人の現代作家が見つけた小宇宙 <https://www.teien-art-museum.ne.jp/exhibition/201017-210112\%5FGardenOfLife.html>

### 10/25（日）

- 国立歴史民俗博物館  
   - 性差ジェンダーの日本史

### 10/11 - 小倉遥花と

- 東京都写真美術館  
   - エキソニモ UN-DEAD-LINK アン・デッド・リンク <https://topmuseum.jp/contents/exhibition/index-3817.html>
- 森美術館  
   - STARS展：現代美術のスターたち―日本から世界へ <https://www.mori.art.museum/jp/exhibitions/stars/index.html>

### 10/4

- プロット48  
   - ヨコハマトリエンナーレ2020 <https://www.yokohamatriennale.jp/2020/>

### 9/26

- 横浜美術館  
   - ヨコハマトリエンナーレ2020 <https://www.yokohamatriennale.jp/2020/>

### 9/19

- 日本科学未来館  
   - 第23回文化庁メディア芸術祭受賞作品展 <https://www.miraikan.jst.go.jp/events/202009191551.html>

### 9/13-上田海斗と

- 国立西洋美術館  
   - ロンドン・ナショナル・ギャラリー展 <https://artexhibition.jp/london2020>

### 8/14-パパと

- 町田市立国際版画美術館  
   - インプリントまちだ展2020 すむひと⇔くるひと ―「アーティスト」がみた町田― <http://hanga-museum.jp/exhibition/schedule/2020-444>

### 7/23-パパと

- Bunkamura ザ･ミュージアム  
   - アンコール開催「永遠のソール・ライター」 <https://www.bunkamura.co.jp/museum/exhibition/20\%5Fsaulleiter\%5Fencore>  
         - ソールライター-星野源にも通ずる考え方？  
                  - My photographs have not contributed to the improvement of mankind's condition, but I'd like to think that the work I do gives others pleasure.
- サントリー美術館  
   - ART in LIFE, LIFE and BEAUTY <https://www.suntory.co.jp/sma/exhibition/2020\%5F1/index.html>

### 7/4

- 東京都現代美術館  
   - もつれるものたち <https://www.mot-art-museum.jp/exhibitions/kadist-art-foundation/>  
   - オラファー・エリアソン ときに川は橋となる <https://www.mot-art-museum.jp/exhibitions/olafur-eliasson/>  
   - MOTコレクション いまーかつて 複数のパースペクティブ <https://www.mot-art-museum.jp/exhibitions/multiple-perspectives3/>

### 6/27

- 21\_21 DESIGN SIGHT  
   - ㊙展 めったに見られないデザイナー達の原画 <http://www.2121designsight.jp/program/inspiration>
- 国立新美術館-パパと  
   - 古典×現代2020ー時空を超える日本のアート <https://kotengendai.exhibit.jp/index.html>

### 2/2

- アーティゾン美術館  
   - 開館記念展「見えてくる光景 コレクションの現在地」 <https://www.artizon.museum/exhibition/past/detail/48>