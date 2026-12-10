# CONNECTIFY — Question Bank (generator-based)
Every practice session has **10 questions**. Six practice types x 3 levels (Easy, Medium, Hard) are generated in `index.html` (`GEN`, `symPool`, `genSession`) from fixed templates, and answers are computed by the same evaluator the Expression Builder uses, so they are never typed by hand.
| Type | Easy | Medium | Hard |
|---|---|---|---|
| Connective Identification | one connective in a sentence | with negated parts | main connective of 2-3 letter expressions |
| Symbol Recognition | name <-> symbol | reading / property -> name | property -> symbol, symbol -> reading |
| English-to-Symbolic | single connective | one negated part | grouped expressions with p, q, r |
| Symbolic-to-English | same forms, reversed | same | same |
| Expression Construction | build with symbol keys (equivalent forms accepted) | | |
| Truth-Value Evaluation | one connective | one negation + connective | 3 letters with parentheses |
Answers and explanations are shown on the results page, not immediately after each submit.
