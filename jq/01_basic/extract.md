# jq 基本抽出
## 配列・オブジェクトの要素取得
jq '.users[]'
jq '.users[0]'
jq '.users[0,1]'
jq '.users[].name'

## 条件付き抽出
jq '.users[] | select(.age > 30)'
jq '.items[] | select(.status == "active")'

## 複数条件
jq '.[] | select(.role == "admin" and .active == true)'
