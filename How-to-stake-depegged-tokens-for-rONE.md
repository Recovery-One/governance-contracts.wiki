# Official token contract

* [0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133](https://explorer.harmony.one/address/0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133?activeTab=7)

# Supported tokens 

| Token   | ERC20 Contract                             | Peg Ratio |
|---------|--------------------------------------------|-----------------------|
| 1USDC   | [0x985458E523dB3d53125813eD68c274899e9DfAb4](https://explorer.harmony.one/address/0x985458E523dB3d53125813eD68c274899e9DfAb4) | 384172000000000000                |
| 1ETH    | [0x6983D1E6DEf3690C4d616b13597A09e6193EA013](https://explorer.harmony.one/address/0x6983D1E6DEf3690C4d616b13597A09e6193EA013) | 422589320             |
| 1WBTC   | [0x3095c7557bCb296ccc6e363DE01b760bA031F2d9](https://explorer.harmony.one/address/0x3095c7557bCb296ccc6e363DE01b760bA031F2d9) | 76834421820000000000            |
| 1USDT   | [0x3C2B8Be99c50593081EAA2A724F0B8285F5aba8f](https://explorer.harmony.one/address/0x3C2B8Be99c50593081EAA2A724F0B8285F5aba8f) | 384172000000000000                |
| 1DAI    | [0xEf977d2f931C1978Db5F6747666fa1eACB0d0339](https://explorer.harmony.one/address/0xEf977d2f931C1978Db5F6747666fa1eACB0d0339) | 384172                |
| 1FRAX   | [0xeB6C08ccB4421b6088e581ce04fcFBed15893aC3](https://explorer.harmony.one/address/0xeB6C08ccB4421b6088e581ce04fcFBed15893aC3) | 384172                |
| 1BUSD   | [0xE176EBE47d621b984a73036B9DA5d834411ef734](https://explorer.harmony.one/address/0xE176EBE47d621b984a73036B9DA5d834411ef734) | 384172                |
| bscBNB  | [0xb1f6E61E1e113625593a22fa6aa94F8052bc39E0](https://explorer.harmony.one/address/0xb1f6E61E1e113625593a22fa6aa94F8052bc39E0) | 84517864              |
| bscBUSD | [0x0aB43550A6915F9f67d0c454C2E90385E6497EaA](https://explorer.harmony.one/address/0x0aB43550A6915F9f67d0c454C2E90385E6497EaA) | 384172                |
| 1FXS    | [0x775d7816afbEf935ea9c21a3aC9972F269A39004](https://explorer.harmony.one/address/0x775d7816afbEf935ea9c21a3aC9972F269A39004) | 2043795               |

Pegged price is based on 6/23/2022 prices, and ONE price of $0.02603; Peg ratio also reflects decimals of 1USDC, 1USDT at 6 decimals and 1WBTC at 9 decimals

# Video tutorial

[![Watch the video](https://user-images.githubusercontent.com/696643/190884875-3f82553c-2853-4313-b4bf-ccd54c8fceac.png)](https://www.youtube.com/watch?v=UW2WU-koYt8&feature=emb_logo)

# Step 1: Approve the token

1. Open your account in explorer
2. Find the token you want to stake (Save this address for Step 2)
3. Go to Contract => Write Contract
4. Click connect to metamask
5. In approve box
* Spender: 0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133
* Amount : 10000000000000000000000000000
* Click WRITE
* Edit gas and put 150 gwei at least, gas limit 100,000
6. Get your balance
* Click on READ
* Go to balanceOf, and enter your address
* Click Query
* Copy this number for step 2 
6. Submit it

# Step 2: Stake the token

1. Go to rONE Contract [0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133](https://explorer.harmony.one/address/0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133?activeTab=7)
2. Go to contract => Write Contract
3. Click connect to metamask
4. Find "Stake"
* Enter Use erc20 address from step 1
* Amount: Use number from step 1
* Click WRITE
* Edit gas and put 150 gwei at least, gas limit 400,000
5. Submit it
6. You should have rONE in your account.

# How to Unstake

1. Go to rONE Contract [0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133](https://explorer.harmony.one/address/0x9De4d1267a1075E994ddc8d6bC31b9056B9b4133?activeTab=7)
2. Go to contract => Write Contract
3. Click connect to metamask
4. Find "Unstake"
* Enter Use erc20 address from step 1
* Amount: Use number from step 1
* Click WRITE
* Edit gas and put 150 gwei at least, gas limit 400,000
5. Submit it

# Misc

If you previous staked on this old contract, please unstake:

* 0xCCF81E121c6c916f57137e2Ad05E121BbF28cccE