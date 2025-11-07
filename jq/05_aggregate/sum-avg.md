# 合計と平均
jq '[.orders[].amount] | {sum: add, avg: (add / length)}'
