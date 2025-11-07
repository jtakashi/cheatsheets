# 値がnullのキーを一覧化
jq 'paths(scalars) as $p | select(getpath($p) == null) | join(".")'
