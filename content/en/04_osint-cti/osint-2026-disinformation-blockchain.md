---
id: osint-2026-disinformation-blockchain
title: "Disinformation and cryptocurrency analysis - from a fake advertisement to a blockchain trail"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "disinformation",
    "misinformation",
    "malinformation",
    "fact-checking",
    "social-engineering",
    "fraud",
    "antifraud",
    "deepfake",
    "false-authority",
    "social-proof",
    "fomo",
    "verification",
    "digital-evidence",
    "chain-of-custody",
    "sha256",
    "exif",
    "c2pa",
    "synthid",
    "google-lens",
    "tineye",
    "yandex",
    "invid-weverify",
    "forensically",
    "meta-ad-library",
    "google-ads-transparency",
    "wayback-machine",
    "archive-today",
    "rdap",
    "whois",
    "crt-sh",
    "urlscan",
    "passive-dns",
    "criminal-ip",
    "blockchain",
    "bitcoin",
    "ethereum",
    "tron",
    "bnb-chain",
    "solana",
    "usdt",
    "erc20",
    "utxo",
    "gas",
    "transaction-hash",
    "mempool-space",
    "etherscan",
    "tronscan",
    "bscscan",
    "solscan",
    "blockchair",
    "arkham",
    "walletexplorer",
    "chainabuse",
    "address-labeling",
    "attribution",
    "wallet-clustering",
    "coinjoin",
    "monero",
    "kyc",
    "python",
    "incident-response",
    "cert-polska",
    "confidence-level",
  ]
difficulty: intermediate
shortDescription: "A methodology for analysing disinformation campaigns and investment scams: verifying advertisements, multimedia and domains, blockchain fundamentals, documenting transactions, and assessing the strength of evidence and limits of attribution."
updatedAt: "2026-12-14"
---

# Disinformation and cryptocurrency analysis - from a fake advertisement to a blockchain trail

## Why I write this note

Imagine an advertisement in which a celebrity endorses an investment platform. Clicking it leads to an article resembling a popular news website. People in the comments boast about their withdrawals, while a consultant assures me that a small deposit is all I need to start earning money.

I can analyse each of these elements separately. I can verify the statement, inspect the domain, preserve the advertisement and examine the public transaction record. What matters most, however, is the relationship between these elements: do I have evidence that they belong to the same campaign?

Investment scam investigations bring together social engineering, SOCMINT, visual OSINT, infrastructure analysis and blockchain intelligence. Knowing how to use a block explorer is not enough. I also need to know why a particular address matters and what connects it to the offer under investigation.

## Mindset

### Disinformation, misinformation and malinformation

Not every false message is a deliberate lie. Classification depends both on the accuracy of the material and on the intention behind its use.

| Category             | Content | Intent                           | Example                                                          |
| -------------------- | ------- | -------------------------------- | ---------------------------------------------------------------- |
| Disinformation       | False   | Deliberate deception             | A forged announcement about a supposed government investment     |
| Misinformation       | False   | No established intent to deceive | Sharing an inaccurate chart in the belief that it is genuine     |
| Malinformation       | Genuine | Used to cause harm               | Publishing authentic private correspondence in a harmful context |
| Ordinary information | Genuine | No harmful intent                | An accurate institutional announcement                           |

False authority is not a separate category of truthfulness. It is a mechanism that makes a message appear more credible: a news brand, an expert's likeness, an institutional logo or a compromised account.

I cannot infer intent directly from a screenshot. I may establish that a claim is false without being able to determine whether the person sharing it knew it was false. When intent remains uncertain, I leave the classification open.

### The false authority mechanism

Fraud often does not require building a new reputation. It exploits one that already exists. A familiar name lowers people's guard, a cloned news website gives the impression of independent confirmation, and comments create an illusion of social acceptance.

```mermaid
flowchart LR
    A[Trusted person or institution] --> B[Impersonation or manipulation]
    B --> C[Apparent credibility]
    C --> D[Decision to deposit funds]
```

| Signal                           | What I verify                                                     |
| -------------------------------- | ----------------------------------------------------------------- |
| Urgency and limited availability | Whether the limitation has a genuine justification                |
| Expert quotation                 | Whether the original interview exists and the context matches     |
| Familiar news website            | Whether the address belongs to the actual publisher               |
| Enthusiastic comments            | Whether independent, credible corroboration exists                |
| Profit screenshots               | Whether they represent actual data rather than just an interface  |
| Guaranteed high returns          | Whether the entity behind the offer and its terms can be verified |

A valid TLS certificate does not establish that a company is honest. A genuine photograph of a celebrity does not imply consent to its use in an advertisement. Even a genuine small withdrawal does not establish the solvency of the entire platform.

### Claims rather than accusations

Instead of writing that someone is definitely a fraudster, I formulate an observation another analyst can verify: an advertisement with a particular identifier directed users to a specified domain on a given date; the domain presented itself as a particular brand; the page contained payment instructions.

I separate four layers: source data, observation, interpretation and conclusion. A transaction record is data. Establishing that an address received a specified amount is an observation. Suggesting that the address serves as a collection point is an interpretation. Attributing it to an operator requires additional evidence.

| Confidence | Meaning                                                            |
| ---------- | ------------------------------------------------------------------ |
| Confirmed  | Primary evidence or independent sources support the specific claim |
| Probable   | Several consistent indications, but no conclusive confirmation     |
| Possible   | A single indication or heuristic                                   |
| Unverified | Information collected but not yet checked                          |

I assign confidence to individual claims, not to the entire case. A confirmed transfer does not automatically increase confidence in an identity attribution.

### The 5W method

- **Who:** who published the material, and is the account authentic?
- **When:** when was it published, and when did the alleged event occur?
- **Where:** on which platform and domain does the message appear?
- **Why:** what might be the purpose of the publication, and what supports that hypothesis?
- **What:** which claim am I investigating, and what evidence can verify it?

## Recon

### Preserving advertisements and publications

I begin by preserving publicly available content. An advertisement may be disabled, a page modified or an account deleted. A link alone is not sufficient to reconstruct its contents.

I record the full URL, advertisement identifier, acquisition date and time in UTC, advertiser name, visible creative and available delivery information. In Meta Ad Library and Google Ads Transparency Center, I check what information is available for the advertisement. I do not assume that a library contains every advertisement or complete information about its funding.

Example sources:

| Tool                                                                        | Application                                                   |
| --------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [Meta Ad Library](https://www.facebook.com/ads/library/)                    | Advertisers, creatives and delivery information               |
| [Google Ads Transparency Center](https://adstransparency.google.com/)       | Advertisements and advertiser information                     |
| [Google Fact Check Explorer](https://toolbox.google.com/factcheck/explorer) | Finding published fact-checks                                 |
| [Demagog](https://demagog.org.pl/)                                          | Fact-checking and Polish-language context                     |
| [Wayback Machine](https://web.archive.org/)                                 | Historical versions of websites                               |
| archive.today                                                               | Additional archived copies requiring independent verification |

I do not sign in to a suspicious platform or make a deposit to test how it works. Existing public material and evidence supplied by the affected person are sufficient for the analysis.

### Verifying images, videos and quotations

Reverse image search with Google Lens, TinEye or Yandex can reveal earlier uses of a photograph. For video, I use keyframes, for example those extracted with InVID-WeVerify. I search for quotations as exact phrases and compare them with the original publication.

I do not equate the publication date of a video with its recording date. I compare signs, language, weather, surroundings and continuity of speech. I check whether the material has been cropped, shortened or given a new description.

```mermaid
flowchart TD
    A[Material] --> B[Preserve a copy]
    B --> C[Search for earlier versions]
    C --> D[Compare content and context]
    D --> E[Claim with confidence level]
```

EXIF metadata is sometimes removed during publication. Its absence does not prove manipulation. The earliest copy discovered may not be the original, and a lack of search matches does not prove that an image is new.

### Deepfakes and detector limitations

When examining an advertising video, I first check whether the person actually said the words attributed to them. I look for the full recording on an official channel and compare it with the advertisement. Unnatural lip movements, inconsistent audio or background anomalies can be indicators, but deepfakes do not necessarily exhibit them.

| Tool or mechanism                                    | Role in analysis                                                  |
| ---------------------------------------------------- | ----------------------------------------------------------------- |
| Hive Moderation, AI or Not, Illuminarty, Sightengine | Probabilistic content classifiers                                 |
| Forensically (29a.ch/photo-forensics)                | Manual analysis of image characteristics                          |
| InVID-WeVerify                                       | Keyframe extraction and multimedia verification                   |
| Content Credentials / C2PA                           | Information about provenance and content history, where available |
| SynthID                                              | Watermarking supported content generated with Google tools        |
| GPTZero                                              | Probabilistic text assessment, not proof of authorship            |

Compression, resizing and screenshots affect classification. A score of 90% is not automatically a 90% probability of fabrication in the population being examined. Missing C2PA data does not establish forgery, and the presence of provenance information does not establish the truth of the depicted event.

## Analysis

### Domain infrastructure

If an advertisement leads to a website resembling a news outlet, I inspect the actual domain rather than the displayed logo. I am interested in its registration history, certificates, public archives and observed redirects.

| Question                                      | Source                                       |
| --------------------------------------------- | -------------------------------------------- |
| When was the domain created?                  | RDAP, WHOIS, dns.pl for .pl domains          |
| Which certificates have been recorded?        | Certificate Transparency, crt.sh             |
| What did the website look like?               | Wayback Machine, existing urlscan.io results |
| How has the infrastructure changed?           | Passive DNS, Criminal IP                     |
| Has the domain already been reported?         | CERT Polska warning list                     |
| Is the entity subject to regulatory warnings? | KNF public warning list                      |

A shared IP address may result from shared hosting or a CDN. A shared analytics identifier can indicate a relationship, but it may also come from a copied template. Domain registration does not automatically establish who operates the website.

When using archiving and scanning services, I primarily rely on existing public records. I do not submit URLs containing session tokens, victim data or private identifiers to public scanners.

### The campaign evidence chain

```mermaid
flowchart LR
    A[Advertisement] --> B[Website and domain]
    B --> C[Documented payment address]
    C --> D[Public transaction record]
    D --> E[Finding or evidence gap]
```

Each edge requires separate justification. I connect the advertisement to the website using a record of the destination URL. I connect the website to the payment address using a preserved document or instruction. I connect the transaction to the address using data from the relevant network. A service label is additional information from outside the blockchain, not another protocol field.

Fake investment platforms may display fabricated balances, invoke consultants and demand additional fees for withdrawals. An event in the user interface is not equivalent to an on-chain transaction. From the affected person's perspective, a demand for another payment to recover funds is a reason to stop payments and report the incident.

## Blockchain fundamentals

### What is a blockchain?

A public blockchain is a shared ledger whose state is agreed upon by network participants. Blocks contain transaction data and cryptographic references to previous blocks. Bitcoin uses Proof of Work, while Ethereum uses Proof of Stake. Consensus mechanisms differ, but both allow analysts to independently examine public records.

A transaction is signed, broadcast to the network and may be included in a block. Further confirmations or finality increase confidence in the permanence of the record. A transaction waiting in the mempool is not yet a confirmed blockchain entry. The block timestamp may not correspond to the exact moment the transaction was signed.

| Term                    | Meaning                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Address                 | An identifier used within a network; not a person's name                             |
| Wallet                  | A tool for managing keys and signing transactions; it may support multiple addresses |
| Private key             | A secret used to authorise operations according to the relevant mechanism            |
| Transaction hash / TXID | Transaction identifier                                                               |
| Network                 | A separate ledger with its own state and rules                                       |
| Token                   | An asset represented, for example, by contract state                                 |
| Fee / gas               | Cost of executing or including a transaction                                         |
| Nonce                   | An account's transaction counter in Ethereum's account model                         |

I do not need a private key, seed phrase or connected personal wallet to read public transactions. Verifying a public address does not require signing any operation.

### Network, token and address

USDT can exist on different networks. A token symbol does not uniquely identify an asset, and an EVM address format does not uniquely identify a network.

| Network   | Typical address format | Explorer      | Native fee unit         |
| --------- | ---------------------- | ------------- | ----------------------- |
| Bitcoin   | e.g. 1…, 3…, bc1…      | mempool.space | BTC                     |
| Ethereum  | 0x…                    | Etherscan     | ETH                     |
| Tron      | T… (Base58Check)       | Tronscan      | TRX / network resources |
| BNB Chain | 0x…                    | BscScan       | BNB                     |
| Solana    | Base58                 | Solscan       | SOL                     |

The same textual 0x… address may have completely different histories on Ethereum and BNB Chain. I identify the network using payment documentation and transaction data, not merely the prefix. For a token, I also verify the contract address and number of decimal places. Syntactic validity alone does not establish ownership.

### Bitcoin and the UTXO model

Bitcoin does not store balances in the same way as Ethereum. A transaction consumes previous Unspent Transaction Outputs (UTXOs) and creates new outputs. If the value of the consumed inputs exceeds the payment amount, change may return as a separate output.

Educational example: inputs of 0.8 BTC and 0.4 BTC; outputs of 1 BTC and 0.19 BTC. The difference of 0.01 BTC is the fee, not a third transaction output.

```mermaid
flowchart LR
    A[Input 0.8 BTC] --> T[Transaction]
    B[Input 0.4 BTC] --> T
    T --> C[Output 1 BTC]
    T --> D[Output 0.19 BTC]
```

```python
from decimal import Decimal

inputs = [Decimal("0.8"), Decimal("0.4")]
outputs = [Decimal("1.0"), Decimal("0.19")]
fee = sum(inputs) - sum(outputs)
assert fee == Decimal("0.01")
print(f"Fee: {fee} BTC")
```

I use satoshis or Decimal for calculations rather than float. I do not assume that the larger output is the payment and the smaller one is change. Common-input ownership and change identification are heuristics; transactions jointly constructed by multiple participants can invalidate them.

### Ethereum: accounts, contracts and tokens

Ethereum uses an account model. An externally controlled account can send a transaction to another account or a contract. An ERC-20 token transfer is a change in contract state, typically recorded through a Transfer event.

In an explorer, I distinguish between:

- the native ETH value of a transaction;
- contract calls and input data;
- execution status;
- event logs and token transfers;
- internal calls visible in execution traces, which are not independently signed transactions;
- gas costs.

A transaction with a value of 0 ETH may transfer tokens. Conversely, the presence of a log named Transfer does not establish that a token is genuine USDT. I verify the contract and execution status. In a conventional ERC-20 transfer, the fee is separate from the token amount being transferred; fee sponsorship mechanisms may also exist.

Practical extension: converting a value expressed in the base units of a token with six decimal places.

```python
from decimal import Decimal

raw_value = 250_500_000
decimals = 6
amount = Decimal(raw_value) / (Decimal(10) ** decimals)
assert amount == Decimal("250.5")
print(amount)
```

I do not infer the decimals value from the token's name alone.

### Explorers and analytical tools

| Tool                                      | Scope                                                  |
| ----------------------------------------- | ------------------------------------------------------ |
| [mempool.space](https://mempool.space/)   | Bitcoin, blocks, inputs, outputs and fees              |
| [Blockchair](https://blockchair.com/)     | Multi-network exploration                              |
| [Etherscan](https://etherscan.io/)        | Ethereum, contracts and token transfers                |
| [Tronscan](https://tronscan.org/)         | Tron                                                   |
| [BscScan](https://bscscan.com/)           | BNB Chain                                              |
| [Solscan](https://solscan.io/)            | Solana                                                 |
| OKLink, Blockchain.com Explorer           | Multi-chain explorers                                  |
| Arkham Intelligence                       | Labels and visualisation of entity-related information |
| WalletExplorer                            | Heuristic Bitcoin address clusters                     |
| Tokenview, AMLCrypto                      | Visualisations and supplementary risk assessments      |
| Blockonomics, Zerion                      | Information about BTC payments or EVM assets           |
| [Chainabuse](https://www.chainabuse.com/) | Address-related abuse reports                          |

An explorer is an interface to network data, not an authority that verifies identity. I treat the output of analytical tools as material requiring validation. Feature availability, access conditions and label quality may change over time.

## Validation

### Documenting the flow of funds

When analysing an incident, I start with a documented transaction made by the affected person or publicly available payment instructions. I record the network, transaction identifier, UTC time, amount, unit, status and source. Each subsequent finding requires its own evidence record.

Typical observations include deposits collected at a common address, subsequent transfers, value split across multiple outputs and interactions with services supporting different assets. These patterns also occur in legitimate exchange, wallet and payment processor operations. They do not independently establish money laundering.

When the analysis involves commingled balances, I do not automatically attribute an entire withdrawal to a particular earlier deposit. I describe amounts, sequences and transactional relationships separately from hypotheses about the origin of funds. I do not equate the number of depositing addresses with the number of victims.

### Address labels and attribution

A Name Tag or Label is an annotation assigned by an explorer or an analytical organisation. It does not come directly from the Bitcoin or Ethereum protocol. It may be based on a public statement by a service, documents from authorities, observations and address clustering.

| Basis                                  | How I interpret it                                                           |
| -------------------------------------- | ---------------------------------------------------------------------------- |
| Explorer label                         | Information assigned by a particular service that requires verification      |
| Analytics company label                | A conclusion based on its methodology, which may not be public               |
| Recurring activity pattern             | My own observation; it may support a hypothesis about the address's function |
| Confirmation by a service or authority | Stronger evidence within the scope of a specific address, period and claim   |

In my report, I provide the label's source, the date it was retrieved and the extent of independent corroboration. Two platforms relying on the same label database are not two independent sources.

An example of appropriate wording: “The explorer labels the address as associated with an exchange. No independent confirmation or data identifying a customer of that service has been obtained.”

### Pseudonymity and limits of visibility

A public blockchain can reveal addresses, amounts, fees, timestamps and transactional relationships. It does not automatically disclose names, locations, intentions or the legality of an activity. A custodial service may manage keys on behalf of many customers.

CoinJoin undermines the assumption that all inputs belong to the same owner. Mixers make it difficult to associate a particular input with a particular output, while privacy-focused systems such as Monero restrict the availability of public information about recipients, spending and amounts. Moving to another network or an exchange's internal ledger may also create an evidence gap.

Interaction with a privacy tool does not establish criminal activity. When the data no longer supports a reliable reconstruction, I mark the gap. I do not construct the missing path based solely on similar amounts or timing.

KYC (Know Your Customer) belongs to the service's data layer, not the public blockchain. Identifying an exchange customer requires appropriate confirmation from the service or competent authorities.

### Examples and analytical lessons

The movement of a large amount of BTC in November 2020 illustrates the difference between observing a transfer and attributing it to the Silk Road case. A report of a transaction and a separate report of a seizure are insufficient without evidence linking the two events.

Movements of funds associated with Mt. Gox demonstrate that a label attached to a known address does not automatically extend to every new recipient. The 2025 Bybit hack, in turn, illustrates the importance of separating on-chain findings from attribution published by law enforcement agencies, as well as the limitations of tracing funds after interactions with privacy-enhancing services.

I apply the same principle to manipulated political material. I can evaluate a forged announcement, cloned news website or AI-generated chart against the original source and primary data. However, I do not attribute a campaign to an author based solely on its content. When an alleged leak of correspondence has not been authenticated, I cannot yet classify it as malinformation.

These cases illustrate analytical methodology rather than the results of my own investigations. I do not treat historical balances or repayment dates as information about the current state of funds.

### Evidence integrity

Practical extension: a local case directory containing originals, working copies and an acquisition log.

```bash
mkdir -p case/originals case/working
# After saving the material as case/originals/ad.png:
date -u '+%Y-%m-%dT%H:%M:%SZ'
shasum -a 256 case/originals/ad.png > case/SHA256SUMS
shasum -a 256 -c case/SHA256SUMS
```

SHA-256 allows me to verify whether a file's bytes have changed relative to the recorded hash. It does not establish whether a photograph is genuine or when it was created. I separately record the acquisition time, source, method, evidence identifier and responsible person. I do not edit originals, and I keep a backup in a controlled location.

## Mini-lab

### Fictional campaign and findings record

An original scenario using synthetic data. It requires neither executing transactions nor visiting real suspicious websites.

An advertisement attributes an investment platform endorsement to a well-known person. A preserved copy points to the fictional domain `investment.example`. The platform dashboard displays a profit of 500 USDT, while the user has confirmation of a deposit of 250 USDT on Ethereum. I label the demonstration evidence E01-E05; addresses A and B are symbolic, not actual addresses.

| Evidence | Content                                                   | Question                                      |
| -------- | --------------------------------------------------------- | --------------------------------------------- |
| E01      | Preserved advertisement and its URL                       | Do I know the source of the message?          |
| E02      | Original interview                                        | Was the attributed quotation actually spoken? |
| E03      | Copy of the page with payment instructions                | Were the network and token specified?         |
| E04      | Synthetic record of a confirmed transfer of 250 USDT to A | What was actually transferred?                |
| E05      | Simulated label identifying address B as a service        | Is there independent corroboration?           |

In this exercise, I record separate claims concerning the consistency of the advertisement with the interview, the relationship between the website and payment instructions, confirmation of the transfer, and the absence of sufficient evidence to identify the operator. I calculate the amount in base units and treat the dashboard balance as an unverified claim.

Example evidence record:

```yaml
case_id: LAB-001
evidence_id: E04
synthetic: true
network: ethereum
asset: USDT-demo
amount: "250.00"
transaction_hash: null
recipient: A
status: confirmed-in-fixture
claim: "The exercise dataset records a transfer of 250 token units."
confidence: confirmed-within-fixture
limitations:
  - "This is not a real transaction."
  - "No evidence of the recipient's identity."
```

Expected result: a report in which I can distinguish the deposit record from the claimed profit, the advertisement from the original statement, and an address label from the identity of its user.

### Additional exercises

Using a benign public BTC transaction, I examine its inputs, outputs and fee. In a public Ethereum explorer, I select a labelled institutional address and describe the scope of its label. In an official advertising library, I select a public advertisement and complete the 5W assessment. Finally, I compare a published fact-check with the primary source of the claim.

## Fix / Defensive perspective

### Reporting and response

When fraud is suspected, the priority is to stop further payments and preserve evidence, not to carry out attribution independently. If funds have already been sent, I do not wait until the analysis is complete before notifying the appropriate parties.

| Recipient                                    | What I provide                                                     |
| -------------------------------------------- | ------------------------------------------------------------------ |
| Police or public prosecutor                  | Incident description, payment confirmations, timeline and evidence |
| [CERT Polska](https://incydent.cert.pl/)     | Suspicious domain, URL, screenshots and context                    |
| NASK                                         | Material concerning disinformation, sources and verification       |
| KNF (Polish Financial Supervision Authority) | Information about a suspicious investment offer and entity         |
| Exchange or token issuer                     | Network, address, TXID and incident context                        |
| Advertising platform                         | Advertisement identifier, advertiser and reason for reporting      |
| Bank or payment provider                     | Payment details and information about suspected fraud              |

Some tokens may have issuer-controlled mechanisms for freezing funds, but this does not guarantee recovery. A public BTC or ETH transaction does not give an analyst the ability to reverse a payment. I never share my seed phrase or pay anyone for supposedly unlocking or recovering funds.

### Reporting findings

The final report contains the objective of the analysis, scope of sources, timeline, evidence inventory, findings with confidence levels, alternative explanations, gaps and recommended actions. I do not publish victims' personal data. For legal assessments and identifying the perpetrator, I rely on the competence of the relevant authorities.

## Lessons learned

The most important lesson for me is to separate the persuasion, infrastructure and payment layers. Each requires a different verification method. Authentic multimedia may carry a false description, a properly registered domain may present a fraudulent offer, and a genuine transaction does not establish the honesty of its recipient.

Blockchain makes it easier to examine financial events, but it does not eliminate the problem of information quality. I still need to assess the source of a label, the limitations of heuristics and the possibility of alternative explanations. A report should present what I can substantiate, not the most convincing story.

## Mini-checklist

- [ ] I defined a verifiable research question.
- [ ] I separated the truthfulness of the content from the author's intent.
- [ ] I identified the false authority mechanism.
- [ ] I completed the 5W assessment.
- [ ] I preserved the advertisement, URL and acquisition timestamp.
- [ ] I checked available advertiser information.
- [ ] I searched for the original quotation or recording.
- [ ] I separated publication time from event time.
- [ ] I did not treat an AI detector's result as proof.
- [ ] I verified the actual domain and its history.
- [ ] I did not equate shared hosting with a common operator.
- [ ] I documented every link between the advertisement, website and payment.
- [ ] I identified the correct network.
- [ ] I verified the token and its contract.
- [ ] I recorded the TXID, amount, unit and time.
- [ ] I checked the transaction status.
- [ ] I distinguished native coin transfers from token transfers.
- [ ] I did not equate an address with a person.
- [ ] I documented the label's source and date.
- [ ] I identified heuristics as hypotheses.
- [ ] I did not fill gaps with unconfirmed connections.
- [ ] I preserved the originals and SHA-256 hashes.
- [ ] I assigned a confidence level to each significant finding.
- [ ] I identified alternative explanations and limitations.
- [ ] I prepared the information to be reported to the appropriate parties.

**A good analyst does not need to know who is behind every address. They need to be able to demonstrate where their findings end and their hypotheses begin.**
