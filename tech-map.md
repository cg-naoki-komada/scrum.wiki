# SNFTの機能からのマップ

```mermaid
mindmap
    top((SNFTtech))
        フロントエンド
            出品
                walletconnect
                seaportjs
                wagmi
                seaportjs
                web3modal
        バックエンド
            バッチ処理
                二次流通ステータスバッチ（[secondaryOnchainStatus](https://github.com/sgc-snft/snm-all/tree/dev/go/cmd/ecs/batch/secondaryOnchainStatus)）
                Indexer
            snmtools
                NBoard
```

# 要素技術からのマップ

```mermaid
mindmap
    top((tech))
        言語、フレームワーク
            golang
                gin
                gorm
                goose
            typescript
                nextjs
                wagmi
                seaportjs
                web3modal
            terraform
            solidity
        インフラ
            AWS
                ECS
                RDS(Aurora)
                ECR
                Secret Manager
                dynamodb
                lambda
        開発環境
            github actions
            github projects
        SNFT
            バックエンド
            フロントエンド
            snmtools
            NBoard

```