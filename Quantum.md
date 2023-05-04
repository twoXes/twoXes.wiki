> Our provisional aim is the Interpretation of time as the possible horizon for any understanding whatsoever of Being.

> So if it is said that 'Being' is the most universal concept, this cannot mean that it is the one which is clearest or that it needs no further discussion. It is rather the darkest of all. 

- Being and Time, Heidegger 

![Double Slit](https://i2.wp.com/opencurve.info/wp-content/uploads/2020/05/double_slit.gif?resize=512%2C384)

[NRC on Quantum](https://nrc.canada.ca/en/research-development/research-collaboration/programs/economic-impact-quantum-technologies)
> Canada is at the forefront of this global effort. 
* > Canada as 5th in the world in total expenditure on quantum science
* > 1st in the world in quantum computing science
* > 1st in the G7 in per-capita spending on research.
* > It was projected that by 2030, Canada will be able to grow an $8.2 billion quantum technology industry, employing 16,000 people and generating $3.5 billion in returns for the government. 
* > By 2040, when quantum technology is expected to reach 50% adoption, it could grow into a $142.4 billion industry, creating 229,000 jobs and generating $55 billion in government returns.
* > The Canadian economy in 2040 is projected to be $4.2 trillion, putting quantum technology at approximately 3.4% of the economy in that year

## Quantum Safe

>  there’s no known quantum method to crack lattice-based encryption, which uses cryptographic algorithms built around lattices.“Lattice cryptography is the one that looks to be the favorite at the moment, simply because it’s the most practical to implement,” [source](https://www.csoonline.com/article/3235970/what-is-quantum-cryptography-it-s-no-silver-bullet-but-could-improve-security.html)

> The land-based version of QKD is a system where photons are sent one at a time through a fiberoptic line. If anyone is eavesdropping, then, according to the principles of quantum physics, the polarization of the photons is affected, and the recipient can tell that the message isn’t secure.


(2017) [Progress in Satellite Quantum Key Distribution](https://www.nature.com/articles/s41534-017-0031-5)
 
* ‘forward security’ - ensuring secrecy of sensitive data that must be kept confidential for long periods of time. 
* Discrete Variable QKD (DV-QKD) - Most satellite QKD projects have chosen to implement discrete-variable schemes
    * Can be subdivided into two types of protocols 
        * prepare-and-measure
            * BB84 Protocol - most delployed prepare and measure
            * To be more resilient against photon-number splitting attacks, an important innovation has been the creation of ‘decoy-states - where Alice also chooses randomly between two intensities of her coherent state signals, which she reveals publicly to Bob after the quantum communication has been completed 
            * these protocols can be currently deployed with commercial off-the-shelf components.
        * entanglement based
            * remove the need for an active choice when encoding states into the photons
            * Most popular protocol is BBM92
                * This protocol has the advantage that no active random number generators are required for preparing the source
                * and that the measurement devices for Alice and Bob are identical.
* Continuous Variable QKD (CV-QKD)- information is encoded in the quadratures of randomly selected coherent states, which are then measured using either homodyne or heterodyne detection
* Limitations:
    * > physical communication channels introduce transmission losses that increase exponentially with distance, greatly limiting the secure key rates that can be achieved over long ranges.
    * > Sufficiently large key rates can only be obtained over metropolitan-scale networks, where the range is within 100 km.
    * > In principle, it is possible to extend the range of QKD by using quantum repeaters.
    * > The difficulty of constructing such systems, however, is comparable to the challenges faced in building universal quantum computers, with the required technology unlikely to be available in the near future.
* > An alternative, which is viable with the present level of technology, is to use satellites as intermediate trusted nodes for communication between locations on the ground. 

## Quantum Banking 

### BBVA 
* 2018 BBVA ["begins its Quantum Journey"](https://www.bbva.com/en/bbvas-journey-to-be-quantum-ready/)
    * the first phase was **“discovery”** during which the bank’s experts spent three months analyzing the potential impact quantum technology could have on the sector in the next five years. 
    * “Out of this we saw that, yes, quantum computing could have an impact on banking prior to the five year time horizon, so we moved to the next phase of the process, **exploration,”** - an exhaustive analysis of the technology’s state of play was conducted; the most important participants on the international stage were identified (including both public and private organizations and institutions), and potential banking applications were studied.
    * The next step was the creation of the BBVA Quantum Hub, a multidisciplinary and autonomous working group comprised of different experts specializing in quantum technologies that follow the same model BBVA uses to research other technological and scientific areas. 
    * Once the team was pulled together, it began to work with different business units — such as Corporate and Investment Banking and BBVA Asset Management — in order to understand any pain points they might have and how they could be addressed by the new technology. “Out of this work, we created a list of more than ten specific and real candidate problems on which we could begin working, applying existing technology and in a reasonable timeframe, and always aligned to both the strategic goals of each business unit and the group,”
    * At this point, the bank also began to explore the first research alliances with the external ecosystem: 
* 2019 - Set up a joint research project with the [Spanish National Research Council](https://www.csic.es/)
    * "One of the most innovative aspects of the agreement is that it will also explore the development of ‘quantum inspired’ methods: new algorithms in traditional computing that take ideas from quantum computing to solve complex problems
* 2019 [BBVA following six lines of research](https://www.bbva.com/en/bbva-pursues-the-financial-sectors-quantum-advantage/) building proof of concept for each one in partnership with CSIC, Accenture, Fujitsu, Zapata, and Multiverse.
    * 1. quantum algorithms with CSIC
    * 2. Static Portfolio Optimization with Fujitsu 
    * 3. Dynamic Portfolio Optimization with Accenture and Multiverse
    * 4. Credit Scoring Optimization with Accenture and [DWave](https://www.dwavesys.com/)
    * 5. Currency Arbitrage Optimization with Accenture and [DWave](https://www.dwavesys.com/)
    * 6. Derivatives Monte Carlo Simulation with [Zapata Computing](https://www.zapatacomputing.com/)
    * Our research is helping us identify the areas where quantum computing could represent a greater competitive advantage, once the tools have sufficiently matured. 
    * We believe this will be, for certain concrete tasks, in the next two to five years,” 
    * we believe that the collaboration with various partners, public and private alike, is key in order to translate the benefits of the technology into tangible progress, for the sector and for society at large,”
    *  in the case of investment portfolio optimization, the tests undertaken by the BBVA researchers indicate that the use of these tools could represent huge progress in terms of speed compared to traditional techniques when there are more than 100 variables. Given the pace with which quantum hardware is developing, it is anticipated that these benefits could be soon be produced when applied to even fewer variables.
* 2020 - BBVA Partners with [Multiverse](https://www.multiversecomputing.com/) to publish [Dynamic Portfolio Optimization with Real Datasets UsingQuantum Processors and Quantum-Inspired Tensor Networks](https://arxiv.org/pdf/2007.00017.pdf)
    * "implements a number of quantum and quantum-inspired algorithms on different hardware platforms to solve its discrete formulation using real data from daily prices over 8 years of 52 assets, and do a detailed comparison of the obtained Sharpe ratios, profits and computing times."
* 2020 [Exploring Quantum Machine Learning](https://www.bbva.com/en/how-may-quantum-computing-affect-artificial-intelligence/)
* 2020 - The BBVA Quantum Hub now finds itself entrenched in a new set of challenges: to expand its partnership network in the international quantum computing ecosystem, progress the list of identified cases, and together with the bank’s other business units, define new uses cases with far-reaching potential.“At the same time, we are already exploring how this technology can contribute to the bank’s strategic priorities: specifically, how can it be used to help our customers’ financial health.  

### JPMorganChase

* 2017 - [Begin Quantum Journey](https://www.wsj.com/articles/j-p-morgan-to-experiment-with-quantum-computing-in-partnership-with-ibm-1513264902?tesla=y) parterning with IBM to experiment with use cases such as risk analysis and trading strategies. 
* Created working group on quantum computing that includes employees from JPMorgan’s corporate and investment bank, asset and wealth management, and the consumer and community bank most likely in  [JPMorgan Chase’s Future Lab for Applied Research and Engineering](https://www.jpmorgan.com/insights/technology/flare)
* 2020 - Team publishes [Canonical Construction of Quantum Oracles](https://arxiv.org/pdf/2006.10656.pdf)
* 2020 - Publishes [Option Pricing using Quantum Computers](https://arxiv.org/pdf/1905.02666.pdf)

### CaixaBank

* 2020 - [Bankia](https://www.bankia.com/en/), [merged with CaixaBank](https://www.bankia.com/en/communication/news/bankia-merger-caixabank-create-value-shareholders.html), partners with [Multiverse](https://www.multiversecomputing.com/) to POC and ["developed a quantum algorithm capable of calculating the optimal investment trajectories for a set of funds, determining the best purchase options , sale and transfer over a year for different risk profiles."](https://thequantumdaily.com/2020/11/07/bankia-am-tests-d-wave-powered-quantum-computer-in-fund-management-with-multiverse-computing/)
   * The firm has managed to identify optimal paths using past data, which “sheds light on which would have been the best decisions at all times” and until now they were not able to determine"
   * This problem is unapproachable with conventional computing, since a normal computer could not find the optimal composition of the portfolio, not even calculating throughout the entire age of the universe.
   * Through this proof of concept Bankia, together with Multiverse Computing, has managed to apply quantum computing to investment analysis and opens the way to new applications of this technology in the financial field.

2020: [BcG: Its Time For Financial Institutions to Place Their Quantum Bets](https://www.bcg.com/en-ca/publications/2020/how-financial-institutions-can-utilize-quantum-computing)

* Optimization:
     * portfolio allocation
     * portfolio rebalancing
     * capital allocation
     * cash management in ATM networks
     * financial arbitrage
     * yield-curve fitting
     * A mature quantum computer could perform much more accurate optimizations in a fraction of the time.
     * “Portfolio optimization is computationally expensive… but there’d be a lot of appetite for quantum simulation that can make any improvement because turnover transaction cost can represent 2% to 3% of assets under management,” said the head of portfolio risk at a large US bank."
* Machine Learning:
   * Quantum computing could enable the industry to tackle complex analyses more effectively and accelerate existing ML techniques. For example, client clustering performed to predict creditworthiness could encompass many more inputs and identify previously unknown correlations, resulting in improved accuracy. Such capabilities have uses in:
      * credit scoring
      * predictive analytics
      * profit and loss attribution
      * detecting money laundering and fraud
* Simulation and Pricing:
   * [Monte Carlo](https://www.investopedia.com/terms/m/montecarlosimulation.asp) Methods 
   * Being able to perform in-depth pricing and risk management computations **almost in real time**, **without the need for model simplifications**, would be a game-changer for the industry.
   * JPMorgan Chase has been researching the potential usage of quantum computing for option pricing. 
  

>  During the so-called noisy intermediate-scale quantum era, when quantum devices will be plagued by high error rates that limit their functionality, quantum-inspired algorithms (quantum algorithms running on a classical computer) and hybrid approaches (mixing quantum and classical computing) could help businesses create significant value and prepare for the longer-term quantum leap

## Quantum Startups
* [Agnostic Labs](https://www.agnostiqlabs.com/) - leverages synthetic biology, machine learning, and quantum computing to create new proteins not found in nature for diverse applications in the pharmaceutical and chemical industries
* [Beit](https://beit.tech/) -  design and implement an algorithm for solving an all relevant NP-complete class of problems using Quantum Computers effectively, i.e. getting speedups better than quadratic, guaranteed by theory. We focus on Hamiltonian cycle problem
* [Kets](https://kets-quantum.com/) - Quantum mechanics to solve challenging problems in randomness generation and secure key distribution and enable ultra secure communications. Unique approach is to use integrated photonic technologies to offer practical, miniaturised and cost-effective solutions.
* [Menten Ai](https://www.menten.ai/) - leverages synthetic biology, machine learning, and quantum computing to create new proteins not found in nature for diverse applications in the pharmaceutical and chemical industries.
* [OTI Lumonics](https://otilumionics.com/quantum-computing/) - materials discovery platform 
* [Orca Computing](https://www.orcacomputing.com/) - ORCA’s novel proprietary quantum memory technology allows quantum computers to be built using telecommunications components for the first-time. ORCA uses our patented quantum memory to store and retrieve single photons on demand.
* [ProteinQure](https://www.proteinqure.com/) -  protein drug discovery. We partner with pharma to deliver experimentally validated novel chemical matter. 
* [SB Quantum](https://sbquantum.com/) - a novel quantum magnetometer that unlocks greater specificity in its measurement of magnetic resonance lines. This powers a custom dashboard that allows our clients to inspect, explore and navigate based on information that is currently hidden fluctuations of the Earth’s magnetic field.
* [Xanadu](https://www.xanadu.ai/) - build quantum computers for everyonere


# Quantum Programming 

[QiR](https://devblogs.microsoft.com/qsharp/introducing-quantum-intermediate-representation-qir/) | [specification](https://github.com/qir-alliance/qir-spec) | [paper](https://arxiv.org/pdf/2101.11365.pdf) | [video](https://youtu.be/_qXCzP5YAZY) - a single intermediate representation that can express programs from all of the different quantum languages and can be converted into code for any of the different quantum computers. This allows language developers to write one compiler and quantum computer developers to write one code generator, while still allowing all languages to run on all computers. 

[Nvidia Cuda Quantum](https://github.com/NVIDIA/cuda-quantum)
 
Gates
---

> Similar to the Pauli-X gate, the **Hadamard Gate** acts on a single qubit, and can be represented by a 2 x 2 matrix as well. In conclusion, applying the Hadamard Gate to a qubit that is in state |0> brings the qubit in a superposition state where the probability of measuring 0 is equal to the probability of measuring 1. Hence, in both cases (qubit |0> or qubit |1>) applying a Hadamard Gate gives an equal chance for the qubit to be 0 or 1' when measured.


## References 

(2022) [Quantum Algorithm Implementations for Beginners](https://arxiv.org/pdf/1804.03719.pdf)

(2022) [Perspective on the Current State-of-the-Art of Quantum Computing for Drug Discovery Applications](https://pubs.acs.org/doi/10.1021/acs.jctc.2c00574)

(2020) [Power in Data in Quantum Machine Learning](https://arxiv.org/pdf/2011.01938.pdf)

(2020) [Long-Range Coherence and Multiple Steady States in a Lossy Qubit Array](https://arxiv.org/pdf/2004.07981.pdf)

(2020) [Quantum Computational Advantage Using Photons](https://science.sciencemag.org/content/early/2020/12/02/science.abe8770)

(2020) [Teleportation Systems Toward a Quantum Internet](https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.1.020317)

(2020) [Option Pricing Using Quantum Computers](https://arxiv.org/pdf/1905.02666.pdf) 

(2020) [Towards Post-Quantum Blockchain: A Review on Blockchain Cryptography Resistant to Quantum Computing Attacks](https://ieeexplore.ieee.org/document/8967098)

(2020) [A novel quantum blockchain scheme base on quantum entanglement and DPoS](https://link.springer.com/article/10.1007/s11128-020-02915-y)

(2020) [Quantum Candies and Quantum Cryptography](https://arxiv.org/pdf/2011.02837.pdf)

(2020) [Even more efficient quantum computations of chemistry
through tensor hypercontraction](https://arxiv.org/pdf/2011.03494.pdf)

(2020) [Quantum Computing: A Taxonomy, Systematic Review and Future
Directions](https://arxiv.org/pdf/2010.15559.pdf)

(2019) [Quantum Blockchain Using Entanglement in Time](https://arxiv.org/pdf/1804.05979.pdf)

(2019) [Classical simulability of noisy boson sampling](https://arxiv.org/abs/1809.01953)

(2019) [Quantum computing for finance: overview and prospects](https://arxiv.org/pdf/1807.03890.pdf)

(2018) [Potential of Quantum Computing for Drug Discovery](https://drive.google.com/file/d/1sAXB2hRGwc01n8kNXahpP9DXqz6q_ATB/view)

(2018) [Classification with Quantum Neural Networks on Near Term Processors](https://arxiv.org/pdf/1802.06002.pdf) | MNIST Classification in QNN - besides showing that NN are supreme to QNN on MNIST data, what is the point? No idea

(2018) [Opportunities and challenges for quantum assisted machine learning in near-term quantum
computers](https://iopscience.iop.org/article/10.1088/2058-9565/aab859/pdf)

(2018) [Quantum Computing in the NISQ era and beyond](https://arxiv.org/pdf/1801.00862.pdf)

(2017) [Programming Languages and Compiler Design for realistic Quantum Hardware](https://www.nature.com/articles/nature23459)

(2017) [A Practical Quantum Instruction Set Architecture](https://arxiv.org/pdf/1608.03355.pdf)

(2017) [Commercialize Early Quantum Technologies](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/45919.pdf) 

(2012) [Surface codes: Towards practical large-scale quantum computation](https://arxiv.org/pdf/1208.0928.pdf)

(2011) [Search Via Quantum Walk](https://arxiv.org/pdf/quant-ph/0608026.pdf)

(2006) [Decoherence and the Transitionfrom Quantum to Classical – Revisited](https://arxiv.org/pdf/quant-ph/0306072.pdf)

(2001) [Quantum Neural Networks](https://arxiv.org/pdf/quant-ph/0107012.pdf)

(1999) [Fault-tolerant Quantum Computation With Constant Error Rate](https://arxiv.org/pdf/quant-ph/9906129.pdf)

(1996) [Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://arxiv.org/pdf/quant-ph/9508027.pdf)

(1995) [Demonstration of a Fundamental Quantum Logic Gate](https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.75.4714) - first appearance of CNot

(1994) [Algorithms for Quantum Computation: Discrete Logorithms and Factoring](https://www.computer.org/csdl/pds/api/csdl/proceedings/download-article/12OmNqNXErh/pdf)

(1989) [Quantum Computational Networks](https://royalsocietypublishing.org/doi/pdf/10.1098/rspa.1989.0099) - Deutsch

(1964) Lectures on Quantum Mechanics - Durac

(1944) What Is Life? - Shrodinger

(1931) The Theory of Groups and Quantum Mechanics 

(1930) The Physical Principles of Quantum Theory - Heisenberg 

(1928) The Quantum Postulate and the Recent Development of Atomic Theory - Bohr

## Notes

(2020) [Quantum Candies and Quantum Cryptography](https://arxiv.org/pdf/2011.02837.pdf)
---

> Quantum key distribution (QKD) protocols solve the key distribution problem
by utilizing quantum objects that, due to the rules of quantum theory, cannot be
copied, and any attempt to copy them or even slightly obtain information from
them enables Alice and Bob to detect the presence of the eavesdropper. 

> there exists
candies to which we gradually assign “quantumness”. We call the resulting sweets
“quantum candy” (or, qandy, or Jacob’s qandies).

> Jacobs considered candies that have two different general properties, color
and taste. The color of a candy can be red (R) or green (G), while the taste can
be chocolate (C) or vanilla (V)

{0, 0}[red,green] ←→ {C, R}[taste,color]

{0, 1}[red,green] ←→ {C, G}[taste,color]

{1, 0}[red,green] ←→ {V, R}[taste,color]

{1, 1}[red,green] ←→ {V, G}[taste,color]

> we impose some unusual rules onto these candies that
make them “qandies”
  * each qandy has only a single specific property
      * a user can only learn about one general
property of a qandy, but not both
      * if one looks at a qandy, it will appear
as red or green, but one cannot taste it anymore (its taste is destroyed by looking
at it)
      * if one tastes a qandy, he/she would taste either chocolate or vanilla, but
one cannot learn anything about its color anymore (its color is destroyed)
* a qandy-making machine has four buttons:
    * one for choosing C
    * one for choosing V
    * one for choosing R 
    * one for choosing G
    * when one general property is
well defined, the other general property becomes random

> This is one form of what is known as the **complementarity principle** in quantum physics.
    * The rule of complementarity applies
both to the person (i.e. person/machine) preparing the qandies, and to anyone
observing the qandy

> we may say the other general property does not exist at all
(it is not even random), and it only becomes random if an observation is made.

[Option Pricing Using Quantum Computers](https://arxiv.org/pdf/1905.02666.pdf) (2020)
---

Recently developed applications of gate-based quantum computing for use in finance include:
  * portfolio optimization
  * the calculation of risk measures 
  * pricing derivatives 
  
Several of these applications are based on the Amplitude Estimation algorithm which can estimate a parameter with a
convergence rate of 1/M, where M is the number of quantum samples used. 

This represents a theoretical quadratic speed-up compared to classical Monte Carlo methods.

Pricing options relies
on AE. This quantum algorithm allows a quadratic
speed-up compared to traditional Monte Carlo simulations, but will most likely require a universal fault tolerant quantum computer.

Here
we have used a new algorithm that retains the
AE speed-up but that uses less gates to measure the
price of an option. Furthermore, we employed a simple error mitigation scheme that allowed us to greatly
reduce the errors from the noisy quantum hardware.

However, larger quantum hardware capable of running deeper quantum circuits with more qubits than
the currently available quantum computers is needed
to price the typical portfolios seen in the financial
industry

[Quantum Computing for Gan Creation - Rigetti + Commonwealth Bank of Australia](https://www.nature.com/articles/s41534-019-0223-2)
---

> Financial institutions are exploring how GANs might solve problems such as identifying fraud, predicting network infrastructure issues, and developing robust trading and risk management strategies.

> Rigetti and CBA addressed a common challenge in GAN training, where the process can fail to produce the optimal discriminative and generative networks because each is stuck in a suboptimal solution that can’t be improved without the other changing simultaneously — a phenomenon known as a local Nash equilibrium.

[Quantum Computing Porfolio Rebalancing - Rigetti + Commonwealth Bank of Australia](https://medium.com/rigetti/advancing-quantum-computing-applications-for-finance-aeb32917eb0c)
---

> New experimental analysis released today from Rigetti Computing and the Commonwealth Bank of Australia paves the path forward for practical quantum computing in the financial services industry.

> Quantum computers have the potential to substantially reduce the time and cost to perform the complex, time-consuming calculations that banks use to optimize portfolios, detect fraud, analyse risk, and determine credit score.

> Institutions like the Commonwealth Bank run calculations like these overnight at mass scale, but their results become less valuable as markets shift throughout the day.

> The results from Rigetti and CBA demonstrate for the first time how a quantum computer can optimise a portfolio rebalancing strategy, including real-world factors such as the number of portfolio assets, total investment value, and trading costs.

> the team was able to calculate how to achieve optimal risk and return for a small portfolio on the Australian Stock Exchange.

> his research tests a small-scale banking problem in a simulated environment, similar to demonstrating the viability of a wing design working in a wind tunnel. At this scale it would not outperform traditional computers for the same use case, however, it brings the industry one step closer to understanding how quantum advantage could be achieved for practical financial use cases.

[Portfolio rebalancing experiments using the Quantum Alternating Operator Ansatz](https://arxiv.org/pdf/1911.05296.pdf)
---
 
> What other problems can quantum computers solve more quickly than classical computers? The short answer is that we don’t know. Coming up with good quantum algorithms seems to be hard. A pessimist might think that’s because there’s nothing quantum
computers are good for other than the applications already discovered! We take a different view. Algorithm design for quantum computers is hard because designers face two
difficult problems not faced in the construction of algorithms for classical computers.
First, our human intuition is rooted in the classical world. If we use that intuition as an
aid to the construction of algorithms, then the algorithmic ideas we come up with will
be classical ideas. To design good quantum algorithms one must ‘turn off’ one’s classical
intuition for at least part of the design process, using truly quantum effects to achieve
the desired algorithmic end. Second, to be truly interesting it is not enough to design an
algorithm that is merely quantum mechanical. The algorithm must be better than any
existing classical algorithm! Thus, it is possible that one may find an algorithm which
makes use of truly quantum aspects of quantum mechanics, that is nevertheless not of
widespread interest because classical algorithms with comparable performance characteristics exist. The combination of these two problems makes the construction of new
quantum algorithms a challenging problem for the future. (p. 7) 

Perspective on the Current State-of-the-Art of Quantum Computing for Drug Discovery Applications (2022) 
---

> To facilitate a quantum mechanical treatment, one must be able to represent the interactions among the electrons and nuclei of molecules as a linear Hermitian operator, the Hamiltonian, the eigensolutions of which represent the possible states of the system and the total energies associated with them.

Here, a less ambitious working definition is used: quantum benefit is reached if quantum computers can outperform classical computers in some industrially relevant process. An important part of that is the ability to give better results than DFT at a reasonable cost.

What is Quantum?
---

* **Hamiltonian** - the function that represents the total energy of a system
    * the sum of its [kinetic energy](https://www.britannica.com/science/kinetic-energy) (that of motion) and its [potential energy](https://www.britannica.com/science/potential-energy) (that of position)
  * the rate of change in time of the condition of a dynamic physical system — one regarded as a set of moving particles.
* **Langrangian** function - [kinetic energy](https://www.britannica.com/science/kinetic-energy) (energy of motion) minus the [potential energy](https://www.britannica.com/science/potential-energy) (energy of position)
   



