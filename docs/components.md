# 🧩 部品の決まり

見本は `samples/ui-kit.html` と `samples/parts.html`（続き）。部品は各アプリの `apps/web/src/components/` に同じ名前・同じ形で置く。

## 🔘 Button

送信しないボタン。`type="button"` に固定し、フォームの送信には使わない（送信は SubmitButton）。

| 種類（`variant`） | 見た目 | 使いどころ |
|---|---|---|
| `primary` | アクセント（濃）の背景 + `on-accent-strong` の文字 | その画面で一番の操作（保存・作成）。1 か所に 1 つ |
| `secondary`（既定） | ベースの背景 + アクセントの枠 | 並べる操作、キャンセル |
| `ghost` | 背景なし + アクセント（濃）の文字。なぞるとサーフェス | 行の中の操作、補助の操作 |
| `danger` | 危険の背景 + `on-danger` の文字 | 削除など取り消しにくい操作の確定 |

| 大きさ（`size`） | 高さ | 余白 | 文字 |
|---|---|---|---|
| `normal`（既定） | 40px 以上 | 8px 16px | 14px |
| `small` | 32px 以上 | 4px 12px | 13px |

- 角は 8px、アイコンと文字の間は 6px。`block` で横いっぱい
- 押せないときは `opacity: 0.55` と `cursor: not-allowed`
- 文言は折り返さない。幅が足りなければボタンの並びを次の行に回す
- アイコンだけのボタンには必ず `aria-label` を付ける
- ダイアログの中で取り消しにくい操作（ゴミ箱に移すなど）は、ほかのボタンと離して左端に置く

## 📨 Form と SubmitButton（二重送信の防止）

- 送信は必ず `Form` と `SubmitButton` で行う。生の `<form>`、`type="submit"`、React Aria の `Form` は lint で禁止する（`docs/coding.md`）
- `Form` の `onSubmit` は `FormData` を受け取る `async` 関数。終わるまで次の送信を受け付けない
- 押された瞬間に同期的に止める印（`useRef`）を持つ。状態（`useState`）の更新は画面への反映が遅れ、連打の 2 回目をすり抜けるため
- 送信中は `SubmitButton` が押せなくなり、文字の前にスピナー（14px、線 2px、`prefers-reduced-motion` で止める）を出す。`aria-busy` も付ける
- 失敗は `onError` で受けて利用者に知らせる。渡さなければ `reportError` に送る
- **サーバー側で防ぐのが本筋**。作成は `Idempotency-Key` で同じ要求を 2 回受けても 1 件しか作らない、保存は内容のハッシュで冪等にする、重い処理は利用者 × 対象の単位で 1 つずつ実行する。画面側の対策は補助
- 送信する操作を足したら、E2E に「連打しても 1 件しか作られない」確認を入れる

## ✏️ TextField

React Aria の `TextField` でラベル・説明・エラーを入力欄と結び付ける（読み上げで何の欄か分かる）。

- ラベル 13px。入力欄は高さ 40px 以上、余白 8px 10px、角 8px、枠は `border`、背景は `base`
- フォーカス中は `accent` の輪（2px）と枠。エラーのときは枠を `danger` にし、下に 12px の赤茶の文字
- 説明（`description`）は 12px の薄い文字。長い URL などは `overflow-wrap: anywhere`
- プレースホルダーは `muted`。ラベルの代わりにしない
- 入力欄の横にボタンを並べるときは `action` に渡し、入力欄とボタンの高さを 40px でそろえる（小さいボタンを下端に寄せない）
- 複数行は同じ見た目で最小 96px、縦にだけ広げられる

### ⌨️ Vim のキー操作で書ける欄（2026-11-30）

長い文章を書く欄に、Vim のキー操作を選べるようにするときの決まり。欄は CodeMirror 6 と `@replit/codemirror-vim` で作る。

- **ふつうの複数行の欄と切り替えて使う。** Vim を選んでいないときは、ふつうの `textarea` のまま出す（スマホの入力や日本語の変換の動きを変えないため）。切り替えても書いた文とカーソルの位置は引き継ぐ
- 切り替えのボタンは、時刻つきのタイムラインの「書く欄」の入力モードの切り替えと同じ（`docs/patterns.md`）: `ghost`・`small` に `aria-pressed`、文言に今の状態（「Vim 入」「Vim 切」）、`title` に説明。ほかのボタンがアイコン付きの並びに置くときは `Keyboard` を添える
- 既定をアカウントの設定に持つときは、メニューの選択肢の節（「本文のキー操作」: ふつう / Vim）で選ばせる。画面の切り替えは、その画面を開いている間だけにしてよい（開き直すと既定に戻る）
- Esc を使うので、ダイアログの中には置かない（`docs/patterns.md` の「書く欄」と同じ）
- 見た目は複数行の欄にそろえる: 枠 `border`、角 10px、背景 `base`、文字 `text`。フォーカス中は `accent` の輪（2px）と枠。長い行は折り返す（`EditorView.lineWrapping`）
- 色は CodeMirror の `EditorView.theme` に CSS 変数で渡す（CodeMirror と Vim の部品の既定の色は固定の値で、暗いテーマで読めなくなるため）
  - 選んでいる範囲: `color-mix(in srgb, var(--color-accent) 28%, transparent)`（一覧の「開いているページ」と同じ）
  - ノーマルモードの四角いカーソル: 地 `accent`、上の字 `on-accent-strong`。欄からフォーカスが外れたら地を消して `accent` の 1px の線だけにする
  - インサートモードの細いカーソル（`.cm-cursor`）: `text` の 2px の線。CodeMirror の既定は黒の 1.2px で、暗いテーマで見えなくなる。`accent` は淡いテーマで地との差が 3 に届かないので、細い線には使わない
  - 下のモードの表示（`--INSERT--`）と `:` のコマンドの欄: 地 `surface`、上の線 `border`、13px。`vim({ status: true })` で出す
- `:w` は保存（自動保存を待たずに送る）。閉じる先が無いときは `:wq` と `:x` も保存だけにする
- インサートモードで `jj` と続けて打つとノーマルモードに戻す（`Vim.map("jj", "<Esc>", "insert")`）。**日本語の変換中のキーは Vim に渡さない**（`event.isComposing` か `keyCode === 229` の `keydown` を `Prec.highest` の `domEventHandlers` で止める）。ローマ字の「っじ」も `j` を続けて押すため、止めないと変換中にノーマルモードへ戻る。切り替えのボタンの `title` に「Esc か jj で戻る」と書く
- **改行（Enter・`o`・`O`）で字下げを足さない**（`indentService.of(() => 0)`）。CodeMirror は前の行の頭の空白を数えて半角スペースで入れるので、段落の頭の全角スペースが次の行で半角スペースになる。ふつうの複数行の欄と同じく、改行だけにする
- 欄の `aria-label` は、ふつうの欄と同じ名前にする（`EditorView.contentAttributes`）
- 外から文を差し替える（下書きを戻す・版に戻すなど）ときは、**差し替えたことを数などで欄に知らせ、そのときだけ写す**。書いた分を親が持つ値と見比べて写す作りにすると、描画のあとの処理が入力より遅れて動いたときに古い値で欄を上書きし、その間に書いた字が消える（Android で起きた）

## ☑️ チェックボックス・ラジオボタン・選択肢のボタン

React Aria の `Checkbox`・`RadioGroup` と `Radio` で作る（読み上げ・矢印キーに対応する）。見た目の箱は飾りなので `aria-hidden`。

| 部品 | 使いどころ |
|---|---|
| `CheckboxField` | オンとオフ、いくつでも選べるもの |
| ラジオボタン | 1 つだけ選ぶもので、選択肢が 5 個以上か、文言が長いもの |
| `ChoiceGroup`（選択肢のボタン） | 1 つだけ選ぶもので、選択肢が 2〜4 個でアイコンで表せるもの |

- **チェックボックス**: 箱は 18px 四方、角 4px、枠 `border`、背景 `base`。選ぶと枠と中を `accent-strong` で塗り、内側に 3px の `base` の余白を残す（中に四角が見える）。文言との間 8px、文言は 14px で長ければ折り返す
- **ラジオボタン**: チェックボックスと同じ作りで、箱を丸（999px）にする。選択肢は縦に並べ、間は 8px。まとまりの見出しは 13px（`TextField` のラベルと同じ）
- **選択肢のボタン**: 等しい幅で横に並べる（間 8px）。高さ 40px 以上、余白 8px 10px、角 8px、枠 `border`、背景 `base`、先頭にアイコン 16px。選んだものは**塗らず**、枠と文字を `accent-strong` にして内側に 1px の輪を足し、文字を太くする（送信のボタンと見分けるため）。なぞると枠を `accent`
- フォーカスはキーボードで動かしたときだけ、箱（選択肢のボタンはボタン全体）に `accent` の輪 2px を 2px 離して出す
- 押せないときはチェックボックス・ラジオボタンは `opacity: 0.5`、選択肢のボタンは `0.55` と `cursor: not-allowed`
- 一覧の行ごとのチェックボックスのように、見えている文言だけで何のチェックボックスか分からないときは `aria-label` を付ける
- 丸いラジオボタンは、チェックボックスに合わせて souan で足した作り（2026-10-23 時点でアプリには無い）

## 🔁 切り替えのボタン

本文の幅など、2 つの状態を行き来する操作は、押すたびに文言とアイコンが入れ替わる `Button`（`ghost`・`small`）にする。

- 文言は「押すとどうなるか」を書く（「幅を広げる」⇔「読みやすい幅に戻す」）。アイコンも次の状態を表すものにする
- 文字は `muted` にして、主な操作より目立たせない。`title` に詳しい説明を入れる
- 切り替えても意味のない狭い画面（899px 以下など）では出さない
- オンとオフの設定には使わない。押してすぐ効く設定はスイッチ、保存のボタンで送る設定の欄はチェックボックスにする

## 🔀 表示の形の切り替え

一覧・グリッド・期間（日・週・月）など、同じ中身の見せ方を切り替える区切りの選択。React Aria の `ToggleButtonGroup`（`selectionMode="single"`・`disallowEmptySelection`）と `ToggleButton` で作る。見本は `samples/ui-kit.html` の「表示の形の切り替え」。

- 使いどころ: 押したその場で表示だけが変わるもの。保存するフォームの値を選ぶものは選択肢のボタン（`ChoiceGroup`）にする
- 枠: 1 つの枠にボタンを並べる。枠 `border`、角 8px、背景 `base`、余白 2px、ボタンの間 2px
- ボタン: 高さ 32px 以上、余白 4px 10px、角 6px、13px の `muted`、アイコン 16px と文字の間 6px。なぞると `text`
- 選んだもの: `surface` の地、`accent-strong` の文字と内側の 1px の輪、太さ 600。主ボタンのように `accent-strong` で塗らない
- アイコンだけの版は 32px 四方。`aria-label` と `title` に「一覧で表示」のように何になるかを書く
- 枠に `aria-label`（「表示の形」「期間」）。選んだボタンは `aria-pressed="true"`（React Aria の `data-selected`）
- 選択肢は 2〜5 個。幅が足りなければ枠の中で折り返す（`flex-wrap: wrap`）。選んだ形は、残す意味があれば保存するか URL に残す

## 🎚️ スイッチ

押したその場で効くオンとオフの設定（「通知を受け取る」「下書きを自動で保存」など）に使う。React Aria の `Switch` で作る。見本は `samples/ui-kit.html` の「スイッチ」。

- 作り: `label` の中に、見えない `input`（React Aria が `role="switch"` を付ける）・飾りの溝（`aria-hidden`）とその中のつまみ・見える文言を置く
- 使いどころ: 押してすぐ効くものだけ。保存のボタンで送るフォームの中のオンとオフはチェックボックス、いくつかの中から 1 つを選ぶものは選択肢のボタン（`aria-pressed` のボタンの組か `ChoiceGroup`）にする
- 読み上げの名前は見える文言にする。状態は `role="switch"` のオンとオフで伝わるので、「入」「切」「ON」のような状態の文字を足さない。文言は状態で変えず、オンのときの意味で書く
- **`label` に `position: relative` を付ける**。見えない `input` は `position: absolute` なので、付けないと `input` がページの先頭へ飛び、押せなくなったり、フォーカスしたときにページが先頭まで動いたりする
- 見た目: 溝は 34×20px、角 999px、枠 `border`、背景 `surface`。つまみは 14px の丸で、オフは `muted` で左、オンは溝を `accent-strong` で塗り、つまみを `on-accent-strong` にして 14px 右へ動かす
- 全体の高さは 32px 以上、文言は 13px で折り返さない。溝と文言の間 8px
- フォーカスはキーボードで動かしたときだけ、溝に `accent` の輪 2px を 2px 離して出す。押せないときは `opacity: 0.55` と `cursor: not-allowed`
- 動きは 0.15 秒。`prefers-reduced-motion: reduce` では動かさない
- つまみの色の比（14 テーマ、2026-11-09 に計算）: オフの `muted` と `surface` は 4.6〜9.4、オンの `on-accent-strong` と `accent-strong` は 4.9〜11.8、オンの溝 `accent-strong` と `base` は 4.9〜11.8 で、どれも 3:1 を超える。オフの溝の枠（`border`）は背景との比が 1.2〜2.0 しかないので、状態はつまみの位置と色で見せ、枠に頼らない

```css
.switch { position: relative; display: inline-flex; align-items: center; gap: 8px; min-height: 32px; padding: 0 4px; font-size: 13px; color: var(--color-text); cursor: pointer; white-space: nowrap; }
.switch__track { position: relative; flex: none; width: 34px; height: 20px; border: 1px solid var(--color-border); border-radius: 999px; background: var(--color-surface); transition: background-color .15s, border-color .15s; }
.switch__thumb { position: absolute; top: 2px; left: 2px; width: 14px; height: 14px; border-radius: 999px; background: var(--color-muted); transition: transform .15s, background-color .15s; }
.switch[data-selected] .switch__track { border-color: var(--color-accent-strong); background: var(--color-accent-strong); }
.switch[data-selected] .switch__thumb { transform: translateX(14px); background: var(--color-on-accent-strong); }
.switch[data-focus-visible] .switch__track { outline: 2px solid var(--color-accent); outline-offset: 2px; }
.switch[data-disabled] { opacity: .55; cursor: not-allowed; }
@media (prefers-reduced-motion: reduce) { .switch__track, .switch__thumb { transition: none; } }
```

```tsx
<Switch className={styles.switch} isSelected={autoSave} onChange={setAutoSave}>
  <span className={styles.switchTrack} aria-hidden="true"><span className={styles.switchThumb} /></span>
  下書きを自動で保存
</Switch>
```

## 📏 文言が変わっても幅が変わらないボタン

「開始」⇔「実行中」のように、状態で文言が変わるボタンは、どの文言のときも同じ幅にする。幅が変わると、隣のボタンや行の中の文字が押すたびに左右へずれ、押そうとした所に別のものが来る。見本は `samples/ui-kit.html` の「文言が変わっても幅が変わらないボタン」。

- ボタンの中に**すべての文言を同じマスに重ねて置き**、今の文言以外を `visibility: hidden` にする。幅は一番長い文言で決まる。`min-width` の固定値は、文字の大きさや字体が変わると合わなくなるので使わない
- 隠した文言は `visibility: hidden` で読み上げからも外れる。念のため `aria-hidden="true"` も付ける
- アイコンも替えるときは同じ大きさのものにする（スピナーにするときは、アイコンと同じ大きさの箱に入れる）
- 押せない状態（「実行中」）は Button の決まりどおり `disabled`。文言は「〜中」にして、押せない理由が分かるようにする
- 文言の長さが大きく違う（倍以上）ときは、短い方が間延びして見える。文言の長さを近づけるか、アイコンだけのボタン＋`aria-label` にする

```css
.steady-label { display: inline-grid; justify-items: center; }
.steady-label > span { grid-area: 1 / 1; }
.steady-label > span:not(.is-current) { visibility: hidden; }
```

```tsx
<span className={styles.steadyLabel}>
  <span className={running ? undefined : styles.isCurrent} aria-hidden={running}>開始</span>
  <span className={running ? styles.isCurrent : undefined} aria-hidden={!running}>実行中</span>
</span>
```

## 📌 行のピンの切り替え

一覧の行を「よく使う項目」などに加える・外すボタン。行の右端（操作のボタンの並び）に置く。見本は `samples/ui-kit.html` の「行のピンの切り替え」。

| 状態 | 見た目 | `aria-pressed` | `aria-label`（`title` も同じ） |
|---|---|---|---|
| オフ | `Pin` の線だけ、`muted` | `false` | 「（題名）をよく使う項目に追加」 |
| オン | `Pin` を塗りつぶす（`fill: currentColor`）、`accent-strong` | `true` | 「（題名）をよく使う項目から外す」 |

- ボタンは行の「…」と同じ 32px 四方、アイコン 18px。なぞると `surface`（オンのときは色を `accent-strong` のまま）
- 線と塗りの形の違いだけにせず、色も変える（形だけの違いは見落としやすい）
- `aria-label` は押すとどうなるかを書き、`aria-pressed` と一緒に切り替える。題名を入れて、どの行のボタンか分かるようにする
- 押したらすぐ見た目を変え、保存は裏で行う。失敗したら元に戻してトーストで知らせる
- サーバーには「切り替える」ではなく「加える」「外す」の状態を送る。連打で同じ要求が 2 回届いても結果が変わらない（冪等）
- 加えた先の一覧（`docs/patterns.md` の「並べ替えのできるカードの一覧」）と同じ画面にあるときは、どちらで変えても両方に反映する

## 🪟 ModalDialog

画面の上に重ねるダイアログ。React Aria の `ModalOverlay` / `Modal` / `Dialog` で作る。

- **外側のクリックでは閉じない**（`isDismissable={false}`）。ほかの画面を見ながら入力していて、うっかり外を押すと入力が消えるため。閉じるのはボタンか Esc だけ
- `onClose` を渡さないダイアログは、選択肢のボタンを押すまで閉じない（Esc も効かない）。`role="alertdialog"` にする
- **入力が長いものはダイアログにせず、ページにする**（ページなら戻る・再読み込みで状況が分かり、入力の途中で閉じる事故も起きない）
- 幅は 3 つだけ。見本は `samples/parts.html` の「ダイアログの 3 つの幅」

| `size` | 幅 | 使いどころ |
|---|---|---|
| `narrow`（既定） | 440px | 確認、入力が 1〜2 項目 |
| `medium` | 560px | 入力欄が 3〜6 個で、日時の組などを 2 列に並べたいもの |
| `wide` | 880px | 本文を並べて比べるもの（差分など） |

- 迷ったら narrow にし、2 列の組が 440px で窮屈になるときだけ medium にする。medium の中でも 599px 以下では 2 列を 1 列にする。入力欄が 7 個を超えるならダイアログにせずページにする

- 見出しは 17px で、先頭に内容を表すアイコンを添える
- 背景の幕は `rgb(30 25 20 / 0.45)`、ダイアログは角 14px、枠 `border`、背景 `base`、影 `0 10px 40px rgb(0 0 0 / 0.25)`、余白 18px 20px 16px
- 中身が画面より高いときは、ダイアログの中だけをスクロールさせ、ボタンまで届くようにする（`max-height: calc(100dvh - 32px)`）。ダイアログの中にさらにスクロールする枠を作らない
- ボタンは右下に右寄せで並べる（間 8px、幅が足りなければ折り返す）
- 新しいダイアログは必ずこの部品を使う

## ✳️ Icon

- アイコンは **Lucide**（ISC。一部は Feather 由来で MIT）、線の太さ **1.5**。ライセンスで守ることは `docs/licenses.md`（最新の条件は <https://lucide.dev/license>）
- Lucide の部品を直接使わず、`Icon` を通す（大きさと線の太さをそろえる）。既定の大きさ 18px、帯や小さい行では 16px
- 飾りなので `aria-hidden="true"`。アイコンだけのボタンにはボタンの側に `aria-label`
- オンの状態（登録済みの星、再開の三角など）は `filled` で塗りつぶす
- 状態・操作・見出しなど、文字のラベルにはアイコンを添える。アイコンは文字の 1 行目と上下の中心をそろえる（数値で位置をずらさない）
- **画面に絵文字を使わない。アイコンは Lucide に統一する**（OS やフォントで絵文字の見た目が変わり、紙の落ち着いた見た目から浮くため）。例外は利用者が書いた本文や Markdown の中身だけ。lint で止める（`docs/coding.md`）

### 🔴 状態の印

成功・失敗・未着手など、行や欄の状態は、Lucide のアイコンを役割の色で塗った、のっぺりとした印で出す。

| 状態 | アイコン | 色 |
|---|---|---|
| 未着手・対象外 | `Circle`（`filled`、12px） | `muted` |
| 成功・反映済み | `CircleCheck`（16px） | `success` |
| 失敗 | `CircleX`（16px） | `danger` |

- 色だけに頼らず、必ず文言を添える。印は `aria-hidden`、文言を読み上げる
- 印と文言の間は 5px、文言も同じ役割の色にする

### 📆 期日の印

期日は、意味の分かる Lucide のアイコンと日付の 2 段で出す（色の円は使わない。円の塗りと輪郭の違いは見分けにくいため）。

| 状態 | アイコン（14px） | 色 | 1 段目 | 2 段目 |
|---|---|---|---|---|
| 期日超過 | `Flame` | `danger`（太さ 600） | `MM-DD` | （n 日超過） |
| 今日が期日 | `TriangleAlert` | `warning`（太さ 600） | `MM-DD` | （今日） |
| まだ先 | `CalendarClock` | `muted` | `MM-DD` | （あと n 日） |
| 期日なし | なし | `muted` | 「—」 | なし |

- 1 段目は「アイコン `MM-DD`」、2 段目は 12px で残りの日数。どの行も 2 段にして、期日の列の幅と行の高さをそろえる（日付は等幅の数字、`white-space: nowrap`）
- 年が今年でないときだけ 1 段目を `YYYY-MM-DD` にする
- 色だけに頼らず、2 段目の文言で状態を伝える。アイコンは `aria-hidden` にし、日付と残りの日数の文字をそのまま読ませる
- 「—」は飾りなので `aria-hidden` にし、読み上げ用に「期日なし」を添える（`visually-hidden`）
- 文字は `base`・`surface` の上に置く（役割の色の文字が 4.5 以上になる地）。分類の色で塗った地の上には置かない

## 🗃️ 欄（DashboardSection）

ダッシュボードなどで、内容ごとにまとめた 1 つの枠。

- 枠 `border`、背景 `surface`、角 12px、余白 14px 16px、中の間 8px
- 見出し（16px）の先頭に、欄の中身を表す Lucide のアイコン（18px、`accent-strong`、`aria-hidden`、文字との間 8px）。同じ画面の欄は全部に付けるか、どれにも付けないかのどちらかにそろえる
- 見出しの横に件数のバッジ（`accent` の枠・`accent-strong` の数字・12px・太さ 600・丸）
- 右端に「3 分前に更新」（12px の薄い文字）
- 読み込み中は中身の代わりに「読み込み中…」（14px の薄い文字）
- **欄そのものの失敗**（取得できなかった）は、中身を出さずに失敗の帯だけを出す
- **更新の失敗**（前回の中身は残っている）は、中身を出したまま、上に失敗の帯を足す
- 失敗の帯: `danger` の文字・`danger-bg`・`danger-border`、左の枠だけ 4px、角 8px、先頭に `CircleAlert` のアイコン 16px、`role="alert"`
- 欄の中の行の背景は `base`（欄のサーフェスと差を付ける）

## 🔢 数字の欄

欄の中に並べる 2 番手の数字（今月の件数・合計の時間など）を、前との差と一緒に出す欄。見本は `samples/ui-kit.html` の「数字の欄」。

- 画面を開いて最初に目に入れたい結論の数字は、この欄ではなく `docs/patterns.md` の「結論の数字」（26px）を使う。大きさの使い分けは `docs/typography.md` の「22px と 26px の使い分け」

- 欄（DashboardSection）と同じ枠: 枠 `border`、背景 `surface`、角 12px、余白 14px 16px、中の間 4px
- 上から: ラベル（13px の `muted`。何の数字か）→ 値（22px・太さ 600・等幅の数字）と単位（13px の `muted`、値との間 4px）→ 前との差（12px、等幅の数字）
- 前との差には `+`・`-`・`±` を必ず付け、比べる相手を書く（「+6 件（先月より）」）。長さは `formatSignedDuration` の形（`-1:40`）
- 差の色は良し悪しで決める。良いときは `success`、悪いときは `danger`、良し悪しの無いものは `muted`。増えたか減ったかで色を決めない（減って良い数字もあるため）。色だけに頼らず、記号と文で伝わるようにする
- 並べるのは 2〜4 個。`grid-template-columns: repeat(auto-fit, minmax(min(100%, 9rem), 1fr))`・間 16px で、360px の幅では 2 個ずつになる。5 個以上は表にする
- 並びは `ul` にし、`aria-label` で何のまとめかを付ける
- 数字の字体は本文の字体のまま（等幅の数字にするだけ）。数字のためだけの書体は使わない

## 🗂️ 値の一覧の欄

ID・日時・保存先など、1 件の項目の値を項目名と並べて見せる欄。開け閉めする欄の中の表、詳細のダイアログの項目の欄と同じ作り。見本は `samples/ui-kit.html` の「値の一覧の欄」。

- 定義リスト（`<dl>`）。行ごとに `div` で包み、項目名（`dt`）と値（`dd`）の 2 列（`minmax(5em, max-content) minmax(0, 1fr)`、間 12px）
- 箱: 枠 `border`、角 8px、背景 `surface`。単独で置くときは余白 10px 14px、値 14px、項目名 13px・太さ 600・`muted`
- 長い値は `overflow-wrap: anywhere`。ID・パス・コマンドは等幅 13px
- 599px 以下では項目名の下に値を重ねる（1 列）
- 何の値かが見出しで分からないときは `aria-label` を付ける

## 📋 一覧の行

- 行は枠 `border`・角 10px・余白 6px 10px・文字 14px。行どうしの間は 4px
- 左から: キー（番号など）→ 題名と補足（2 段）→ 期日・時刻など → 時間 → 操作のボタン（右寄せ）
- 題名は 1 行で省略。補足（分類・状態など）は 12px の薄い文字で 2 段目
- 時刻・時間は等幅の数字、右寄せ
- 下書きなど仮の状態の行は枠を破線にし、文字を薄くする
- 期日は「期日の印」（上）の 2 段で出す
- 同じものをまとめた行は、先頭に件数のバッジを出し、押すと下に個別の行を 24px 字下げで出す
- **スマホの幅（599px 以下）では行をカードに崩す**: 1 段目にキーと題名、2 段目に期日や時刻（右寄せ）、3 段目に操作のボタン（右寄せ）。横にはみ出させない
- 行の「…」のメニューは 32px 四方のボタンに `aria-label="その他の操作"`

## 📄 ページ送り

決まりと見本は `docs/patterns.md` と `samples/patterns.html` の「ページ送り」に 1 つにまとめた。

## 🔵 分類のベタ塗りの印

一覧の行頭や結論のカードの頭に置く、分類の色で塗った小さな印。見本は `samples/ui-kit.html` の「分類の印」。

| 種類 | 塗り | 大きさ | 使いどころ |
|---|---|---|---|
| ベタ塗り（既定） | `fill`、中のアイコンと文字は `onFill` | 28px 四方・角 8px（大きい版 32px） | 一覧の行頭、結論のカードの頭。**画面に色の面を作る** |
| 丸（`round`） | 同上、角 999px | 同上 | 人や場所など、四角が固く見えるもの |
| 淡い（`soft`） | `bg`、枠 `border`、中は `text` | 同上 | 同じ画面に印が 10 個以上並ぶとき（面が多すぎると騒がしい） |
| 順位の印 | `fill` / `onFill`、中は数字 14px・太さ 600・等幅 | 32px 四方・角 8px | 上位から並べた一覧の順位 |

- 淡い配色では、**淡い印だけを並べると色がほとんど見えない**。既定はベタ塗りにして、落ち着かせたいときだけ淡い版にする
- 分類の名前は必ず文字でも出す。印の色とアイコンだけで分類を伝えない
- 「分類の色のマスの行のカード」（下）は行の左端そのものを塗る作り。こちらは**行の中に置く印**なので、同じ一覧で両方は使わない
- 色は `data-extra-color="<キー>"` で当て、値を画面に書かない。キーが無いときは枠だけの淡い形に戻す

## 🧺 分類の色のマスの行のカード

一覧の行（カード）の左に、分類のアイコンと番号を入れたマスを置き、そのマスだけを分類の濃い色で塗る。行ごとの分類をひと目で見分けたい一覧に使う。右の本文は塗らない（いつもの `base` の地のまま）ので、補足の `muted`・期日の役割の色の文字もそのまま読める。

| 項目 | 色のある行 | 色の無い行 |
|---|---|---|
| 左のマスの塗り | 分類の色の `fill`（暗い見た目のときは `dark.fill`） | 塗らない。マスの右に `border` の線 1px |
| マスの文字とアイコン | `onFill`（塗りとの比 4.5 以上） | `text` |
| カードの枠 | `fill` と同じ色でカード全体を囲む | `muted` で囲む |
| 右の本文 | 塗らない（`base`） | 塗らない（`base`） |

- マスは行の高さいっぱい（`align-self: stretch`）。行の余白を負の `margin` で打ち消して左端と上下に貼り付け、行の左の角に合わせて**左だけ**丸める（`border-radius: 9px 0 0 9px`。行の角 10px から枠の 1px を引く）
- マスの中は「分類のアイコン（14px）＋番号」、13px・太さ 600・等幅の数字。番号を押すと詳細を開くときはボタンにし、番号に下線を付ける
- **カードの枠はマスの部品が描く**。行に `position: relative` を付け、マスの中の飾りの要素（`aria-hidden`）を `position: absolute; inset: -1px; border: 1px solid; border-radius: 10px; pointer-events: none` で行の線の上に重ねる。マスそのものには `position` を付けない（付けると枠がマスの大きさになる）
- 色の無い行の枠を `muted` にするのは、`border` の色では `base` の地との差が小さく、カードの境目が分からないため
- 題名の下の分類のバッジは、マスの小さい版（同じ `fill`・`onFill` の塗り、アイコン 12px ＋分類の名前、角 6px、12px の文字）。色の無い分類は `border` の枠だけ
- 分類の名前も文字で書く（色だけに頼らない）
- 行の帯（`docs/color.md`）と同時には使わない

**`fill` と `onFill`**: `tokens/extra-colors.json` の各色の `light`・`dark` に入っている。`fill` は `dot` を基本にし、白に近い文字（`#fffcf7`）と濃い文字（`#2b2621`）の比の高い方を `onFill` にする。どちらでも 4.5 に届かない色だけ、OKLCH の明るさを最小限に下げる（白い文字）か上げる（濃い文字）。30 色 × ライト・夜の 60 組すべてで 4.5 以上（`docs/color.md`）。

**実装**: 分類の色のキーから塗りの値を返す関数を 1 つ作り、マスの `style` に渡す。

```ts
// 30 色のプリセットのキーだけを受け付ける。null・空・知らないキーは null を返す（塗らずに枠線だけ）
export function cellColors(key: string | null, dark: boolean): { fill: string; onFill: string } | null {
  const color = EXTRA_COLORS.find((item) => item.key === key);
  if (color === undefined) return null;
  const tone = dark ? color.dark : color.light;
  return { fill: tone.fill, onFill: tone.onFill };
}
```

```css
.row--keyed { border-color: var(--color-muted); }
.key-cell {
  display: inline-flex; align-items: center; gap: 4px; align-self: stretch;
  margin: -6px 0 -6px -10px; padding: 6px 10px; border-radius: 9px 0 0 9px;
  background: var(--cell-fill, transparent); color: var(--cell-on-fill, var(--color-text));
  font-size: 13px; font-weight: 600; font-variant-numeric: tabular-nums; white-space: nowrap;
}
.key-cell--plain { border-right: 1px solid var(--color-border); }
.key-cell__frame {
  position: absolute; inset: -1px; border: 1px solid var(--cell-fill); border-radius: 10px; pointer-events: none;
}
```

- `tokens/extra-colors.css` を読み込んでいる画面では、関数の代わりに行へ `data-extra-color="<key>"` を付け、`--extra-fill`・`--extra-on-fill` で塗ってもよい（30 色に無いキーには何も当たらず、塗らない形に戻る。テーマの切り替えも CSS が追う）
- 関数は `tokens/extra-colors.json` の 30 色のキー以外を受け付けない。保存された値をそのまま `style` に入れると、比を確かめていない色や、CSS として解釈される文字列が入るため
- `dark` は `docs/color.md` の「今の見た目が暗いか」の判定で決め、`data-theme` の変化と `prefers-color-scheme` の変化の両方で塗り直す

## 🏷️ バッジ・チップ

| 種類 | 見た目 |
|---|---|
| 状態のバッジ（成功・注意・危険・お知らせ・薄い） | 役割の色の 3 つ組、丸（999px）、12px、余白 0 9px。アイコン付きは下の「状態のバッジの 5 つの色合い」 |
| 件数のバッジ | `accent` の枠、`accent-strong` の数字、丸、12px 太さ 600 |
| 小さなタグ（分類・ラベル） | `border` の枠、`base` か `surface` の背景、丸、11px |
| タグのチップ | `border` の枠、丸、12px、最大 10em で省略。入りきらない分は「+N」 |
| 色のバッジ | その他の配色の `bg`・`border`・`text`、角 6px、先頭に選んだアイコン（12px）、無ければ 7px の丸（`docs/color.md`） |
| 塗りのバッジ | その他の配色の `fill`・`onFill`、角 6px、先頭にアイコン（12px）。分類の色のマスの行のカードの題名の下に置く |
| 札の形のラベル | 角 4px、左の線 4px で種別を出す（下の「札の形のラベル」） |

### 🚦 状態のバッジの 5 つの色合い

見本は `samples/parts.html` の「状態のバッジ」。

| 色合い | 3 つ組 | アイコン（12px） | 例 |
|---|---|---|---|
| 成功 | `success` | `CircleCheck` | 済み・反映済み・影響なし |
| 注意 | `warning` | `CircleAlert` | 確認待ち・期限切れ |
| 危険 | `danger` | `CircleX`（止まった）・`TriangleAlert`（影響がある） | 失敗・障害 |
| お知らせ | `info` | `Info`・`Search`（調べている） | 調べている・予定 |
| 薄い | `muted` の文字、`surface` の地、`border` の枠 | `Circle` | 未着手・保留・対象外 |

- 丸（999px）、12px、余白 0 8px、アイコンと文字の間 4px。アイコンは `aria-hidden`、文言で状態を伝える
- 1 つのアプリの中で、同じ状態には同じ色合いとアイコンを使う。状態の一覧（状態 → 色合い・アイコン・文言）を 1 か所に置き、画面ごとに決めない
- 5 つで足りないときも色合いを増やさない。文言とアイコンで分ける

### 🔖 札の形のラベル

種別（不具合・要望・調べものなど）を、左の線の色で出す札。見本は `samples/parts.html` の「札の形のラベル」。

- 角 4px（丸いバッジと形で見分ける）、枠 `border`、左の線 4px、背景 `base`、13px・行の高さ 1.5、余白 0 8px 0 6px
- 役割の色の 4 つ（`danger`・`warning`・`info`・`success`）は枠・地・文字も 3 つ組にし、左の線をその色にする。ふつうは左の線だけ `muted`、薄いは左の線を `border`・文字を `muted`
- 小さい版は 12px・左の線 3px・余白 0 6px 0 4px
- 頭に読み上げ用の「種類: 」を `visually-hidden` で置く
- **状態はバッジ（丸）、種別は札（角 4px）**。同じ行に両方を置いても形で見分けられるようにする

## 🔔 メッセージの帯

| 種類 | 色 | 使いどころ |
|---|---|---|
| 失敗 | `danger` の 3 つ組 | 取得・保存・送信の失敗 |
| 注意 | `warning` の 3 つ組 | 保存は止めないが知っておいてほしいこと |
| お知らせ | `info-bg`・`info-border`、文字は `text` | 設定を促すなど |

- 左の枠だけ 4px、角 8〜10px、先頭にアイコン。文字は 13〜14px

### ✖️ 帯を閉じる

- お知らせと注意の帯には、右端に閉じるボタンを置ける（28px 四方、角 6px、`X` 16px、`muted`、なぞると `base` の地と `text`）
- 失敗の帯には付けない。直るまで出したままにする
- `aria-label` は「このお知らせを閉じる」のように何を閉じるかを書く
- 閉じたらフォーカスを帯の次の要素に移す（ボタンが消えてフォーカスが迷子にならないように）
- 閉じたことを覚えるかは帯ごとに決める。条件が続いている帯（設定がまだ、など）は、次に開いたときにまた出す

## 🍽️ メニュー（Popover）

- 背景 `base`、枠 `border`、角 10px、影 `0 6px 20px rgb(0 0 0 / 0.15)`、余白 4px、最小の幅 160〜220px
- 項目は 14px、余白 8px 10px、角 6px、アイコンとの間 10px。フォーカス中は `surface`
- 選んでいる項目は右端にチェックのアイコン（`accent-strong`）

## ⌨️ キー（kbd）

キーボードの操作を示す印。見本は `samples/ui-kit.html` の「キー」。

- 等幅 12px・行の高さ 1.5、余白 0 5px、最小の幅 1.6em、中央寄せ。枠 `border` で下だけ 2px（キーの厚み）、角 4px、背景 `surface`、文字 `text`
- `surface` の上（欄の中・選んだ行）では地を `base` にする（地と同じ色になって形が消えるため）
- Markdown の本文の中では 0.85em にする（`docs/patterns.md`）
- 組み合わせは `<kbd><kbd>Ctrl</kbd> + <kbd>K</kbd></kbd>` のように外側も `kbd` で包み、` + ` でつなぐ
- 修飾キーは端末に合わせて出し分ける（Mac は `⌘`、ほかは `Ctrl`）
- 印だけで操作を伝えない。横に「検索を開く」のように何が起きるかを書く（12px の `muted`、間 4px）

## ↕️ キーボードで選び直せる一覧

一覧の行を ↑↓ で選び直し、Enter で開く一覧（最近開いたもの・候補など）。React Aria の `ListBox`（`selectionMode="single"`）で作る。見本は `samples/ui-kit.html` の「キーボードで選び直せる一覧」。

- 枠 `border`・角 10px・背景 `base`・余白 4px、行の間 2px
- 行: 高さ 40px 以上、余白 6px 10px、角 6px、14px。左にアイコン 16px（`muted`）、題名（1 行で省略）と補足（12px の `muted`）の 2 段。なぞると `surface`
- **選んだ行は塗りつぶさない**。`surface` の地と左の内側の 3px の線（`box-shadow: inset 3px 0 0 var(--color-accent-strong)`）、題名を太さ 600 にする（検索のダイアログの選んだ行と同じ）。地を反転させると、行の中のバッジや期日の色が読めなくなるため
- 選んだ行の右端にだけ、次の操作のキー（`Enter`）を出してよい
- キー: ↑↓ で 1 行、Home・End で端へ。端で止める（一周させない）。Enter で開く
- フォーカスは一覧に置いたまま `aria-activedescendant` で行を指す。選んだ行は `aria-selected="true"`、今開いているものを示すときは `aria-current="page"`（見た目は同じ）
- 選んだ行は見える位置まで送る（`scrollIntoView({ block: "nearest" })`）

## 🔽 SelectField（セレクト）

一覧から 1 つを選ぶ欄。React Aria の `Select`・`ListBox` で作る（矢印キー・頭文字で動ける、読み上げで選んだ値が分かる）。

| 選択肢の数 | 使う部品 |
|---|---|
| 2〜4 個でアイコンで表せる | 選択肢のボタン（`ChoiceGroup`） |
| 5 個以上、または文言が長い | `SelectField`（ラジオボタンを縦に並べる場所がないとき） |
| 多くて名前で探したい | 探して選ぶ欄 |

- ラベル 13px、ラベルとボタンの間 4px。説明は 12px の薄い文字（`TextField` と同じ）
- ボタンは入力欄と同じ見た目: 高さ 40px 以上、余白 8px 10px、角 8px、枠 `border`、背景 `base`。右端に `ChevronDown`（16px、`muted`）
- 選んだ値は 1 行で省略する。列の幅を置き場所に固定する（`grid-template-columns: minmax(0, 1fr)`）。長い選択肢でボタンが広がらないようにするため
- なぞると枠を `accent`。キーボードで来たときは `accent` の輪 2px（オフセット 0）と枠
- 選択肢の箱はメニュー（Popover）と同じ見た目: 背景 `base`、枠 `border`、角 10px、影 `0 6px 20px rgb(0 0 0 / 0.15)`、余白 4px
- 箱の幅はボタンに合わせる（`--trigger-width`）。高さは 320px までで、超えたら箱の中だけをスクロール
- 項目は 14px、余白 8px 10px、角 6px。フォーカス中は `surface`。長い文言は折り返す（`overflow-wrap: anywhere`）
- 選んでいる項目は文字を `accent-strong`・太さ 600 にし、右端にチェック（`accent-strong`）
- 押せないときは `opacity: 0.55` と `cursor: not-allowed`

## 🔎 探して選ぶ欄

選ぶ対象が多く、名前で絞り込んでから選ぶ欄。押すと開くボタンと、開いたポップオーバーの中の絞り込みの欄と一覧で作る。React Aria の `DialogTrigger`・`Popover`・`Dialog`・`Autocomplete`・`SearchField`・`ListBox`・`ListBoxSection` を使う。

- **押すボタン**は `SelectField` のボタンと同じ見た目（高さ 40px）。先頭に対象を表すアイコン 16px。まだ選んでいなければ文言を `muted` にする。選んだ後は分類の色のバッジと名前を並べ、名前は 1 行で省略
- ボタンの `aria-label` には「やること: 週末の買い出しリストを作る」のように欄の名前と選んだ値を入れる
- **ポップオーバー**: 幅 `min(28rem, calc(100vw - 32px))`、余白 8px、中の間 6px。見た目はメニューと同じ（背景・枠・角 10px・影）
- **絞り込みの欄**: 枠 `border`、角 8px、余白 0 8px、先頭に `Search`（16px、`muted`）、高さ 36px、14px。フォーカス中は欄全体に `accent` の輪 2px と枠。検索欄の × は出さない（Esc で閉じるため）。開いたらここにフォーカスを置く
- **一覧**: 高さ `min(24rem, 50vh)` まで、超えたら一覧だけをスクロール
- **区分の見出し**（最近使った・すべて など）: 12px の `muted`、余白 8px 10px 2px、スクロールしても上に残す（`position: sticky`、背景 `base`）。中身の無い区分は出さない
- **項目**: メニューの項目と同じ（14px、余白 8px 10px、角 6px、フォーカス中は `surface`）。2 段にするときは 2 段目を 12px の `muted`（分類のバッジ・状態・期日）。題名は 1 行で省略
- 選んでいる項目は右端にチェック。「選ばない」の行を先頭に置くときは文字を `muted` にする
- 一覧の下に、読み込み中・見つかりません・失敗を 12px の文で出す（`aria-live="polite"`、失敗は `danger` の文字と `role="alert"`）
- 入力のたびにサーバーへ問い合わせない（300ms 待ってから送る）
- 上下キーで行を動き、Enter で選び、Esc で閉じる。選ぶと閉じてボタンにフォーカスを戻す

## 🪜 段階的に絞る選択

項目が多く、分類から選ぶほうが早い欄。見た目と部品は「探して選ぶ欄」と同じ（押すボタン・ポップオーバー・絞り込みの欄・項目）で、中身の並びが違う。

上から:

1. **固定した項目**（ピン）: 先頭に `Pin`（16px、`muted`）。下に `border` の線で区切る
2. **検索欄**: 「すべてから探す」。文字を入れると、分類に関係なくすべての項目からの結果に切り替わる（区分の見出しは「すべてから探した結果」、下に件数か「見つかりません」）。結果の間は固定した項目を隠す
3. **一覧**: 「なし（選ばない）」→「最近使った」（5 件）→「分類」。分類の行は印（7px の丸）・名前・件数（12px の `muted`）・`ChevronRight`
4. 分類を押すと、その分類の項目だけの一覧にする。先頭に「分類の一覧」の行（`ArrowLeft`、`muted`）を置き、押すと戻る

| | 探して選ぶ欄 | 段階的に絞る選択 |
|---|---|---|
| 一覧の作り | 区分（最近使った・すべて）を 1 枚に並べる | 分類の一覧 → 分類の中の 2 段 |
| 固定した項目 | なし | 検索欄の上に置く |
| 検索 | 今の一覧を絞り込む | すべての項目から探す（分類の中にいても） |
| 戻る | なし | 「分類の一覧」の行、Backspace（検索欄が空のとき）、← |
| 使いどころ | 数十件まで | 分類があり、項目が数十件を超えるもの |

**キーボード**（フォーカスは検索欄に置いたまま、`aria-activedescendant` で行を指す）

| キー | 動き |
|---|---|
| ↑ ↓ | 行を動く。端で止まる。一覧の先頭から ↑ で固定した項目に上がる |
| Enter | 項目なら選んで閉じ、分類なら開き、「分類の一覧」なら戻る |
| → | 分類の行で、検索欄が空なら開く |
| ← ・ Backspace | 分類の中で、検索欄が空なら分類の一覧に戻る（戻った分類の行を指す） |
| Esc | 閉じて押すボタンにフォーカスを戻す |
| Tab | 閉じて次へ移る（一覧にはフォーカスを入れない。`tabindex="-1"`） |

- 開いたときは、選んでいる項目が見えていればそれを、無ければ一覧の最初の項目を指す。分類を開いたときはその分類の最初の項目を指す
- 日本語の変換中のキーは変換の操作として扱い、選ぶ操作にしない
- 外側を押したら閉じる。選ぶと閉じて押すボタンにフォーカスを戻し、ボタンに分類の色のバッジと名前を出す
- 固定した項目・最近使った件数（5 件）は利用者ごとに覚える。固定するかどうかは項目のメニューで選ぶ（このポップオーバーの中では外さない）

## 📅 日付・時刻の入力

ブラウザの素の入力欄（`type="date"`・`"time"`・`"datetime-local"`）を使い、`TextField` の入力欄と同じ見た目にする。

- 見た目は入力欄そのもの（高さ 40px 以上、余白 8px 10px、角 8px、枠 `border`、背景 `base`）。ラベル・説明・エラーの付け方も `TextField` と同じ
- 数字の幅をそろえる（`font-variant-numeric: tabular-nums`）。iOS で値が中央に寄るので左寄せにする（`::-webkit-date-and-time-value { text-align: left; }`）
- Chrome は日付の欄の内側に上下 1px の余白があり、ほかの入力欄より 2px 高くなる。`::-webkit-datetime-edit-fields-wrapper { padding: 0; }` で消す
- カレンダーのアイコンの色は `color-scheme`（テーマごとに `light` / `dark`）で切り替わる。自分で塗らない
- 開始と終了のように組になるものは 2 列に並べ（間 12px）、599px 以下では 1 列にする
- 終了が開始より前などの誤りは、送信の前に確かめて欄の下にエラーを出す
- 日付を選ぶ独自の部品（カレンダーのポップオーバー）は作らない。必要になったら React Aria の `DatePicker` で作る

## 🔖 選ぶタグ（TagFilter・TagPicker）

タグはどちらも React Aria の `TagGroup` で作る（矢印キーで動き、読み上げで選んだかが分かる）。

### TagFilter（絞り込み・いくつでも選べる）

- 札は丸（999px）、高さ 32px 以上、余白 2px 12px、13px、枠 `border`、背景 `base`。先頭に `Tag` のアイコン 14px、間 4px
- 札どうしの間 6px、幅が足りなければ折り返す。見出し（ラベル）は 13px で、札との間 4px
- 選んだ札は**塗らず**、枠と文字を `accent-strong` にして内側に 1px の輪を足し、文字を太くする（選択肢のボタンと同じ考え方）
- なぞると枠を `accent`。キーボードで来たときは `accent` の輪 2px を 2px 離して出す
- タグが 1 つも無いときは欄ごと出さない

### TagPicker（名前を付ける）

- 付けたタグは丸、高さ 32px 以上、余白 2px 3px 2px 12px、13px、枠 `accent`、文字 `accent-strong`、背景 `base`
- 右端に外すボタン: 24px の丸、`X` のアイコン 14px、`aria-label="〇〇を外す"`。なぞると `surface`。Backspace・Delete でも外せる（`TagGroup` の `onRemove`）
- 見出しは 13px、先頭に `Tags` のアイコン 14px、「タグ（5 個まで）」のように上限を書く
- 候補は小さいボタン（`small`）を丸くし、枠を `border` にする。先頭に `Plus` 14px。付けた候補は一覧から除く
- 新しい名前は `TextField` と「足す」ボタン（`action`）で足す。入力欄で Enter を押したときは外側のフォームを送らずに足す（変換中の Enter は無視する）
- 上限まで付けたら、候補と入力欄を出さない
- 付けたタグが無いときは、空の並びで間を空けない

## 🎨 色とアイコンの選び手（ColorPicker・IconPicker）

分類などに「その他の配色」の色と、`tokens/icons.json` のアイコンを選ぶ部品。React Aria の `DialogTrigger`・`Popover`・`Dialog` で作り、選ぶと閉じる。

- **押すボタン**: 32px 四方以上、余白 4px 6px、角 8px、枠 `border`、背景 `base`。なぞると枠を `accent`
  - 色: 今の色の見本（20px）と `Palette` のアイコン 14px
  - アイコン: 今のアイコン（18px）。選んでいなければ `Shapes` を `opacity: 0.45` で出す
  - `aria-label` に「庭の色: 常磐」のように対象と今の値を入れる
- **ポップオーバー**: メニューと同じ見た目で、余白 8px、中の間 6px
- **マス**: 32px 四方、角 6px、枠は透明。選んでいるものは `aria-pressed="true"` で、枠を `accent` にして右下（1px 内側）にチェック 12px（`accent-strong`）を重ねる。なぞったとき・キーボードで来たときも枠を `accent`
- マスの名前（色の名前・アイコンの名前）は `aria-label` と `title` に入れる
- **色の見本**: 20px 四方、角 5px、`data-extra-color` で `--extra-bg` の背景と `--extra-border` の枠、中央に `--extra-dot` の 8px の丸。暗いテーマでは自動で dark の組になる
- **色なし**: 枠 `border` に 45 度の細い斜線（`border` の色）。マスの並びの上に横長の行（「色なし」の文字 13px）で置く
- **色の並び**: 色相ごとに濃・中・淡の 3 列 × 10 行（`tokens/extra-colors.json` の並びのまま）。マスの間は縦 4px・横 6px。高さ `min(24rem, 60vh)` まで
- **アイコンの並び**: 幅 `min(19rem, calc(100vw - 48px))`、32px のマスを詰めて並べ（間 4px）、高さ `min(16rem, 45vh)` まで。上に絞り込みの欄（探して選ぶ欄と同じ作り。名前と key のどちらでも、全角・半角と大文字・小文字の違いを無視して絞り込む）、その下に「なし」（`Ban` のアイコン）の横長の行。1 つも合わなければ「見つかりません」

## 🍞 トーストと画面の上の知らせ

### トースト（ToastProvider・useToast）

操作の結果を、画面の右下に重ねて知らせる。

| 種類 | 左の枠とアイコンの色 | アイコン | 役割 | 消えるまで |
|---|---|---|---|---|
| 成功 | `success` | `CircleCheck` | `role="status"` | 4 秒 |
| お知らせ | `info` | `Info` | `role="status"` | 4 秒 |
| 注意 | `warning` | `TriangleAlert` | `role="status"` | 4 秒 |
| 失敗 | `danger` | `CircleX` | `role="alert"` | 閉じるまで残す |

- 置き場所は右下（右と下から 16px）、間 8px で積む。幅は `min(360px, calc(100vw - 32px))`、640px 以下は左右 16px までいっぱい
- 1 つのトースト: 背景 `base`、枠 `border`、左の枠だけ 4px を役割の色、角 10px、余白 10px 10px 10px 14px、影 `0 6px 20px rgb(0 0 0 / 0.15)`、中の間 10px
- アイコンは 20px、題名の 1 行目にそろえる。題名は 14px で太く、補足は 13px の `muted`
- 右端に閉じるボタン（28px 四方、角 6px、`X`、`aria-label="閉じる"`、文字 `muted`、なぞると `surface`）
- 入れ物に `aria-live="polite"` を付けて常に置いておく（後から足したトーストが読み上げられるように）
- 失敗は読み落とさないよう自動では消さない。画面の中で直せる失敗（入力の誤りなど）はトーストにせず、欄の下のエラーや帯で出す

### 元に戻せるトースト

取り消せる操作（ゴミ箱に移す・外す・まとめて変える）の結果は、確認のダイアログを出す代わりに、すぐ実行してトーストに「元に戻す」を添える。

- 本文の下に `ghost`・`small` のボタン「元に戻す」（`RotateCcw` 16px）。操作は 1 つだけ
- 消えるまで 8 秒（操作の無いトーストより長く）。なぞっている間と、中にフォーカスがある間は消さない
- 押したらトーストを閉じて元に戻し、結果を成功のトースト（「〜を元に戻しました」）で知らせる。戻せなかったときは失敗のトースト
- **トーストの中だけに操作を置かない**。読み上げやキーボードでは間に合わないことがあるので、ゴミ箱の一覧などからも同じことができるようにする
- 取り消せない操作（完全に消す）には使わない。確認のダイアログ（`role="alertdialog"`）にする
- サーバーには「戻す」操作を、元の操作と組になる ID を付けて送り、2 回届いても結果が変わらないようにする

### 画面の上の知らせ

利用者の操作なしに画面を書き換えたこと（ほかの画面で変わったので読み直した、など）を伝えるだけの小さな帯。

- 画面の上の中央（ヘッダーの下、上から 64px）に 1 つだけ出す。4 秒で消す。閉じるボタンは置かず、押せない（`pointer-events: none`）
- 丸（999px）、余白 4px 12px、13px、`info` の 3 つ組（文字 `info`）、先頭にアイコン 14px（読み直しなら `RefreshCw`）、影 `0 4px 12px rgb(0 0 0 / 0.1)`
- 幅は文言に合わせ（`width: max-content`）、`calc(100vw - 32px)` を超えたら折り返す
- 入れ物は `role="status"` で常に置いておき、文言が入ったときに読み上げさせる
- 利用者の操作の結果はこれで知らせない（トーストにする）

## ⏳ Spinner

処理中を表す回る輪。ボタンの送信中・欄の読み込み中・更新中に使う。

- 14px 四方、線 2px（`currentColor`）、右側だけ透明、0.8 秒で 1 回転（`linear`）
- 色は周りの文字と同じ（`currentColor`）。主ボタンの中なら `on-accent-strong`、薄い文字の中なら `muted` になる
- 飾りなので `aria-hidden="true"`。必ず「保存中…」「読み込み中…」「更新中…」の文言と並べ、文言との間は 6px
- 処理中のボタンは押せなくし、`aria-busy="true"` を付ける。読み込み中の文は `role="status"`
- `prefers-reduced-motion: reduce` のときは回さない（止まった輪と文言で伝わる）
- 大きさは 1 つだけ。ページ全体を覆う大きな読み込みの表示は作らない（欄ごとに「読み込み中…」を出す）

### 進み具合の棒

- 進み具合・使った量は、丸い棒（高さ 8px、角 999px、下地 `border`、中身 `accent-strong` か分類の色）で示す。目標と比べるときは `docs/patterns.md` の「目標に対する横棒」
- 棒の横か上に、必ず数字（「5 / 8 件」「72%」）を出す。棒の長さだけで量を伝えない。棒は `role="img"` と `aria-label`（「8 件のうち 5 件が済み」）か、飾りとして `aria-hidden`
- 区切った目盛りを並べた棒は作らない。丸い棒で量は伝わり、線を重ねる飾りは紙の見た目に合わないため

## 💬 ツールチップ（title で済ませる）

- 独自のツールチップの部品は作らず、`title` 属性で済ませる（例外は下の「すぐ出るツールチップ」だけ）
- `title` に入れるもの: 省略した題名や名前の全文、アイコンだけのボタンの補足、切り替えのボタンの詳しい説明、色やアイコンのマスの名前
- `title` は読み上げとタッチで確実には伝わらない。アイコンだけのボタンには必ず `aria-label` を付け、操作に欠かせない説明は画面に文で出す
- 文言が `aria-label` と同じなら `title` にも同じ文言でよい（ずらさない）

### ⚡ すぐ出るツールチップ（title が出ない場面だけの例外）

画面の端に浮かぶ小さなパネルや、別に開いた小さな窓では、`title` が遅れて出る・まったく出ないことがある。その中のアイコンだけのボタンにだけ、すぐ出るツールチップを使う。見本は `samples/parts.html` の「すぐ出るツールチップ」と、`samples/workspace.html` の浮かぶパネル。

- ボタンに `data-tip="畳む"` を付け、`:hover::after` と `:focus-visible::after` で `content: attr(data-tip)` を出す。待たずにすぐ出す
- 見た目: 地 `text`、文字 `base`、11px・太さ 400・行の高さ 1.4、余白 2px 6px、角 6px、折り返さない。ボタンの下 4px（`top: calc(100% + 4px)`、右端をそろえる）。下が切れる場所（パネルの下の端のボタン）では上に出す。`pointer-events: none`
- 名前は `aria-label` に別に付ける（`::after` の文字は読み上げに頼らない）。`title` は付けない（2 つ出るため）
- 普通の画面のボタンには使わない。`title` で済ませる

## 📂 開け閉めする欄（Disclosure）

本文の一部を折りたたむ欄。素の `<details>` は使わず、React Aria の `Disclosure`・`DisclosurePanel` と、`Heading` の中の `Button slot="trigger"` で作る（見出しとして読み上げられ、`aria-expanded` が付く）。

| 種類 | 見た目 | 使いどころ |
|---|---|---|
| 枠つき（既定） | 枠 `border`、角 10px、背景 `base`、頭は 14px の太さ 600 | 見出しごとの本文、前回の記録など、中身が主役のもの |
| 枠なし（`quiet`） | 枠なし、頭は 13px の `muted` | 本文の上に添える補足（詳しい情報・設定の中身など） |

- **頭（押すところ）**: 幅いっぱいのボタン、高さ 40px 以上、余白 8px 12px、左に `ChevronRight`（16px、`muted`）を置き、開くと 90 度回して下を向ける（0.15 秒。`prefers-reduced-motion` で動かさない）。アイコンと文字の間 6px
- 頭の右端に件数や日付を添えるときは 12px の `muted`、太さは普通
- **中身**: 余白 4px 12px 12px、14px。中身の最初と最後の要素の外の余白は消す
- 枠なしの版は、頭の幅を文字に合わせ（`fit-content`）、高さ 32px 以上、余白 4px 0。中身は上に 4px だけ空ける。中に表（項目名と値）を出すときは、`surface` の背景・枠 `border`・角 8px・余白 8px 12px の箱にする
- 並べるときは間 6px。見出しの深さで字下げするときは 1 段 12px
- フォーカスの輪は、枠つきは内側（`outline-offset: -2px`）、枠なしは 2px 外
- 最初に開いておくかは置き場所で決める（浅い見出しは開く、など）。開け閉めの状態は保存しない

**React Aria を使わないアプリ**（素の HTML を組み立てるアプリ）では、`<details>` と `<summary>` で作ってよい。見た目の値は上の表と同じにし、次を守る。

- `summary` の既定の三角は消す（`list-style: none` と `::-webkit-details-marker { display: none }`）。矢印は `ChevronRight` を自分で置く
- 開閉の状態はブラウザが読み上げるので、`aria-expanded` を自分で足さない
- 閉じている間は中身が読み上げにもフォーカスにも入らない。JS が無くても開ける
- JS で足すのは「外を押したら閉じる」「Esc で閉じる」「別のものを開いたら前のものを閉じる」の 3 つだけ。開閉そのものを JS で持たない
- メニュー（上の「メニュー（Popover）」）も同じ作りでよい。その場合も中身の見た目はメニューの決まりに合わせる

## 📭 空の表示（EmptyState）

一覧に何も無いときの表示。2 つの大きさを使い分ける。

| 種類 | 見た目 | 使いどころ |
|---|---|---|
| ページの大きい版 | 破線 1px の枠（`border`）、角 12px、余白 28px 16px、中の間 8px、アイコン 32px | ページの主な一覧がまだ 1 件も無いとき。最初の 1 件を作るボタンを 1 つ置ける |
| 欄の中の小さい版（`.empty`） | 枠なし、余白 24px 16px、中の間 6px、アイコン 28px | 欄（DashboardSection）の中の一覧が空、絞り込み・検索の結果が 0 件 |

- どちらも中央寄せ、文字は 14px の `muted`、アイコンは `accent` の色で上に置く（`aria-hidden`）
- 文言は 1〜2 文。何が無いかと、次にできること（「〜から作れます」）を書く。絞り込みで 0 件なら、何で絞り込んだかを書く（「『大掃除』に合うものはありません」）
- ボタンは大きい版にだけ、主な操作を 1 つ（ページのほかの場所にある作成のボタンと同じもの）
- 読み込み中・失敗を空の表示で代用しない（「読み込み中…」・失敗の帯を出す）
- **ページが見つからない画面**は、専用の部品を作らず大きい版で出す（アイコン `FileQuestion`、「このページは見つかりません」と、トップへ戻るリンクを 1 つ）。見出しは `h1` にする

## 🎚️ 範囲から数を選ぶスライダー

決まった範囲の中から数を選ぶ（音の大きさ・文字の大きさ・一度に読む件数など）。React Aria の `Slider`・`SliderTrack`・`SliderThumb`・`SliderOutput` で作る。見本は `samples/parts.html` の「範囲から数を選ぶスライダー」。

- 上の段にラベル（13px、`text`）と今の値（13px の `muted`、等幅の数字、右寄せ）。間 6px
- 押せる高さ 24px の中に、溝 4px（`border`、角 999px）と、値までの中身（`accent-strong`）
- つまみは 18px の丸、`base` の地に `accent-strong` の 2px の枠、影 `0 1px 3px rgb(0 0 0 / 0.2)`。ドラッグ中は `accent-strong` で塗る。キーボードのときは `accent` の輪 2px を 2px 離す
- キー: ←→↑↓ で 1 刻み、PageUp・PageDown で 10 刻み、Home・End で端。溝を押すとそこへ飛ぶ
- `aria-valuetext` は単位まで入れる（「40%」「13px」）。小数は桁数を決めて丸め、`-0` を出さない
- **動かしている間は画面だけを変え、離したときに保存する**（`onChange` で画面、`onChangeEnd` で保存）
- 押せないときは `opacity: 0.55` と `cursor: not-allowed`
- 正確な値を打ちたいもの（金額・時間）には使わない。数字の入力欄にする

## 📝 Markdown を書く欄

メモや本文を Markdown で書く欄。見本は `samples/parts.html` の「Markdown を書く欄」。

- 上に「編集」と「プレビュー」の切り替え（「表示の形の切り替え」、`aria-pressed`）と、右に操作の案内（12px の `muted`、キーの印）
- 書く欄は `TextField` の複数行と同じ見た目（14px、`tab-size: 2`）。プレビューは同じ大きさの箱を破線 1px の枠にし、Markdown の小さい版で描く（`role="region"`、`aria-label`）
- **Tab** は 2 文字の字下げを入れる。**Shift+Tab** は行頭の字下げを 2 文字まで戻す。**Esc を押した直後の Tab** はフォーカスを次へ移す（欄から出られなくならないように）。この操作は案内の文か `aria-describedby` で伝える
- **Cmd（Windows は Ctrl）+ Enter** で保存する（保存の関数が無い欄ではフォームを送る）。変換中の Enter は無視する
- 上限のある欄は、残りが上限の 1 割を切ったら下に「残り n 字 / 上限」（12px の `muted`、右寄せ、等幅の数字、`role="status"`）。超えたら文を `danger`・太さ 600 にして `role="alert"` で「n 字多すぎます」、欄に `aria-invalid="true"` と `danger` の枠を付け、保存を止める
- 数え方（文字・バイト）はアプリで決め、文言の単位をそれに合わせる

## ✍️ 入力できる表と「自動に戻す」

自動で埋めた値を、人が行ごとに直せる表。見本は `samples/parts.html` の「入力できる表と「自動に戻す」」。表の見た目は `docs/patterns.md` の「表」（画面の表）。

- 入力の列のセルに、入力欄（14px・高さ 36px・余白 6px 8px・角 8px）を置く。数字の列は幅 6rem・右寄せ・等幅の数字
- 入力欄の `aria-label` は「（行の名前）の（列の名前）」
- **自動の値**は入力欄の文字を `muted` にし、右に「自動で入った値の印」を添える。**人が直した値**は文字を `text` にし、印の代わりに「自動に戻す」（`ghost`・`small`、`RotateCcw`）を出す
- 「自動に戻す」の `aria-label` は「（行）の（列）を自動に戻す」、`title` に自動の値。押したら自動の値に戻し、ボタンを消して入力欄にフォーカスを戻す
- 保存するのは「人が直した値」だけ。自動の値は保存せず、空（`null`）にしておく（後で自動の値が変わったときに追従させるため）
- 入力欄の中の Enter ではフォームを送らない（変換中の Enter も止めない）
- 699px 以下では行をカードに崩す（画面の表と同じ）

## 🪄 自動で入った値の印

自動で入れた値（分類・期日・担当など）に添えて、人が決めた値と見分ける札。見本は `samples/parts.html` の「自動で入った値の印」。

- 丸（999px）、`info` の 3 つ組、11px・太さ 600・行の高さ 1.5、余白 1px 6px、`Sparkles` 12px と文字の間 3px、折り返さない
- 文言は「自動」。何が入れたか（仕組み・サービスの名前）は出さない。`title` に「自動で入れた値です。直すと、入れた値に替わります」
- 人が値を直したら消す（サーバーで「誰が入れたか」を人に戻す）
- 狭い所ではアイコンだけにし、「自動」を `visually-hidden` で残す

## ✏️ 1 つの値をその場で直すポップオーバー

一覧や欄の中の値を 1 つだけ、ページを移らずに直す。React Aria の `DialogTrigger`・`Popover`・`Dialog` で作る。見本は `samples/parts.html` の「1 つの値をその場で直すポップオーバー」。

- 開くボタン: 28px 四方、枠は透明、角 6px、`Pencil` 16px、`muted`。なぞる・開いている間は枠 `border`・文字 `text`。`aria-label` は「（何）を変える」
- ポップオーバー: ボタンの下に右端をそろえて開く。幅 `min(320px, 100vw - 16px)`、余白 12px 14px、中の間 8px、13px。見た目はメニュー（背景・枠・角 10px・影）
- 中身: 見出し（14px）→ 説明（範囲と、空にしたらどうなるか）→ 誤り（`role="alert"`、失敗の帯の小さい版、余白 4px 8px）→ 入力欄（幅 6rem・高さ 32px）と単位と「保存」（`primary`・`small`）。既定に戻せる値には「既定に戻す」（`ghost`・`small`）
- 開くたびに、入力欄を今の値に・誤りを空にし、入力欄にフォーカスして全体を選ぶ
- Enter で保存、Esc・外側のクリック・ボタンをもう一度押すと閉じてボタンへフォーカスを戻す。保存できたら閉じる
- 保存は二重送信を防ぐ（開いたときに冪等のキーを作り、同じキーで送る）

## 🔢 文の中に置く数の入力欄

「毎月 [ 1 ] 日に作る」のように、文の途中に数の入力欄を置く。見本は `samples/parts.html` の「文の中に置く数の入力欄」。

- 文と入力欄を 1 行に並べる（`flex-wrap: wrap`、間 6px 8px、14px）。狭い幅では文ごと折り返す
- 入力欄は `type="number"`、幅 5em、高さ 36px、余白 6px 8px、右寄せ・等幅の数字。`min`・`max` を付ける
- 見えるラベルが無いので、`aria-label` に文の意味を入れる（「毎月の日」）
- 範囲の外・整数でないときは、欄に `aria-invalid="true"` と `danger` の枠、文の下に 12px の `danger` で「日は 1〜31 で入れてください」。`aria-describedby` で欄と結ぶ
- 選択肢がある語（「第 [2] [営業日]」）はセレクトを同じ高さ 36px で並べる

## ➕ 行を足し引きできる入力の並び

休みの日・リンクの一覧など、同じ形の行をいくつでも入れる欄。見本は `samples/parts.html` の「行を足し引きできる入力の並び」。

- `ul`（`aria-label`）、行の間 6px。1 行は入力欄（高さ 36px）を並べ、右端に消すボタン（`ghost`・`small` の `X`、`aria-label`「n 行目を消す」）。幅が足りなければ折り返す
- 入力欄の `aria-label` は「n 行目の（項目）」
- 下に「行を足す」（`ghost`・`small`、`Plus`）。上限で押せなくし、`title` と `role="status"` の文で理由を書く
- **フォーカス**: 足したら新しい行の最初の欄へ、消したら次の行の同じ欄（無ければ前の行、それも無ければ「行を足す」）へ移す。消したことは `role="status"` で読み上げる
- 0 行のときは 13px の `muted` で「まだありません」
- 保存するときに、必要な欄が空の行は捨てる。誤りは欄の下か、フォームの上の失敗の帯にまとめる

## 🔑 一度だけ見せる値（API キーなど）

作った直後に一度だけ見せ、二度と表示できない値。見本は `samples/parts.html` の「一度だけ見せる値」。

- 作るダイアログの中身を、作ったあとの画面に入れ替える（別のダイアログを重ねない）
- 上から: 注意の帯（`warning`、`role="alert"`、「閉じると二度と表示できません」）→ 読むだけの欄（等幅 13px、`readonly`、フォーカスで全体を選ぶ）と右の「コピー」（`secondary`、高さ 40px でそろえる）→ 結果の文（成功は `success`、失敗は `danger` で「欄を選んでコピーしてください」、`role="status"`）→「閉じる」（`primary`）
- 一覧では頭の数文字と「…」だけを等幅の `muted` で出す。全文はどこにも出さない
- 期限切れは `warning` のバッジ「期限切れ」（`TriangleAlert`）。期限は時刻で変わるので、一覧を定期的に描き直す
- 使えなくする操作は `ghost`・`small` の `danger` の文字。確認のダイアログ（`role="alertdialog"`）で名前と頭の数文字、「元に戻せません」を添え、「やめる」と `danger` の「使えなくする」
- 値はログや URL に出さない。コピーできなかったときも、値を別の場所に書き出さない

## ✅ 作成の完了と次の操作の欄

何かを作ったあと、入力の欄の代わりに出す結果の欄。見本は `samples/parts.html` の「作成の完了と次の操作の欄」。

- `section`、`success` の 3 つ組、左の線 4px、角 8px、余白 12px 16px、中の間 12px
- 上から: 題（16px・太さ 600、`CircleCheck` 18px、`role="status"`）→ 作ったもの（札のラベル・番号・題名、14px）→ 次の操作（`secondary`・`small` を並べ、「続けて作る」だけ `primary`）
- 出したら題にフォーカスを移す（`tabindex="-1"`）。入力の欄が消えてフォーカスが迷子にならないように
- 外のページで開くものはリンク（`target="_blank"`・`rel="noopener noreferrer"`）
- 一度だけ効く操作（よく使う項目に加えるなど）は、押したら押せなくし、文言を「〜しました」にする（「文言が変わっても幅が変わらないボタン」）
- 「続けて作る」で入力の欄に戻し、最初の欄にフォーカスする
- 失敗は欄の下に失敗の帯（`role="alert"`）

## 🛑 ダイアログを重ねずにその場で確認する

取り消しにくい操作の確認を、もう 1 枚のダイアログを重ねずに、その場所で行う。見本は `samples/parts.html` の「ダイアログを重ねずにその場で確認する」。

- **ページや欄の中の操作**: 押したボタンの場所を確認の箱に替える。箱は `warning` の 3 つ組、左の線 4px、角 8px、余白 10px 12px、中の間 8px、14px。説明（何が起き、何が残るか）→ 右寄せの「やめる」（`secondary`・`small`）と実行（`primary`・`small`、取り消せないものは `danger`）
- 開いたら説明にフォーカスを移す（`tabindex="-1"`）。「やめる」と Esc で閉じて元のボタンにフォーカスを戻す
- 結果は同じ場所に `success` の帯（`role="status"`）。失敗は `role="alert"` の帯
- **ダイアログの中の操作**（削除・複製など）: ダイアログを重ねず、同じダイアログの中身を確認に差し替える。「やめる」で元の中身に戻す。ダイアログの中の取り消しにくい操作は、ほかのボタンと離して左端に置く（Button の決まり）
- 取り消せる操作は確認をせず「元に戻せるトースト」にする。完全に消すなど取り消せないものだけ確認する

## 🔗 スピードダイヤルのタイル

よく開くページへのリンクを、印と名前の小さなタイルで並べる。見本は `samples/parts.html` の「スピードダイヤルのタイル」。

- 並べ方: `ul`（`aria-label`）、`grid-template-columns: repeat(auto-fill, minmax(84px, 1fr))`、間 8px
- タイル: リンク全体。縦に並べ、間 6px、余白 10px 4px 8px、透明の枠 1px、角 10px。なぞる・フォーカスで枠 `border`・地 `surface`
- 印の箱: 52px 四方、枠 `border`、角 12px、地 `base`。中の印は 32px
- 印の代わりの順: **ファビコン**（`img`、`alt=""`、読めなければ次へ）→ **選んだアイコン**（Lucide、`accent-strong`）→ **頭文字**（1 文字目を大文字に、`accent-strong` の地に `on-accent-strong` の 16px・太さ 700、32px 四方・角 6px）。絵文字は使わない
- 名前: 12px・行の高さ 1.35・中央寄せ、2 行で切る（`-webkit-line-clamp: 2`）、`overflow-wrap: anywhere`。`title` に名前と URL
- 印はすべて `aria-hidden`。リンクの名前は見える名前
- 右上の「…」（26px 四方、角 6px）は、なぞる・中にフォーカス・メニューを開いている間だけ出す（`opacity`）。タッチの端末（`hover: none`）ではいつも出す。`aria-label`「（名前）の操作」
- メニューは「編集・前へ・後へ・削除」。端では「前へ」「後へ」を押せない。並べ替えたら、動かしたタイルの「…」にフォーカスを戻す
- 外のページへのリンクは `target="_blank"`・`rel="noopener noreferrer"`。ファビコンは外から読み込まず、保存した画像を出す

## 🟢 期間の進み具合を点で見せる表

月・週などの期間のうち、どこまで過ぎたかを点で見せる。見本は `samples/parts.html` の「期間の進み具合を点で見せる表」。

| 日 | 見た目 |
|---|---|
| 過ぎた日 | `color-mix(in srgb, var(--color-muted) 35%, transparent)` で塗る |
| 今日 | `accent-strong` で塗る |
| これから | `text` の 2px の輪だけ |
| 休み | × の 2 本線（幅 16px・太さ 2.5px・±45°）。色は過ぎた日なら薄く、ほかは `text` |

- 日曜から始まる 7 列（`repeat(7, 14px)`、間 8px）、点は 14px の丸。月の初めの前は空けておく。上に曜日（11px の `muted`）
- 左に文字のかたまり（日付 22px・太さ 600、「30 日のうち 26 日目」13px の `muted`）。全体は `flex-wrap`、間 16px 24px
- **色だけでなく形で見分ける**（塗り・輪・×）。下に凡例を置く
- 点の並びは `role="img"` と `aria-label`（「11 月 30 日のうち 26 日目」）。点の `title` に日付と休みの名前

## 🔵 未読・新着の印

見本は `samples/parts.html` の「未読・新着の印」。

| 種類 | 見た目 | 使いどころ |
|---|---|---|
| ボタンの点 | 12px の丸、`accent-strong`、`surface` の 2px の輪、右上（2px 内側） | 畳んだパネルのボタンに新着がある |
| 行の点 | 8px の丸、`accent-strong` | 一覧の行の頭（未読） |
| 新着の札 | 丸、`accent` の枠、`accent-strong` の 11px・太さ 600、余白 0 6px、頭に 8px の点 | 吹き出しや行の見出し |

- 点は `aria-hidden`。ボタンの `aria-label` に「（新しい話があります）」、行には `visually-hidden` の「（未読）」を入れる
- 点滅させない。読んだら（開いたら）消す
- 赤（`danger`）にしない。失敗と取り違えるため

## 🫥 なぞると出る小さな操作と、選んだ文字に添える操作

本文の段落や見出しに添える小さな操作（メモを足す・リンクをコピーするなど）。見本は `samples/parts.html` の「なぞると出る小さな操作と、選んだ文字に添える操作」。

- **なぞると出るボタン**: 26px 四方、角 6px、地 `surface`、`muted`、透明の枠。かたまり（段落・見出し・図・表）の左上に置く（置き場は高さ 0 の `position: relative` の箱、ボタンは `absolute`）
- 普段は `opacity: 0`。かたまりをなぞる・中にフォーカスがあるときに 1（0.12 秒）。ボタン自体をなぞる・フォーカスで枠 `border`・文字 `text`
- タッチの端末（`hover: none`）では、いつも `opacity: 0.55` で出す
- `aria-label` と `title` に何をするかを書く。押しても親の操作（図の拡大など）を起こさない（`stopPropagation`）
- **選んだ文字に添えるボタン**: 選んだ範囲の下の左端から 6px 下に出す（`absolute`、`z-index: 2`）。余白 3px 10px、角 8px、地 `surface`、枠 `border`、13px、影はメニューと同じ。アイコン 14px と文字の間 4px
- 選択が空・本文の外なら出さない。`mousedown` を止めてフォーカスを奪わない（選択を保つ）。押したら選択を外して消す
- 本文に倍率（`zoom`）をかけている画面では、位置を倍率で割って補う
- どちらも、キーボードだけの人のために同じ操作をメニューや書く欄からもできるようにする
- `prefers-reduced-motion: reduce` では変わり方の動きを止める

## ⏱️ 経過時間の数字の欄と、丸い開始・停止のボタン

動いている処理の経過時間と、その開始・停止の部品。見本は `samples/parts.html` の「経過時間の数字の欄と、丸い開始・停止のボタン」。

- **経過時間**: `H:MM:SS`（時は 0 で埋めない）、18px、等幅の数字、右寄せ、最小の幅 5.2rem。止まっている間は「0:00:00」の文字
- 動いている間は押せるボタンにする（縦に 2 段、右寄せ、行の高さ 1.1、余白 2px 6px、透明の枠、角 8px。なぞる・フォーカスで枠 `border`・地 `base`）。下の段に `Pencil` 10px と「HH:MM 開始」（11px の `muted`、`aria-hidden`）
- ボタンの `aria-label` は「経過時間 0:12:05。09:00 開始。押すと開始時刻を直せます」。押すと開始時刻を直すポップオーバー（「1 つの値をその場で直すポップオーバー」と同じ作り）。今より後の時刻は誤り（`role="alert"`）。触っていなければ送らずに閉じる
- **丸いボタン**: 48px の丸、アイコン 22px の塗り（`fill: currentColor`）。止まっている間は `secondary` の見た目（`base` の地、`accent` の枠）に `Play`、動いている間は `primary` の見た目（`accent-strong` の地）に `Square`。`aria-label` は「開始」⇔「停止」
- 置き場の帯: 余白 10px 14px、枠 `border`、角 12px、地 `surface`。動いている間は枠を `accent` にする。狭い幅では折り返す
- 長く動きすぎたとき（12 時間を超えたなど）は、帯の下に注意の文（`role="status"`）

## 📐 設定の横にその場で変わる見本

文字の大きさ・行間・配色など、見た目の設定を変えるとき、横に「その設定を当てた見本」を置く。見本は `samples/parts.html` の「設定の横にその場で変わる見本」。

- 設定の欄（`flex: 1 1 16rem`）と見本（`flex: 1 1 14rem`）を `flex-wrap` で並べ、間 20px。狭い幅では見本を下に回す
- 見本は実際の置き場所と同じ見た目の箱にする（吹き出しなら吹き出し）。上に「見本」（12px の `muted`）
- 動かしている間は見本だけを変え、離したとき（スライダーの `onChangeEnd`、セレクトの `onChange`）に保存して「保存しました」を `role="status"` で出す。保存の失敗は `role="alert"`
- スライダーに `aria-controls` で見本を結ぶ

## ⚖️ アプリごとの違いと決めたこと（2026-10-23）

- **ダイアログを外側のクリックで閉じるか**: アプリによって閉じるものと閉じないものがあった。閉じると入力が消える事故が起きるため、**閉じない**を正にした。閉じるアプリは合わせて直すこと
- **ダイアログの幅**: 420px / 640px と 440px / 880px の 2 通りがあった。**440px / 880px** を正にした。項目の多い入力は wide のダイアログではなくページにする
- **二重送信**: サーバー側で防ぐアプリと、当面は画面側だけで防ぐアプリがあった（アプリごとの判断）。souan の決まりは**サーバー側が本筋**
- **アイコンの塗りつぶし**: `filled` は一部のアプリにだけある。souan では部品の一部として含めた
- **ダイアログの見出し**: `TitleWithIcon` を使うアプリと、`Icon` を直に並べるアプリがある。見た目は同じなので、どちらでもよい
- **探して選ぶ欄のボタンの高さ**: 36px だった。入力欄・セレクトと並ぶので **40px** にそろえた。中の項目の余白（6px 8px）もメニューの項目（8px 10px）にそろえた
- **セレクトの選んだ項目**: 文字を太くするだけのアプリがあった。メニューにそろえて**右端のチェック**も出す
- **絞り込みの欄の高さ**: 探して選ぶ欄は 36px、アイコンの選び手は 34px だった。ポップオーバーの中の絞り込みの欄は **36px** にそろえた
- **付けたタグの高さ**: 外すボタン（24px）で高さが 30px になっていた。絞り込みのタグと並べてそろうよう **32px 以上**にした
- **開け閉めする欄**: アプリによって素の `<details>` の作りがばらばらだった（頭の余白 6px 10px / 8px 12px、背景 `base` / `surface`、枠の有無、文字 13px / 14px）。**React Aria の `Disclosure`** にそろえ、値はアイコンとフォーカスの輪まで決めてあった作り（頭の余白 8px 12px・14px）を元にした。高さはボタンと同じ 40px を足した
- **空の表示**: 破線の太さ（1px / 1.5px）、余白（16px / 28px / 32px）、アイコンの有無と大きさ（なし / 28px / 40px）がばらばらだった。ページの大きい版は**破線 1px・角 12px・余白 28px・アイコン 32px**、欄の中や 0 件は既存の `.empty` にした
- **画面の上の知らせ**: 1 つのアプリにだけあった。トーストとは役割が違う（操作の結果ではなく、自動で書き換えたことを知らせる）ので、部品として残した。左右の真ん中に置くと文言が折り返すことがあったので、幅を文言に合わせる（`width: max-content`）を足した
- **ツールチップ**: どのアプリも独自の部品は無く `title` だけだった。そのままを正にした
- **働きの部品を足した（2026-11-26）**: 数字の欄・値の一覧の欄・表示の形の切り替え・キー・キーボードで選び直せる一覧・帯を閉じるボタン・元に戻せるトーストを足した。どれも既存の部品の値（欄の枠、選択肢のボタンの選び方、検索のダイアログの選んだ行、トーストの閉じるボタン）から作り、新しい色や書体は足していない。選んだものは反転させず、`surface` の地と `accent-strong` の線や輪で示す形にそろえた
- **数字の欄の大きさ**: 数字のためだけの大きな書体は使わず、文字の段階の「合計など目立たせる数字」（22px・太さ 600）にした
- **進み具合の棒**: 区切った目盛りの棒は足さず、既存の丸い棒で示す形を決まりにした
- **入力と印の部品を足した（2026-11-26、`samples/parts.html`）**: スライダー・Markdown を書く欄・入力できる表と「自動に戻す」・自動で入った値の印・その場で直すポップオーバー・文の中の数の入力欄・行を足し引きする並び・一度だけ見せる値・作成の完了の欄・その場で確認・スピードダイヤルのタイル・点で見せる進み具合・未読の印・なぞると出る操作・経過時間の欄と丸いボタン・設定の横の見本・状態のバッジの 5 つの色合い・札の形のラベル・ダイアログの medium・すぐ出るツールチップを足した
- **値を souan に寄せた**: 一覧の上の欄・行の中の入力欄の高さは 34px のものがあったが、36px（ポップオーバーの中の絞り込みの欄と同じ）にそろえた。会話の時刻は 11px だったが、日時の段階の 12px にした。浮かぶパネルの丸いボタンは 68px だったが、丸いボタンの 48px にそろえた
- **自動で入った値の印**: 固定の色で塗っていたものを、役割の色の `info` の 3 つ組にした。文言は「自動」で、何が入れたかの名前は出さない
- **スピードダイヤルの印**: 絵文字を選べる作りがあったが、souan は画面に絵文字を使わないので、ファビコン → 選んだアイコン → 頭文字の 3 段にした
- **その場で確認するとき・行を足し引きするとき**: フォーカスを動かさない作りがあった。souan では、確認を開いたら説明へ、閉じたら元のボタンへ、足したら新しい行へ、消したら次の行へ移す形を正にした
- **Markdown を書く欄の Shift+Tab**: 字下げを戻さない作りがあった。souan では行頭の字下げを戻し、Esc の直後の Tab で欄から出られる形にした
- **ダイアログの幅**: 440px / 880px の間に、入力欄が並ぶもののための 560px（medium）を足した

