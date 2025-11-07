# JSON構造ツリー出力
jq '
def tree:
  if type == "object" then
    to_entries[] | "\(.key):", (.value | tree)
  elif type == "array" then
    .[] | tree
  else
    type
  end;
tree
'
