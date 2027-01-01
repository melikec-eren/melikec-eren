## Melike Eren

Neuroscience researcher and physiotherapist. Most of my questions start in the clinic and end up, several weeks later, inside a public dataset that did not ask to be involved. 

What I keep returning to: microglia and the way they run their mitochondria, biological rhythms and what timing does to immunity, the glymphatic system and how the brain takes out the rubbish while we sleep, the blood brain barrier and the cells that hold it shut, exercise physiology, and neuroanatomy, which I read for pleasure and have stopped apologising for.

This account is where I take one small question, point it at open data, and then spend most of my time trying to break whatever answer comes out. Some of them survived that treatment and some did not, and both outcomes are written up at the same length. The analyses are mine, the datasets belong to everyone, and the mistakes stay in writing instead of quietly disappearing overnight.

### What is here

**[microglia-mitochondria](https://github.com/melikec-eren/microglia-mitochondria)** Microglia run their mitochondria on a clock. The respiratory chain genes peak together, about three hours ahead of *Dbp*, the clustering survives a single-batch control, and the same genes keep the same hour in astrocytes and in two independent organ atlases. The question that started the project, whether losing *Sall1* changes the mitochondrial programme, failed to replicate in two datasets and is written up as the negative it is. It was not the paper I had in mind, but the clock held.

**[microglia-evolution](https://github.com/melikec-eren/microglia-evolution)** The mitochondrial budget of microglia is largely conserved across mammals, and the primate difference I found is not microglial at all: it reappears in peripheral macrophages and in heart, kidney and liver, so it is a species difference wearing a microglia costume. Pinning that down took a sheep control, a rodent control and four organ atlases. Earlier in the same project an elegant evolutionary gradient turned out to be an artefact of matching genes by their symbols, which I only needed to learn once.

**[brain-cell-origin](https://github.com/melikec-eren/brain-cell-origin)** Embryonic origin does not decide how a brain cell spends its mitochondrial budget. One dataset said otherwise, but I had reached that grouping by rearranging it after the first version failed, so I wrote the test down in advance and ran it once on a fourth dataset. It did not confirm. The pre-registered test is the best thing in the repository, and it exists because I caught myself.

**[human-brain-mito-rhythms](https://github.com/melikec-eren/human-brain-mito-rhythms)** A gene-level circadian signal in human cortical mitochondria, 96 rhythmic genes where 44 were expected with their peaks clustered in the evening, evaporates under a permutation null that preserves the correlation between genes. The core clock genes sail through that same null with a mean F of 39.5 against a null mean of 1.0, so the negative is a real one rather than a blunt instrument. A per-gene test that ignored gene-gene correlation would have published this.

**[barrier-and-glymphatic](https://github.com/melikec-eren/barrier-and-glymphatic)** Astrocytes expressing their identity programme more strongly carry more mitochondrial investment, r = 0.604 after removing depth, pre-specified and confirmed, with capture quality hiding the effect rather than creating it. *Aqp4* turned out to be a label on that programme and nothing more. On the vascular side the barrier story did not hold: it rests on *Mfsd2a* alone, is absent in lung and does not replicate in a second cortex. Two of my own pre-specifications here set their thresholds against the wrong null, which is written up where I made it.

[brain-drug-rhythms](https://github.com/melikec-eren/brain-drug-rhythms) asks whether drug targets and drug transporters in the human brain vary with time of day, which is the claim chronopharmacology rests on, and finds that they do not: neither the efflux transporters, nor the solute carriers, nor the 3078 measured targets of approved drugs are more rhythmic than random gene sets of the same size, in 292 post-mortem cortical samples with a recorded hour of death. The clock genes in those same samples are strongly rhythmic, so the null result is a result rather than a failed measurement. One secondary pattern did survive and is reported as exploratory rather than confirmed: the peak times of the rhythmic drug targets are more clustered than chance once each gene is weighted by its amplitude, and that holds with the clock genes removed.

### How I work

**[mitoscore](https://github.com/melikec-eren/mitoscore)** The code underneath all five, pulled out into a small package with twenty-five tests: competitive gene-set scores, a null that keeps the correlation between genes instead of pretending genes are independent, and a power calculation meant to be run before a threshold is written down rather than after it fails. Each piece is there because it caught something I had got wrong, and the test I care about most plants a shared factor across a gene set and checks that the null widens in response.

Write the test down before looking, particularly when the first answer is the one I was hoping for. Compare like with like, paired gene by gene. Treat anything that appears in one dataset only as a hypothesis wearing a result's clothes. Keep a section in every repository for what I got wrong, which is usually the part worth reading and always the part that took longest.

Open questions from these analyses are tracked on a [public board](https://github.com/users/melikec-eren/projects/1).

### Elsewhere

[ORCID](https://orcid.org/0000-0001-8629-6145) · [Bluesky](https://bsky.app/profile/neurowithmelike.bsky.social)
