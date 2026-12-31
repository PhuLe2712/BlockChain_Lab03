# BlockChain_Lab03 - SpeedRunEthereum (Challenges 0 - 5)

Bài tập cá nhân môn Blockchain: hoàn thành các challenge từ 0 đến 5 trên [SpeedRunEthereum](https://speedrunethereum.com/) sử dụng Scaffold-ETH 2 và Hardhat.

## Danh sách các Challenge

| STT | Tên Challenge | Thư mục | Contract chính | Kết quả `yarn test` |
| --- | --- | --- | --- | --- |
| 0 | Tokenization | `challenge-0-tokenization` | `YourCollectible.sol` | 3 passing |
| 1 | Crowdfunding | `challenge-1-crowdfunding` | `CrowdFund.sol` | 13 passing |
| 2 | Token Vendor | `challenge-2-token-vendor` | `YourToken.sol`, `Vendor.sol` | 13 passing |
| 3 | Dice Game | `challenge-3-dice-game` | `RiggedRoll.sol` | 8 passing |
| 4 | Build a DEX | `challenge-4-dex` | `DEX.sol` | 12 passing |
| 5 | Oracles | `challenge-5-oracles` | `WhitelistOracle.sol`, `StakingOracle.sol`, `OptimisticOracle.sol` | 81 passing |

## Hướng dẫn chạy local

Vào thư mục từng challenge và chạy:

```bash
yarn install
yarn test
```

Chạy ứng dụng web local:

```bash
yarn chain
yarn deploy
yarn start
```
