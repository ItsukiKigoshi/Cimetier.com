# Cimetier.com
- お気に入りの/訪問済みの美術館を保存, 共有できる.
- 少なくとも私1人が熱狂的なユーザであるような．

- 世界中の美術館/博物館+展覧会を巡った記録/訪れたい場所を保存できるWebサイト.  
   - 作品の墓場 (cimetière) と揶揄されてきた世界中のmuseumを巡ることができる.  
      - Paul Valéry ["Le problème des musées"](https://classiques.uqam.ca/classiques/Valery%5Fpaul/probleme%5Fdes%5Fmusees/probleme%5Fdes%5Fmusees.html) (1923)  
      - Filippo Tommaso Marinetti [« Manifeste du Futurisme »](https://pierre-lamble2.eu/resources/Expos%C3%A9s%5FBTS/Manifeste%20du%20Futurisme.pdf) (1909)  
   - とりあえずはテキストのみで記録.  
   - 博物館/美術館/ギャラリーなどでカテゴライズ.  
   - teamLabのようなアミューズメントパークまで取り込むかは要議論

- 敢えて非動的な（jQueryっぽい？）UIにしたいかも．気の散らない．
  - カルーセルは動かないし動画も表示されない
  - そのためには，あえて書き慣れていないSvelteやDjangoに挑戦してみても良いだろう
    - SvelteKit
      - https://www.offerzen.com/community/svelte-origins-documentary
        - SvelteのInteractivityやnicheさ, minimalityは芸術を扱う今回のプロジェクトにとても近そう
        - \[slug\]で生成されるページはstaticになる？検索エンジンにindexされないなら検索に不利?
          - https://svelte.dev/docs/kit/seo
      - とりあえずSvelteKitでつくりはじめて，必要になればAstroに載せる
      - 特徴: アニメーション，エッジ環境，軽快さ，シンプルさ
    - Vue+Nuxt
    - モバイルアプリかするなら他の技術選定?
    - Hono
  - 古き良きインターネットと，人間性への回帰
  - 近頃のWebは動的が過ぎる
  - https://www.allmusic.com/
  - https://rateyourmusic.com/
  - https://musicbrainz.org/
  - Loadingアイコンやスケルトンがベストプラクティスとされているが本当にそうか？別に何も表示されなくても良くないか？
  - AIに任せるとそんな静的なサイトは出ないだろうから自分で書かないとだな
- なるべくWeb標準で長続き
- No AI Code Writing Policy
  - LLM is only used for Quality and Security Management (Not for Design and Creativity)

## Deployment

- 見積りする

- [AWS Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/get-started-sveltekit.html)
- [Google Cloud Run](https://docs.cloud.google.com/run/docs/quickstarts/frameworks/deploy-sveltekit-service)
- [Vercel](https://vercel.com/docs/frameworks/full-stack/sveltekit)
- [Railway](https://docs.railway.com/guides/sveltekit)
- [Cloudflare](https://developers.cloudflare.com/pages/framework-guides/deploy-a-svelte-kit-site/)
- [Render](https://render.com/docs/deploy-sveltekit)
- [Fly.io](https://fly.io/docs/js/frameworks/svelte/)
- [Netlify](https://docs.netlify.com/build/frameworks/framework-setup-guides/sveltekit/)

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
 - とりあえず博物館法，とかICOM会員とかで基準を決めてやりたい．特定の都市とか（ドミナント戦略やで！）
---
# Development
## 検討
- Frontend: 仮にSvelte+Astro?
- DB: Timetable.icuでCloudflareを使い倒したので，今度はVercel (+Neon), さくら，Oracle, GCP, AWS当たりに挑戦してみたい
- CapacitorでiOSとAndroidネイティブアプリ
  - 一般社団でDUNS(?)番号もらえるかな
- GitLab
