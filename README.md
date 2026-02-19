# 🚀 Upwego ($UP) Token - Official Smart Contract

**The only way is UP!** 🎮💰

Upwego is a community-driven meme coin built on the Ethereum blockchain, capturing the unstoppable energy of collective growth and viral engagement.

---

## 📊 Token Information

| Property | Value |
|----------|-------|
| **Name** | Upwego |
| **Symbol** | $UP |
| **Blockchain** | Ethereum (ERC-20) |
| **Contract Address** | `0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e` |
| **Total Supply** | 999,999,999,999 UP (999 billion) |
| **Decimals** | 9 |
| **Compiler** | Solidity 0.8.25 |
| **License** | No License |

---

## 🔗 Quick Links

- **🌐 Official Website**: [upwegoeth.xyz](https://upwegoeth.xyz/)
- **🎮 Tap Game**: [upwegotaptap.netlify.app](https://upwegotaptap.netlify.app/)
- **🔍 Etherscan**: [View Contract](https://etherscan.io/address/0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e)
- **📈 CoinMarketCap**: [Upwego Price](https://coinmarketcap.com/currencies/upwego/)
- **💱 Uniswap**: [Trade $UP](https://app.uniswap.org/swap?outputCurrency=0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e)
- **🐦 Twitter**: [@uperc20](https://twitter.com/uperc20)

---

## ✨ Contract Features

### Core Functionality
- ✅ **ERC-20 Standard**: Full compliance with ERC-20 token standard
- ✅ **Burnable**: Token holders can burn their tokens to reduce supply
- ✅ **Ownable**: Secure ownership management with 2-step transfer
- ✅ **Trading Controls**: Owner can enable/disable trading and manage restrictions
- ✅ **DEX Integration**: Built-in Uniswap V2 router and pair management
- ✅ **AMM Support**: Automatic Market Maker (AMM) whitelist functionality

### Security Features
- 🔒 **Non-Upgradeable**: Contract cannot be modified after deployment
- 🔒 **Trading Restrictions**: Pre-launch trading protection
- 🔒 **Ownable2Step**: Two-step ownership transfer for added security
- 🔒 **Assembly Checks**: Deployment validation to prevent EOA deployment

---

## 📁 Repository Structure

```
upwego-token-contract/
├── contracts/
│   ├── Upwego.sol              # Main token contract
│   ├── ERC20.sol               # OpenZeppelin ERC20 implementation
│   ├── ERC20Burnable.sol       # Burnable extension
│   ├── Ownable2Step.sol        # Ownership management
│   ├── Initializable.sol       # Initialization logic
│   ├── IUniswapV2Factory.sol   # Uniswap V2 Factory interface
│   ├── IUniswapV2Pair.sol      # Uniswap V2 Pair interface
│   ├── IUniswapV2Router01.sol  # Uniswap V2 Router interface
│   └── IUniswapV2Router02.sol  # Uniswap V2 Router V2 interface
├── README.md                   # This file
└── LICENSE                     # License information
```

---

## 🎮 Upwego Tap Game

Earn $UP tokens by playing our viral tap-to-earn game!

**Features:**
- 💰 **3 tokens per tap** in normal mode
- 🐦 **7 tokens per tap** after Twitter boost
- 🎯 **100M token claim threshold**
- 📱 **Telegram Mini App** integration
- 🏆 **Global leaderboard**
- 💼 **Wallet integration** for token claims

**Play Now**: [upwegotaptap.netlify.app](https://upwegotaptap.netlify.app/)

---

## 🔧 Contract Functions

### Public Functions

#### `name()` → `string`
Returns the token name: "Upwego"

#### `symbol()` → `string`
Returns the token symbol: "UP"

#### `decimals()` → `uint8`
Returns the number of decimals: 9

#### `totalSupply()` → `uint256`
Returns the total token supply

#### `balanceOf(address account)` → `uint256`
Returns the token balance of an account

#### `transfer(address to, uint256 amount)` → `bool`
Transfers tokens to a specified address

#### `approve(address spender, uint256 amount)` → `bool`
Approves an address to spend tokens on behalf of the caller

#### `transferFrom(address from, address to, uint256 amount)` → `bool`
Transfers tokens from one address to another (requires approval)

#### `burn(uint256 amount)`
Burns (destroys) a specified amount of tokens from the caller's balance

### Owner-Only Functions

#### `enableTrading()`
Enables trading for the token (can only be called once)

#### `excludeFromTradingRestriction(address account, bool isExcluded)`
Excludes or includes an address from trading restrictions

#### `setAMM(address AMM, bool isAMM)`
Sets whether an address is an Automated Market Maker

#### `afterConstructor(address _router)`
Post-deployment setup function (can only be called once)

---

## 📜 Smart Contract Code

The main contract (`Upwego.sol`) inherits from:
- **ERC20**: Standard token functionality
- **ERC20Burnable**: Token burning capability
- **Ownable2Step**: Secure ownership management
- **Initializable**: One-time initialization logic

### Key Implementation Details

**Total Supply Calculation:**
```solidity
_mint(supplyRecipient, 9999999999990 * (10 ** decimals()) / 10);
// = 999,999,999,999 * 10^9 (with 9 decimals)
// = 999 billion UP tokens
```

**Trading Protection:**
```solidity
// Trading is disabled by default
// Owner must call enableTrading() to allow DEX trading
// Excluded addresses can trade before public launch
```

**Uniswap Integration:**
```solidity
// Automatic pair creation with Uniswap V2
// Router and pair are set as AMMs
// Infinite approval for router for gas efficiency
```

---

## 🚀 Deployment Information

- **Deployed On**: August 14, 2025
- **Deployment Block**: 24,304,162
- **Deployer Address**: `0x0367eE83604a33efd0932bB7D8e169f991eae6f8`
- **Initial Owner**: `0x0367eE83604a33efd0932bB7D8e169f991eae6f8`
- **Uniswap V2 Pair**: Created post-deployment via `afterConstructor()`

---

## 🛡️ Security & Auditing

### Contract Verification
✅ **Verified on Etherscan**: [View Source Code](https://etherscan.io/address/0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e#code)

### Security Considerations
- Contract uses OpenZeppelin battle-tested libraries
- Non-upgradeable design prevents malicious modifications
- Two-step ownership transfer prevents accidental ownership loss
- Trading restrictions protect against sniping bots at launch
- Assembly check prevents EOA deployment vulnerabilities

### Audit Status
⚠️ **Community Project**: This is a community-driven meme coin. Always DYOR (Do Your Own Research) before investing.

---

## 💡 How to Interact

### Add $UP to MetaMask

1. Open MetaMask
2. Click "Import tokens"
3. Enter contract address: `0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e`
4. Token symbol and decimals will auto-fill
5. Click "Add Custom Token"

### Buy $UP on Uniswap

1. Visit [Uniswap](https://app.uniswap.org/swap?outputCurrency=0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e)
2. Connect your wallet
3. Select ETH → UP
4. Enter amount and swap
5. Confirm transaction in your wallet

### Earn $UP via Tap Game

1. Visit [upwegotaptap.netlify.app](https://upwegotaptap.netlify.app/)
2. Connect your wallet
3. Tap to earn tokens
4. Share on Twitter for 7x boost
5. Claim tokens when you reach 100M

---

## 📱 Community & Social

- **🐦 Twitter**: [@uperc20](https://twitter.com/uperc20)
- **💬 Telegram**: [Join Community](https://t.me/upwego)
- **🌐 Website**: [upwegoeth.xyz](https://upwegoeth.xyz/)
- **🎮 Tap Game**: [upwegotaptap.netlify.app](https://upwegotaptap.netlify.app/)

---

## ⚠️ Disclaimer

**This is a meme coin and should be treated as such.** Cryptocurrency investments carry significant risk. The value of $UP tokens can fluctuate dramatically. Never invest more than you can afford to lose. This contract is provided "as is" without warranty of any kind. Always conduct your own research (DYOR) before making any investment decisions.

---

## 📄 License

This project is released with **No License**. The contract source code is publicly available for transparency and verification purposes.

---

## 🎯 Roadmap

- ✅ Token Launch on Ethereum
- ✅ Uniswap V2 Listing
- ✅ Tap-to-Earn Game Launch
- ✅ Telegram Mini App Integration
- 🔄 Community Growth & Marketing
- 🔄 CEX Listings
- 🔄 Additional Utility Features
- 🔄 Partnership Announcements

---

## 🤝 Contributing

This repository contains the deployed smart contract code for transparency. The contract is non-upgradeable and cannot be modified. For community contributions, feature requests, or bug reports related to the Upwego ecosystem, please reach out via our social channels.

---

**Made with ❤️ by the Upwego Community**

*The only way is UP!* 🚀

---

**Contract Address**: `0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e`

**Etherscan**: [View on Etherscan](https://etherscan.io/address/0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e)
