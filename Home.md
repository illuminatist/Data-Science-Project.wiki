Welcome to the Data-Science-Project wiki! This is for sharing ideas refereneces and resources regarding data science project.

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
1. <a name="ExplainOrderStats">Order statistics</a>
  * David & Nagaraja, Order statistics, Wiley
  * Arnold & Balakrishnan, Relations, bounds and approximations for order statistics, LNCS Springer

The goal is to find bounds on the higher order statistics of a given set of random variable preferably in a distribution-free manner. Bounds exist (Grumbel, Arnold & Groenvald, Hartley & David) under certain assumptions like independence or identical means and variances. [A]a explain how to compute such bounds (not necessarily tight) using bisection search method and shows its application to option pricing.
