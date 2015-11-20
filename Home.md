# (Heuristic) All Pairs Shortest Path
This is the Wiki page for my implementation of APSP that uses a learning heuristic for approximating subgraphs with similar shortest paths to their respective original graphs.

## Results to report
For the learning model:
* Cross validation results (R^2, Average error, etc...)
* Plot of regression error (y_pred vs y_label)

For the graph search:
* Average % of edges pruned
* Max % edges pruned
* Average percent error
* Max % error
* Bin the results to produce plots of percent error, for each test vector, find percent error, bin by [<2.5%, <5%, <7.5%,<10%,>=10%]
* Plot distribution

Try to increase the Importance Threshold _T_ and measure corresponding drop.
