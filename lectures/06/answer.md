# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
    - app.agent：[search_materials]
    - app.mcp_agent：[glossary_search_glossary]
- STEP 2 の [tool call]：
    ```
    [tool call]   glossary_search_glossary({'query': '3レベル'})
    [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
    [usage] 入力 715 tokens / 出力 138 tokens / モデル応答 2 回
    ```
- STEP 3 の [tool call]：
    ```
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
    [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
    > ## Documentation Index
    > Fetch the complete documentation index at: http…
    [usage] 入力 2,179 tokens / 出力 140 tokens / モデル応答 2 回
    ```
- STEP 4 の [tool call]：
    ```
    [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
    [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
    [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})
    [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
    [usage] 入力 11,160 tokens / 出力 127 tokens / モデル応答 3 回
    ```
- 気づき・疑問：
    - MCPサーバーの設定ファイルに接続情報を追加するだけで、エージェントから利用できるツールが1個、2個、7個と増えていくことを確認できた。
    - fetchサーバーはuvxを使ってCodespaces内で起動する一方、AWSのMCPサーバーはURLを指定して外部サーバーに接続するという違いを理解した。
    - STEP 4では、モデル応答が3回となっていた点が気になった。実行ログを確認すると、1回目は日本語、2回目は英語でAWSのドキュメントを検索していた。1回目の検索で十分な情報が得られなかったため、LLM自身が検索語を変更して再検索し、3回目のモデル応答で最終回答を生成したと考えられる。ツールの実行結果を踏まえて、LLMが次の行動を自律的に判断するというAIエージェントの特徴を理解できた。
    - MCPサーバーの接続情報を設定ファイルに追記するだけで、利用可能なツールが1個、2個、7個と増えていくことを確認できた。MCPではツールの情報取得や呼び出し方法が共通化されているため、エージェント側でツールごとの呼び出し処理を個別に実装する必要がなく、機能拡張が容易になると理解した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.pyに以下の1行を追加し、tools.pyに実装されているget_lecture_summaryをMCPツールとして公開した。
    server.tool()(tools.get_lecture_summary)
  - --list-toolsで利用可能なツールの一覧を確認した。
  - 「第2回では何を学びますか？」と質問し、追加したツールが呼び出されることを確認した。
  - pytestによるテストを実施した。

- 結果：
  - 利用可能なツールが7個から8個に増え、glossary_get_lecture_summaryが追加されたことを確認した。
  - 以下の実行ログから、追加したツールが正常に呼び出されたことを確認した。

    ```
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
    ```

  - モデルの利用状況は以下のとおり。

    ```
    [usage] 入力 5,942 tokens / 出力 249 tokens / モデル応答 2 回
    ```

  - pytestでは、当初、第3回の宿題で追加したテストコードと現在の実装との不整合により3件のテストが失敗した。tests/test_tools.pyをupstreamの内容に戻して再実行した結果、全26件のテストが成功した。

    ```text
    26 passed in 4.28s
    ```

- 気づき・疑問：
  - MCPサーバー側に1行追加するだけで、エージェント側の設定やコードを変更することなく、利用可能なツールを増やせることを確認できた。エージェントは起動時にMCPサーバーから公開されているツールの一覧を取得するため、このような機能拡張が可能になると理解した。
  - 関数名、docstring、型ヒントからツール名、説明文、引数の情報が生成されることを実行結果から確認できた。LLMが適切なツールを選択し、正しい引数で呼び出すためには、ツールの説明文や引数の定義が重要であると感じた。
  - 演習ではapp/mcp_servers.jsonにMCPサーバーの接続情報を追加することで、利用可能なツールを増やした。一方、宿題ではapp/mcp_server.pyにapp/tools.pyで実装されている関数をMCPツールとして公開する処理を1行追加した。いずれもエージェント本体であるapp/mcp_agent.pyのコードを変更することなく機能を拡張できた、ということがポイントだと理解した。