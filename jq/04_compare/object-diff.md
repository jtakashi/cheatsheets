# 2つのオブジェクトの差分を比較（要素レベル）
jq -n --argfile old old.json --argfile new new.json '
{
  added:   ($new | to_entries | map(select(.key as $k | ($old[$k] | not)))),
  removed: ($old | to_entries | map(select(.key as $k | ($new[$k] | not)))),
  changed: ($new | to_entries | map(select(.key as $k | ($old[$k] != $new[$k]))))
}'
