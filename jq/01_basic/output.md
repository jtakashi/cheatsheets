# jq 出力制御
## CSV形式に変換
jq -r '.users[] | [.id, .name, .email] | @csv'

## TSV形式に変換
jq -r '.data[] | [.id, .status] | @tsv'

## JSON Linesに変換
jq -c '.items[]'
