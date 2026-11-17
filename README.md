# Enteric-Neuron-Subtypes-in-Proximal-Colon
This code was used to simulate ICC-smooth muscle-ENS dynamics that spontaneously generate CMCs in the proximal colon. Our model consists of ICCs modeled based on Imtiaz et al. (2002) "A theoretical model of slow wave regulation using voltage-dependent synthesis of inositol 1, 4, 5-trisphosphate," smooth muscle consisting of voltage and calcium dynamics, and three neuron populations: Calca IPANs, excitatory Chat+ neurons, and inhibitory Nos+ neurons. In our mechanism, ICCs produce ripple contractions that organize into aboral to oral waves. These ripples influence the smooth muscle via gap junctions. As the ripples grow in amplitude, the smooth muscle stretches more resulting in IPAN activation. The IPANs inhibit the tonically active Nos+ neurons. Inhibition of the Nos+ neurons lifts inhibition from the Chat+ neurons. The Chat+ neurons cause further muscle contraction and ICC disruption. The increased muscle activity results in a positive feedback loop between the smooth muscle and ENS that produces a CMC. Adaptation in the IPAN eventually ends the CMC and the cycle repeats.

There are two files: one for simulating a chain of units for both VEH and DSS trials (Figures_5_and_7) and one for simulating a single unit over a 2-parameter sweep of neuron thresholds (Figure_8).

The Figures_5_and_7 notebook produces the following:
  > from the baseline model simulations:
  > >  (5B) a heat map for the calcium activity in the smooth muscle across two CMCs and the corresponding ICC activity at different points in the CMC cycle
>   > 
  > >  (5C) activity traces of the three neuron subtypes across two CMCs
>   > 
  > >  (5D) IPAN activity prior to CMC activation
  
  > from the VEH and DSS comparisons:
  > >  (7A) activity traces of three neuron subtypes for VEH and DSS
>   > 
  > >  (7B) heat maps for calcium activity in the smooth muscle across two CMCs (equivalent of 5B for VEH and DSS)
>   > 
  > >  (7C) bar graphs for CMC frequency, interval, and duration statistics
>   > 
  > > (7D) ICC sample traces for VEH and DSS

From figure 5, our model demonstrates that the proposed cell models, do indeed produce CMCs as we expect. In particular, 5B shows the CMC generation cycle. 5C shows the ICCs organizing before a CMC, being disrupted during the CMC, and then reorganizing before the next CMC. 5D shows the IPAN activity gradually increasing as the ICC ripples increase in amplitude.

From figure 7, we see that altering cell properties (namely the Chat+ and Nos+ activation thresholds) predicts the CMC effects that we observe in lab experiments using DSS to disrupt colon motility in mice. 7A shows how DSS disrupts neuron activity in the model. 7B shows how DSS affects CMCs in the model. The statistics in 7C show that DSS decreases CMC frequency and interval while increasing CMC duration. Additionally, the relative variability in statistics is higher for DSS measurements. Lastly, 7D shows that ICC frequency is higher in DSS simulations (in which the Nos+ activity has been lowered).

The Figure_8 notebook produces the following:
  > (8A) heat map for mean CMC duration, interval, and period at different Chat+ and Nos+ thresholds
> 
  > (8B) heat map for total variation of CMC duration, interval, and period at different Chat+ and Nos+ thresholds
> 
  > (8C) distribution for CMC duration, interval, and period for VEH and DSS parameters

Figure 8A provides a wider range of predictions beyond just the VEH and DSS conditions. In particular, we notice that Nos+ disruption has a larger effect than Chat+ disruption (i.e. changes in the Nos+ threshold/x-axis produce larger changes in CMC stats than changes in the Chat+ threshold/y-axis). This is because the Chat+ activity depends directly on the Nos+ neurons deactivating. Furthermore, larger Chat+ thresholds and smaller Nos+ thresholds (upper left of plots) result in no CMCs with the muscle permanently relaxed while smaller Chat+ thresholds and larger Nos+ thresholds (bottom right of plots) result in no CMCs with the muscle permanently contracted. Figure 8B shows higher variability at the boundaries of the region where CMCs occur. 8C emphasize the higher relative variance for DSS measurements and the DSS effects seen in figure 7C.
