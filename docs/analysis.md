# 分析: model-harbor

- 更新日: 2026-12-27
- 対象: `6b6da5f`
- 結論: 良い点は、認証と変換部品にテストがあり、README が現状を正しく書くこと。弱点は、認証の追加で中継の接続が外れ、呼ぶと 501 になること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードは動かしておらず、外部の API にも触れていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- 機能を足す前に、`internal/router` を `internal/httpapi/server.go` につなぐ(R1)。以前の接続(`git show 883ae70:cmd/modelharbor/main.go`)は認証が無いので、そのまま戻さない。`/v1/chat/completions` は `RequireAuth` の内側に置いたままにする。OPA・キャッシュ・コスト記録・Dockerfile は、この後に回す。
- `docs/spec.md`・`docs/tech-stack.md`・`docs/data-model.md` は設計の目標として読む。実装済みの一覧ではない。たとえば OPA・Redis・PostgreSQL の依存は `go.mod` に無い。実装の範囲は README の Status と `go.mod` で確かめる。
- ルールの仕組みを作るときは、`docs/adr/ADR-002-opa-policy.md` のトレードオフ欄を先に読む。最初は YAML と Go の単純な照合で代替し、後で OPA に移すと書いてある。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 進み方 | 注意 | 最後のコミットは 2026-11-23。マージした PR のうち `internal/` の機能を足した題のものは #2(2026-07-18)と #5(2026-08-07)で、後の PR の題は CI と文書。`README.md` の Status は「初期の骨組み」。open の Issue は持ち越し受け箱の #16 だけで、open の PR は無い |
| 動く範囲 | 悪い | `internal/httpapi/server.go` の `handleChatCompletions` は常に 501 を返す。今 `router.New` を呼ぶのは `internal/router/router_test.go` だけ(R1) |
| テスト | 良い | 2026-11-23 の master の CI ログで、全体のカバレッジは 76.0%(閾値 70%)。`httpapi` 97.7%、`router` 81.0%、`provider` 76.1%。`cmd/modelharbor` は 0.0% |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 認証、2 社向けの変換、モデル名での振り分けはコードとテストがある。残る最初の一歩は接続(R1)。2026-11-23 の CI と gitleaks は成功。#16 には、次の実験の候補と Docker イメージ化の案がある(2026-11-29 と 2026-12-26 の記録)。
- まとめる材料: 追跡ファイルは 25 個と小さい。置き先の候補と移す手間は未確認。
- archive の材料: 中継は 2026-08-08 から HTTP で使えない状態が続いている(コミット `9bf2198`)。2026-11-23 の後にコミットが無い。
- 決めるのに要る事実: このゲートウェイを実際に使う予定や、呼び出し元があるか。リポからは分からない。

## 改善点

### R1 `/v1/chat/completions` を router につなぐ

- 優先: 高
- 観点: 動く範囲
- 状態: 未着手
- 根拠: `internal/httpapi/server.go` 29-39 行は固定の 501。`cmd/modelharbor/main.go` はプロバイダーを作らない。`internal/router/router.go` は振り分けを実装済みだが、テスト以外から呼ばれていない。#2 では `main.go` が router を起動していたが、認証を足した #5(`9bf2198`)で固定の 501 に置き換わった。Issue #1(Phase 1 のプロキシ)は 2026-07-18 に閉じているが、`docs/implementation-guide.md` 9 行の完成条件「curl で両方に通る」は今の接続では満たせない
- 直し方: Go で。`main.go` で `NewOpenAI` と `NewAnthropic` を作り(キーと接続先は環境変数)、`NewMux` に router を渡して 501 の代わりに使う。`stream: true` は未対応なので 400 にする。エラーは今の認証エラーと同じ JSON の形にする(`router.go` は平文の `http.Error`)。README の Usage・API・Status も直す
- 完了条件: 偽の上流(`httptest`)を使う `go test ./...` で、認証付きの `gpt-` と `claude-` の要求がそれぞれの上流に届いて 200 になる。認証なしは 401 のまま。CI のカバレッジが 70% 以上
- Issue: なし

### R2 変換で黙って落ちる内容をなくす

- 優先: 中
- 観点: 動く範囲
- 状態: 未着手
- 根拠: `internal/provider/types.go` の `ChatRequest` は 4 項目だけなので、`temperature` や `tools` などは OpenAI 向けでも転送されない。`anthropic.go` 112 行は `system` が複数あると最後の 1 つだけ残す。126-128 行は応答の最初のブロックの本文だけを返す。129-132 行は `max_tokens` 以外の終了理由をすべて `stop` にする。R1 でつなぐと、利用者から見える違いになる
- 直し方: Go で。`system` は順に連結し、応答は `text` のブロックをすべて連結する。`tool_use` などの終了理由は対応表を作る。扱わない要求の項目は、黙って捨てずに 400 にするか、OpenAI 向けは本文をそのまま転送する。どちらかを決めて `docs/spec.md` に書く
- 完了条件: `system` が 2 つの要求、本文ブロックが 2 つの応答、`temperature` を含む要求のテストが `go test ./internal/provider/...` で通る
- Issue: なし
