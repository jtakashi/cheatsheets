# APIレスポンス差分
curl -s https://api1.example.com | jq --argfile ref api2.json '
{added: (.data - $ref.data), removed: ($ref.data - .data)}
'
