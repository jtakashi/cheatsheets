# 配列要素数をカウント
jq '.items | length'

# 条件付き件数
jq '[.users[] | select(.active == true)] | length'
