## **MyToken ERC-20 Token Project**



#### 1\. Token Details



Property     -	Value

Token Name   -	MyToken

Symbol	MTK

Decimals     -	18

Total Supply -	1,000,000 MTK (1e24 units)

Network Used -  (any Ethereum test network like Sepolia or local VM)



#### 2\. About ERC-20 Tokens



ERC-20 is a standard interface for fungible tokens on the Ethereum blockchain. It defines rules and functions for token behavior such as:



totalSupply() – total tokens created



balanceOf(address) – balance of a specific address



transfer(address, amount) – send tokens



approve(address, amount) – allow someone else to spend your tokens



transferFrom(address, address, amount) – spend approved tokens



This standard ensures interoperability between different tokens, wallets, and smart contracts.



#### 3\. Implemented Features

#### 

transfer() – transfer tokens between accounts



approve() – approve a spender to use tokens on your behalf



transferFrom() – transfer tokens using allowance



Event logging: Transfer and Approval



Validations / edge-case checks:



Cannot transfer to zero address



Cannot transfer more than balance



Cannot approve zero address



transferFrom cannot exceed allowance



#### 4\. Deployment Instructions (Remix IDE)



Open Remix IDE

.



Create a file: contracts/MyToken.sol and paste the contract code.



Select compiler version 0.8.x → click Compile.



Go to Deploy \& Run Transactions.



Environment: JavaScript VM (London).



Constructor input: 1000000000000000000000000 (1,000,000 tokens with 18 decimals).



Click Deploy.



Expand the deployed contract to access all functions.



#### 5\. Usage Examples



**1️⃣ Check your balance**



Function: balanceOf(address)

Example: balanceOf(0xYourAddress)

Expected Result: Shows your token balance



2️⃣ Transfer tokens



Function: transfer(address recipient, uint256 amount)

Example: transfer(0x1234567890123456789012345678901234567890, 1000000000000000000)

Meaning: Send 1 MTK (18 decimals)

Expected Result: Balance decreases from sender and increases for receiver



3️⃣Approve spender



Function: approve(address spender, uint256 amount)

Example: approve(0xabcdefabcdefabcdefabcdefabcdefabcdefabcd, 500000000000000000)

Meaning: Allow spender to use 0.5 MTK on your behalf

Expected Result: allowance is recorded



4️⃣ transferFrom using allowance



Function: transferFrom(address from, address to, uint256 amount)

Example: 

Transfer from: Owner

To: Spender

Amount: 0.5 MTK

Expected Result: Success only if allowance is enough



5️⃣ Check allowance



Function: allowance(owner, spender)

Example: allowance(Owner, Spender)

Result: Shows how much the spender is allowed to use



#### 6\. Testing Scenarios \& Results



Test: Transfer tokens → Valid address

Expected: Success

Result: Passed ✔



Test: Transfer more tokens than balance

Expected: Revert (fail)

Result: Passed ✔



Test: Transfer to zero address (0x000…000)

Expected: Revert (fail)

Result: Passed ✔



Test: Approve spender and check allowance

Expected: Success

Result: Passed ✔



Test: transferFrom without approval

Expected: Revert (fail)

Result: Passed ✔



Test: transferFrom with valid allowance

Expected: Success

Result: Passed ✔



Test: Events emitted

Expected: Logs show Transfer/Approval

Result: Passed ✔





#### 7\. Lessons Learned



Learned how ERC-20 tokens work and the role of owner, spender, and recipient.



Practiced Solidity smart contract development and handling balances and allowances.



Understood event logging (Transfer \& Approval) and how to verify transactions in Remix.



Learned to test edge cases to make smart contracts secure and error-proof.



Practiced documenting blockchain projects with inputs, results, and screenshots for submission.









