# ステータス別件数集計
jq '
group_by(.status) |
map({status: .[0].status, count: length})
'
