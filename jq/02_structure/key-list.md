# JSON内のキー一覧を列挙
jq -r '
path(..) | map(tostring) | join(".")
'
→ 例：user.address.city
