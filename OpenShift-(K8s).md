# イメージ作成

- Red Hat Universal Base Image (UBI) というのが提供されている。これを使うと安全に Docker イメージを作ることができるかもだが、Python の対応バージョンが古いかもしれない。

## 参考文献

- 公式ドキュメント: https://www.redhat.com/en/blog/introducing-red-hat-universal-base-image
- Flask で OpenAPI を実装するチュートリアル?: https://github.com/IBM/python-ubi-openshift/blob/master/README.md
- IBM の人の Qiita 記事: https://qiita.com/ayatokura/items/6c6abaae906043302a8e

# Kopf

- Kubernetes Operator Pythonic Framework (Kopf)。K8s のオペレータを実装するための F/W。何かはあまりわかってないが: https://github.com/zalando-incubator/kopf