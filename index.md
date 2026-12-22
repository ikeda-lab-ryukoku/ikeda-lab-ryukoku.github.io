---
layout: default
title: ホーム
kind: home
---
{::nomarkdown}
<main id="top">
<div class="hero">
<div class="say"><h1>人と機械、<br><span>見るを究める</span></h1>
<p>池田研究室のテーマは<span style="white-space:nowrap">ビジョン</span>です．「見ること」だけでなく，「見えないこと」も含みます．人の視覚，機械の視覚，拡張現実感の三つを柱に，見る力を広げ，見えない人の行動を支えます．</p></div>
<img data-p="eyes hess visor goggles reach" alt=""><noscript><img src="img/eyes.webp" alt="両眼の向きを調べる眼科の検査機器"></noscript>
</div>
<section id="kenkyu">
<div class="eye" style="margin-top:0"><h2>人の視覚<small>ヒューマンビジョン</small></h2><p>人は，どこを，どのように見ているのか．眼の動きと視覚の働きを正しく測ることから，見るしくみに迫ります．</p></div>
<div class="half">
<figure><svg viewBox="0 0 400 300" role="img" aria-label="視線の動きの模式図"><g fill="none" stroke="#1d1f1e" stroke-width="1.2"><path d="M70 206 128 96 206 142 292 74 338 178 238 232"/></g><g fill="#1d1f1e" fill-opacity=".13" stroke="#1d1f1e" stroke-width="1.2"><circle cx="70" cy="206" r="15"/><circle cx="128" cy="96" r="27"/><circle cx="206" cy="142" r="12"/><circle cx="292" cy="74" r="20"/><circle cx="338" cy="178" r="14"/></g><circle cx="238" cy="232" r="33" fill="#c8371f" fill-opacity=".85"/></svg>
<h3>視線を測る</h3><p>人が何かをじっと見つめた瞬間を見つけ出し，それを手がかりに視線の計測を自動で合わせる方法を研究しています．歩きながらでも，見ている物が正しく分かることを目指します．</p></figure>
<figure><img loading="lazy" data-p="hess chart chart2 plates" src="img/hess.webp" alt="壁に映した赤い格子で，両眼の動きを調べる実験"><h3>視覚の働きを調べる</h3><p>斜視，視力，色覚などの検査を，ゴーグル型の装置ひとつで行う方法を研究しています．従来の検査機器とも比べながら，確かさを調べています．</p></figure></div>
<div class="eye"><h2>機械の視覚<small>コンピュータビジョン</small></h2><p>カメラの映像から，機械は何を読み取れるのか．自分の居場所や物の位置を，映像だけから正しく求めます．</p></div>
<div class="half">
<figure><img loading="lazy" data-p="points points2" src="img/points.webp" alt="カメラ映像から見つけた目印の点"><h3>自分の場所を知る</h3><p>カメラの映像から目印となる点を見つけ，自分の位置と向きを割り出します．動くうちに少しずつたまるずれを，どう抑え，どう人に伝えるかを探っています．</p></figure>
<figure><img loading="lazy" src="img/rays.webp" alt="岩壁の画像に位置を求めるための線を重ねたところ"><h3>物の位置を求める</h3><p>いくつもの場所から見た映像を照らし合わせ，物の位置を正確に求めます．離れた岩壁にある小さな金具の位置も，近づかずに登録できることを目指します．</p></figure></div>
<div class="eye"><h2>拡張現実感<small>AR</small></h2><p>読み取った情報を，どうすれば人に役立つ形で届けられるのか．目の前の世界に，情報を絵や音で重ねます．</p></div>
<div class="half">
<figure><img loading="lazy" data-p="route hero visor" src="img/route.webp" style="object-position:50% 38%" alt="岩壁に重ねて表示したルート"><h3>見える形で重ねる</h3><p>とっさの掛け声を文字にして見せる，岩場に登る道を描く．気づきにくいものや，そこにないものを，目の前に示します．</p></figure>
<figure><img loading="lazy" data-p="climb touch reach" src="img/climb.webp" alt="ゴーグル型の装置をつけて壁を登るところ"><h3>見えない人に，音で届ける</h3><p>視覚障碍者が壁を登るとき，次に手をかける場所を，その方向から聞こえる音で伝えます．声で導く案内役に頼りきらず，自分で探しながら登れることを目指します．</p></figure></div>
</section>
<section id="hoshin"><div><h2>研究室は，<br>職業訓練所．</h2></div><div>
<p>研究者である教員の仕事を，インターンシップのように体験できる場所．実際に世の中に役立つ事を題材とした学習環境を提供します．</p>
<p>最も重視するのは，コミュニケーション技術です．仲間どうしで上手くやり取りすることにとどまらず，技術的に複雑な事を，立場が大きく異なる人に正確に分かりやすく伝え，認識する技術を含みます．</p>
<p>動画作成，プレゼンテーション，プログラミング，その他の研究室活動を通して，大学教育ではカバーされていない技術を鍛え抜くことができます．</p>
<a class="more" href="https://www.youtube.com/@ikeda-lab">研究室の動画を見る</a></div></section>
<section id="hito"><h2>メンバー</h2><div class="members" data-kind="members">
{% capture t %}{% include_relative members.md %}{% endcapture %}{{ t | split: "# 修了生" | first | split: "# メンバー" | last | markdownify }}</div>
<a class="more" href="members.html">修了生・卒業生を見る</a></section>
<section id="shinro"><h2>卒業後の進路</h2><div class="members" data-kind="members">
{% capture t %}{% include_relative members.md %}{% endcapture %}{{ t | split: "# 卒業後の進路" | last | markdownify }}</div></section>
<section class="two" id="katsudo"><div><h2>最近の活動</h2><div class="latest" data-kind="activities">
{% capture t %}{% include_relative activities.md %}{% endcapture %}{% assign n = 0 %}{% assign t = t | newline_to_br | split: "<br />" %}{% for l in t %}{% assign s = l | strip %}{% assign k = l | lstrip | slice: 0, 2 %}{% assign ind = l | remove: "
" | slice: 0, 1 %}{% if k == "- " and ind == "-" and n < 4 %}{% assign n = n | plus: 1 %}{{ s | markdownify }}{% endif %}{% endfor %}</div>
<a class="more" href="activities.html">すべての活動を見る</a></div>
<div><h2>受賞</h2><div class="latest" data-kind="entries">
{% capture t %}{% include_relative awards.md %}{% endcapture %}{% assign n = 0 %}{% assign t = t | newline_to_br | split: "<br />" %}{% for l in t %}{% assign s = l | strip %}{% assign k = l | lstrip | slice: 0, 2 %}{% assign ind = l | remove: "
" | slice: 0, 1 %}{% if k == "- " and ind == "-" and n < 3 %}{% assign n = n | plus: 1 %}{{ s | markdownify }}{% endif %}{% endfor %}</div>
<a class="more" href="awards.html">すべての受賞を見る</a></div></section>
<section id="kuwawaru"><h2>研究室に加わりたい方へ</h2><p>修士・博士課程への進学，働きながらの研究，退職後の学び直し，企業や大学からの研究参加．国籍も年齢も問わず，見ることの研究に関心のある方を歓迎します．</p><a class="more" href="join-ja.html">募集について</a><a class="more" href="join.html" lang="en">Join us (English)</a></section>
<section id="basho"><h2>交通案内</h2><p>〒520-2123 滋賀県大津市瀬田大江町横谷1-5<br>龍谷大学 瀬田キャンパス 6号館<br>研究室14（203），学生実験室10（B111）</p>
<a class="more" href="https://maps.app.goo.gl/XARKd7ithry7agER7">地図を開く</a></section>
</main>
{:/nomarkdown}
