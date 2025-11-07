# 特定キーを持たない要素を抽出
jq '.[] | select(has("id") | not)'
