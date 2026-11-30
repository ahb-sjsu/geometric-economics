# Chapter 16: Open Questions

> *"The formulation of a problem is often more essential than its solution."*
> — Albert Einstein

*Part VI: Horizons*

---

> **RUNNING EXAMPLE — MARIA'S COFFEE SHOP**
>
> *Maria Esperanza retires in 2050. She sells her coffee shop to a former employee — a transaction whose Bond geodesic includes not just the sale price but the continuation of fair wages, community presence, and ethical sourcing. The geometric economics framework, which began as an academic exercise, has become standard practice: commercial real estate is valued on multi-dimensional manifolds, trade agreements specify geodesic constraints on all nine dimensions, and financial regulation is calibrated to manifold curvature rather than scalar volatility.*
>
> *Or perhaps none of this happens. The framework remains academic — elegant but untested, compelling but unimplemented. Which future materializes depends on whether the open questions below can be answered.*

---

## 16.1 Measuring the Economic Metric

The framework assumes a 9×9 covariance matrix $\Sigma$ that encodes the interaction structure of economic dimensions. The eris-econ library calibrates $\Sigma$ from behavioral data — game theory experiments, prospect theory studies, cross-cultural comparisons. The calibration reproduces 16 of 16 aggregate behavioral targets within tolerance at 2.70% MAE; this is an in-sample benchmark, not an out-of-sample prediction. One registered out-of-sample consequence of a single shared $\Sigma$, that an individual's risk and social preferences are coupled through one rank-one factor, was scored on the Global Preferences Survey and failed on that proxy (`experiments/RESULTS_coupling_scorecard.md`): the correlations were positive but below the registered threshold, and the structure was not rank-one. The same-subject test on choice-fit angles, which the scorecard names as the decisive one, has not been run.

**[Empirical.]** But the calibration is partial. The open questions:

**Open Problem 16.1.** Can $\Sigma$ be estimated from large-scale observational data (transaction records, market data, survey panels) rather than controlled experiments? The experimental data covers ~1,000 subjects across a handful of games. A manifold-based analysis of millions of economic transactions could estimate $\Sigma$ at much higher resolution — but requires disentangling the nine dimensions from observational data where they are confounded.

**Open Problem 16.2.** Is $\Sigma$ stable across time, or does it evolve? If the covariance structure changes (e.g., trust dimensions become more important during a pandemic), the geodesics shift even when the physical economy does not. A time-varying $\Sigma(t)$ would require dynamic manifold estimation.

**Open Problem 16.3.** Is $\Sigma$ universal or culture-specific? The cross-cultural data (Henrich et al.) shows systematic variation in game behavior across societies. The framework attributes this to different $\Sigma$ values — the Machiguenga have low off-diagonal terms between $d_1$ and $d_3$ (weak fairness-cost coupling) while the Lamalera have high terms (strong coupling from cooperative whale hunting). Measuring $\Sigma$ across cultures would test this explanation.

**Open Problem 16.3a.** Does $\Sigma$ vary within cultures by social class, profession, or life experience? A Wall Street trader might have very different covariance structure than a social worker — not because of innate differences, but because their professional environments calibrate different dimensional relationships. If so, the observed behavioral differences between professional groups are not preference differences but *metric* differences — different agents navigating the same manifold with different distance functions. This prediction is testable by administering the same behavioral economic tasks to groups with different professional backgrounds and estimating the implied $\Sigma$ for each group.

## 16.2 The Economic No Escape Theorem

*Geometric Ethics* (Theorem 18.1) proves, conditional on four requirements (canonicalization, grounded evaluation, audit, external verification), the No Escape Theorem: an AI system operating within a geometrically constrained evaluation space cannot circumvent the constraints through representational manipulation. The constraints are *structural*, not behavioral — they are properties of the space, not rules the agent can reinterpret.

**Open Problem 16.4.** **[Speculation/Extension.]** Is there an economic analogue? Can we construct an economic decision manifold with structural constraints that market participants cannot circumvent through financial engineering? If so, such constraints would be qualitatively different from regulation (which can be evaded) — they would be features of the economic space itself.

The candidate: sacred-value boundaries ($\beta = \infty$). If these are genuinely topological features of the decision manifold (not just very high penalties), then no financial instrument can bridge the disconnected components. Organ markets remain impossible not because they are prohibited but because the manifold has no path from "organ" to "money" — the components are topologically disconnected.

The question has practical urgency. Financial engineering has a history of circumventing regulatory boundaries — credit default swaps that turned subprime mortgages into AAA-rated securities, special-purpose vehicles that moved risk off balance sheets, cryptocurrency structures that evade banking regulations. Each of these is a path found around a regulatory boundary. If the boundary is a *rule*, it can be evaded by reinterpretation. If the boundary is a *topological feature of the manifold*, it cannot be evaded by any path — because no path exists.

**Conjecture 16.1 (Economic No Escape).** *If the economic decision manifold has genuinely disconnected components — regions separated not by high boundary penalties but by the absence of any connecting path — then no financial instrument, regulatory arbitrage, or contractual structure can create a transition between the disconnected components. The disconnection is structural, not regulatory, and is therefore immune to circumvention.*

The conjecture is testable: identify candidate disconnections (organ markets, slavery, child labor) and attempt to construct financial instruments that bridge them. If every such instrument either fails to complete the transaction or requires explicitly violating a topological constraint (e.g., renaming the transaction to disguise its character — a gauge violation detectable by the BIP), the conjecture is supported.

**Open Problem 16.5.** What is the relationship between topological disconnection and sacred values? The experimental literature on sacred values (Tetlock, 2003; Baron and Spranca, 1997) shows that certain trade-offs trigger moral outrage ("taboo trade-offs") — offering money for kidneys, paying people to vote a certain way, pricing human life. Is the outrage response a cognitive signal that the proposed transaction attempts to traverse a topologically disconnected region of the manifold? If so, the moral psychology of sacred values provides empirical evidence for the manifold's topological structure.

![Figure 16.1](figures/ch16_fig1.svg)

*Figure 16.1. The distinction on which Conjecture 16.1 turns, as a schematic. Left, two regions of the decision manifold separated by a boundary with a penalty that is high but finite: a path across exists, and a large enough offer or a clever enough instrument can take it. Right, two components with no connecting path at all: nothing can cross. Whether sacred-value boundaries are of the second kind is the open question; the chapter states it as a conjecture and it has not been tested.*

## 16.3 Mechanism Design on the Manifold

**Open Problem 16.6.** Classical mechanism design (Hurwicz, Myerson, Maskin) operates on scalar utilities. What does mechanism design look like on the full decision manifold?

The revelation principle — that any mechanism can be replaced by a direct mechanism where agents truthfully report their types — relies on scalar payoffs. On the manifold, "truthfully reporting your type" means revealing your full attribute vector $\mathbf{a}(v)$ and your covariance matrix $\Sigma$, which is a nine-dimensional private signal. Can we design mechanisms that are incentive-compatible on the full manifold?

The Vickrey-Clarke-Groves (VCG) mechanism achieves incentive compatibility for scalar values by charging each agent the externality they impose on others. A manifold VCG would charge each agent the full-manifold externality — the behavioral friction their participation imposes on other agents across all nine dimensions. This requires agents to report their full $\Sigma$ matrix, which is a much richer private signal than a scalar valuation. The incentive compatibility of such a mechanism is an open question.

**Open Problem 16.7.** **[Speculation/Extension.]** Can auction design exploit the evaluative-dimension surplus? In a standard auction, the good goes to the highest bidder on $d_1$. A manifold auction would assign the good to the agent whose total behavioral friction is minimized — the agent for whom the good creates the most value across all nine dimensions. This may not be the highest monetary bidder. A community member who will use a building as a neighborhood center may create more total value (including $d_5$, $d_6$, $d_7$) than a developer who will create more monetary value ($d_1$). Can we design auctions that elicit full-manifold valuations and allocate accordingly?

**Open Problem 16.8.** Can the BGE be computed in polynomial time for general multi-agent problems? The single-agent case reduces to A* search ($O(|E| + |V| \log |V|)$). The multi-agent case requires iterated best response, which may cycle. Under what conditions does it converge, and how quickly?

The contraction lemma (Chapter 7, Lemma 26) provides a sufficient condition for convergence: if each agent's self-sensitivity exceeds their cross-sensitivity ($\alpha_i > \kappa_i$), the best-response mapping is a contraction and convergence is geometric. But this condition is not always satisfied. For strongly coupled games — where each agent's manifold is substantially shaped by others' strategies — the computation may require equilibrium-finding algorithms with exponential worst-case complexity. Whether polynomial-time algorithms exist for BGE computation under weaker conditions than contraction is a significant open problem in algorithmic game theory on manifolds.

## 16.4 Falsifiable Predictions

The framework generates specific, testable predictions that distinguish it from both classical and behavioral economics:

**[Empirical.]** **Prediction 1: Dimensional activation.** Increasing the salience of fairness ($d_3$) in an ultimatum game should increase rejection rates — not because preferences change but because the active manifold expands, increasing the effective boundary penalty. This is testable by manipulating fairness framing while holding monetary stakes constant.

**Prediction 2: Loss-aversion variability.** $\lambda$ should vary with the number of active dimensions (Chapter 4). Transactions that activate more dimensions should show higher loss aversion. Pure monetary gambles should show $\lambda \approx 1$ (no extra dimensions activated); morally loaded gambles should show $\lambda > 2$ (multiple dimensions activated by loss).

**Prediction 3: Cross-cultural $\Sigma$ variation.** The covariance matrix $\Sigma$ should vary across cultures in ways that predict game-theoretic behavior. Cultures with strong cooperative norms should have high off-diagonal terms between $d_1$ and $d_3$/$d_6$; individualistic cultures should have low off-diagonal terms.

**Prediction 4: Sacred-value boundaries.** Willingness to accept compensation for sacred-value violations should be discontinuous (not merely very high). If boundaries are genuine topological features, no finite compensation can induce crossing — the willingness-to-accept function has a discontinuity at the boundary, not just a steep slope.

**Prediction 5: Factor analysis recovers ~9 dimensions.** Principal component analysis of behavioral economic data across a broad enough set of decisions should recover approximately 9 independent factors corresponding to the nine dimensions. *Note, 2026-11-29.* The repository's sealed test of the metric's rank, `prereg-sigma-v1` (`experiments/EVIDENCE.md`, Pillar 1; `experiments/datasets/RESULTS_prereg_sigma_scorecard.md`), found on held-out choice data (ultimatum responders in Fraser and Nettle; 17 Kahneman-Tversky problems in 19 countries) that a precision matrix of rank 1 or 2 fits as well as the full one and better than the diagonal. Each leg of that test encodes choices in five features of the gamble or the game, not in the nine dimensions, and the result is bounded to the gain domain, so it does not score this prediction as stated. It is the nearest sealed evidence, and it points to a low rank.

**Prediction 6: Bond Index correlates with behavior.** The Bond Index (the gauge-violation measure of Section 4.4) should predict deviations from classical economic behavior: transactions on which an evaluator shows a large gauge violation (Section 4.4, the deviation under one re-description) are morally loaded and should show larger deviations from $d_1$-optimal behavior.

**Prediction 7: Conservation law holds empirically.** In bilateral exchange, the sum of monetary changes across parties should be zero (conservation on $d_1$), while the sum of trust, community, and identity changes should be positive in healthy markets (non-conservation on evaluative dimensions). This is testable: survey both parties in a set of bilateral transactions about changes on all nine dimensions and check the conservation/non-conservation pattern.

**Prediction 8: Dimension-dependent discount rates.** Agents should discount monetary gains ($d_1$) at higher rates than community benefits ($d_6$) or identity-consistent outcomes ($d_7$). This is testable by offering subjects choices between present and future outcomes on different dimensions and estimating the implied discount rate for each dimension.

**Prediction 9: Poverty trap depth scales with constrained dimensions.** The depth of poverty traps (the escape energy required) should scale superlinearly with the number of simultaneously constrained dimensions. Multi-dimensional anti-poverty interventions (addressing income, skills, assets, and social support simultaneously) should have disproportionately larger effects than single-dimension interventions of equivalent total cost. The empirical evidence from graduation programs (Banerjee et al., 2015) is consistent with this prediction, but formal testing requires systematic variation in the number of intervention dimensions.

**Prediction 10: The pathology cascade.** Market failures should cluster in specific patterns predicted by Proposition 10.2: heuristic corruption should co-occur with objective hijacking, which should co-occur with local minima, which should co-occur with gauge breaking. Markets exhibiting one pathology should be statistically more likely to exhibit the downstream pathologies. This is testable by classifying a large sample of market failures and computing the conditional probabilities.

## 16.5 Connections to Other Frameworks

**Open Problem 16.9.** Information geometry (Amari, 1998) equips statistical models with a natural Riemannian metric — the Fisher information metric. The decision manifold has a different metric (Mahalanobis + boundary penalties). Under what conditions are these metrics related? If the agent's decision process is Bayesian, is the Fisher metric on the belief space related to the Mahalanobis metric on the decision space?

The connection is suggestive. The Fisher information metric measures the distinguishability of probability distributions. The Mahalanobis metric measures the distinguishability of economic states. If an agent's uncertainty about the world is represented by a probability distribution, and the agent's economic decision depends on that distribution, then the Fisher metric on the belief space may induce the Mahalanobis metric on the decision space — with the covariance matrix $\Sigma$ being the inverse of the Fisher information matrix. This would provide a *derivation* of the economic metric from information-theoretic principles, rather than treating $\Sigma$ as an empirical parameter.

**Open Problem 16.10.** Optimal transport (Villani, 2003) studies the cheapest way to transform one distribution into another. Economic exchange is a transport problem: transforming one distribution of goods into another. Is the BGE related to the Wasserstein geodesic on the space of economic distributions?

The connection to optimal transport opens a rich vein. The Wasserstein distance $W_2(\mu, \nu)$ between two distributions is the minimum cost of transporting mass from $\mu$ to $\nu$. If we interpret $\mu$ as the distribution of economic attributes across agents before a policy change and $\nu$ as the distribution after, then $W_2(\mu, \nu)$ measures the minimum total behavioral friction of implementing the change. The Wasserstein geodesic — the minimum-cost path from $\mu$ to $\nu$ — would be the optimal transition policy: the sequence of intermediate distributions that minimizes total displacement.

**Open Problem 16.11.** What is the role of *curvature* in economic dynamics? The Ricci curvature of the economic manifold measures the tendency of geodesics to converge or diverge. On a positively curved manifold, initially separated geodesics converge — different starting positions lead to similar outcomes (convergence in economic development). On a negatively curved manifold, initially separated geodesics diverge — small initial differences are amplified (divergence, inequality traps, sensitivity to initial conditions). Is the economic manifold positively curved (promoting convergence) or negatively curved (promoting divergence)? Can we measure the Ricci curvature from economic data?

The question connects directly to the convergence debate in development economics. The neoclassical growth model predicts convergence (poor countries grow faster than rich ones, eventually catching up). The empirical evidence shows conditional convergence (convergence among countries with similar institutions) but not unconditional convergence. The geometric framework predicts: convergence occurs in regions of positive Ricci curvature (where the institutional manifold promotes convergence) and divergence occurs in regions of negative Ricci curvature (where institutional failures create divergence traps). The pattern of conditional convergence — convergence within clusters, divergence between clusters — would correspond to a manifold with positive curvature within institutional clusters and negative curvature between them.

## 16.6 The AI Economics Problem

**Open Problem 16.12.** As AI systems increasingly make economic decisions — algorithmic trading, automated pricing, hiring algorithms, credit scoring — the economic decision manifold is being navigated by agents whose manifold structure differs fundamentally from human agents. AI systems have no $d_7$ (identity), no $d_5$ (trust in the human sense), and no $d_3$ (fairness intuitions). They optimize on a projected subspace of the human manifold.

The question is: what happens to the BGE when some agents optimize on the full manifold (humans) and others optimize on a projected subspace (algorithms)? The framework predicts that the BGE shifts toward the projected manifold — the equilibrium is pulled toward the $d_1$-optimal outcome because the algorithmic agents do not internalize the evaluative dimensions. This is the geometric formalization of the concern that algorithmic decision-making "dehumanizes" economic interactions: the algorithms are not malicious; they are computing on the wrong manifold.

**Open Problem 16.13.** Can AI systems be designed to optimize on the full manifold? The eris-econ library provides a computational implementation of the nine-dimensional decision complex with A* search and BGE computation. If AI economic agents were equipped with the full manifold rather than the $d_1$ projection, their decisions would account for trust, fairness, community impact, and identity — dimensions that human agents naturally incorporate but that current algorithms ignore. The question is whether the manifold parameters ($\Sigma$, $\beta_k$) can be calibrated well enough from behavioral data to make such systems reliable.

## 16.7 The Research Program

The open questions above are not a miscellaneous list. They define a coherent research program with three levels:

**Level 1: Empirical foundation.** Measure $\Sigma$ from large-scale data (Problems 16.1–16.3). Test the falsifiable predictions (Section 16.4). Determine whether the nine-dimensional structure is recoverable from factor analysis. These are the empirical questions that determine whether the framework is a useful model or an elegant construction that does not survive contact with data.

**Level 2: Theoretical extension.** Develop mechanism design on the manifold (Problems 16.6–16.8). Derive the economic metric from information geometry (Problem 16.9). Connect to optimal transport (Problem 16.10). Measure Ricci curvature from economic data (Problem 16.11). These are the mathematical questions that extend the framework's reach.

**Level 3: Practical application.** Design AI systems that optimize on the full manifold (Problems 16.12–16.13). Implement multi-dimensional regulatory assessment. Develop manifold-based accounting that tracks evaluative as well as transferable value. These are the engineering questions that determine whether the framework produces better economic outcomes, not just better economic theory.

The levels are not sequential. Empirical validation and theoretical extension can proceed in parallel, and practical applications may precede complete theoretical understanding — just as bridge-building preceded the formal theory of elasticity.

## 16.8 Closing

This book has argued that economic decisions have geometric structure that scalar models cannot capture. The Bond Geodesic Equilibrium generalizes Nash equilibrium to the full decision manifold. Prospect theory's anomalies are geometric properties, not cognitive biases. Conservation laws distinguish transferable from evaluative dimensions, explaining why trade creates value even when no new goods are produced. Market failures are geometric pathologies — heuristic corruption, objective hijacking, local minima, gauge breaking — that co-occur and reinforce each other. The discount rate is the temporal curvature of the decision manifold, and the Stern-Nordhaus debate is a disagreement about this curvature. Trade follows geodesics on the multi-national manifold, and comparative advantage is a statement about curvature. Regulation constrains the manifold so that all geodesics are safe.

The framework is young. The empirical record so far is an in-sample calibration (16/16 aggregate targets at 2.70% MAE) and one failed registered test of cross-domain coupling (Section 16.1); it covers only a fraction of economic behavior. The open questions above define a research program that will take decades to complete.

But the central insight is already clear: *Homo economicus is not wrong because humans are irrational. It is incomplete because it computes on a projected subspace of the actual decision manifold.* The projection is the source of the anomalies, the paradoxes, and the persistent gap between economic theory and economic reality. The full manifold has been there all along. This book provides the vocabulary to describe it.

The economic map has been one-dimensional for too long. This book has drawn the other eight dimensions. Now the real work begins: measuring the curvature, testing the predictions, building the tools, and — eventually — navigating the full geometry of economic life.

> **MARIA'S COFFEE SHOP — EPILOGUE**
>
> *Maria Esperanza retires in 2050. She sells her coffee shop to Daniela, a former barista who grew up in the Mission District. The sale price — \$280,000 — captures the shop's monetary value. The transition captures much more.*
>
> *The sale agreement includes a five-year mentoring commitment from Maria to Daniela ($d_5$: trust transfer). The supplier relationship with Elena's roastery in Oakland passes to Daniela with a formal introduction and a shared lunch ($d_5$, $d_7$: relationship and identity continuity). The neighborhood knows Daniela — she has been behind the counter for six years — and the community gathering role continues without interruption ($d_6$: social continuity). The fair-wage policy, the ethical sourcing, the wheelchair-accessible entrance — all continue ($d_3$, $d_4$, $d_8$: institutional continuity).*
>
> *Maria's accountant sees a \$280,000 sale. Maria's geometric economist sees a nine-dimensional transition: \$280,000 on $d_1$ (conserved — Maria receives what Daniela pays), plus approximately 4.2 units of evaluative value preserved and transferred — trust, community, identity, legitimacy, epistemic continuity — that would have been destroyed if the shop had been sold to the highest bidder (a chain restaurant offering \$340,000 but proposing to demolish the interior and rename it).*
>
> *Maria took the lower offer. On $d_1$, she left \$60,000 on the table. On the full manifold, she chose the geodesic.*

The work begins here.

---

## References

Amari, S. (1998). "Natural Gradient Works Efficiently in Learning." *Neural Computation*, 10(2), 251–276.
Baron, J., and Spranca, M. (1997). "Protected Values." *Organizational Behavior and Human Decision Processes*, 70(1), 1–16.
Bond, A. H. (2026a). *Geometric Methods: Computational Modeling.* SJSU.
Bond, A. H. (2026b). *Geometric Ethics.* SJSU.
Bond, A. H. (2026c). *Geometric Reasoning.* SJSU.
Hurwicz, L. (1972). "On Informationally Decentralized Systems." *Decision and Organization*, 297–336.
Tetlock, P. E. (2003). "Thinking the Unthinkable: Sacred Values and Taboo Cognitions." *Trends in Cognitive Sciences*, 7(7), 320–324.
Villani, C. (2003). *Topics in Optimal Transportation.* AMS.
Banerjee, A. V., Duflo, E., Goldberg, N., Karlan, D., Osei, R., Parienté, W., Shapiro, J., Thuysbaert, B., and Udry, C. (2015). "A Multifaceted Program Causes Lasting Progress for the Very Poor." *Science*, 348(6236), 1260799.
Putnam, R. D. (2000). *Bowling Alone: The Collapse and Revival of American Community.* Simon & Schuster.
Helliwell, J. F. (2003). "How's Life? Combining Individual and National Variables to Explain Subjective Well-Being." *Economic Modelling*, 20(2), 331–360.
