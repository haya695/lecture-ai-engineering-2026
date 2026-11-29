# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 1 個]

- STEP 2 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIエンジニアリング講座（AIE2026）における「3レベル」とは、**宿題の難易度や取り組み方の3つの段階（構成）**のことです。

具体的には以下の3つのレベルに分かれています。

1. **基礎**：講義内容の確認
2. **実装**：自分でコードを書く
3. **発展**：調査や試行

受講生は、これら3つのうち**どれか1つ**に取り組めばその回の宿題完了となります（原則として採点は行われません）。ご自身の学習状況や目的に合わせて選んでみてくださいね。

関係する回：第1回

--- trace ---
[tool call]   glossary_search_glossary({'query': '3レベル'})
[tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
[usage] 入力 717 tokens / 出力 164 tokens / モデル応答 2 回

- STEP 3 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
Installed 46 packages in 194ms
モデルに見えているツール: 2 個

- STEP 4 の [tool call]：
uv run python -m app.mcp_agent --trace \
"AWSのドキュメントを検索して、 Amazon S3 のバージョニングを 2行で説明して"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3のバージョニングとは、1つのバケット内で同じオブジェクトの複数のバリエーション（世代）を保持し、すべてのバージョンの保存・取得・復元を可能にする機能です。
誤操作やアプリケーションのエラーによるデータの意図しない上書きや削除から、データを保護するために使用されます。

（※今回の内容に関連する講座の回については、AIエンジニアリング講座（AIE2026）のカリキュラムをご参照ください。）

--- trace ---
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Why do I get a 200 response with "InternalError" or "SlowDown" for c…
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
[tool call]   glossary_search_glossary({'query': 'バージョニング'})
[tool return] glossary_search_glossary -> 用語集に「バージョニング」は見つかりませんでした。…
[usage] 入力 15,894 tokens / 出力 191 tokens / モデル応答 4 回
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：MCP サーバーに、get_lecture_summaryツールを公開・実行。
- 結果：
v run python -m app.mcp_agent --trace \
"第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、「ファインチューニングとLoRA」について学びます。
### 主な学習内容
1. **事前学習とファインチューニングの違い**
   - ファインチューニングが向く場面（出力形式や口調、特定タスクの振る舞い）と、向かない場面（新しい事実や頻繁に変わる情報の追加）を理解します。
2. **SFT（教師あり微調整）**
   - 入力と望ましい出力のペアを用いて学習させる手法を学びます。
3. **PEFTとLoRAの考え方**
   - 全パラメータを更新するのではなく、小さな低ランク行列だけを学習させることで、GPUメモリや保存容量を大幅に削減できるLoRAの仕組みを学びます。また、量子化を活用するQLoRAについても触れます。
4. **過学習への注意**
   - 学習データに過剰適合させず、検証データで性能を確認する重要性を学びます。

### 演習
Google Colab上で小さなモデル（Qwen3.5-0.8Bなど）を用い、架空のFAQデータを使って実際にLoRA学習を行い、学習前後での出力形式の変化などを体験します。

関連回: 第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい
- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 288 tokens / モデル応答 2 回

- 気づき・疑問：
toolcallの形式が{lecture:2}となっており、要約したい会の該当講義をキーバリューでLLMにcallさせるjson構造になっていることを理解した。
今回はtoolcallに成功したが、より複雑なtoolcallの形状にしたときに、LLMのツールコールが失敗するのか、失敗した際のPydanticAIの動きについてどのような動きになるのか疑問に思った。
