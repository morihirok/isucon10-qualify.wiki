## .sqlファイルをcsvに変換する

```sh
cat initial-data/result/1_DummyEstateData.sql | grep -Eo "\(.+?\)" | awk '{print substr($0, 2, length($0)-2)}' > 1_DummyEstateData.csv
```