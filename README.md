# Blockchain Lab 3 — SpeedRunEthereum (Challenges 0–5)

- **MSSV:** `23120325`
- **Repository:** https://github.com/PhuLe2712/BlockChain_Lab03
- **Platform:** https://speedrunethereum.com/

## Cấu trúc thư mục

| Thư mục | Challenge | Contract chính | Kết quả kiểm thử |
| --- | --- | --- | --- |
| `challenge-0-tokenization/` | Challenge #0: Tokenization (NFT) | `YourCollectible.sol` | 3 passing |
| `challenge-1-crowdfunding/` | Challenge #1: Crowdfunding | `CrowdFund.sol` | 13 passing |
| `challenge-2-token-vendor/` | Challenge #2: Token Vendor (ERC-20) | `YourToken.sol`, `Vendor.sol` | 13 passing |
| `challenge-3-dice-game/` | Challenge #3: Dice Game | `RiggedRoll.sol` | 8 passing |
| `challenge-4-dex/` | Challenge #4: Build a DEX | `DEX.sol` | 12 passing |
| `challenge-5-oracles/` | Challenge #5: Oracles | `WhitelistOracle.sol`, `StakingOracle.sol`, `OptimisticOracle.sol` | 81 passing |

**Tổng số kiểm thử:** 130 passing.

## Giới thiệu

Repository lưu trữ lời giải cho sáu thử thách đầu tiên (Challenge 0 đến Challenge 5) của chương trình SpeedRunEthereum. Các challenge tập trung vào việc thực hành phát triển smart contract trên Ethereum bằng Solidity, kiểm thử contract và xây dựng ứng dụng blockchain dựa trên Scaffold-ETH 2.

## Công nghệ sử dụng

- **Solidity:** xây dựng smart contract.
- **Scaffold-ETH 2:** bộ khung phát triển ứng dụng Ethereum.
- **Hardhat:** biên dịch, triển khai và kiểm thử smart contract.
- **Yarn:** quản lý package và chạy các lệnh trong dự án.
- **Next.js / React:** giao diện ứng dụng web.
- **Ethereum Sepolia:** testnet dùng để triển khai và kiểm tra contract.

## Nội dung các Challenge

1. **Tokenization:** triển khai NFT và các chức năng liên quan đến việc tạo, quản lý collectible.
2. **Crowdfunding:** xây dựng smart contract huy động vốn, quản lý đóng góp và điều kiện rút hoặc hoàn tiền.
3. **Token Vendor:** thực hành ERC-20 và cơ chế mua/bán token thông qua smart contract Vendor.
4. **Dice Game:** tìm hiểu trò chơi blockchain và vấn đề an toàn khi sử dụng dữ liệu on-chain cho tính ngẫu nhiên.
5. **Build a DEX:** xây dựng sàn giao dịch phi tập trung và cơ chế trao đổi token.
6. **Oracles:** tìm hiểu cách smart contract tiếp nhận và xác thực dữ liệu thông qua các mô hình oracle.

## Hướng dẫn chạy kiểm thử

Mở terminal tại thư mục của challenge cần kiểm tra, sau đó chạy:

```bash
yarn install
yarn test
```

Kết quả kiểm thử đã ghi nhận trong quá trình thực hiện:

| Challenge | Kết quả |
| --- | ---: |
| Challenge 0 — Tokenization | 3 passing |
| Challenge 1 — Crowdfunding | 13 passing |
| Challenge 2 — Token Vendor | 13 passing |
| Challenge 3 — Dice Game | 8 passing |
| Challenge 4 — Build a DEX | 12 passing |
| Challenge 5 — Oracles | 81 passing |
| **Tổng cộng** | **130 passing** |

## Chạy ứng dụng local

Tại thư mục dự án Scaffold-ETH 2 tương ứng, mở các terminal riêng và chạy:

```bash
yarn chain
```

```bash
yarn deploy
```

```bash
yarn start
```

- `yarn chain`: khởi chạy blockchain local.
- `yarn deploy`: triển khai smart contract lên mạng local.
- `yarn start`: khởi chạy giao diện frontend.

## Triển khai lên Sepolia

Quy trình triển khai tham khảo:

```bash
yarn generate
yarn deploy --network sepolia
yarn verify --network sepolia
```

Đối với Challenge 0 — Tokenization, contract `YourCollectible` đã được triển khai và xác minh trên Sepolia.

- **Contract:** `YourCollectible`
- **Contract address:** `0xbc7b60b5ece4d04ee8df7aa6ea8da9ffc9d6ae5`
- **Transaction:** `0x150876e80e8ff09a426f5e8e60ed03a6a84433e9ae4c3c43c9dd0678245c454c`
- **Etherscan:** https://sepolia.etherscan.io/address/0xbc7b60b5ece4d04ee8df7aa6ea8da9ffc9d6ae5

Các challenge còn lại có kết quả kiểm thử local như bảng trên. Không xem kết quả test local là bằng chứng đã triển khai hoặc được SpeedRunEthereum chấp nhận chính thức.

## Tài liệu tham khảo

- SpeedRunEthereum: https://speedrunethereum.com/
- Scaffold-ETH 2: https://github.com/scaffold-eth/scaffold-eth-2
- Ethereum Sepolia Etherscan: https://sepolia.etherscan.io/
