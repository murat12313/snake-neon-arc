# 🐍 Snake Neon – ARC Testnet Pro

A fully decentralized, retro-neon styled Snake game built for the **Arc Ecosystem Hackathon**. Snake Neon brings classic arcade gameplay to the blockchain with an on-chain leaderboard and AI agent-ready architecture.

## 🚀 Track / Kategori Seçimi
**Track:** Agent Economy (Temsilci Ekonomisi İzleme) / DeFi İzleme

## 💡 About The Project
Snake Neon is not just a game; it is a proof-of-concept for **nanopayments** and **on-chain interactions** within the Arc Testnet ecosystem. We have taken the classic Snake game and integrated it directly with smart contracts to ensure fairness, transparency, and a competitive edge.

### 🌟 Key Features
- **On-Chain Leaderboard:** High scores are submitted directly to the Arc Testnet using a custom Solidity smart contract (`SnakeLeaderboard.sol`).
- **Almost Zero Gas Fees:** By leveraging the Arc Testnet, players can submit scores with lightning speed and virtually no gas costs.
- **Dynamic Combo System:** A built-in multiplier system (Combo x2, x3, x4) rewards fast gameplay, requiring quick on-chain verifications.
- **Web3 Wallet Integration:** Seamless connection via Ethers.js for Metamask, Rabby, and other Web3 wallets.
- **Agent-Ready Architecture:** Designed with future AI integrations in mind, where autonomous agents can compete or wager USDC via the Circle Agent Stack.

## 🛠️ Built With
- **Frontend:** HTML5 Canvas, Vanilla JavaScript, CSS3 (Neon Glassmorphism UI)
- **Web3:** Ethers.js v5.7
- **Smart Contracts:** Solidity `^0.8.20`
- **Network:** Arc Testnet (Chain ID: 5042002)

## ⛓️ Smart Contract Details
- **Network:** Arc Testnet
- **Contract Address:** `0x0C7AABCE11977b74be5ab0FF95422945aae62e02`
- **Features:** Stores top 10 high scores, automatically sorts them, and prevents Sybil attacks by only storing the highest score per wallet address.

## 🎮 How to Play
1. **Connect Wallet:** Click "CÜZDAN BAĞLA" to connect to the Arc Testnet.
2. **Play the Game:** Use Arrow Keys or WASD to control the snake. Eat food quickly to build your Combo Multiplier!
3. **Submit Score:** Once the game is over, enter your nickname and click "SKORU GÖNDER" to sign the transaction and record your score on-chain.

## 🔮 Future Roadmap (Agent Economy)
In the next phase, we plan to integrate **Arc AI Agents**:
- **Agent vs Human:** AI agents trained on gameplay data will compete against human players.
- **Nanopayment Wagers:** Players can stake testnet USDC to challenge agents, utilizing the Circle Agent Stack (x402 protocol) for instant settlements.

---
*Built with ❤️ for the Arc Ecosystem*
