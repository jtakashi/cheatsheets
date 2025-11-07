# jq 整形出力
## 整形表示（デフォルト）
jq '.'

## コンパクト出力
jq -c '.'

## クォートなし出力
jq -r '.name'

## JSON整形→保存
jq '.' input.json > formatted.json
