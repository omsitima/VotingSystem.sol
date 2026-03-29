# VotingSystem.sol
How to deploy a contract on Base Chain VotingSystem.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract VotingSystem {
    mapping(string => uint) public votes;

    function vote(string memory _candidate) public {
        votes[_candidate]++;
    }

    function getVotes(string memory _candidate) public view returns (uint) {
        return votes[_candidate];
    }
}
