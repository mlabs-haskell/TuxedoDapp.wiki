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



### **Below is the initial idea for demo:**

Wallet should mint coins when a user account is created. The amount of minted coins should be equal to or greater than the default price of a kitty, ensuring that users can purchase at least one kitty for breeding.
For example, if the default price of a kitty is 100, then the user should have at least 100 coins upon account creation.
The following use cases encompass the most important functionalities:

1. Minting coins: Triggered upon account creation.

2. Creating kitties: Also triggered upon account creation.

3. Viewing individual kitty details.

4. Sellers listing kitties for sale.

5. Sellers updating the price and name of tradable kitties.

6. Buyers purchasing kitties from seller accounts (current limitation identified in "Off-Narrative-Labs/Tuxedo/issues/62").

7. Buyers/new owners delisting kitties.

8. New owners updating kitty names.

9. New owners breeding kitties from their own collection and previously purchased ones.

10. Wallet displaying all owned kitties.

11. Wallet showing kitties owned by individual accounts.

I can see one potential issue here, now gender of newly created is decided randomly. So it can potentially hinder breeding if all minted kitties are of the same gender.

For demo purpose we can have below workaround :

1. Modify the existing Create Kitty API to accept gender as a parameter.

2. Create multiple kitties upon account creation to ensure there is at least one male and one female kitty. This option doesn't require modifications from the web server and can be handled within the wallet. The advantage is a larger pool of kitties for display on screens showing all kitties and owned kitties.