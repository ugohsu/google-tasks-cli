---
name: google-tasks
description: Google Tasks のタスクを gtasks コマンドで読み書きする。ユーザーが Google Tasks・ToDo・タスクの確認、追加、完了、期限変更を頼んだときや、今日の作業一覧・日報を作るときに使う。
---

# Google Tasks (gtasks)

`gtasks` は Google Tasks API を呼ぶ自作の CLI。結果は JSON で標準出力に出る。失敗すると終了コード 1 で、理由が標準エラーに出る。

## 読む

```sh
gtasks lists                              # リストの一覧 (id, title)
gtasks list --all-lists                   # 全リストの未完了タスク。各タスクに "list" (リスト名) が付く
gtasks list -l 仕事                       # リストは名前か ID で指定。省略すると既定のリスト
gtasks list --all-lists --due-by 2026-10-16   # 期限がその日以前のもの
gtasks list --all-lists --completed-since 2026-10-16  # その日以降に完了したものも含める (日報用)
```

タスクの項目: `id`, `title`, `notes`, `status` (`needsAction` / `completed`), `due` (YYYY-MM-DD), `completed`, `parent` (サブタスクのとき親の id)。並びは親のすぐ後に子が来る。

## 書く

タスクの操作には、そのタスクがあるリストを `-l` で渡す (省略すると既定のリスト)。

```sh
gtasks add "タイトル" -l 仕事 -n "メモ" -d 2026-10-20   # -p 親ID でサブタスクにする
gtasks update TASK_ID -l 仕事 --title "新しいタイトル" -n "メモ" -d 2026-10-21
gtasks update TASK_ID -l 仕事 --no-due
gtasks move TASK_ID -l 仕事 --to 家        # 別のリストへ移す。-p 親ID でそのリストのタスクのサブタスクにする
gtasks move TASK_ID -l 仕事 -p 親ID        # 同じリストの中でサブタスクにする
gtasks done TASK_ID -l 仕事
gtasks undone TASK_ID -l 仕事
gtasks delete TASK_ID -l 仕事
```

## 注意

- 追加・変更・移動・完了・削除は、ユーザーが頼んだもの、またはユーザーが確かめた案だけを実行する。削除は取り消せないので、対象のタイトルを示して確認してから行う。
- リストを移すときは、足して消さずに `move` を使う (ID・メモ・日付が残り、サブタスクも一緒に移る)。`-p` を省くと一番上の階層になるので、サブタスクを移すときは親も渡す。親から外すだけなら `--to` に同じリストを渡す。
- Web の画面の「期限」(締切) は API から見えず、`move` で残るかは確かめていない。
- 期限は日付だけ。時刻を付けたい予定は Google Calendar に入れる。
- 優先度・タグはない。込み入った内容は `notes` に書く。
- 画面で設定した繰り返しは API からは見えず、1 件のタスクとして見える。
- 「まだ認可されていません」「リフレッシュトークンが失効」と出たら (アプリが「テスト」状態なので週に一度ほど起きる)、`gtasks auth-url` を実行して出た URL をユーザーに渡し、ブラウザで許可したあとに飛ばされた `http://127.0.0.1:8765/?...` の URL (「接続が拒否されました」の画面でよい) を貼ってもらう。貼られたら `gtasks auth-finish '<その URL>'` を実行し、元の作業に戻る。認可コードは数分で切れるので、間が空いて失敗したら `auth-url` から出し直す。
- 認可が切れたときは、そのたびに Anthropic 公式の Google Tasks コネクタ (claude.ai のコネクタ、Claude Code の MCP) が出ていないかを調べて、ユーザーに伝える。公式のものがあれば、週に一度の認可のやり直しがいらなくなるかもしれないため。
