# CYBER TYPE

## そのまま使う(無料・設定不要)
ZIPを展開して `cyber_type.html` を開く。教育管理は「この端末だけ」で動きます。
- 先生: 設定 → プロダクトコードを有効化 → 先生
- 生徒: 設定 → プロダクトコードを有効化 → 生徒

## 別の端末と使う(Firebase無料のSparkプラン。Cloud Functionsは不要)
1. プロジェクト作成 → Authenticationで「匿名」と「Google」を有効化
2. Realtime DatabaseとFirestoreを作成
3. ウェブアプリの設定値を `online/firebase-config.js` に入力
4. このフォルダで `npm i -g firebase-tools` → `firebase login` → `firebase use --add` → `firebase deploy`
5. 公開された `/cyber_type.html` を開く

## 限界
- サーバー処理がないため、得点の改ざん、パスワードの総当たり、ブラウザデータ消去による管理回避は防ぎきれません。
- 端末内モードは開発者ツールで簡単に解除できます。
