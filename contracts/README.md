# Upwego Smart Contract

This directory contains the Upwego token smart contract and its dependencies.

## Dependencies

The contract uses OpenZeppelin libraries for secure, battle-tested implementations:

- **ERC20.sol**: Standard ERC-20 token implementation
- **ERC20Burnable.sol**: Extension allowing token burning
- **Ownable2Step.sol**: Secure ownership management with two-step transfer
- **Initializable.sol**: One-time initialization pattern

## Uniswap V2 Interfaces

The contract integrates with Uniswap V2 for DEX functionality:

- **IUniswapV2Factory.sol**: Factory interface for pair creation
- **IUniswapV2Pair.sol**: Pair interface for liquidity pools
- **IUniswapV2Router01.sol**: Router interface for swaps
- **IUniswapV2Router02.sol**: Enhanced router interface

## Main Contract

**Upwego.sol** is the main token contract that inherits from the above dependencies and implements:

- Token minting and burning
- Trading restrictions and controls
- DEX integration and AMM management
- Ownership and access control

## Deployment

The contract was deployed to Ethereum mainnet at:
`0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e`

View on Etherscan: https://etherscan.io/address/0xf95151526F586dB1c99fb6eBb6392Aa9CFE13f8e
