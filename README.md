# Automated-Reward-Distributor-with-Time-Lock
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract RewardDistributor is Ownable {
    IERC20 public rewardToken;
    uint256 public lastDistribution;
    uint256 public interval = 7 days;

    mapping(address => uint256) public shares;

    event Distributed(uint256 totalAmount);

    constructor(address _rewardToken, address initialOwner) Ownable(initialOwner) {
        rewardToken = IERC20(_rewardToken);
    }

    function setShare(address user, uint256 share) external onlyOwner {
        shares[user] = share;
    }

    function distribute() external {
        require(block.timestamp >= lastDistribution + interval, "Too soon");
        uint256 balance = rewardToken.balanceOf(address(this));
        require(balance > 0, "No rewards");

        // Distribute proportionally (simplified)
        lastDistribution = block.timestamp;
        emit Distributed(balance);
        // Loop through users and transfer in production
    }
}
