# Why are we here?

Grow and support the Tomb ecosystem by providing an easy way to send $TOMB tips to users in the Discord group.

# How will we accomplish that?

Create a discord bot written in python that interacts with a solidity smart contract.

# How long will it take?

🙊?

# MosCow

## Must

- be open source (will be hosted on the Tomb Finance github with the creators of the bot as maintainers and of course mentioned as authors)
- Support for FTM and TOMB (preferably with config which allows to replace/introduce new token from Fantom Opera)
- Allow deposits from anyone
- Limit who can give tips by discord roles
- Withdrawls transfers 1% of withdrawn amount to DAO
- Primary interface is via trigger commands in discord, secondary interface via python CLI
- No one can withdraw balances of other users

## Should

- be easy to deploy, and migrate to different hosts/service providers
- be a simple and easy to maintain codebase
- avoid functions that internally modify state as much as possible(Immutability), pass around functions instead of data
- avoid functions >100 lines
- break up single files >1000 lines into separate modules

## Could

- Support tokens other than FTM and TOMB

## Will Not


# References

Python Web3 Docs:

- https://web3py.readthedocs.io/en/stable/examples.html#

Beefy finance dev discord bot:
- https://github.com/DefiDebauchery/discordpricebot

