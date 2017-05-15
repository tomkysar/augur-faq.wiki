
Augur Terminology 
===================

Below are definitions of frequently used terms in relation to the Augur project. 

----------


All Terminology
-------------

API

>A toolkit that allows third party systems to interact with Augur’s functionality and data in an automated manner. Augur’s API is open to all.

Appeal Bond 

>A bond posted by anyone to have an Open Market re-adjudicated by every reporter. If the consensus remains the same when the market is resolved, the Appeal Bond is paid to reporters to supplement trading fees. If the final consensus is different than the one appealed when the market resolves, the Appeal Bond is doubled in value at the expense of reporters that reported in opposition to the consensus and sent to the Appeal Bond poster.

Appeal Period

>The last 24 hours of the Reporting Period. When the Appeal Period begins the Augur platform runs the reported data through analysis and determines the current consensus for each expired market. During the appeal period the consensus outcome can be contested by anyone willing to post a contesting bond. Each time a consensus is appealed, a new consensus is obtained from a more reliable and more expensive source. The first appeal increases the number of reporters to every single reporter. The second appeal ignores reporters and instead determines consensus using market forces. If a contesting bond is not paid to a market during this 24-hour period the consensus most recently determined becomes the final consensus.

Arrow-Debreu Model

>An economic model that there is a correct schedule of prices for everything that would allow supply and demand to converge across all goods and services. In the context of a prediction market, it’s posits that there’s a correct probability for every potential outcome across all subject matter and provides a guide (and expectation) for the pricing of securities in a derivative market and the pricing of probabilities in a prediction market.

Augur

>An open, decentralized prediction market platform.

Automated Market Maker

>A program guided by a formula designed to emulate and “jumpstart” organic market activity. See Liquidity-Sensitive Logarithmic Market Scoring Rule.

Binary Markets	

>A prediction market with only 2 possible outcomes, for instance “yes” or “no.”
	
Bitcoin	

>A cryptocurrency, currently the largest by total network value and daily transaction volume.

Blockchain
	
>A distributed network that establishes consensus on network transactions, generates a tamper-proof history of such transactions and engages in other actions based on a decentralized consensus of all peers.

Clustering	

>Grouping sets of objects by a common factor or factors – an early method of establishing decentralized reporter consensus in a previous version of Augur’s oracle system

Combinatorial Markets	

>Markets in which outcomes are influenced by one another and are not mutually exclusive.
	
Commit And Reveal

>A cryptographic measure that prevents the revelation of a decision until all parties on the system have committed to their decisions.
	
Commit Period	

>The first 30 days of a Reporting Period. During this time reporters are required to log in and submit encrypted reports about the markets they are assigned.
	
Commodities Futures Trading Commission	

>The government body charged with regulating derivatives markets in the United States, including centralized prediction markets.

Consensus	

	The result of reporters voting on a market outcome. If not significantly and successfully disputed, it is accepted as truth and determines the distribution of all funds remaining in a market.

Cryptocurrency	

	Digital money limited in supply by mathematical proof of ownership and behavior incentives for those that authorize transactions.

Decentralized	

>Managed in a distributed manner that is not subject to the risk a potential single point of failure.
	
Decentralized Autonomous Organization (Dao)

>An organization whose processes are defined and managed to a significant extent by algorithms – smart contracts – operating on a decentralized basis.

Early Resolution Bond

>A bond paid by anyone to request a market be resolved before its expiration date. It is returned to the poster if the next consensus from reporters is anything except “Market is not ready for early expiration,” which results in the bond being paid to the reporters.
	
Ether	

>The foundational cryptocurrency of the Ethereum network, accepted as payment for computational power and data storage.
	
Ethereum	

>A blockchain-powered distributed application platform that executes smart contracts which make up Augur’s back-end. Augur interacts with it to purchase provably accurate computational power and data storage.
	
Expired Market

>A market that has passed its expiration date. Expired Markets are scheduled to be resolved by reporters.

Expropriation Bond	

>When reputation is forked, one of the forks represents the fork being justified. On this fork of reputation, 20% of reputation is taken from each of the reporters that committed to the consensus that stood before the fork was initiated. When the market is resolved this reputation is given to to the reporters that committed to the final consensus.

Fork	

>The creation of a new variant of an existing blockchain caused by an irreconcilable disagreement and the subsequent split of the transaction history into two separate time-lines. When a Fork Bond is posted towards an appealed market this disagreement over consensus creates a time-line in which the original consensus is valid and another where the claimed consensus is valid. This duality soon collapses as the invalid fork rapidly loses all value. This collapse of activity and value is monitored by the Augur system to autonomously select the honest fork for Open Markets.

Fork Bond	

>A bond paid by anyone to have the reputation currency fork in order to contest the consensus that resulted from an appealed markets re-adjudication. In the first fork of reputation, reputation is adjusted as if the previous consensus is correct. The fork bond is distributed respectively to all reporters that committed to this consensus. In the second fork of reputation, the fork bond is returned to the bond poster. All reporters that committed to the previous consensus pay a penalty of X% of their reputation holdings where X is the percent of all reputation spent on the Fork Bond.

Indeterminate	

>Lacking conclusive information to decide the question, one of the determinations an Augur reporter can make — for instance, besides “yes” or “no” in the case of binary questions.

Initial Liquidity Requirement	

>The starting value of currency assets a market obtains that allows it to begin trading shares and pay for reporters labor.

Intrade	

>A centralized prediction market that was once the most popular in the US before it failed due to regulatory, legal and internal management problems.

Javascript	

>A programming language used for Augur’s front-end interface and for middleware it uses to communicate Ethereum network functionality to/from the front end.

Limit Orders

>An order to buy or sell a security at a specific price or better.

Liquidity-Sensitive Logarithmic Market Scoring Rule (LS-LMSR)	

>The Logarithmic Market Scoring Rule refined to account for changes in market volume, making it a more responsive and precise emulator of organic conditions at the expense of relaxing the loss limit of the LMSR.

Logarithmic Market Scoring Rule (LMSR)	

>A formula for automated pricing of prediction market outcomes that directs an automated market maker to offer at least four useful properties critical to well functioning prediction markets: 1) set prices for a set of mutually exclusive outcomes form a realistic  set of odds, 2) be availability as a “buyer” or “seller” of last resort in the absence of one or the other, 3) have prices be updated in a realistic manner approximating how “organic” markets typically work and 4) restrict the market creator’s potential losses to a fixed limit.

Market	

>A system where people buy and sell products, services or securities from each other for mutual gain.

Market Fee	

>The maximum fee a market can charge, set by the market creator.

Market Creator

>Anyone who asks a question about the future by creating a prediction market that defines possible outcomes and providing initial liquidity to that market.
	
Market Scoring Rule	

>In the context of a prediction market, a framework for determining how a price changes in response to a series of actions by users.

Merkle Roots	

>Condensed, encoded, cryptographic summaries of transactions. They provide a shortcut — essential information on the transaction history of a cryptocurrency network  without having to download the entire blockchain.

Open Market

>A market that is past its open date but has not yet reached its expiration date.

Prediction Market

>A financial exchange for speculating on potential outcomes.
	
Principal Component Analysis (PCA)

>A statistical method for isolating the biggest sources of variation in a system.
	
Proof Of Stake	

>One method by which cryptocurrency networks establish consensus and harden network security involving the weighting of each node’s clout by the size of their coin balance.

Proof Of Work	

>One method by which cryptocurrency networks establish consensus and harden network security involving computer work on mathematical puzzles.

Pythereum	

>A programming language of Ethereum.

Reporter	

>Anyone that has a Reputation Token. They resolve Augur’s prediction markets that have reached their expiration dates by voting on which predicted outcomes occurred. Reporters lose reputation tokens if they report false results and are paid for their labor with a portion of market trading fees. Reporters lose up to 20% of their reputation tokens if their reports conflict with the final consensus.
	
Reputation Token (REP)	

>A tradeable asset numbering 11 million tokens whose possession makes its owners the reporters of Augur’s platform.  Each token entitles its owner 1/22-millionth of all market trading fees in return for faithful reporting on market outcomes.

Reveal Period	

>The 29-day period after the Reporting Period. At least once during this period every reporter must briefly log in to decrypt the reports they submitted.

Resolved Market	

>A market that has received a consensus from reporters without that consensus being appealed.

Scalar Markets	

>Markets in which the outcome can be any number between the limits set by the market creator, for instance “The Standard & Poors 500 Index will hit ____ by January 1, 2017”.

Scaling	

>“Futureproofing” a system to handle more activity over time.

Schelling Point	

>The point at which (or decision upon which) a consensus is likely to congregate (settle).

Serpent	

>A programming language of Ethereum.

Sidechain	

>Technology in development that aims to allow different cryptocurrency networks to communicate with each other.

Sidecoin

>A means of replicating Bitcoin’s current distribution onto a new blockchain.

Singular Value Decomposition (SVD)	
	
>See Principal Component Analysis.

Smart Contracts

>Computer code on the Ethereum network that represents fixed sets of rules governing what is to be done or not done with specific cryptocurrency balances under specific conditions.

Stablecoin	

>A cryptocurrency designed to ensure purchasing power equivalent to a specific fiat currency – for example, Dai.

Sybil Attack	

>Attacks on a system, like a reputation or feedback system, using the creation of multiple false identities created to undermine the system or otherwise weaken its integrity

Trader	

>Anyone who buys or sells shares in a prediction market. Traders make profit by selecting markets they are more knowledgeable about than the average trader. They trade shares in these markets based on their expectations about event probabilities.

Trading Fee	

>The fee a trader pays for a transaction. Because fees are applied to predicted profit, trading fees are lower than the advertised market fee when trading options with odds close to 0% or 100%. Trading Fees are split 50/25/25 to Reporters/Market Creators/Liquidity Providers.

Trustless	

>Not requiring trust in a third party. Note that the meaning of this term is different in cryptocurrency circles than in the mainstream.

Two Factor Authorization (2FA)	

>The requirement of a two-step process to access an account involving entry of at least one password and information from another device owned by the account holder.

Wallet	

>An application for storing, receiving and sending your cryptocurrency balance and accessing other available cryptocurrency network functions.

Wisdom of the Crowd

>The notion that certain frameworks, like a prediction market, can act as a magnet that pools the biases, awareness, knowledge and insight of many diverse people with different perspectives in such a way that the overall total is “greater than the sum of its parts”.

Validity Bond

>An anti-spam security deposit Market Creators must pay to create markets. It is refunded when the market is resolved with any outcome other than “Indeterminate/Spam” or “Unethical.”
