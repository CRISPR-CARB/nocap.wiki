Technical noise model motivated by the SERGIO [paper](https://doi.org/10.1016/j.cels.2020.08.003) 

Let the expression level for a cell sample $C$ and gene $i$ be given by $X^C_i$.

Gene expression outliers for a given cell sample: 

$$ X^c_{i} \sim  X \cdot f^O \cdot I^O + (1 - I^O) \cdot X \\ $$ 
$$ I^O \sim \text{Bernoulli}(\pi^O) \\ $$
$$ f^O \sim \text{LogNormal}(\mu^O, \sigma^O) \\ $$

Gene expression library size effect for a given cell sample:


