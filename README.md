## Melike Eren

Neuroscience researcher and physiotherapist. Most of my questions start in the clinic and end up, several weeks later, inside a public dataset that did not ask to be involved. 

What I keep returning to: microglia and the way they run their mitochondria, biological rhythms and what timing does to immunity, the glymphatic system and how the brain takes out the rubbish while we sleep, the blood brain barrier and the cells that hold it shut, exercise physiology, and neuroanatomy, which I read for pleasure and have stopped apologising for.

This account is where I take one small question, point it at open data, and then spend most of my time trying to break whatever answer comes out. So far I have broken rather more of my own hypotheses than anyone else's, which I am assured is the point. The analyses are mine, the datasets belong to everyone, and the mistakes stay in writing instead of quietly disappearing overnight.

### What is here

**[microglia-mitochondria](https://github.com/melikec-eren/microglia-mitochondria)** Do microglia run their mitochondria on a clock? They do. The respiratory chain genes peak together, about three hours ahead of *Dbp*, the clustering survives a single-batch control, and the same genes keep the same hour in astrocytes and in two independent organ atlases. The question that actually started the project, whether losing *Sall1* changes the mitochondrial programme, failed to replicate in two datasets and is written up as the negative it is. It was not the paper I had in mind.

**[microglia-evolution](https://github.com/melikec-eren/microglia-evolution)** Is the mitochondrial budget of microglia conserved across species? Largely yes. The primate difference I was briefly delighted by is not microglial at all: it shows up in peripheral macrophages, and in heart, kidney and liver, so it is a species difference in a microglia costume. Earlier in the same project an elegant evolutionary gradient turned out to be an artefact of matching genes by their symbols. I only needed to learn that one once.

**[brain-cell-origin](https://github.com/melikec-eren/brain-cell-origin)** Does embryonic origin decide how a brain cell spends its mitochondrial budget? No. One dataset said yes, but I had reached that grouping by rearranging it after the first version failed, which is the recipe for exactly the result I got. So I wrote the test down in advance and ran it once on a fourth dataset. It did not confirm. The pre-registered test is the best thing in the repository, and it exists because I caught myself.

**[human-brain-mito-rhythms](https://github.com/melikec-eren/human-brain-mito-rhythms)** Do mitochondrial genes cycle over the day in the human cortex? Not in a way this design can show. The pre-specified prediction failed, and the gene-level signal that looked convincing, 96 rhythmic genes where 44 were expected and their peaks clustered in the evening, did not survive a permutation null that keeps the correlation between genes. The clock genes sail through that same null, so the negative is a real one rather than a blunt instrument.

**[barrier-and-glymphatic](https://github.com/melikec-eren/barrier-and-glymphatic)** Is holding the blood-brain barrier shut expensive? In brain endothelium the answer looked like yes, until taking the barrier score apart showed it resting on Mfsd2a alone, with the tight junctions contributing nothing. It is absent in lung and fails to replicate in a second cortex. The glymphatic half went the other way: Aqp4-high astrocytes really do carry more mitochondria, but a fifty-gene module of plain astrocyte identity explains all of it and leaves Aqp4 at zero. Two of my own pre-specifications in this repository set their thresholds against the wrong null, which is written up where I made it rather than quietly fixed.

### How I work

Write the test down before looking, particularly when the first answer is the one I was hoping for. Compare like with like, paired gene by gene. Treat anything that appears in one dataset only as a hypothesis wearing a result's clothes. Keep a section in every repository for what I got wrong, which is usually the part worth reading and always the part that took longest.

Open questions from these analyses are tracked on a [public board](https://github.com/users/melikec-eren/projects/1).

### Elsewhere

[ORCID](https://orcid.org/0000-0001-8629-6145) · [Bluesky](https://bsky.app/profile/neurowithmelike.bsky.social)
