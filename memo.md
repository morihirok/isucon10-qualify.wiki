## .sqlファイルをcsvに変換する

```sh
cat initial-data/result/1_DummyEstateData.sql | grep -Eo "\(.+?\)" | awk '{print substr($0, 2, length($0)-2)}' > 1_DummyEstateData.csv
```

## csvファイルをMongoDBにインポートする

```sh
mongoimport --username=isucon --password=isucon --authenticationDatabase=admin --db=isuumo --collection=estate --type=csv --file=1_DummyEstateData.csv --headerline
mongoimport --username=isucon --password=isucon --authenticationDatabase=admin --db=isuumo --collection=chair --type=csv --file=2_DummyChairData.csv --headerline
```