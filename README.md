# rectified-flow-ot

# Rectified Flow & Optimal Transport

Reproduction numérique de résultats clés de :

> *On the Relation between Rectified Flows and Optimal Transport*  
> Hertrich, Chambolle, Delon ; NeurIPS 2025

## Notebooks

**1. `rectified_flow_gaussian.ipynb`**  
Exploration du Théorème 3 dans le cas gaussien :
- Champ de vitesse exact (eq. 5)
- Trajectoires droites vs courbées selon la géométrie de Σ0, Σ1
- Constante de Lipschitz et erreur de discrétisation

**2. `rectified_flow_counterexamples.ipynb`**  
Contre-exemples de la Section 4 et rectification lissée :
- Construction des deux couplages sur support déconnecté
- Démonstration que loss ≈ 0 n'implique pas l'optimalité
- Rectification lissée (Section 5) : convergence selon le niveau de bruit c


## Contexte

Ces notebooks explorent la question théorique : quels chemins (αt, βt) rendent le transport plus
facile à apprendre et à intégrer numériquement ?