# 2つのJSONファイルの差分を比較
jq --argfile a a.json --argfile b b.json -n '
{
  only_in_a: ($a - $b),
  only_in_b: ($b - $a)
}'
