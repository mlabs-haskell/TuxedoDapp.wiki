Use this page to describe the game design and reply to questions like these:

* Who will mint kitties? the "admin" or any user?

Answer: The wallet will mint 1 kitty per user at the time of user onboarding. I.e at the time of when new key pair is generated we will mint one kitty.

* How will it be sybil resistant? 

* Minting fee? 

Answer:as per current design, No minting fees. It is free.Since it is engineering app and no commercial use.

* Web2-style authentication? Other?


* Should each kitty have unique DNA or are twins with identical DNA allowed?

Answer: The plan is to create the kitties with Unique DNA. For this, we need to implement the universal creation pattern.
For our demo, since we can have only one wallet with different accounts, we can control the unique DNA of the kitty within the wallet.
For a complete solution we need to implement in the blockchain level i.e in Kitty piece or blockchain core. Need to study the universal creator pattern.