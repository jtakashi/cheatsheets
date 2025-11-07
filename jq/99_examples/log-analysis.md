# JSON Linesログのステータス別集計
cat logs.jsonl | jq -s '
group_by(.status) |
map({status: .[0].status, count: length})
'
