# offset-flash

A flash loan protocol for carbon credits on the Stacks blockchain, enabling arbitrage opportunities and liquidity provision with atomic transaction guarantees.

## Overview

offset-flash is a Clarity smart contract that implements flash loans for carbon credit tokens compliant with the SIP-010 fungible token standard. The protocol allows users to borrow carbon credits within a single transaction without collateral, as long as the borrowed amount plus a small fee is returned before the transaction completes.

## Features

- **Flash Loan Execution**: Borrow carbon credits instantly without collateral within a single atomic transaction
- **Multi-Token Support**: Add and manage multiple SIP-010 compliant carbon credit tokens
- **Liquidity Provisioning**: Deposit carbon credits to earn fees from flash loan operations
- **Low Fee Structure**: 0.09% fee (9 basis points) on flash loan amounts
- **Reentrancy Protection**: Built-in safeguards prevent concurrent flash loan execution
- **Statistics Tracking**: Comprehensive tracking of user activity, protocol metrics, and token utilization
- **Protocol Governance**: Owner-controlled protocol enable/disable functionality
- **Trait-Based Architecture**: Flexible design using Clarity traits for token and receiver contracts

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity (version 3)
- **Epoch**: Latest
- **Flash Loan Fee**: 0.09% (9 basis points)
- **Token Standard**: SIP-010 Fungible Token Trait
- **Contract Version**: 1.0.0

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | err-owner-only | Operation restricted to contract owner |
| u101 | err-insufficient-balance | Insufficient token balance for operation |
| u102 | err-flash-loan-failed | Flash loan execution or repayment failed |
| u103 | err-invalid-amount | Amount must be greater than zero |
| u104 | err-fee-calculation-failed | Fee calculation error |
| u105 | err-repayment-failed | Flash loan repayment failed |
| u106 | err-unauthorized | Unauthorized operation or token not supported |
| u107 | err-invalid-receiver | Invalid flash loan receiver contract |

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed (for local development and testing)
- [Stacks CLI](https://docs.stacks.co/docs/write-smart-contracts/cli-wallet-quickstart) (for deployment)
- Node.js and npm (optional, for additional tooling)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/offset-flash.git
cd offset-flash
```

2. Navigate to the contract directory:
```bash
cd offset-flash_contract
```

3. Run Clarinet tests:
```bash
clarinet test
```

4. Check the contract:
```bash
clarinet check
```

## Usage Examples

### 1. Adding a Supported Carbon Credit Token

Only the contract owner can add supported tokens:

```clarity
(contract-call? .offset-flash add-supported-token 'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.carbon-token)
```

### 2. Depositing Liquidity

Provide liquidity to earn fees from flash loans:

```clarity
(contract-call? .offset-flash deposit-liquidity
  'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.carbon-token
  u1000000) ;; Amount in token base units
```

### 3. Withdrawing Liquidity

Withdraw your deposited liquidity (subject to availability):

```clarity
(contract-call? .offset-flash withdraw-liquidity
  'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.carbon-token
  u500000)
```

### 4. Executing a Flash Loan

Flash loans require a receiver contract implementing the `flash-loan-receiver-trait`:

```clarity
(contract-call? .offset-flash flash-loan
  'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR.carbon-token
  u100000 ;; Loan amount
  .my-arbitrage-contract) ;; Receiver contract
```

### 5. Querying Protocol Statistics

Check overall protocol metrics:

```clarity
(contract-call? .offset-flash get-protocol-stats)
;; Returns: { total-flash-loans, total-fees-collected, protocol-enabled }
```

### 6. Checking User Statistics

View statistics for a specific user:

```clarity
(contract-call? .offset-flash get-user-stats 'SP2C2YFP12AJZB4MABJBAJ55XECVS7E4PMMZ89YZR)
;; Returns: { total-borrowed, loan-count, fees-paid }
```

### 7. Calculating Flash Loan Fee

Determine the fee for a specific loan amount:

```clarity
(contract-call? .offset-flash calculate-fee u100000)
;; Returns fee amount: 90 (0.09% of 100000)
```

## Contract Functions Documentation

### Public Functions

#### `add-supported-token`
```clarity
(define-public (add-supported-token (token-contract principal)))
```
Adds a carbon credit token to the list of supported tokens for flash loans.
- **Access**: Contract owner only
- **Parameters**:
  - `token-contract`: Principal of the SIP-010 token contract
- **Returns**: `(response bool uint)`

#### `remove-supported-token`
```clarity
(define-public (remove-supported-token (token-contract principal)))
```
Removes support for a carbon credit token.
- **Access**: Contract owner only
- **Parameters**:
  - `token-contract`: Principal of the token contract to remove
- **Returns**: `(response bool uint)`

#### `deposit-liquidity`
```clarity
(define-public (deposit-liquidity (token <sip-010-trait>) (amount uint)))
```
Deposits carbon credits to provide liquidity for flash loans.
- **Access**: Public
- **Parameters**:
  - `token`: SIP-010 token contract trait reference
  - `amount`: Amount of tokens to deposit
- **Returns**: `(response uint uint)` - deposited amount on success

#### `withdraw-liquidity`
```clarity
(define-public (withdraw-liquidity (token <sip-010-trait>) (amount uint)))
```
Withdraws deposited liquidity from the protocol.
- **Access**: Public (withdraws to caller)
- **Parameters**:
  - `token`: SIP-010 token contract trait reference
  - `amount`: Amount of tokens to withdraw
- **Returns**: `(response uint uint)` - withdrawn amount on success

#### `flash-loan`
```clarity
(define-public (flash-loan (token <sip-010-trait>) (amount uint) (receiver <flash-loan-receiver-trait>)))
```
Executes a flash loan transaction.
- **Access**: Public
- **Parameters**:
  - `token`: SIP-010 token to borrow
  - `amount`: Amount to borrow
  - `receiver`: Contract implementing flash-loan-receiver-trait
- **Returns**: `(response uint uint)` - borrowed amount on success
- **Process**:
  1. Validates protocol state and token support
  2. Calculates fee (0.09%)
  3. Transfers tokens to receiver contract
  4. Calls receiver's `execute-flash-loan` function
  5. Verifies repayment of principal + fee
  6. Updates statistics

#### `set-protocol-enabled`
```clarity
(define-public (set-protocol-enabled (enabled bool)))
```
Enables or disables the entire protocol.
- **Access**: Contract owner only
- **Parameters**:
  - `enabled`: true to enable, false to disable
- **Returns**: `(response bool uint)`

### Read-Only Functions

#### `calculate-fee`
```clarity
(define-read-only (calculate-fee (amount uint)))
```
Calculates the flash loan fee for a given amount.
- **Parameters**: `amount` - loan amount
- **Returns**: `(optional uint)` - fee amount (0.09% of input)

#### `get-user-stats`
```clarity
(define-read-only (get-user-stats (user principal)))
```
Retrieves statistics for a specific user.
- **Parameters**: `user` - principal address
- **Returns**: `{ total-borrowed: uint, loan-count: uint, fees-paid: uint }`

#### `get-token-info`
```clarity
(define-read-only (get-token-info (token-contract principal)))
```
Gets information about a supported token.
- **Parameters**: `token-contract` - token principal
- **Returns**: `(optional { enabled: bool, total-liquidity: uint, total-borrowed: uint })`

#### `get-protocol-stats`
```clarity
(define-read-only (get-protocol-stats))
```
Retrieves overall protocol statistics.
- **Returns**: `{ total-flash-loans: uint, total-fees-collected: uint, protocol-enabled: bool }`

#### `is-protocol-enabled`
```clarity
(define-read-only (is-protocol-enabled))
```
Checks if the protocol is currently enabled.
- **Returns**: `(response bool uint)`

#### `get-available-liquidity`
```clarity
(define-read-only (get-available-liquidity (token-contract principal)))
```
Gets available liquidity for a specific token.
- **Parameters**: `token-contract` - token principal
- **Returns**: `(response uint uint)` - available amount (total-liquidity - total-borrowed)

### Traits

#### `sip-010-trait`
Standard SIP-010 fungible token trait with required functions:
- `transfer`
- `get-name`
- `get-symbol`
- `get-decimals`
- `get-balance`
- `get-total-supply`
- `get-token-uri`

#### `flash-loan-receiver-trait`
Required trait for contracts receiving flash loans:
```clarity
(define-trait flash-loan-receiver-trait
  (
    (execute-flash-loan (uint principal) (response bool uint))
  )
)
```

Receiver contracts must:
1. Implement the `execute-flash-loan` function
2. Perform their operations (arbitrage, swaps, etc.)
3. Approve the offset-flash contract to transfer repayment amount + fee
4. Return success or failure

## Implementing a Flash Loan Receiver

To use flash loans, create a contract implementing the `flash-loan-receiver-trait`:

```clarity
(impl-trait .offset-flash.flash-loan-receiver-trait)

(define-public (execute-flash-loan (amount uint) (initiator principal))
  (begin
    ;; 1. Receive flash loan (tokens already transferred)

    ;; 2. Execute your arbitrage/trading logic here
    ;; Example: swap on DEX, arbitrage between markets, etc.

    ;; 3. Calculate repayment amount
    (let ((fee (unwrap-panic (contract-call? .offset-flash calculate-fee amount)))
          (repayment (+ amount fee)))

      ;; 4. Approve offset-flash to take repayment
      (try! (contract-call? .carbon-token approve
        .offset-flash
        repayment))

      ;; 5. Return success
      (ok true)
    )
  )
)
```

## Deployment Guide

### Local Development (Devnet)

1. Start a local devnet:
```bash
clarinet integrate
```

2. Deploy the contract:
```bash
clarinet deployments apply -p deployments/default.devnet-plan.yaml
```

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`

2. Generate a deployment plan:
```bash
clarinet deployment generate --testnet
```

3. Deploy to testnet:
```bash
clarinet deployment apply -p deployments/default.testnet-plan.yaml
```

### Mainnet Deployment

1. Review and configure `settings/Mainnet.toml`

2. Generate mainnet deployment plan:
```bash
clarinet deployment generate --mainnet
```

3. Carefully review the deployment plan

4. Deploy to mainnet:
```bash
clarinet deployment apply -p deployments/default.mainnet-plan.yaml
```

5. Post-deployment steps:
   - Add supported carbon credit tokens using `add-supported-token`
   - Verify protocol is enabled
   - Monitor initial transactions

## Security Notes

### Reentrancy Protection

The contract includes reentrancy protection through the `flash-loan-in-progress` flag, preventing concurrent flash loan execution.

### Access Control

- Only the contract owner (deployer) can:
  - Add or remove supported tokens
  - Enable or disable the protocol

- All users can:
  - Deposit and withdraw liquidity
  - Execute flash loans (if protocol is enabled)

### Flash Loan Safety

1. **Atomic Execution**: All flash loans must complete within a single transaction
2. **Repayment Verification**: The contract verifies full repayment (principal + fee) before completing
3. **Token Validation**: Only explicitly supported tokens can be used
4. **Amount Validation**: Prevents zero-amount operations
5. **Liquidity Checks**: Ensures sufficient liquidity before loan execution

### Best Practices

- **Liquidity Providers**: Monitor token utilization rates before depositing
- **Flash Loan Users**: Test receiver contracts thoroughly on testnet
- **Always verify**: Check token info and available liquidity before operations
- **Emergency Controls**: Protocol owner can disable the protocol if needed

### Known Limitations

- Flash loans are limited to tokens explicitly added by the contract owner
- No partial withdrawals if tokens are currently borrowed
- Receiver contracts must properly implement the trait and handle repayment
- Fee is fixed at 0.09% (9 basis points) and cannot be adjusted without contract upgrade

### Audit Status

This contract has not been formally audited. Use at your own risk. Community audits and reviews are welcome.

## License

This project is licensed under the MIT License.

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## Support

For questions, issues, or feature requests, please open an issue on the GitHub repository.

## Acknowledgments

Built with Clarity on the Stacks blockchain, enabling sustainable carbon credit markets through decentralized flash loan infrastructure.
