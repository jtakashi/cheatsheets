# 配列内オブジェクトのキー構造が統一されているか検証
jq 'map(keys) | unique | length == 1'
