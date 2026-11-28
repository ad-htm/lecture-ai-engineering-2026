# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning Amazon Simple StorageService'})
- 気づき・疑問：[tools]の中にMCPの簡単な概要が表記され、その中のtools:で使ったツールの数を返していた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎と実装
- やったこと：get_lecture_summaryと第三回のmake_quizを足した
- 結果：ツールは7個から9個に増え、エージェント側を変えなくても、glossary_make_quizが呼ばれた
- 気づき・疑問：サーバーへの登録（server.tool()）は main() より前に書く必要があった。main() の後ろに書くと、サーバーが動いている間は実行されず、ツールが公開されなかった
