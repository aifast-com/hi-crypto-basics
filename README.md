# USDT और TRC20 की बुनियादी बातें, आधिकारिक पृष्ठों से जाँची गई

नीचे हर पंक्ति आधिकारिक पृष्ठों (Tether, Tron, विनिमय सहायता पृष्ठ) से पढ़ी गई है। "Not stated" का मतलब है कि पढ़े गए पृष्ठों में नहीं लिखा था; हम अनुमान नहीं लगाते।

सीमाएँ बदलती रहती हैं; यह सूची साप्ताहिक रूप से दोबारा जाँची जाती है।

हम साप्ताहिक दोबारा जाँचते हैं; बदलाव Telegram चैनल पर आते हैं:[USDT India Guide](https://t.me/usdt_in_guide)

## हाल के बदलाव (आधिकारिक changelog)

### USDT runs on many blockchains

Tether issues USDT on several blockchains, including Tron (TRC20), Ethereum (ERC20), Solana and TON. Same coin, different roads: the network you pick when sending must match the one the receiver supports.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “TETHER tokens exist on multiple blockchains” / “TRC20 Token via Tron Blockchain” / “ERC20 Token via Ethereum Blockchain” / “Solana Token via Solana Blockchain” / “Ton Jetton via Ton Blockchain”
- **Checked:** 2026-12-13

### Wrong network = money at risk

Coins.ph warns that sending a token over a network it does not support can fail or be lost for good, and that funds sent as unsupported tokens cannot be recovered.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/16825824904473-Supported-Tokens-and-Networks-on-Coins-ph](https://support.coins.ph/hc/en-us/articles/16825824904473-Supported-Tokens-and-Networks-on-Coins-ph)
- **The page says:** “Sending unsupported tokens or using an unsupported network may result in failed transactions or permanent loss of funds.” / “Sending unsupported tokens will result in loss of funds as they cannot be recovered.”
- **Checked:** 2026-12-13

### What a Tron (TRC20) address looks like

A Tron wallet address as shown in wallets is 34 characters long and starts with the letter T.

- **Official page:** [https://developers.tron.network/docs/account](https://developers.tron.network/docs/account)
- **The page says:** “Base58Check — 34 characters starting with T”
- **Checked:** 2026-12-13

### No undo button

Coins.ph: once a crypto transaction is sent it is irreversible, and transactions cannot be cancelled once confirmed. Check the address and the network before you tap Confirm.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/900005937126-How-to-Send-Crypto-from-your-Coins-Wallet](https://support.coins.ph/hc/en-us/articles/900005937126-How-to-Send-Crypto-from-your-Coins-Wallet)
- **The page says:** “Once a transaction is sent, it is irreversible.” / “No, transactions in general are irreversible once confirmed.”
- **Checked:** 2026-12-13

### Sending USDT on Tron burns TRX unless you have Energy

On Tron, a TRC-20 token such as USDT is a smart contract, and every smart contract call consumes Energy on top of Bandwidth. Energy has no free quota: without staked or delegated TRX, the network burns TRX from the sender's wallet to pay. In a wallet you control, keep some TRX next to your USDT or the send can fail.

- **Official page:** [https://developers.tron.network/docs/resource-model](https://developers.tron.network/docs/resource-model)
- **Also:** [https://developers.tron.network/docs/trc20](https://developers.tron.network/docs/trc20)
- **The page says:** “Any smart contract implementing the required functions and events qualifies as a TRC-20 token” / “Smart contract calls additionally consume Energy.” / “Energy has no free quota — accounts must either stake (or receive delegated) TRX to obtain it, or rely on the TRX-burn fallback.”
- **Checked:** 2026-12-13

### Plain TRX sends can be free

Each activated Tron account gets 600 free Bandwidth, refilled gradually over 24 hours. A plain TRX transfer only needs Bandwidth, so small TRX sends often cost nothing; USDT sends also need Energy, which is never free.

- **Official page:** [https://developers.tron.network/docs/resource-model](https://developers.tron.network/docs/resource-model)
- **The page says:** “each activated account receives an allowance of 600 free Bandwidth. After use, the available allowance replenishes gradually over 24 hours and can be used again.” / “Energy has no free quota”
- **Checked:** 2026-12-13

### First send to a brand-new Tron address

Sending TRX to a Tron address that has never been used activates it, and the sender pays an account creation fee, currently 1 TRX on Mainnet.

- **Official page:** [https://developers.tron.network/docs/account](https://developers.tron.network/docs/account)
- **The page says:** “Send any amount of TRX or a TRC-10 token from an existing account to the new address” / “The sender pays the account creation fee, currently 1 TRX on Mainnet.”
- **Checked:** 2026-12-13

### Real USDT on Tron has one contract address

Tether lists one contract for USDT on Tron: TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t. Anyone can create a token called "USDT"; if a token in your wallet comes from any other contract, it is not Tether's USDT, whatever its name or logo says.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “USD₮ contract address: https://tronscan.org/\#/token20/TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t”
- **Checked:** 2026-12-13

### Nobody legit asks for your codes

Coins.ph says it and its employees will never ask for your password or OTP codes by email, text or call, and that your login details and verification codes should never be shared with anyone. The same goes for a wallet's seed phrase: whoever has it controls the wallet.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/360000221102-How-to-spot-phishing-emails](https://support.coins.ph/hc/en-us/articles/360000221102-How-to-spot-phishing-emails)
- **Also:** [https://support.coins.ph/hc/en-us/articles/202408060](https://support.coins.ph/hc/en-us/articles/202408060)
- **The page says:** “Coins.ph and its employees will NEVER ask for your password, OTP codes, and other personal information through email, text, or call.” / “should never be shared with anyone under any circumstances”
- **Checked:** 2026-12-13

### Treat a send like handing over cash

Coins.ph tells users to treat online transactions like cash payments and not to send money to someone they do not know or trust; it cannot revert a payment and return the funds.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/215996477](https://support.coins.ph/hc/en-us/articles/215996477)
- **The page says:** “Treat online transactions like cash payments. Do not send money to someone you do not know or trust.” / “We will not be able to revert the payment and return your funds since it works like virtual cash.”
- **Checked:** 2026-12-13

### Fake "task" jobs paid in USDT

Coins.ph warns about easy work-from-home offers (liking videos, rating products) that arrive through Viber, Telegram or social media. The first payouts come fast, often in USDT; then the "employer" asks for deposits to unlock bigger tasks, and the promised earnings can never be withdrawn. A real job pays you; it never asks you to pay to keep working.

- **Official page:** [https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions](https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions)
- **The page says:** “such as liking videos or rating products, arrive through Viber, Telegram or social media” / “often in the stablecoin USDT” / “asks for deposits to unlock bigger tasks” / “the promised earnings can never be withdrawn” / “A real job pays you; it never asks you to pay to keep working.”
- **Checked:** 2026-12-13

### Fake Coins.ph representatives

Coins.ph says its official representatives do not use personal accounts and will never ask you to pay to a personal account. Official Coins.ph links start with https://coins.ph/ or https://pro.coins.ph/, and its emails come from addresses ending in @coins.ph.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/4540118969625-How-to-spot-fake-Coins-ph-representatives](https://support.coins.ph/hc/en-us/articles/4540118969625-How-to-spot-fake-Coins-ph-representatives)
- **The page says:** “Official representatives do not use personal accounts.” / “Legitimate representatives will never ask you to pay to a personal account.” / “Official Coins.ph URLs should start with "https://coins.ph/" or "https://pro.coins.ph/".” / “Ensure emails come from addresses ending in "@coins.ph".”
- **Checked:** 2026-12-13

### "Guaranteed" returns are a Ponzi sign

Coins.ph warns that Ponzi schemes generally offer high "guaranteed" returns of 20% or more per week or per month, and that all investments carry some risk. Before investing, ask for the BIR registration and SEC secondary license of whoever collects the money; payments to an individual instead of a business account are a red flag.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/900001974003-How-to-spot-an-investment-scheme](https://support.coins.ph/hc/en-us/articles/900001974003-How-to-spot-an-investment-scheme)
- **The page says:** “Ponzi schemes generally offer high "guaranteed" returns of 20% or more per week or per month.” / “All investments carry a certain level of risk” / “ask for their BIR registration and SEC secondary license” / “Payments are made to individuals instead of business accounts”
- **Checked:** 2026-12-13

### Cloud mining contracts need SEC registration

The Securities and Exchange Commission (SEC) has concluded that cloud mining contracts are securities and investment contracts, so firms offering them need proper registration with the SEC. Coins.ph says it does not endorse and is not affiliated with such products.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/360000042901-Are-cloud-mining-contracts-safe](https://support.coins.ph/hc/en-us/articles/360000042901-Are-cloud-mining-contracts-safe)
- **The page says:** “concluding that they are securities and investment contracts” / “firms offering such contracts require proper registration with the SEC” / “Coins.ph does not endorse or is affiliated in any way with such activities or products”
- **Checked:** 2026-12-13

### Where to report a crypto scam

Coins.ph asks scam victims to report through the Coins app or its contact form with screenshots, or by calling its helpline 882-26467 (882-COINS), and says it gives an update within 2 business days. For legal action, report to the PNP Anti-Cybercrime Group or the NBI Cybercrime Division.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/115000045622-Reporting-scam-or-fraudulent-activity](https://support.coins.ph/hc/en-us/articles/115000045622-Reporting-scam-or-fraudulent-activity)
- **The page says:** “Message us immediately through the Coins app or fill out our contact form” / “You can also call us at our helpline: 882-26467 (882-COINS).” / “giving you an update within 2 business days” / “PNP Anti-Cybercrime Group” / “NBI Cybercrime Division”
- **Checked:** 2026-12-13

सुधार और अपडेट:[चैनल जॉइन करें](https://t.me/usdt_in_guide)
