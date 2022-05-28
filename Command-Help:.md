# Coffeechat
1. `.coffeechat match`
*Requires at least moderation permissions* \
Matches all users who has role `COFFEE_ROLE_ID`, and DM's them their matchings. \
TODO: Should not be required as CronJob should match weekly.
1. `.coffeechat test <int usercount>`
*Requires at least moderation permissions* \
Simulates a coffeematch with `usercount` number of users. Runs repeatedly until a repeated matching of 2 people is found. \
*Warning*: Try to keep matches < 100 or else bot may hang on other commands.
# Coin
1. `.coin info` \
