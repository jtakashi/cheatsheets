# JSON → CSV 出力例
jq -r '.records[] | [.id, .name, .score] | @csv' data.json > result.csv
