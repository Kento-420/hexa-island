# HEXA ISLAND

六角タイルの島を切りひらく、3〜4人用の資源あつめと陣取りのゲーム。ブラウザだけで動く。

- CPUと遊ぶ（よわい／ふつう／つよい）
- 1台をまわして遊ぶ
- 友達とオンライン：部屋コードか招待リンク（`?room=コード`）で集まる。ログイン不要。部屋を作った人の端末が親になり、全員がそこへ直接つながる（PeerJS）
  - 待合で全員が「準備OK」を押すと、ホストが始められる
  - 通信が切れても対戦は終わらない。自動でつなぎ直し、ページを開き直しても同じリンクなら同じ席にもどる
  - 切れた人の席は、ホストが「CPUに代わってもらう」を押せる。本人がもどると自動で交代する

## 作り
- `src/engine.js` ルール（状態はただのJSON、`apply(S, seat, action)`）
- `src/ai.js` CPUの考え方
- `src/app.js` 画面と通信
- `src/template.html` 見た目（HTMLとCSS）
- `index.html` `peerjs.min.js` は `node src/build.js` で作られる公開用ファイル

## 確かめ方
```
node src/test_engine.js   # ルール：自動対戦300ゲーム
node src/test_lv.js       # CPUの強さの差
node src/test_counter.js  # 交渉の逆提案
```
