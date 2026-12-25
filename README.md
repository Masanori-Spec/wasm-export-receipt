# WasmExportReceipt | WebAssembly export の参照先を守るレシート

[配布ZIPをダウンロード](./WasmExportReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


WebAssembly の関数 index 空間は import 関数が先に並び、定義関数が続きます。バイナリ処理やパッケージングで import や定義関数を追加・並べ替えたとき、export の名前が残っていても index が古いままだと別の関数を指すことがあります。異なるシグネチャだけでなく、同じシグネチャの異なる関数を指す事故も正常な Wasm として検証を通過し得ます。

WasmExportReceipt は旧モジュール・候補モジュールを読み、選択した関数exportの旧同一性（関数型と純粋整数ローカル処理の body バイトSHA-256、または import の module/name/型）を候補内で確認します。対応が一つであれば候補を提示し、複数なら明示的な index の指定を要求。選択export同士の alias の分裂・統合を拒否し、成立時だけ候補のexport indexを局所修復します。選択以外のexport・コード・型・import・memory・table・global・データ・custom section は元バイトのまま維持します。

無料オフラインCLI。**入力モジュールは Node.js の WebAssembly.validate による妥当性確認だけを行い、実行・インスタンス化しません。**

## 試す

Python 3.10+ 標準ライブラリと、既にインストール済みの Node.js（実測24.24.0）が必要です。ZIPを展開し WasmExportReceipt ディレクトリから実行。

    python wasmreceipt.py inspect examples/01-import-shifts-defined/old.wasm
    python wasmreceipt.py inspect examples/01-import-shifts-defined/candidate.wasm
    python wasmreceipt.py policy examples/01-import-shifts-defined/old.wasm examples/01-import-shifts-defined/candidate.wasm examples/01-import-shifts-defined/intent.json > policy.json
    python wasmreceipt.py plan examples/01-import-shifts-defined/old.wasm examples/01-import-shifts-defined/candidate.wasm policy.json > receipt.json
    python wasmreceipt.py apply examples/01-import-shifts-defined/old.wasm examples/01-import-shifts-defined/candidate.wasm policy.json receipt.json restored.wasm
    python wasmreceipt.py undo restored.wasm receipt.json candidate-back.wasm

Windows は py -3 でも可。JSONリダイレクトがUTF-8になる cmd.exe/PowerShell7+ を使用。apply/undoの出力先は存在しないファイル名。終了コード0=成功、3=plan HOLD、2=対象外・不正・適用拒否。

### 選択と証拠

intent.json で、選択した旧関数export名と許可する候補indexを記載。null は指紋が一致する候補が一つの場合だけ自動選択する指定です。

    {"select":[{"export":"api","candidate_index":null}]}

inspect は section指紋・関数型・import/定義関数の index・body指紋・export参照先、証明対象可否を表示。policy は旧・候補ファイルSHA-256、選択exportの旧/候補観察値、候補可能index、解決した対象を結び付けます。確認後に計画してください。選択旧exportは関数でなければならず、候補に同名関数exportが存在する場合だけ index 修復できます。候補名欠落・種類変更・指紋不一致・不明確な複数候補・選択alias分裂/統合はHOLD。明示indexも旧指紋に一致しなければ拒否します。複数選択は全成立のみ出力します。

READY レシートには選択indexの元/新LEB128、選択aliasと他の候補exportの関係、出力SHA-256、元export sectionの escrowを記録。apply は実際に計画を再計算して一致を検証し、Node native validation を通した新規ファイルのみ作成。undo は復元後の候補SHA-256まで照合します。選択indexは最短u32 LEB128で書き換え、export payload長が同じなら元の section sizeの表現を維持、長さが変わる場合だけ再符号化。元の export count・名前・種類・非選択entryは完全維持。変更不要なら候補ファイル全体をそのまま出力。

### 例

32件の合成例（20 READY、12 HOLD）、旧/候補/修復の実 Node 出力を native-output.json に同梱。実行したのはこの自作合成例とテストだけです。

- 01/03: import 追加で定義関数・re-exportの index がずれる
- 04: type index の並べ替えでも型内容で照合
- 05/06: 同一bodyの別関数が複数なら明示 index 選択を要求
- 07: call命令の body 完全一致でも呼出し先が変わる反例、opaque扱いで保留
- 10/11/12: 選択export alias の維持・分裂/統合拒否
- 13/14/25: 127/128 index・section sizeのLEB128境界
- 16/30: memory/table/global/data/element・非選択opaque関数保持
- 19: 意味が同じでも符号化 body が違う場合は保留
- 31: 同じ整数除算のtrapを実測

## 重要な対象範囲

- 1MiB以下の core Wasm binary version 1、関数512、関数型256、export512、import512、section128、body64KiB、ローカル512、名前256 UTF-8 bytes、選択1～8。選択名は128 UTF-8 bytes以下/制御文字なし。空名・Unicode名対応。
- 関数型は i32/i64/f32/f64、引数16・戻り値最大1。table funcref/externref、通常32bit memory、数値globalと限定した初期化式、start、MVP型の関数index element segment（flags 0～3）・data flags 0～2/data countを対象。custom sectionは内容を解釈しません。GC/タグ/shared/memory64/複数戻り値・ref local型などの外部構造は対象外。
- 選択定義関数に限り、引数・ローカル・戻り値はi32/i64のみ、最大64ローカル（引数込み）、4,096命令。ローカルget/set/tee、const、drop、nop、整数比較/算術/bit/shift、限定整数変換などの直線的処理のみ。call、global、memory、table、float、制御分岐等は同一性の証明対象外。opaqueな既存関数は元バイトのまま保持し、Nodeの全モジュール妥当性確認を必須にします。
- bodyの完全バイト指紋は保守的です。最適化・符号化変更による意味同値を推定しません。importの同名同型はリンク先の身元契約であり、ホスト実装の振る舞いが同じとは証明しません。選択間のalias関係のみ維持し、非選択exportへのalias関係の変化をレシートに明示。外部customメタデータ・ABI利用側・実運用の初期化や挙動は検証対象外です。
- 利用者の入力は native validation のみ。WASI、import先へのアクセス、実行、ネット送信なし。ファイル内の名前などもレシートに含まれます。秘密・資格情報・個人情報・実本番モジュールを入力せず、合成・非機密の資料に限ってください。Nodeのバリデーションは実行可能性・安定性・正しい業務ロジック・安全性を保証するものではありません。SHA-256は誤操作防止で、電子署名ではありません。

## 検証

Node v24.24.0で独立212契約、431選択、172 READY / 40 HOLD、281index変更、279指紋漂移復元、250非選択export、1,304非export section/34,200B維持、172完全逆復元。1,192実インスタンスと7,196実関数呼出し、1,736実index同一性照合。さらに整数opcode64種・714実呼出し、CLI263回。両Python環境の結果一致。詳細は METHODS.md、VERIFICATION.md、verification/*.json。未検証の実システム、WABT等との動作互換性、需要を主張しません。

MIT。README.en.md 英語版。
