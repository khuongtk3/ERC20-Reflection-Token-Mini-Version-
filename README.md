# ERC20-Reflection-Token-Mini-Version-
ERC20 Reflection Token (Mini Version)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract ReflectToken is ERC20 {
    constructor() ERC20("ReflectToken", "RFL") {
        _mint(msg.sender, 1000 ether);
    }

    function reflect(uint256 amount) public {
        _burn(msg.sender, amount);
    }
}
