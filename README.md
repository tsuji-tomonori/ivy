# ivy

<img src="docs/assets/logo.png" alt="ivy logo" width="200"/>

- Claude Code がMCPを介して利用するタスク管理ツール
- 人間によるタスクの追加/確認も可能

## Quick Start !

```shell
claude mcp add ivy -- uvx --from git+git+https://github.com/tsuji-tomonori/ivy ivy start-mcp-server --context ide-assistant --project $(pwd)
```

## 目的

Claude Code は作業時に計画を立てることがありますが, 時にその計画を忘れ作業を完了させます.

ivy では, Claude Code が立てた計画をタスクとして管理し, 進捗を管理します. これにより, Claude Code がタスクを忘れることなく作業を完了させるようアシストします.

## 重要な概念

### ユーザー

ivy はClaude Code によるMCP を介した操作を第一に設計します.

ユーザー(=人間) による操作もできるよう, CLIを提供します.

### タスク

Claude Code が行うべき作業を記したオブジェクトです.

Claude Code はivy のMCP を介して, タスクを追加/確認, ステータスを変更させることができます.

- **TODOタスク**
  - 主にClaude Code が MCP を通じて登録するタスクです
  - ユーザーが手動で登録することも可能です
  - ステータスを完了にすると, Claude Code から不可視となります
- **テンプレートタスク**
  - ユーザーが事前に登録するタスクです
  - 単体テストの実行やフォーマットチェックなど, 各セッションで繰り返し実施する作業を想定します
  - あるセッションにおいてステータスを完了としても, 別のセッションでは未実施として再利用できます

### ステータス

タスクの状態を表します.

- **未着手**
  - 初期状態です
  - タスクは実行されていません
- **完了**
  - タスクが完了したことを示します
  - 完了したタスクは, Claude Code から見えなくなります

### スコープ

タスクは, グローバル > プロジェクト > セッション の3階層で管理します.

- **グローバル**
  - すべてのプロジェクト, セッションから参照可能です
  - コーディング規約のチェックや共通の品質保証手順を追加することを想定します
  - ユーザーのみタスクを登録可能です
  - テンプレートタスクは, `~/.ivy/template.json` にて管理します
- **プロジェクト**
  - Claude Code は, 特定のプロジェクト配下で作業する場合にのみ参照可能です
  - プロジェクトに関する作業タスクを想定します
  - LLMによるタスク登録が可能ですが, ユーザーによる同意のもとに登録します
  - テンプレートタスクは, `{PROJECKT_HOME}/.ivy/template.json` にて管理します
- **セッション**
  - LLMは, 特定のセッション (Claude Code セッション) にのみ参照可能です
  - 作業単位のタスクを想定します
  - LLMは自由にタスクを登録できます
  - セッションスコープにはTODOタスクのみ登録できます

### 条件

タスクの実行可否や、タスクのステータスを定める指針です. テンプレートタスクに対してのみ設定できます.

- **決定論的条件** (deterministic)
  - プログラム的に判定できるものです

  - 現在サポートしている決定論的条件は以下です.

| type        | 適用時期       | 概要                                           | 詳細                                                         |
| ----------- | -------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| file_filter | 実行可否判断   | 編集されたファイルのパターンマッチ             | 次の glob 構文にマッチした場合, LLMにタスクが見られるようにします.<br/><br/>`/`パスセグメントを分離する<br/>`*`パスセグメント内の0個以上の文字に一致する<br/>`?`パスセグメント内の1文字に一致する<br/>`**`任意の数のパスセグメントに一致します（0を含む）<br/>`{}`条件をグループ化する（たとえば、`{**/*.html,**/*.txt}`すべてのHTMLファイルとテキストファイルに一致する）<br/>`[]`一致する文字の範囲を宣言する(`example.[0-9]` は次のファイルにマッチします `example.0`, `example.1`, …)<br/>`[!...]`一致する文字の範囲を否定する(`example.[!0-9]` は次のファイルにマッチしますが `example.a`, `example.b`, 次のファイルにはマッチしません `example.0`) |
| cmd_filter  | ステータス判断 | 任意のコマンド実行後の結果によるパターンマッチ | 指定されたコマンドを実行した結果, <br /> 異常終了した場合 → ステータスは変更されません<br /> パターンマッチにヒット → ステータスを完了にします |

- **確率論的条件** (probabilistic)
  - 判断をClaude Code にさせるものです
  - typeは`probabilistic` 固定です

## template.json

`template.json` では, テンプレートタスクを管理します.

```json
[
  {
    "id": "run_tests",               // テンプレートタスク識別子 (任意の文字列)
    "title": "単体テストの実行",        // タスクのタイトル
    "description": "pytest を実行してユニットテストを確認する", // タスクの詳細
    "conditions": [
      {
        "type": "file_filter",       // 決定論的条件の種類
        "pattern": "**/tests/**"     // 条件パラメータ (glob パターン)
      }
    ],
    "task_type": "template"          // タスク種別 (固定で "template")
  },
  {
    "id": "lint_format",
    "title": "コードフォーマットチェック",
    "description": "フォーマッタが掛かっていないファイルがないか確認する",
    "conditions": [
      {
        "type": "cmd_filter",           // コマンド出力による条件
        "command": "black --check .",   // 実行するコマンド
        "pattern": "would reformat"     // 出力に含まれていたらステータスを完了にするパターン
      }
    ],
    "task_type": "template"
  },
  {
    "id": "readme_review",
    "title": "READMEレビュー",
    "conditions": [
        {
            "type": "probabilistic",   // 確率論的条件
            "prompt": "README に大きな変更があった場合のみ実行"
        }
    ]
  },
  {
    "id": "format",                    // 条件なく実行する
    "title": "format実行",
    "description": "ruff format を実行する",
  }
]
```

`id` はテンプレートタスクを識別するための任意の文字列です. `template.json` 内で一意である必要があります.

`conditions` は決定論的または確率論的条件をリストで持たせます. 確率論的条件の場合は例えば以下のようになります.

条件を指定しないテンプレートタスクも定義できます. その場合は常にClaude Code が見られるようにします.

## MCP

MCPとして公開する関数は以下の通りです.

| 関数名                   | 引数                                | 戻り値                         | 詳細                                                         |
| ------------------------ | ----------------------------------- | ------------------------------ | ------------------------------------------------------------ |
| `create_task`            | `description: str` タスクの詳細     | `None`                         | タスクを作成します                                           |
| `list_not_started_tasks` | `None`                              | `list[Task]`: タスクの詳細一覧 | 完了していない対象のタスクの一覧を取得します.<br />対象がない場合, 空のリストを返します. |
| `get_task`               | `task_id: int` – 取得対象タスクのID | `Task`: タスクの詳細           | タスクIDをもとに対象のタスクを1件取得します.<br />存在しない場合, エラーを返します. |
| `mark_task_as_done`      | `task_id: int` – 更新対象タスクのID | `None`                         | 対象のタスクを完了にします.                                  |

## CLI

ユーザーへ提供するCLIのコマンドは以下の通りです.

```text
Usage: ivy [OPTIONS] COMMAND [ARGS]...

Claude Code が利用するタスク管理ツール (MCP 経由)
人間ユーザーによるタスク管理操作も可能

Options:
  -h, --help     このヘルプを表示します
  -v, --version  ivy のバージョンを表示します

Commands:
  add        新しいタスクを追加します
  list       タスクを一覧表示します
  get        指定したタスクの詳細を表示します
  done       指定したタスクを完了にします
  template   テンプレートタスクを管理します
```

### `add`

```text
Usage: ivy add [OPTIONS] [DESCRIPTION]

新しいTODOタスクを作成します

Arguments:
  DESCRIPTION   タスクの詳細説明

Options:
  -h, --help                             このコマンドのヘルプを表示します
```

### `list`

```text
Usage: ivy list [OPTIONS]

タスクを一覧表示します

Options:
  -s, --scope [global|project|session]   表示するスコープを指定します
  -p, --project PATH                     プロジェクトスコープの場合にプロジェクトルートを指定します
  -S, --session NAME                     セッションスコープの場合にセッション名を指定します
  -a, --all                              完了タスクも含めて表示します
  -h, --help                             このコマンドのヘルプを表示します
```

### `get`

```text
Usage: ivy get [OPTIONS] [TASK_ID]

指定したタスクの詳細を表示します

Arguments:
  TASK_ID   取得対象のタスクID

Options:
  -h, --help                             このコマンドのヘルプを表示します
```

### `done`

```text
Usage: ivy done [OPTIONS] [TASK_ID]

指定したタスクを完了にします

Arguments:
  TASK_ID   完了対象のタスクID

Options:
  -h, --help                             このコマンドのヘルプを表示します
```

### `template`

```text
Usage: ivy template [OPTIONS] COMMAND [ARGS]...

テンプレートタスクを管理します

Commands:
  list    登録されているテンプレートタスクを一覧表示します
  remove  指定したテンプレートタスクを削除します

Options:
  -s, --scope [global|project]   テンプレートスコープを指定します (default: project)
  -p, --project PATH             プロジェクトスコープの場合にプロジェクトルートを指定します
  -h, --help                     このコマンドのヘルプを表示します
```
