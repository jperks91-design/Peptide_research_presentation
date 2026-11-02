# Peptides and cell signalling

This note supports Stage 2 of the presentation. It introduces general peptide biology; the mechanisms, clinical effects, and safety of individual substances require separate research.

## What is a peptide?

A peptide is a chain of **amino acids—the building blocks also used to make proteins**—joined by chemical links called **peptide bonds**.

Think of a peptide as a string of beads: each bead represents an amino acid, and each connection represents a peptide bond. Different amino acids have different chemical properties, so both the number of “beads” and their order matter. They influence the chain's shape and how it interacts with other molecules.

Peptides are generally shorter than proteins, although there is no universally strict dividing line. See [OpenStax, *Biology 2e*, §3.4: Proteins](https://openstax.org/books/biology-2e/pages/3-4-proteins) for background on amino acids, peptide bonds, and protein structure.

Peptides have many functions. Some act as chemical messengers, carrying signals between cells. **Oxytocin, for example, is a signalling peptide made of nine amino acids.** The examples below focus on signalling peptides. See [OpenStax, *Biology 2e*, §37.1: Types of Hormones](https://openstax.org/books/biology-2e/pages/37-1-types-of-hormones) for examples of peptide hormones.

### Visual examples

![Two amino acids join to form a peptide bond, with the resulting carbon–nitrogen bond highlighted in blue.](../presentation/assets/peptide-bond-formation.jpg)

*Peptide bond formation: two amino acids become linked by a peptide bond, with water released. The blue box highlights the new bond. This diagram adds chemical detail to the “beads and connections” analogy.*

![Bovine insulin shown as two chains of green circles representing amino acids, with separate disulfide bonds labelled S–S.](../presentation/assets/bovine-insulin-amino-acid-chains.jpg)

*Optional real-world example: bovine insulin has two peptide chains. Each green circle represents an amino acid, labelled with its three-letter abbreviation. Connections along each chain are peptide bonds; the labelled S–S connections are separate disulfide bonds that help stabilise the structure. This is a sequence diagram, not a picture of the molecule's folded shape.*

Both diagrams are reproduced unchanged from OpenStax, *Biology 2e*, §3.4 ([source text and captions](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66442/index.cnxml)). The source repository specifies **CC BY-NC-SA 4.0**. See the [asset credits and reuse terms](../presentation/assets/README.md) before reusing them.

## How can peptides communicate?

Some cells release peptides that act as chemical messengers. These messages can travel through the bloodstream to distant cells (**endocrine signalling**), act on nearby cells (**paracrine signalling**), or act on the cell that released them (**autocrine signalling**).

A cell can respond only if it has a suitable **receptor—a protein that recognises the peptide—and the internal pathways needed to respond**. The same peptide can produce different effects in different types of cells.

Responses may include changes in metabolism, the release of substances such as hormones, or changes in gene expression—which genes the cell uses to make proteins. These are possible responses, rather than a single pathway followed by every peptide.

### Signalling routes

![Comparison of chemical signalling routes: autocrine signals act on the releasing cell, paracrine signals act on nearby cells, and endocrine signals travel through the bloodstream to distant cells. A separate panel shows communication through gap junctions.](../presentation/assets/chemical-signalling-routes.jpg)

*Chemical signalling routes. The autocrine, paracrine, and endocrine panels illustrate the three routes described above. The diagram also includes gap junctions, a separate form of communication outside this paragraph's scope. These are general routes for chemical signals, not just peptides. For an introductory slide, the three relevant panels can be used with the image identified as adapted if cropped.*

Source: OpenStax, *Biology 2e*, [§9.1: Signaling Molecules and Cellular Receptors](https://openstax.org/books/biology-2e/pages/9-1-signaling-molecules-and-cellular-receptors). Reproduced unchanged from `09_01_01_fix.jpg`; the source repository specifies **CC BY-NC-SA 4.0**. See the [asset credits and reuse terms](../presentation/assets/README.md#chemical-signalling-routes).

### From receptor to response

```mermaid
flowchart TD
    A["Cell releases a signalling peptide"] --> B["Peptide reaches a cell with a suitable receptor"]
    B --> C["Peptide binds the receptor"]
    C --> D["Signalling pathways inside the cell are activated"]
    D --> E["Changes in metabolism"]
    D --> F["Release of substances"]
    D --> G["Changes in gene expression"]
```

*Simplified overview. The response depends on the peptide, receptor, and cell; not every response shown occurs.*

For background on receptors and cellular responses, see OpenStax, *Biology 2e*, [§37.2: How Hormones Work](https://openstax.org/books/biology-2e/pages/37-2-how-hormones-work) and [§9.3: Response to the Signal](https://openstax.org/books/biology-2e/pages/9-3-response-to-the-signal).

## Where do peptides bind?

Many extracellular peptide hormones bind to receptors on the **cell surface**. These peptides are often water-soluble and do not readily cross the fatty cell membrane on their own. Binding changes the receptor's activity and can initiate a signalling pathway inside the cell. The original peptide generally does not need to enter the cell for this to happen.

```mermaid
flowchart LR
    A["Peptide outside the cell"] --> B["Cell-surface receptor"]
    B --> C["Intracellular signalling"]
    C --> D["Change in cell activity"]
    C --> E["Signal can influence the nucleus"]
    E --> F["Gene expression may change"]
```

## How is the signal reduced or stopped?

Cells also have ways to control how strong a signal is and how long it lasts. In some pathways, activation can start processes that later reduce the same response. This is called **negative feedback**: part of the response acts to dampen the signalling pathway that produced it.

```mermaid
flowchart LR
    A["Peptide binds receptor"] --> B["Cell signalling begins"]
    B --> C["Cell response"]
    B --> D["In some pathways:<br/>feedback mechanisms activate"]
    D -->|"Dampens signalling"| B
```

Signals can also diminish when the peptide is removed or broken down, when a receptor becomes less responsive, or when processes inside the cell switch signalling molecules off. These are different ways of regulating a signal; they are not all necessarily negative feedback.

The precise mechanisms and timing depend on the peptide, receptor, and cell. Binding does not automatically trigger a separate shutdown message in every pathway, and a reduction in signalling does not necessarily stop every effect immediately.

## Which receptors?

There is no single receptor for all peptides. A peptide's target depends on its structure, and a cell's response depends on the receptors and signalling pathways it expresses. These are examples of natural signalling peptides:

| Peptide | Receptor | Receptor type and location | Example role |
| --- | --- | --- | --- |
| Insulin | Insulin receptor | Cell-surface receptor tyrosine kinase | Helps regulate how cells handle nutrients, including glucose. |
| GLP-1 | GLP-1 receptor | Cell-surface G protein-coupled receptor | Helps regulate insulin release and other responses. |
| Oxytocin | Oxytocin receptor | Cell-surface G protein-coupled receptor | Contributes to responses including uterine contractions and milk ejection. |

These examples do not establish the receptors, effects, or clinical evidence for the substances discussed later in the presentation. Assess each substance separately and identify uncertainty where its mechanism is not established.

## Nucleus and nucleolus

The **nucleus** is the compartment containing most of the cell's DNA. Signals initiated at the cell surface can influence gene expression in the nucleus without the original peptide entering it.

The **nucleolus** is a region inside the nucleus involved in producing components of ribosomes, which cells use to make proteins. It is not the usual initial binding site for an extracellular peptide hormone.

## How are peptides related to hormones?

*Peptide* describes a molecule's structure; *hormone* describes a signalling role. Some peptides are hormones, and insulin is an example of both. Not all peptides are hormones, and not all hormones are peptides: cortisol, for example, is a steroid hormone.

## Suggested slide sequence

1. **Structure:** show amino acids joined into a peptide chain.
2. **Communication:** show a cell releasing a signalling peptide and a target cell receiving it.
3. **Receptors:** show binding at the cell surface and signalling inside the cell.
4. **Response:** show possible changes in cell activity and gene expression, and explain how peptide hormones fit in.

**Transition:** “Peptides are not all the same. Their effects depend on their structure, where they go, their targets, and the cells they encounter.”

## References consulted

- OpenStax, *Biology 2e*, [§3.4: Proteins](https://openstax.org/books/biology-2e/pages/3-4-proteins). [Source text and figure captions reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66442/index.cnxml), 2 November 2026. Supports the explanation of amino acids, peptide bonds, sequence, and structure; provides the peptide-bond and bovine-insulin diagrams above.
- OpenStax, *Biology 2e*, [§37.1: Types of Hormones](https://openstax.org/books/biology-2e/pages/37-1-types-of-hormones). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66626/index.cnxml), 2 November 2026. Identifies oxytocin as a peptide hormone and provides examples of peptide hormones of different sizes.
- OpenStax, *Biology 2e*, [§9.1: Signaling Molecules and Cellular Receptors](https://openstax.org/books/biology-2e/pages/9-1-signaling-molecules-and-cellular-receptors). [Source text and figure caption reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66378/index.cnxml), 2 November 2026. Defines endocrine, paracrine, and autocrine signalling and provides the chemical-signalling-routes diagram.
- OpenStax, *Biology 2e*, [§37.2: How Hormones Work](https://openstax.org/books/biology-2e/pages/37-2-how-hormones-work). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66628/index.cnxml), 2 November 2026. Supports the explanation of receptor-dependent target-cell responses.
- OpenStax, *Biology 2e*, [§9.3: Response to the Signal](https://openstax.org/books/biology-2e/pages/9-3-response-to-the-signal). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66380/index.cnxml), 2 November 2026. Describes varied cellular responses, including changes in metabolism, protein synthesis, and gene expression.

## Starting points for references

These authoritative reference links are starting points for checking the biology above. They have not yet been accessed and reviewed for this project; check the relevant pages and add appropriate citations before using the material in a presentation.

- NCBI Gene: [INSR, insulin receptor](https://www.ncbi.nlm.nih.gov/gene/3643); [GLP1R, GLP-1 receptor](https://www.ncbi.nlm.nih.gov/gene/2740); [OXTR, oxytocin receptor](https://www.ncbi.nlm.nih.gov/gene/5021).
- National Human Genome Research Institute: [Nucleolus](https://www.genome.gov/genetics-glossary/Nucleolus).
- OpenStax, *Anatomy and Physiology 2e*: [Hormones](https://openstax.org/books/anatomy-and-physiology-2e/pages/17-2-hormones).
