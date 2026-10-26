# The Role of ATP and Ion Activity in the Emergence of Epileptiform Activity (PYTHON)

<p>
  <strong>Authors:</strong>
  Guillaume Girier<sup>1</sup>,
  Piotr Suffczynski<sup>2</sup>,
  Ko Matsui<sup>3,4</sup>,
  Jan Kudláček<sup>5</sup>,
  Anna Svobodová<sup>5,6</sup>,
  Přemysl Jiruška<sup>5</sup>,
  Jaroslav Hlinka<sup>1,7</sup>,
  and Helmut Schmidt<sup>1</sup>
</p>

<p>
  <sup>1</sup> Department of Complex Systems, Institute of Computer Science of the Czech Academy of Sciences, Prague, Czech Republic<br/>
  <sup>2</sup> Department of Biomedical Physics, Faculty of Physics, University of Warsaw, Warsaw, Poland<br/>
  <sup>3</sup> Super-network Brain Physiology, Graduate School of Life Sciences, Tohoku University, Sendai, Japan<br/>
  <sup>4</sup> Super-network Brain Physiology, Graduate School of Medicine, Tohoku University, Sendai, Japan<br/>
  <sup>5</sup> Department of Physiology, Second Faculty of Medicine, Charles University, Prague, Czech Republic<br/>
  <sup>6</sup> Department of Circuit Theory, Faculty of Electrical Engineering, Czech Technical University, Prague, Czech Republic<br/>
  <sup>7</sup> National Institute of Mental Health, Klecany, Czech Republic
</p>


Contact : guillaumegirier@gmail.com

## Abstract :

Epilepsy is characterized by spontaneous episodes of excessive neuronal activity that can take different forms, including brief recurrent seizures, prolonged seizure states, and sustained depolarization. What determines which of these states emerges remains unclear. Here, we used computational simulations to examine how ATP-dependent Na+/K+-ATPase activity and astrocytic potassium buffering contribute to these state transitions. The simulations were constrained using previously published electrophysiological recordings and neuronal ATP-sensitive fluorescence measurements. Reducing ATP production prolonged seizure-like activity, whereas reducing astrocytic potassium clearance promoted extracellular potassium accumulation and ultimately drove the system into a sustained depolarized state. Changes in neuronal excitability further influenced whether seizure-like activity emerged under near-physiological extracellular potassium conditions. These results suggest that metabolic limitation, potassium-clearance failure, and neuronal excitability make distinct contributions to transitions between epileptic states.

## Model :

In this study, we developed an extension of the Epileptor-2 framework [1, 2] by incorporating ATP-dependent energetic constraints on Na-K pump dynamics, together with astrocytic potassium buffering.
We examined how these mechanisms, together with neuronal excitability thresholds, jointly shape seizure dynamics and their transitions between distinct regimes.

<p align="center">
  <img src="Model-Figure/Fig0.png" alt="Extended Epileptor-2 Model Schematic" width="750"/>
</p>

<p align="justify">
  <strong>Figure 1.</strong>
  Schematic representation of extended Epileptor-2 dynamics under homeostatic and epileptiform conditions.
  Under homeostatic conditions, extracellular potassium concentration is maintained at
  <em>K</em><sub>bath</sub> = 3 mM, keeping the model in a resting state, with balanced ion exchange
  between the neuron, the extracellular space (ECS), and the bath via the Na<sup>+</sup>/K<sup>+</sup>-ATPase
  (NKA) and K<sup>+</sup> glial buffering.
  Under epileptiform conditions,
  (1) an increase in bath potassium concentration (<em>K</em><sub>bath</sub>), mimicking the
  <em>in vitro</em> protocol, raises extracellular potassium;
  (2) this depolarizes the membrane potential (<em>V</em>) and reduces the slow permittivity variable
  (<em>x</em><sub>D</sub>);
  (3) the resulting firing-rate-dependent ion transfers drive an accumulation of intracellular sodium
  ([Na<sup>+</sup>]<sub>i</sub>) and extracellular potassium ([K<sup>+</sup>]<sub>o</sub>);
  (4) this triggers increased NKA activity, which compensates for the ion imbalance at the cost of
  depleting the available ATP pool.
  Together, these mechanisms generate periodic seizure-like events (SLEs) in the model.
</p>

## Repository organization :

In this github, each notebook is made to reproduce one (sub-)figure of the article.

Please, note that we do not provide experimental data in this repository. 
The previously acquired <i>in vivo</i> an <i>in vitro</i>-related experimental data used in this study are available from Premysl Jiruska upon reasonable request (jiruskapremysl@gmail.com).
The previously acquired ATP-related experimental data used in this study are available from Ko Matsui upon reasonable request (matsui@tohoku.ac.jp).

## Prerequisites :

Python : v. 3.12.4

Numpy : v. 1.26.0

Matplolib : v. 3.9.2

Scipy : v. 1.13.1

Numba	: v. 0.59.1

Plotly :	v. 5.24.1

## AI-assisted refactoring :

The core code was entirely handcrafted. Claude AI (Anthropic) was used to improve code readability and apply optimizations, without altering the original logic.

## Bibliography :

[1] Chizhov AV, Zefirov AV, Amakhin DV, Smirnova EY, Zaitsev AV (2018) Minimal model of interictal and ictal discharges “Epileptor-2”. PLOS Computational Biology 14(5): e1006186. https://doi.org/10.1371/journal.pcbi.1006186

[2] Guillaume Girier, Isa Dallmer-Zerbe, Jan Chvojka, Jan Kudlacek, Premysl Jiruska, Jaroslav Hlinka, and Helmut Schmidt. Ion dynamics underlying the seizure delay effect of low-frequency electricalstimulation. PLOS Computational Biology, 21(12):e1013838, 2025. doi: 10.1371/journal.pcbi.1013838

## License :

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>. 

