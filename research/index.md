---
title: Research
nav:
  order: 1
  tooltip: High-level research overview
---

# {% include icon.html icon="fa-solid fa-microscope" %}Research


The core goal of our group is to **make internal representations and reasoning of machine-learned models transparent**. The main motivation here is twofold. First, we would like to have **control:** Modern models deal with increasingly complex reasoning and tasks, such as image and video generation or reasoning over multimodal input. We - as humans - need to make sure that these models do not fail unexpectedly, do the right thing for the right reasons, and do no harm. Examples of such issues are image generation models failing to generate multiple complex objects at once or creating NSFW output, or large vision language models generating text that propagates harmful biases or hallucinate in reasoning or answer. We build new methodology to *understand*. *explain*, and *steer* their reasoning. Second, we would like to **gain new knowledge**: Nobel-prize winning models in science, such as AlphaFold, and foundation models in genomics ingest enourmous amounts of data enabling new, unprecedented breakthroughs. A key question is *which learned information or reasoning* enabled these breakthroughs. We build methods to *extract scientific insights* from these models that could help improve our understanding of health and disease.

{% include section.html %}

{% capture text %}


**Explicit Representations** are a cornerstone of our work. We develop the methods to translate foundation-scale models into inherently interpretable models, where internal representations are represented by *human-interpretable*, and *intervenable* features. Such features could be *concepts*, i.e., objects, parts, attributes, or physical properties. Our specific goals here are to *preserve the performance* of the underlying large-scale model, be applicable to diverse tasks, and enable more *human-interpretable* explanations. Our recent Concept Foundation Models are an example of those, where we enable concept-based descriptions and interventions for language-aligned vision foundation models. Given the success of these lines of models, we currently explore similar concept-based representations for 3D worlds, to improve planning and navigation, and biomedical foundation models, to gain better understanding of diseases such as cancer. Moreover, we explore visual tokens explicitly encoding semantically meaningful regions, facilitating more interpretable and efficient tokenization.

:page_facing_up: Wittenmayer, K, Rao, S, Parchami-Araghi, A, Schiele, B, Fischer, J, ***CFM: Language-aligned Concept Foundation Model for Vision*** ECCV 2026. \[[Article](https://arxiv.org/abs/2601.13798)\] \[[code](https://github.com/kawi19/Insight)\] \[[demo](https://concept-foundation-model.mpi-inf.mpg.de/)\]

:page_facing_up: Pham, N, Wewer, C, Schiele, B, Fischer, J\*, Lenssen, JE\*, ***TrackTok: Object-Centric Video Tokenization with Semantically Persistent Tokens*** NeurIPS 2026. \[[preprint](https://arxiv.org/abs/2610.33857v1)\] \[[project page](https://phamleyennhi.github.io/tracktok/)\]\
\*equal contribution

{% endcapture %}

{%
  include feature.html
  image="images/cfm.png"
  title="Explicit Representations"
  text=text
%}

{% include section.html %}

{% capture text %}



**Theoretical Guarantees for Explanations** are essential grounds for human trust. We work on theoretical frameworks that *certify robustness and uncertainty* of explanations including mechanistic circuits, concept-based representation layer, and attributions. An important aspect here is *efficiency and scale* of these frameworks, as they should be applicable to existing and newly developed explanation and intervention approaches, for example on vision foundation models or large vision language models, ideally translating into practical benefits.
Examples of such works include our certification of mechanistic circuits for stability against input perturbations, which provide strong formal guarantees that, if abstaining from unstable circuit parts, improve performance on out-of-distribution data. We further developed new theory for such certifications, which allow to certify for *semantic* rather than adversarial perturbations in the input. In relation to our work on explicit representations, we also developed concept-based vision models in which we can *faithfully* trace the exact contribution from input to an internally represented concept, and from this concept to the output.


:page_facing_up: Anani, A, Lorenz, T, Schiele, B, Fritz, M\*, Fischer, J\*, ***Certified Circuits: Stability Guarantees for Mechanistic Circuits*** ICML 2026. \[[preprint](https://arxiv.org/abs/2602.22968)\] \[[project page](https://alaaanani.github.io/certified-circuits)\]\
\*equal contribution

:page_facing_up: Parchami-Araghi, A, Rao, S, Fischer, J\*, Schiele, B\*, ***FaCT: Faithful Concept Traces for Explaining Neural Network Decisions*** accepted at NeurIPS 2025. (24.5% acceptence rate) \[[PDF](https://papers.nips.cc/paper_files/paper/2025/file/b115c688cbc8c3402f56b26333c7c53a-Paper-Conference.pdf)\] \[[code](https://github.com/m-parchami/FaCT)\]\
\*equal contribution

:memo: Niazi, D, Anani, A, Schiele, B, Fischer, J, ***Randomized Manifold Smoothing for Formal Robustness to Semantic Perturbations*** preprint: arXiv:2611.36126, 2026. \[[preprint](https://arxiv.org/pdf/2611.36126)\]

{% endcapture %}

{%
  include feature.html
  image="images/manifoldsmooth.png"
  title="Theoretical Guarantees for Explanations"
  text=text
%}



{% include section.html %}

{% capture text %}

**Understanding and Steering Generative Models** is a third pillar of our work. The underlying models we consider here are diffusion and flow-based, which behave different to the vision language models or foundation models investigated above. Yet, they play an important role for different tasks such as generating images, videos, or as world models and come with their own set of problems. We are interested in *understanding* what these models encode and derive effective *test-time solutions* based on the gained knowledge, improving editing or tackling problems such as compositional instability. Further, we aim to *steer* diffusion models to prevent harmful generations, such as violent or nude images. In our work on prompt-conditioned interventions we wanted to understand when concepts emerge during generation and show that such knowledge can be directly used to improve image editing. In Steering Fields, which extend the poular steering vectors to entire vector fields underlying flow models, we improve the safety of image generation and show excellent image editing capabilities. Besides, we are actively investigating also how such approaches can benefit science, such as safer or more targeted generation of molecules.


:page_facing_up: Facchiano, S, Lenssen, JE, Schiele, B, Stammer, W, Galasso, F\*, Fischer, J\*, ***Steering Fields: Adaptive Vector Fields for Safe Image Generation and Beyond*** NeurIPS 2026. \[[preprint](https://arxiv.org/abs/2609.39573)\] \[[project page](https://simonefacchiano.github.io/steeringfields-projectpage/)\]\
\*equal contribution

:page_facing_up: Görgün, A‡, Sammani, F‡, Deligiannis, N, Schiele, B, Fischer, J, ***Temporal Concept Dynamics In Diffusion Models Via Prompt-Conditioned Interventions*** ICLR 2026. \[[preprint](https://arxiv.org/pdf/2512.08486)\] \[[project page](https://adagorgun.github.io/PCI-Project/)\]\
‡equal contribution


{% endcapture %}

{%
  include feature.html
  image="images/steeringfields.png"
  title="Understanding and Steering Generative Models"
  text=text
%}

{% include section.html %}


