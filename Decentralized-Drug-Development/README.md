# Decentralized Drug Development Platform

A blockchain-based platform for community-funded pharmaceutical research using Stacks/Clarity smart contracts.

## Overview

This smart contract enables decentralized funding and governance of drug development research. Community members can fund research proposals, vote on milestone completions, and track progress transparently on the blockchain.

## Features

### Research Proposals
- Researchers can submit detailed research proposals with funding goals
- Multi-milestone project structure for incremental funding release
- Deadline-based funding periods
- Minimum funding thresholds

### Community Funding
- STX-based funding mechanism
- Weighted voting rights based on contribution amount
- Automatic funding goal tracking
- Refund mechanisms for failed proposals

### Decentralized Governance
- Community voting on milestone approvals
- Reputation-based researcher verification system
- Evidence submission for milestone completion
- Transparent decision making process

### Researcher Management
- Researcher profile system with reputation scoring
- Verification system for credible researchers
- Project completion tracking
- Funding history maintenance

## Smart Contract Functions

### Public Functions

#### Research Management
- `create-research-proposal`: Submit new research proposals
- `fund-proposal`: Fund existing research proposals
- `create-milestone`: Define project milestones (researcher only)
- `submit-milestone-completion`: Submit evidence for milestone completion

#### Governance
- `vote-on-milestone`: Vote on milestone completion (funders only)
- `approve-milestone-payment`: Release milestone payments (admin only)

#### Administration
- `set-platform-fee`: Adjust platform fee percentage
- `verify-researcher`: Verify researcher credentials

### Read-Only Functions
- `get-proposal`: Retrieve proposal details
- `get-researcher-profile`: Get researcher information
- `get-milestone`: View milestone status
- `get-funding-info`: Check funding details
- `get-platform-stats`: Platform statistics

## Contract Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| Platform Fee | 2.5% | Fee taken from milestone payments |
| Min Proposal Amount | 1 STX | Minimum funding goal for proposals |
| Approval Threshold | 60% | Required votes for milestone approval |

## Usage Examples

### Creating a Research Proposal

```clarity
(create-research-proposal 
  "Novel Cancer Drug Research"
  "Development of targeted therapy for lung cancer patients"
  u10000000  ;; 10 STX target
  u4320      ;; 30 days duration
  u5)        ;; 5 milestones
```

### Funding a Proposal

```clarity
(fund-proposal u1 u1000000) ;; Fund 1 STX to proposal #1
```

### Creating Milestones

```clarity
(create-milestone 
  u1 
  u1 
  "Complete preclinical toxicity testing"
  u2000000) ;; 2 STX release amount
```

## Voting System

The voting system uses weighted voting based on funding contribution:
- ≤ 0.1 STX: 1 vote weight
- ≤ 1 STX: 5 vote weight  
- ≤ 10 STX: 10 vote weight
- > 10 STX: 20 vote weight

## Milestone Approval Process

1. Researcher submits milestone completion with evidence hash
2. Funders vote on milestone approval
3. Admin releases payment if ≥60% approval threshold met
4. Researcher reputation score increases upon completion

## Error Codes

| Code | Description |
|------|-------------|
| u100 | Owner only function |
| u101 | Proposal not found |
| u102 | Unauthorized access |
| u103 | Invalid amount |
| u104 | Proposal closed |
| u105 | Already voted |
| u106 | Insufficient funds |
| u107 | Milestone not ready |

## Security Features

- Access control for researcher-specific functions
- Time-locked funding periods
- Evidence-based milestone completion
- Community-driven approval process
- Reputation system to prevent fraud

## Deployment

1. Deploy contract to Stacks testnet/mainnet
2. Set initial platform parameters
3. Verify initial researchers (optional)
4. Begin accepting research proposals

## Testing

Test scenarios should include:
- Proposal creation and funding
- Milestone completion workflows
- Voting mechanisms
- Edge cases and error conditions
- Gas optimization

## Future Enhancements

- Multi-token funding support
- Advanced reputation algorithms
- Integration with research data oracles
- Automated milestone verification
- Cross-chain funding mechanisms

## License

MIT License - See LICENSE file for details

## Contributing

1. Fork the repository
2. Create feature branch
3. Write comprehensive tests
4. Submit pull request with detailed description

## Audit Status

**WARNING: This contract has not been professionally audited. Use at your own risk in production environments.**

## Support

For questions, issues, or feature requests, please open an issue in the project repository.