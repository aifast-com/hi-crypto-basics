# USDT और TRC20 की बुनियादी बातें, आधिकारिक पृष्ठों से जाँची गई

नीचे हर पंक्ति आधिकारिक पृष्ठों (Tether, Tron, विनिमय सहायता पृष्ठ) से पढ़ी गई है। "Not stated" का मतलब है कि पढ़े गए पृष्ठों में नहीं लिखा था; हम अनुमान नहीं लगाते।

सीमाएँ बदलती रहती हैं; यह सूची साप्ताहिक रूप से दोबारा जाँची जाती है।

हम साप्ताहिक दोबारा जाँचते हैं; बदलाव Telegram चैनल पर आते हैं:[USDT India Guide](https://t.me/+1JH8Vc5d88E1YjBl)

## हाल के बदलाव (आधिकारिक changelog)

### USDT runs on many blockchains

Tether issues USDT on several blockchains, including Tron (TRC20), Ethereum (ERC20), Solana and TON. Same coin, different roads: the network you pick when sending must match the one the receiver supports.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “TETHER tokens exist on multiple blockchains” / “TRC20 Token via Tron Blockchain” / “ERC20 Token via Ethereum Blockchain” / “Solana Token via Solana Blockchain” / “Ton Jetton via Ton Blockchain”
- **Checked:** 2026-12-19

### Wrong network = money at risk

Coins.ph warns that sending a token over a network it does not support can fail or be lost for good, and that funds sent as unsupported tokens cannot be recovered.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/16825824904473-Supported-Tokens-and-Networks-on-Coins-ph](https://support.coins.ph/hc/en-us/articles/16825824904473-Supported-Tokens-and-Networks-on-Coins-ph)
- **The page says:** “Sending unsupported tokens or using an unsupported network may result in failed transactions or permanent loss of funds.” / “Sending unsupported tokens will result in loss of funds as they cannot be recovered.”
- **Checked:** 2026-12-19

### What a Tron (TRC20) address looks like

A Tron wallet address as shown in wallets is 34 characters long and starts with the letter T.

- **Official page:** [https://developers.tron.network/docs/account](https://developers.tron.network/docs/account)
- **The page says:** “Base58Check — 34 characters starting with T”
- **Checked:** 2026-12-19

### No undo button

Coins.ph: once a crypto transaction is sent it is irreversible, and transactions cannot be cancelled once confirmed. Check the address and the network before you tap Confirm.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/900005937126-How-to-Send-Crypto-from-your-Coins-Wallet](https://support.coins.ph/hc/en-us/articles/900005937126-How-to-Send-Crypto-from-your-Coins-Wallet)
- **The page says:** “Once a transaction is sent, it is irreversible.” / “No, transactions in general are irreversible once confirmed.”
- **Checked:** 2026-12-19

### Sending USDT on Tron burns TRX unless you have Energy

On Tron, a TRC-20 token such as USDT is a smart contract, and every smart contract call consumes Energy on top of Bandwidth. Energy has no free quota: without staked or delegated TRX, the network burns TRX from the sender's wallet to pay. In a wallet you control, keep some TRX next to your USDT or the send can fail.

- **Official page:** [https://developers.tron.network/docs/resource-model](https://developers.tron.network/docs/resource-model)
- **Also:** [https://developers.tron.network/docs/trc20](https://developers.tron.network/docs/trc20)
- **The page says:** “Any smart contract implementing the required functions and events qualifies as a TRC-20 token” / “Smart contract calls additionally consume Energy.” / “Energy has no free quota — accounts must either stake (or receive delegated) TRX to obtain it, or rely on the TRX-burn fallback.”
- **Checked:** 2026-12-19

### Plain TRX sends can be free

Each activated Tron account gets 600 free Bandwidth, refilled gradually over 24 hours. A plain TRX transfer only needs Bandwidth, so small TRX sends often cost nothing; USDT sends also need Energy, which is never free.

- **Official page:** [https://developers.tron.network/docs/resource-model](https://developers.tron.network/docs/resource-model)
- **The page says:** “each activated account receives an allowance of 600 free Bandwidth. After use, the available allowance replenishes gradually over 24 hours and can be used again.” / “Energy has no free quota”
- **Checked:** 2026-12-19

### First send to a brand-new Tron address

Sending TRX to a Tron address that has never been used activates it: transfer TRX or a TRC-10 token from an existing account, and on Mainnet the sender pays an account creation fee of 1 TRX.

- **Official page:** [https://developers.tron.network/docs/account](https://developers.tron.network/docs/account)
- **The page says:** “There are two activation paths: Standard activation — Transfer TRX or TRC-10 tokens from an existing account to the new address, or call wallet/createaccount.” / “On Mainnet, the sender pays an account creation fee of 1 TRX. Standard activation cannot use free Bandwidth.”
- **Checked:** 2026-12-19

### Real USDT on Tron has one contract address

Tether lists one contract for USDT on Tron: TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t. Anyone can create a token called "USDT"; if a token in your wallet comes from any other contract, it is not Tether's USDT, whatever its name or logo says.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “USD₮ contract address: https://tronscan.org/\#/token20/TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t”
- **Checked:** 2026-12-19

### Nobody legit asks for your codes

Coins.ph says it and its employees will never ask for your password or OTP codes by email, text or call, and that your login details and verification codes should never be shared with anyone. The same goes for a wallet's seed phrase: whoever has it controls the wallet.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/360000221102-How-to-spot-phishing-emails](https://support.coins.ph/hc/en-us/articles/360000221102-How-to-spot-phishing-emails)
- **Also:** [https://support.coins.ph/hc/en-us/articles/202408060](https://support.coins.ph/hc/en-us/articles/202408060)
- **The page says:** “Coins.ph and its employees will NEVER ask for your password, OTP codes, and other personal information through email, text, or call.” / “should never be shared with anyone under any circumstances”
- **Checked:** 2026-12-19

### Treat a send like handing over cash

Coins.ph tells users to treat online transactions like cash payments and not to send money to someone they do not know or trust; it cannot revert a payment and return the funds.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/215996477](https://support.coins.ph/hc/en-us/articles/215996477)
- **The page says:** “Treat online transactions like cash payments. Do not send money to someone you do not know or trust.” / “We will not be able to revert the payment and return your funds since it works like virtual cash.”
- **Checked:** 2026-12-19

### Fake "task" jobs paid in USDT

Coins.ph warns about easy work-from-home offers (liking videos, rating products) that arrive through Viber, Telegram or social media. The first payouts come fast, often in USDT; then the "employer" asks for deposits to unlock bigger tasks, and the promised earnings can never be withdrawn. A real job pays you; it never asks you to pay to keep working.

- **Official page:** [https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions](https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions)
- **The page says:** “such as liking videos or rating products, arrive through Viber, Telegram or social media” / “often in the stablecoin USDT” / “asks for deposits to unlock bigger tasks” / “the promised earnings can never be withdrawn” / “A real job pays you; it never asks you to pay to keep working.”
- **Checked:** 2026-12-19

### Fake Coins.ph representatives

Coins.ph says its official representatives do not use personal accounts and will never ask you to pay to a personal account. Official Coins.ph links start with https://coins.ph/ or https://pro.coins.ph/, and its emails come from addresses ending in @coins.ph.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/4540118969625-How-to-spot-fake-Coins-ph-representatives](https://support.coins.ph/hc/en-us/articles/4540118969625-How-to-spot-fake-Coins-ph-representatives)
- **The page says:** “Official representatives do not use personal accounts.” / “Legitimate representatives will never ask you to pay to a personal account.” / “Official Coins.ph URLs should start with "https://coins.ph/" or "https://pro.coins.ph/".” / “Ensure emails come from addresses ending in "@coins.ph".”
- **Checked:** 2026-12-19

### "Guaranteed" returns are a Ponzi sign

Coins.ph warns that Ponzi schemes generally offer high "guaranteed" returns of 20% or more per week or per month, and that all investments carry some risk. Before investing, ask for the BIR registration and SEC secondary license of whoever collects the money; payments to an individual instead of a business account are a red flag.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/900001974003-How-to-spot-an-investment-scheme](https://support.coins.ph/hc/en-us/articles/900001974003-How-to-spot-an-investment-scheme)
- **The page says:** “Ponzi schemes generally offer high "guaranteed" returns of 20% or more per week or per month.” / “All investments carry a certain level of risk” / “ask for their BIR registration and SEC secondary license” / “Payments are made to individuals instead of business accounts”
- **Checked:** 2026-12-19

### Cloud mining contracts need SEC registration

The Securities and Exchange Commission (SEC) has concluded that cloud mining contracts are securities and investment contracts, so firms offering them need proper registration with the SEC. Coins.ph says it does not endorse and is not affiliated with such products.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/360000042901-Are-cloud-mining-contracts-safe](https://support.coins.ph/hc/en-us/articles/360000042901-Are-cloud-mining-contracts-safe)
- **The page says:** “concluding that they are securities and investment contracts” / “firms offering such contracts require proper registration with the SEC” / “Coins.ph does not endorse or is affiliated in any way with such activities or products”
- **Checked:** 2026-12-19

### Where to report a crypto scam

Coins.ph asks scam victims to report through the Coins app or its contact form with screenshots, or by calling its helpline 882-26467 (882-COINS), and says it gives an update within 2 business days. For legal action, report to the PNP Anti-Cybercrime Group or the NBI Cybercrime Division.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/115000045622-Reporting-scam-or-fraudulent-activity](https://support.coins.ph/hc/en-us/articles/115000045622-Reporting-scam-or-fraudulent-activity)
- **The page says:** “Message us immediately through the Coins app or fill out our contact form” / “You can also call us at our helpline: 882-26467 (882-COINS).” / “giving you an update within 2 business days” / “PNP Anti-Cybercrime Group” / “NBI Cybercrime Division”
- **Checked:** 2026-12-19

### FIU-IND: India's central financial intelligence unit

Financial Intelligence Unit - India (FIU-IND) is the central, national agency responsible for receiving, processing, analyzing and disseminating information relating to suspect financial transactions to enforcement agencies and foreign FIUs.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “Financial Intelligence Unit - India (FIU-IND) is the central, national agency responsible for receiving, processing, analyzing and disseminating information relating to suspect financial transactions to enforcement agencies and foreign FIUs.”
- **Checked:** 2026-12-19

### FIU-IND: VDA service providers register as reporting entities

FIU-IND's homepage carries a notice on registering Virtual Digital Asset Service Providers with FIU-IND as reporting entities; its laws section lists PMLA 2002 and the PML (Maintenance of Records) Rules 2005.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “Registration of Virtual Digital Asset Service Providers in FIU-IND as Reporting Entity-reg.” / “PMLA 2002 Scheduled Offences PML(Maintenance of Records) Rules 2005”
- **Checked:** 2026-12-19

### FIU-IND: the unit never asks individuals for information

FIU-IND's homepage warns that it does not seek any information from individuals: a letter or query asking for it is a fraud and should be reported to the police and brought to FIU-IND's notice.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “Warning for attempted Frauds! FIU-India does not seek any information from individuals. If any person receives any such letter/query, it is a fraud and it should be immediately reported to the Police and also brought to the notice of FIU-IND”
- **Checked:** 2026-12-19

### CoinDCX help center: KYC, tax & reports, fraud prevention

CoinDCX's help center covers KYC, bank account verification, INR and crypto deposit & withdrawal, Tax & Reports (verify your tax deductions) and fraud prevention topics.

- **Official page:** [https://support.coindcx.com/](https://support.coindcx.com/)
- **The page says:** “Know Your Customer (KYC) Everything you need to know about KYC” / “Tax & Reports Verify your Tax Deductions” / “Fraud Prevention & Account Safety Protect your account from scams and fraud”
- **Checked:** 2026-12-19

### India VDA tax: 30% on transfers, 1% TDS (§2(111) definition, §§194, 393 table)

Transfer of a virtual digital asset (VDA) is taxed at 30% with no deduction for expenditure (other than cost of acquisition) or allowance or set-off of loss (§194); TDS of 1% on the sum by way of consideration for transfer, threshold limit Nil (§393 TDS table); VDA is defined in §2(111).

- **Official page:** [https://wm.incometaxindia.gov.in/w/section-2-1](https://wm.incometaxindia.gov.in/w/section-2-1)
- **Also:** [https://wm.incometaxindia.gov.in/w/section-194-78](https://wm.incometaxindia.gov.in/w/section-194-78)
- **Also:** [https://wm.incometaxindia.gov.in/w/section-393-5](https://wm.incometaxindia.gov.in/w/section-393-5)
- **The page says:** “(111) "virtual digital asset" means— (a) any information or code or number or token (not being Indian currency or foreign currency), generated through cryptographic means or otherwise, called by any name, providing a digital representation of value exchanged with or without consideration, with the promise or representation of having inherent value, or functions as a store of value or a unit of account including its use in any financial transaction or investment, but not limited to investment scheme; and can be transferred, stored or traded electronically” / “Any income from the transfer of any virtual digital asset. 30% (a) No deduction in respect of any expenditure (other than cost of acquisition, if any) or allowance or set off of any loss shall be allowed to the assessee under any provision of this Act in computing the income referred to in column C” / “Any sum by way of consideration for transfer of a virtual digital asset. Any person. Rate: 1% \_\_\_\_\_ Threshold limit: Nil.” / “Section 2, (2 of 2) Section 2 Definitions. Back to Search Section Section Number 2 Chapter CHAPTER I - PRELIMINARY Act Income-tax Act, 2025” / “Section 194, (2 of 2) Section 194 Tax on certain incomes Back to Search Section Section Number 194 Chapter CHAPTER XIII - Determination of tax in special cases Act Income-tax Act, 2025” / “Section 393, (2 of 2) Section 393 Tax to be deducted at source. Back to Search Section Section Number 393 Chapter CHAPTER XIX - Collection and recovery of tax Act Income-tax Act, 2025”
- **Checked:** 2026-12-19

### FIU-IND and the cyber-crime centre: landmark MOU

FIU-IND's homepage notices: the Financial Intelligence Unit-India and the Indian Cyber Crime Coordination Centre signed a landmark MOU to combat cyber fraud and financial crimes.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “Financial Intelligence Unit-India and Indian Cyber Crime Coordination Centre Sign Landmark MOU to Combat Cyber Fraud and Financial Crimes”
- **Checked:** 2026-12-19

### FIU-IND: list of non-compliant NBFCs (PML Act, FINnet2.0)

FIU-IND publishes the list of non-compliant NBFCs that have not fulfilled their obligation under the PML Act and rules relating to registration on the FINnet2.0 portal, as on 30 September 2026.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “List of Non-Compliant NBFCs which have not fulfilled their obligation under PML Act and rules relating to registration on FINnet2.0 portal of FIU-IND as on 30 September 2026”
- **Checked:** 2026-12-19

### FIU-IND: reporting entities file on FINGate 2.0

FIU-IND notices require reporting entities to file reports on FINGate 2.0: a notification for filling of reports on FINGate 2.0, and an office memorandum covering FINGate 2.0 and FINGate 1.0.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “Notification for Filling of reports on FINGate 2.0” / “Office Memorandum for Filling of reports on FINGate 2.0 and FINGate 1.0”
- **Checked:** 2026-12-19

### FIU-IND: FINex portal change for law enforcement agencies

FIU-IND announces a change of the FINex portal for Law Enforcement Agencies (LEAs).

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “Change of FINex portal for Law Enforcement Agencies (LEAs)”
- **Checked:** 2026-12-19

### FIU-IND: MoUs with RBI, IRDAI, NHB and NABARD

FIU-IND's homepage lists memoranda of understanding between FIU-IND and RBI, IRDAI, NHB and NABARD for enhanced coordination and information exchange.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “MoU between FIU-IND and RBI for enhanced coordination and information exchange” / “MoU between FIU-IND and NHB for enhanced coordination and information exchange” / “MoU between FIU-IND and IRDAI for enhanced coordination and information exchange” / “MoU between FIU-IND and NABARD for enhanced coordination and information exchange”
- **Checked:** 2026-12-19

### CoinDCX: FIU-registered entity, unregulated-products disclaimer

CoinDCX's support center states it is an FIU registered entity (NEBLIO TECHNOLOGIES PVT LTD), and carries the disclaimer that crypto products and NFTs are unregulated and can be highly risky, with no regulatory recourse for losses.

- **Official page:** [https://support.coindcx.com/](https://support.coindcx.com/)
- **The page says:** “FIU Registered entity, NEBLIO TECHNOLOGIES PVT LTD” / “Crypto products and NFTs are unregulated and can be highly risky. There may be no regulatory recourse for any loss from such transactions.”
- **Checked:** 2026-12-19

### Tether: legacy blockchains and old tokens are no longer redeemed

Tether's supported-protocols page: Tether is no longer issuing or obligated to redeem Tether Tokens on the Kusama, Bitcoin Cash SLP, Omni Layer, EOS and Algorand blockchains; it has wound down EUR₮; and starting February 20, 2027 Tether will no longer be obligated to accept redemption of CNH₮. On supported chains, one TETHER token on one blockchain equals one TETHER token on another.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “Please note that Tether is no longer issuing or obligated to redeem Tether Tokens on the Kusama, Bitcoin Cash SLP, Omni Layer, EOS and Algorand blockchains” / “Please note that Tether has wound down and is no longer obligated to redeem EUR₮” / “please note that starting February 20, 2027 Tether will no longer be obligated to accept redemption of CNH₮” / “1 TETHER token on Blockchain X = 1 TETHER token on Blockchain Y” / “All information provided on this page regarding Tether Tokens on those blockchains is maintained strictly for historical reference purposes only”
- **Checked:** 2026-12-19

### UPI पर पैसे पाने के लिए PIN या OTP की ज़रूरत नहीं

CERT-In के मुताबिक पैसे पाने के लिए UPI PIN या OTP डालने की ज़रूरत नहीं है।

- **Official page:** [https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2024-0050&pageid=PUBVLNOTES02](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2024-0050&pageid=PUBVLNOTES02)
- **The page says:** “you don't need a UPI PIN or OTP to receive money.”
- **Checked:** 2026-12-20

### Tron पर ब्लॉक में दर्ज होना और ट्रांसफ़र सफल होना अलग बातें हैं

Tron के दस्तावेज़ के मुताबिक अंतिम माने गए ब्लॉक में दर्ज स्मार्ट कॉन्ट्रैक्ट लेनदेन भी असफल हो सकता है।

- **Official page:** [https://developers.tron.network/reference/gettransactioninfobyid-1](https://developers.tron.network/reference/gettransactioninfobyid-1)
- **The page says:** “Inclusion in a solidified block does not guarantee successful contract execution.”
- **Checked:** 2026-12-20

### भारत में ऑनलाइन वित्तीय धोखाधड़ी की हेल्पलाइन 1930

गृह मंत्रालय के अनुसार ऑनलाइन साइबर शिकायत दर्ज कराने में मदद के लिए टोल-फ़्री नंबर 1930 उपलब्ध है।

- **Official page:** [https://www.pib.gov.in/PressReleasePage.aspx?PRID=2287674&lang=1&reg=1](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2287674&lang=1&reg=1)
- **The page says:** “A toll-free Helpline number ‘1930’ has been operationalized to get assistance in lodging online cyber complaints.”
- **Checked:** 2026-12-20

### Tron पर USDT मिलने की पुष्टि के लिए टोकन कॉन्ट्रैक्ट, पता और रकम मिलाएँ

Tron की गाइड सफल ट्रांसफ़र के रिकॉर्ड में टोकन का कॉन्ट्रैक्ट पता, पाने वाले का पता और रकम मिलाने को कहती है।

- **Official page:** [https://developers.tron.network/docs/track-1-exchange-and-custodial-wallet-integration](https://developers.tron.network/docs/track-1-exchange-and-custodial-wallet-integration)
- **The page says:** “verify the token contract, recipient, and amount in the corresponding \`Transfer\` event.”
- **Checked:** 2026-12-20

### ‘डिजिटल अरेस्ट’ की कॉल आए तो संबंधित एजेंसी से सीधे पुष्टि करें

CERT-In की सलाह है कि क़ानून लागू करने वाली एजेंसी के नाम से फ़ोन आए तो फ़ोन करने वाले की पहचान सीधे संबंधित एजेंसी से जाँचें।

- **Official page:** [https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2024-0050&pageid=PUBVLNOTES02](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2024-0050&pageid=PUBVLNOTES02)
- **The page says:** “Verify their identity by directly contacting the relevant agency.”
- **Checked:** 2026-12-20

### वॉलेट की लेनदेन सूची से भुगतान का पता कॉपी करने में जोखिम

MetaMask की सुरक्षा रिपोर्ट भरोसेमंद स्रोत से पता लेने की सलाह देती है। लेनदेन सूची में असली पते जैसा दिखने वाला दूसरा पता हो सकता है।

- **Official page:** [https://metamask.io/news/metamask-security-monthly-may-2024](https://metamask.io/news/metamask-security-monthly-may-2024)
- **The page says:** “users should avoid copying addresses directly from their transaction history and instead, copy them from a trusted source.”
- **Checked:** 2026-12-20

### TRON: अनपेक्षित TRC-20 approvals समय-समय पर=revoke करें

TRON docs: periodically revoke unused TRC-20 approvals — a long-running approval to a now-defunct DApp is an open door if that DApp's contracts get exploited later; manage active approvals via TRONSCAN's wallet view.

- **Official page:** [https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide](https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide)
- **The page says:** “Periodically revoke unused TRC-20 approvals. A long-running approval to a now-defunct DApp is an open door if that DApp's contracts get exploited later.” / “Use TRONSCAN's wallet view to manage active approvals.”
- **Checked:** 2026-12-23

### TRON: हार्डवेयर वॉलेट खरीदें और साइन करते समय डिवाइस स्क्रीन देखें

TRON docs hardware-wallet rules: buy directly from the vendor's website (Ledger.com), never second-hand; generate a fresh seed phrase on the device itself and never accept a pre-printed seed card; when signing, the recipient and amount on the device's own screen are the ground truth, not what the host computer shows.

- **Official page:** [https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide](https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide)
- **The page says:** “Buy directly from the vendor's website (Ledger.com), never second-hand. Generate a fresh seed phrase on the device itself; never accept a pre-printed seed card.” / “Verify the device's display when signing — the recipient and amount shown on the device's screen are the ground truth, not what the host computer shows.”
- **Checked:** 2026-12-23

### TRON: seed phrase मास्टर बैकअप है — कोई सपोर्ट कभी नहीं माँगता

TRON docs: the seed phrase (mnemonic) is the master backup of the wallet — anyone with the phrase can drain every account derived from it; never share it with anyone, including wallet support staff, and no legitimate support team ever asks for it. Fake support scammers watch public Telegram and Discord channels, DM the asker and end with "I need your seed phrase / private key to help you".

- **Official page:** [https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide](https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide)
- **The page says:** “Anyone with the phrase can drain every account derived from it.” / “Never share the phrase with anyone, including wallet support staff. No legitimate support team ever asks for your seed phrase.” / “The script always ends with "I need your seed phrase / private key to help you" or "connect your wallet to this site."”
- **Checked:** 2026-12-23

### TRON: ~3 सेकंड ब्लॉक — भेजा गया पैसा गया

TRON docs: TRON's low fees and ~3-second blocks make it attractive for legitimate use but also for high-velocity attack flows; treat any operation that signs a transaction with the same care as a bank wire — once it leaves your account, it's gone.

- **Official page:** [https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide](https://developers.tron.network/docs/tron-network-security-and-scam-prevention-guide)
- **The page says:** “TRON's low fees and ~3-second blocks make it attractive for legitimate use but also for high-velocity attack flows.” / “once it leaves your account, it's gone”
- **Checked:** 2026-12-23

### धोखाधड़ी के आँकड़े: 84% फ़िलिपीनो वयस्क, ₹-बिलियन नुकसान

Coins.ph's user advisory cites GASA's State of Scams Philippines Report 2026: 84% of Filipino adults had encountered a scam in the past year, up from 77%; GASA estimates annual nationwide losses at ₱121.8 billion, and scammers' use of e-wallets to move stolen money rose from 34% to 73%. A separate CICC report: 18,633 cybercrime complaints in 2025, up from 10,004 in 2024, with reported losses of ₱418.2 million.

- **Official page:** [https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions](https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions)
- **The page says:** “Coins.ph notes that 84% of Filipino adults had encountered a scam in the past year, up from 77%. GASA estimates annual losses nationwide at ₱121.8 billion. Scammers' use of e-wallets to move stolen money rose from 34% to 73%” / “the agency received 18,633 cybercrime complaints in 2025, up from 10,004 in 2024. Reported losses from fraud, hacking and phishing reached ₱418.2 million” / “State of Scams Philippines Report 2026”
- **Checked:** 2026-12-23

### FIU-IND: कोई पर्सनल क्वेरी/लेटर — धोखा है, रिपोर्ट करें

FIU-IND homepage warning: FIU-India does not seek any information from individuals — if anyone receives such a letter or query it is a fraud and should be reported to the police and brought to FIU-IND's notice.

- **Official page:** [https://fiuindia.gov.in/](https://fiuindia.gov.in/)
- **The page says:** “FIU-India does not seek any information from individuals. If any person receives any such letter/query, it is a fraud and it should be immediately reported to the Police and also brought to the notice of FIU-IND”
- **Checked:** 2026-12-23

सुधार और अपडेट:[चैनल जॉइन करें](https://t.me/+1JH8Vc5d88E1YjBl)
