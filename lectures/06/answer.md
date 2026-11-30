# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary、glossary_get_lecture_summary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：MCP サーバーに公開されたツールは、サーバー名を接頭辞にした名前でモデルから見える。command と url のどちらで接続するかでサーバーの動かし方が違う。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO を削除し、app/tools.py の get_lecture_summary を MCP ツールとして公開した。
- 結果：[tool call] glossary_get_lecture_summary({'lecture': 6}) が呼ばれ、MCP サーバーが第6回の講義要点を返した。
- 気づき・疑問：サーバー側で関数を公開するだけで、クライアント側の変更なしにツール一覧と呼び出しに反映された。
