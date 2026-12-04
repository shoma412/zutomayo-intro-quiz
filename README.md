# ずとまよ イントロクイズ

ずっと真夜中でいいのに。／Mrs. GREEN APPLE の全曲から、イントロだけで曲名を当てるクイズ（上のタブで切り替え）。
曲リストの取得と再生には Spotify Web API / Web Playback SDK を使います（Spotify Premium が必要）。

遊ぶ: https://shoma412.github.io/zutomayo-intro-quiz/

## 準備
1. https://developer.spotify.com/dashboard でアプリを作成
2. Redirect URIs に `https://shoma412.github.io/zutomayo-intro-quiz/` を追加
3. Web API と Web Playback SDK にチェック
4. Client ID をページに貼ってログイン
5. 自分以外が遊ぶときは User Management にその人の Spotify メールアドレスを追加（5人まで）

音源ファイルは含まれていません。再生はすべて各自の Spotify アカウント経由です。
