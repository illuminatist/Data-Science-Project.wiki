Welcome to the Data-Science-Project wiki! This is for sharing ideas references and resources regarding data science project.

Like I said this is area I wanted to read for sometime now and am as much a beginner as you are. Lets start by looking into some models and the underlying optimization (leaving out proofs and technical details) and the pick some areas of application. I quickly picked a few papers and made the below list.  
 * Let us spend a week (until 31Jan) preparing the list with all relevant material we can find. 
 * The following week (1-7Feb) refine, prune and choose a few of them for a thorough reading and focus on them in the weeks following that. 
 * Our target in about two months should be a fair understanding of a paper from the field by a quick reading.

## Optimization and statistics 
A. A whole list of papers from [DB's robust optimization](http://www.mit.edu/~dbertsim/papers.html#Robust).
 * Overview papers like this would be best starters: Robust and Data-Driven Optimization: Modern Decision-Making Under Uncertainty.
 * Specific applications like that of [KN's](http://people.sutd.edu.sg/~natarajan_karthik/?page_id=2) or [IP's](http://faculty.insead.edu/ioana-popescu/) (both his students)
  * [Theory papers to get the broad idea](#ExplainOrderStats): 
    1. Tight Bounds on Expected Order Statistics
    1. Probabilistic Combinatorial Optimization: Moments, SDP, And Asymptotic Bounds
    1. Optimal Inequalities in Probability Theory: A Convex Optimization Approach
    1. An SDP Approach to Optimal Moment Bounds for Convex Classes of Distributions 
  * and applications to see how they are used:
    1. On Theoretical and Empirical Aspects of Marginal Distribution Choice Models 
    1. Beyond Risk: Ambiguity in Supply Chains 
    1. A Data-Driven Heuristic for Inventory Models with Incomplete Demand Information using Robust Partitioning 
    1. Robustness to Dependency in Portfolio Optimization Using Overlapping Marginals

B. TODO

## Fx modeling
* TODO

## Quick summaries
### <a name="ExplainOrderStats">Order statistics</a>
  * David & Nagaraja, Order statistics, Wiley
  * Arnold & Balakrishnan, Relations, bounds and approximations for order statistics, LNCS Springer

The goal is to find bounds on the higher order statistics of a given set of random variables preferably in a distribution-free manner. Bounds exist (Grumbel, Arnold & Groenvald, Hartley & David) under certain assumptions like independence or identical means and variances. [Aa] explains how to compute such bounds (not necessarily tight) using bisection search method and shows its application to option pricing.

[Ab], that improves upon [Ac], takes a 0-1 optimization problem where each variable takes either 0 or 1. The coefficients of the objective are stochastic and we wish to find the expected value of the maximum value of the objective. The uncertainty in the coefficients are known only through the moments of their marginal distributions. Like the expected value or variances of their coefficients. The coefficients could be dependent and the set of feasible (or permissible) joint distributions that lead to these marginals is not uniquely determined, however, if the coefficients were independent, that could have been uniquely determined. Meaning the set has cardinality greater than one unless independent: (*Note that this model does not assume that objective coeﬃcients are independently distributed, and hence _$\theta$(joint distribution set)_ is not uniquely speciﬁed (sec1.1,pg2)*). The problem is fairly common in probabilistic combinatorial optimization:
  * J. M. Steele, Probability Theory and Combinatorial Optimization, SIAM Series in Applied Math.

and has been applied to problems like linear assignment, longest path, etc. It also shows numerical example of project management. Reference 18 in [Ab] might have further example for its applications.

### Summary: Robust and Data Driven Optimization
The author talks about linear optimization problem that account for uncertainty in coefficient for making decisions. **Reason:** Most of the coefficients are forecasted values which come with some amount of uncertainty(different from risk). Therefore solving the optimization problem for the scenario where all the  coefficients assume their worst value would be a more conservative approach. **Robust Optimization** Some where in the middle of nominal and conservative strategy, provides optimal solution even if certain percent of the coefficients assume their worst values. A more pragmatic alternative is to consider the ellipsoidal regions of uncertainty leading to an SOCP or polyhedral regions where it remains an LP.

The following give an overview of the solving techniques:
1. Introduction to stochastic programming, Birge and Louveaux, Springer and
2. Stochastic linear programming: Models, theory and computation, Kall and Mayer, Springer.

Author provides a framework to apply robust optimization which is computationally tractable (remains LP rather than becoming SOCP). This framework  is based on **strong duality** of linear programming.
Some example problem domain: **Portfolio Management**, **Inventory Management**, **Capital Allocation**(Binary Programming Problem).

Author also talks about Dynamic Decision Decision making under uncertainty. Talks about some multi-stage stochastic models which are used for making dynamic decisions but have to consider all the circumstances making the problem intractable. There are errors in estimation at one stage that could propagate to the next, therefore the problem addressed is not the true problem.

Author provides a tractable framework for dynamic decision making,  which provides deeper insights by considering uncertainty and also incorporate additional information received by the decision maker with time.

Look back options http://www.investopedia.com/terms/l/lookbackoption.asp

### Application to *Choice modeling*
Choice models involve building the hierarchical structure of a given set of choices and fit a model that faithfully represents the underlying distribution of social choice. Parameters are fit to data collected from social experiments. Multinomial logit and mixed logit (Logits) (by McFadden et al) are fairly standard choice models. Hetrogeneity estimation model (HEM) by (Evgeniou et al) is much more recent. Marginal distribution model (MDM) by (Natarajan et al) is yet another alternative.

+ [Logits and Probits](http://eml.berkeley.edu/~train/distant.html)
+ HEM: A Convex Optimization Approach to Modeling Consumer Heterogeneity in Conjoint Estimation
+ MDM: On Theoretical and Empirical Aspects of Marginal Distribution Choice Models

### Application to *Option pricing*
Bounding risks and evaluating options, possibly in a multi-stage approach.
