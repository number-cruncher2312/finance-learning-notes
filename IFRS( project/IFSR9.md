## Lifetime PD

- Lifetime PD has a very long horizon
- So much so that even if your PD is reasonable, say 2%, taken over a lifetime, it can balloon to 30%   


## Staging

- Stage 1: No significant risk increase (12 month ECL)
    - no SICR (Significant Increase in Credit Risk)
    - Measure ECL wrt default events that can happen in the next 12 months
- Stage 2: Significant increase in risk, but no default yet (Lifetime ECL)
    - Risk has deteriorated so much that  the next 12 months alone are no longer appropriate
    - So lifetime
- Stage 3: Defaulting or Defaulted, credit impaired (Lifetime ECL)
    - Recovery basically, how much they can get back over a lifetime

### Why doesnt every loan get lifetime ECL?

- Imagine a borrower with 2% annual PD, over one year, this risk is fairly small, but over 20 years? Much larger
- This would lead to an overly conservative view, with provisions being much larger than they are needed in practice, even when the credit has not deteriorated
- Staging gives a mechanism to account for credit deterioration

## LGD
- We need LGD for this, but its very hard to model
- So we mostly use Assumed LGD based on external studies, existence of collateral and/or its type , secured/unsecured loan, etc.


## EAD


- How much money is exposed when a default occurs
- We know this, but the interesting thing here is how revolving facilities like credit cards change this
- Suppose you've taken a car loan, you make payments till you have 5 lakhs due, but then default. EAD is, at that point, 5 lakhs. Simple
- But say you've taken a credit card with a 10 Lakh limit. You have spent 5 lakh.. but you know you're going to default, so you think 'might as well' and spend 4.8 lakh more, the EAD is NOT 5 lakh, it is now 9.8 Lakh
- But you also cant assume the person will go on a crazy spending spree. some people would, and some people would minimise it as they dont want a bad credit score, some would only buy essentials, and so on.
- This is where CCF, or Credit Conversion Factor come in

EAD=Current Drawn Balance+CCF×Undrawn Amount
- for example, if CCF in the earlier case was 50%, the EAD is 5 lakh, plus 50% of the undrawn balance of 5 lakh, so a total of 7.5 lakh
- The intuition is: "Historically, when borrowers eventually default, how much of their unused credit do they tend to consume before default?"

- For a fully drawn term loan:
    - Undrawn=0
    - So, EAD≈outstanding balance


    Expected Loss=PD×LGD×EAD



## Discounting
- Thing is, this loss is not necessarily gonna happen today, you have to take PVs and FVs into account, using a discount rate of r
- ₹5,000 received/paid ten years from now is economically less significant today than ₹5,000 today.

- Discounting is not exclusive to lifetime ECL.


- The difference is simply that lifetime ECL can contain expected losses much further into the future, so the discounting effect can become much more material.