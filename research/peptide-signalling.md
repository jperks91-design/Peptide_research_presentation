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

Many peptide hormones are water-soluble and do not readily cross the cell's fatty membrane. Instead, they bind to specific **receptors on the cell surface**. A receptor is a protein that recognises a signal and initiates a response.

Binding changes the receptor's shape or activity, passing the message into the cell. The peptide generally does not need to enter the cell itself.

Inside the cell, the message may travel through a chain of protein activations or through **second messengers**, such as cyclic AMP (**cAMP**) or calcium ions (**Ca²⁺**). The hormone is the **first messenger**; a second messenger carries or amplifies its signal inside the cell. Different receptors use different pathways, and not every peptide pathway uses cAMP.

These pathways can change:

- **Metabolism:** how the cell uses or stores nutrients.
- **Secretion:** what substances the cell releases.
- **Gene expression:** which genes the cell uses to make proteins.

**A peptide does not usually need to enter the nucleus to influence it.** Signals starting at the cell surface can activate proteins that regulate gene expression.

For comparison, steroid hormones such as testosterone are generally fat-soluble, allowing them to cross the membrane and bind to receptors inside the cell. These are usual patterns; hormone classification is based on chemical structure, rather than receptor location alone. For example, adrenaline acts at cell-surface receptors but is not a peptide, and thyroid hormones act through intracellular receptors but are not steroids.

```mermaid
flowchart LR
    A["Peptide outside the cell<br/>First messenger"] --> B["Binds a cell-surface receptor"]
    B --> C["Protein activation and/or<br/>second messengers inside the cell"]
    C --> D["Changes in metabolism or secretion"]
    C --> E["Proteins that regulate genes are activated"]
    E --> F["Gene expression can change in the nucleus"]
```

*Simplified overview. The message can reach the nucleus without the original peptide entering it; the pathways and responses depend on the receptor and cell.*

### A closer look at a cell-surface receptor

![Four panels show a signal binding outside a cell, receptor activation across the membrane, addition of phosphate groups inside the cell, and activation of relay proteins that produce cellular responses.](../presentation/assets/cell-surface-receptor-activation.png)

*One example: a receptor tyrosine kinase. The red signal molecules bind outside the membrane; the receptor activates purple relay proteins inside. The yellow P symbols represent phosphate groups added during activation. This illustration shows a pathway involving ligand-induced receptor pairing; it is not a step-by-step depiction of insulin receptor activation or a pathway shared by every peptide.*

Source: OpenStax, *Biology 2e*, [§9.1: Signaling Molecules and Cellular Receptors](https://openstax.org/books/biology-2e/pages/9-1-signaling-molecules-and-cellular-receptors). Credit: Rao, A., Ryan, K., Tag, A., Fletcher, S. and Hawkins, A., Department of Biology, Texas A&M University. Reproduced unchanged; see [asset credits and reuse terms](../presentation/assets/README.md#cell-surface-receptor-activation).

For background on second messengers and intracellular signalling, see [§9.2: Propagation of the Signal](https://openstax.org/books/biology-2e/pages/9-2-propagation-of-the-signal) and [§37.2: How Hormones Work](https://openstax.org/books/biology-2e/pages/37-2-how-hormones-work).

## How is the signal reduced or stopped?

The body controls signalling at several levels:

- **Hormone release can decrease** when the original stimulus falls.
- **Receptors can become less responsive** or less available on the cell surface.
- **Enzymes can switch off intracellular signals**, for example by reversing protein activation or breaking down second messengers. Phosphatases remove phosphate groups from proteins, while phosphodiesterases can break down cAMP.
- **The peptide can be broken down or cleared**, reducing exposure.

Some of these processes involve **negative feedback**: an effect feeds back to reduce the process that produced it. Other processes simply terminate the signal. Feedback can regulate hormone release or act within a cell's signalling pathway; these are different levels of control.

Insulin provides a clear example of feedback on hormone release:

```mermaid
flowchart TD
    A["Blood glucose rises"] --> B["Pancreatic beta cells release insulin"]
    B --> C["Target tissues respond<br/>Blood glucose falls toward its usual range"]
    C --> D["The stimulus for further insulin release decreases"]
    D -->|"Reduces further release"| B
```

*Negative feedback regulates the body's own insulin release. Reducing pancreatic insulin release does not stop insulin already injected from continuing to act.*

![A diagram shows insulin helping lower blood glucose after it rises, and glucagon helping raise blood glucose after it falls.](../presentation/assets/insulin-glucagon-regulation.jpg)

*Insulin and glucagon help regulate blood glucose. This illustration shows the complementary responses to rising and falling glucose; the flowchart above makes the reduction in the stimulus for insulin release explicit. It is a simplified overview, not a prediction of a fixed cycle or timing.*

Source: OpenStax, *Biology 2e*, [§37.3: Regulation of Body Processes](https://openstax.org/books/biology-2e/pages/37-3-regulation-of-body-processes). Reproduced unchanged; see [asset credits and reuse terms](../presentation/assets/README.md#insulin-and-glucagon-regulation).

These controls take time, and downstream effects can persist after the original signal diminishes. Binding does not automatically trigger a separate shutdown message in every pathway. The precise mechanisms and timing depend on the peptide, receptor, and cell.

For background on feedback control of hormone release, see [§37.4: Regulation of Hormone Production](https://openstax.org/books/biology-2e/pages/37-4-regulation-of-hormone-production).

## Which receptors?

There is no single receptor for all peptides. A peptide's target depends on its structure, and a cell's response depends on the receptors and signalling pathways it expresses. These are examples of natural peptide and protein messengers. **All the receptors listed below are located on the cell surface**, but they pass the signal into the cell in different ways.

| Peptide / protein messenger | Receptor | Receptor type | Example response |
| --- | --- | --- | --- |
| Insulin | [Insulin receptor (INSR)](https://www.ncbi.nlm.nih.gov/gene/3643) | Receptor tyrosine kinase | Helps regulate how cells handle nutrients, including glucose. |
| GLP-1 | [GLP-1 receptor (GLP1R)](https://www.ncbi.nlm.nih.gov/gene/2740) | G protein-coupled receptor | Helps regulate insulin release and other responses. |
| Oxytocin | [Oxytocin receptor (OXTR)](https://www.ncbi.nlm.nih.gov/gene/5021) | G protein-coupled receptor | Contributes to responses including uterine contractions and milk ejection. |
| Glucagon | [Glucagon receptor (GCGR)](https://www.ncbi.nlm.nih.gov/gene/2642) | G protein-coupled receptor | Stimulates the liver to release glucose, helping raise blood glucose. |
| Vasopressin / ADH | [Vasopressin V2 receptor (AVPR2)](https://www.ncbi.nlm.nih.gov/gene/554) | G protein-coupled receptor | Helps the kidneys retain water by increasing water-channel availability. |
| Vasopressin / ADH | [Vasopressin V1a receptor (AVPR1A)](https://www.ncbi.nlm.nih.gov/gene/552) | G protein-coupled receptor | Can cause vascular smooth muscle contraction. |
| Parathyroid hormone / PTH | [PTH type 1 receptor (PTH1R)](https://www.ncbi.nlm.nih.gov/gene/5745) | G protein-coupled receptor | Helps regulate calcium through effects on bone and kidneys. |
| Growth hormone / GH | [Growth hormone receptor (GHR)](https://www.ncbi.nlm.nih.gov/gene/2690) | Cytokine receptor that activates associated enzymes, including JAK2 | Influences growth and metabolism, including stimulating IGF-1 production. |
| IGF-1 | [IGF-1 receptor (IGF1R)](https://www.ncbi.nlm.nih.gov/gene/3480) | Receptor tyrosine kinase | Supports cell growth and survival. |
| Atrial natriuretic peptide / ANP | [Natriuretic peptide receptor A (NPR1, also called GC-A)](https://www.ncbi.nlm.nih.gov/gene/4881) | Receptor guanylyl cyclase | Produces the second messenger cGMP, helping promote sodium and water excretion and blood-vessel relaxation. |
| Somatostatin | Somatostatin receptors (SSTR1–5; [representative SSTR1 entry](https://www.ncbi.nlm.nih.gov/gene/6751)) | G protein-coupled receptors | Can inhibit hormone release, including growth hormone and insulin, depending on the receptor and tissue. |

The two vasopressin rows illustrate an important point: **the same peptide can activate different receptor subtypes and produce different responses**. V2 receptors help regulate water retention in the kidneys, while V1a receptors can produce contraction in vascular smooth muscle.

Cell-surface receptors are not all the same. Some activate G proteins, some activate associated enzymes, and others make second messengers directly. The response depends on both the receptor and the cell. For example, growth hormone's receptor activates associated enzymes rather than having its own intrinsic tyrosine kinase activity; ANP's receptor can directly generate cGMP.

For a shorter presentation table, prioritise glucagon, vasopressin, growth hormone, and ANP alongside the existing examples. These provide familiar physiological roles and a range of receptor mechanisms.

For background on their physiological roles, see OpenStax, *Biology 2e*, [§37.3: Regulation of Body Processes](https://openstax.org/books/biology-2e/pages/37-3-regulation-of-body-processes) and [§37.5: Endocrine Glands](https://openstax.org/books/biology-2e/pages/37-5-endocrine-glands). The receptor links above are NCBI Gene reference starting points; their review status is recorded in the [source register](../sources/source-register.md).

These examples do not establish the receptors, effects, or clinical evidence for the substances discussed later in the presentation. Assess each substance separately and identify uncertainty where its mechanism is not established.

## Nucleus and nucleolus

### The cell membrane and the nuclear envelope are different barriers

The **plasma membrane** forms the cell's outer boundary. Inside the cell, the **nucleus** contains most of its DNA and is surrounded by a separate double membrane called the **nuclear envelope**. Nuclear pores control movement between the nucleus and the cytoplasm, the region outside the nucleus but inside the cell.

The nucleus is where DNA is transcribed into RNA. One type, **messenger RNA (mRNA)**, carries instructions that ribosomes use to make proteins. Changing gene expression can increase or decrease the production of particular proteins, influencing the cell's activity. Regulating gene expression does not mean changing the DNA sequence.

### How steroid hormones reach receptors inside the cell

**Steroid hormones**, such as testosterone, cortisol, and oestrogens, are derived from cholesterol and are generally fat-soluble. This allows them to cross the lipid-rich plasma membrane and reach receptors inside the cell. Fat solubility permits access; **binding to a suitable receptor initiates signalling**.

Depending on the hormone and receptor, the receptor may be in the cytoplasm or already in the nucleus. For receptors initially located in the cytoplasm, the activated hormone–receptor complex can move into the nucleus through nuclear pores. Other steroid receptors act within the nucleus after binding their hormone.

In the classical pathway, the activated receptor interacts with regulatory regions of DNA and other proteins to increase or decrease transcription of particular genes. Changes in mRNA can then change protein production and cell function. For example, testosterone binds the androgen receptor, while cortisol binds the glucocorticoid receptor.

This describes the classical gene-regulating pathway. Steroid hormones can also produce more rapid effects through other signalling mechanisms; their actions are not confined to this one sequence.

### How peptide signals can also influence the nucleus

Many peptide hormones bind to receptors on the cell surface. The receptor activates proteins or second messengers inside the cell, and these pathways can influence proteins called **transcription factors**, which regulate gene expression in the nucleus.

**The peptide generally does not need to cross the plasma membrane or enter the nucleus for its signal to influence gene expression.** Both peptide and steroid hormone signals can therefore affect the nucleus, although they initiate signalling differently. Peptide signals can also change metabolism or secretion without first changing gene expression.

```mermaid
flowchart TD
    A["Steroid hormone"] --> B["Crosses the plasma membrane"]
    B --> C["Binds a receptor in the cytoplasm or nucleus"]
    C --> D["Activated receptor regulates transcription in the nucleus"]
    E["Peptide hormone"] --> F["Binds a cell-surface receptor"]
    F --> G["Signalling pathways influence transcription factors"]
    G --> H["Transcription factors regulate genes in the nucleus"]
    D --> I["Changes in mRNA can change protein production"]
    H --> I
```

*Simplified comparison of gene-regulating pathways. It shows possible routes to changes in gene expression, rather than every action of every hormone. An intracellular receptor may already be in the nucleus; it does not always travel there after binding.*

### What does the nucleolus do?

The **nucleolus** is a specialised region inside the nucleus. It helps produce and process **ribosomal RNA (rRNA)** and assemble the large and small **ribosomal subunits** from rRNA and proteins. These subunits are exported through nuclear pores to the cytoplasm, where they participate in making proteins. Ribosomes operate in the cytoplasm, including on the surface of the rough endoplasmic reticulum.

The nucleus and nucleolus therefore have related but different roles: **the nucleus houses most of the DNA and supports gene transcription; the nucleolus helps build the machinery that makes proteins**. The nucleolus is not the usual initial binding site for extracellular peptide hormones or the usual site of classical steroid hormone receptor action.

For background, see OpenStax, *Biology 2e*, [§4.3: Eukaryotic Cells](https://openstax.org/books/biology-2e/pages/4-3-eukaryotic-cells) and [§37.2: How Hormones Work](https://openstax.org/books/biology-2e/pages/37-2-how-hormones-work).

## How are peptides related to hormones?

*Peptide* describes a molecule's structure; *hormone* describes a signalling role. Some peptides are hormones, and insulin is an example of both. Not all peptides are hormones, and not all hormones are peptides: cortisol, for example, is a steroid hormone.

### Why is insulin both a peptide and a hormone?

- **Peptide/protein describes its structure:** mature insulin contains **51 amino acids arranged in two chains**, linked by disulfide bonds. The A chain contains 21 amino acids and the B chain contains 30. See the [insulin chain diagram](../presentation/assets/bovine-insulin-amino-acid-chains.jpg) above; that illustration depicts bovine insulin, which also has this chain-length arrangement.
- **Hormone describes its role:** pancreatic beta cells release insulin into the bloodstream to regulate activity in target tissues, including muscle, fat, and liver.

Insulin is therefore a **peptide hormone**. The terms describe compatible features, rather than competing categories. Other hormones have different structures: testosterone is a steroid hormone, while adrenaline is an amino-acid-derived hormone.

For background, see OpenStax, *Biology 2e*, [§3.4: Proteins](https://openstax.org/books/biology-2e/pages/3-4-proteins), [§37.1: Types of Hormones](https://openstax.org/books/biology-2e/pages/37-1-types-of-hormones), and [§37.3: Regulation of Body Processes](https://openstax.org/books/biology-2e/pages/37-3-regulation-of-body-processes).

## Suggested slide sequence

1. **Structure:** show amino acids joined into a peptide chain.
2. **Communication:** show a cell releasing a signalling peptide and a target cell receiving it.
3. **Receptors:** show binding at the cell surface and signalling inside the cell.
4. **Response:** show possible changes in cell activity and gene expression, and explain how peptide hormones fit in.

**Transition:** “Peptides are not all the same. Their effects depend on their structure, where they go, their targets, and the cells they encounter.”

## References consulted

- OpenStax, *Biology 2e*, [§4.3: Eukaryotic Cells](https://openstax.org/books/biology-2e/pages/4-3-eukaryotic-cells). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66449/index.cnxml), 2 November 2026. Explains the nuclear envelope, nuclear pores, nucleolus, ribosomal subunits, and the relationship between mRNA and protein synthesis.
- OpenStax, *Biology 2e*, [§3.4: Proteins](https://openstax.org/books/biology-2e/pages/3-4-proteins). [Source text and figure captions reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66442/index.cnxml), 2 November 2026. Supports the explanation of amino acids, peptide bonds, sequence, and structure; provides the peptide-bond and bovine-insulin diagrams above.
- OpenStax, *Biology 2e*, [§37.1: Types of Hormones](https://openstax.org/books/biology-2e/pages/37-1-types-of-hormones). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66626/index.cnxml), 2 November 2026. Identifies oxytocin as a peptide hormone and provides examples of peptide hormones of different sizes.
- OpenStax, *Biology 2e*, [§9.1: Signaling Molecules and Cellular Receptors](https://openstax.org/books/biology-2e/pages/9-1-signaling-molecules-and-cellular-receptors). [Source text and figure caption reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66378/index.cnxml), 2 November 2026. Defines endocrine, paracrine, and autocrine signalling and provides the chemical-signalling-routes diagram.
- OpenStax, *Biology 2e*, [§37.2: How Hormones Work](https://openstax.org/books/biology-2e/pages/37-2-how-hormones-work). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66628/index.cnxml), 2 November 2026. Supports the explanation of receptor-dependent target-cell responses.
- OpenStax, *Biology 2e*, [§9.3: Response to the Signal](https://openstax.org/books/biology-2e/pages/9-3-response-to-the-signal). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66380/index.cnxml), 2 November 2026. Describes varied cellular responses, including changes in metabolism, protein synthesis, and gene expression.
- OpenStax, *Biology 2e*, [§9.2: Propagation of the Signal](https://openstax.org/books/biology-2e/pages/9-2-propagation-of-the-signal). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66379/index.cnxml), 2 November 2026. Explains protein activation, phosphorylation, phosphatases, and second messengers including cAMP and calcium.
- OpenStax, *Biology 2e*, [§37.3: Regulation of Body Processes](https://openstax.org/books/biology-2e/pages/37-3-regulation-of-body-processes). [Source text and figure caption reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66629/index.cnxml), 2 November 2026. Describes insulin and glucagon, feedback regulating insulin release, and the accompanying glucose-regulation diagram.
- OpenStax, *Biology 2e*, [§37.4: Regulation of Hormone Production](https://openstax.org/books/biology-2e/pages/37-4-regulation-of-hormone-production). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66630/index.cnxml), 2 November 2026. Explains negative feedback and the stimuli controlling hormone release.
- OpenStax, *Biology 2e*, [§37.5: Endocrine Glands](https://openstax.org/books/biology-2e/pages/37-5-endocrine-glands). [Source text reviewed](https://github.com/openstax/osbooks-biology-bundle/blob/5ae2f953cfe924469a6618578a00b3160439fc43/modules/m66631/index.cnxml), 2 November 2026. Background on the sources and physiological roles of hormones including glucagon, vasopressin, PTH, growth hormone, and ANP; receptor-specific references are listed separately in the source register.

## Starting points for references

These authoritative reference links are starting points for checking the biology above. They have not yet been accessed and reviewed for this project; check the relevant pages and add appropriate citations before using the material in a presentation.

- NCBI Gene: [INSR, insulin receptor](https://www.ncbi.nlm.nih.gov/gene/3643); [GLP1R, GLP-1 receptor](https://www.ncbi.nlm.nih.gov/gene/2740); [OXTR, oxytocin receptor](https://www.ncbi.nlm.nih.gov/gene/5021).
- NCBI Gene, additional receptor examples: [GCGR](https://www.ncbi.nlm.nih.gov/gene/2642), [AVPR2](https://www.ncbi.nlm.nih.gov/gene/554), [AVPR1A](https://www.ncbi.nlm.nih.gov/gene/552), [PTH1R](https://www.ncbi.nlm.nih.gov/gene/5745), [GHR](https://www.ncbi.nlm.nih.gov/gene/2690), [IGF1R](https://www.ncbi.nlm.nih.gov/gene/3480), [NPR1](https://www.ncbi.nlm.nih.gov/gene/4881), and [SSTR1](https://www.ncbi.nlm.nih.gov/gene/6751), a representative somatostatin receptor subtype.
- National Human Genome Research Institute: [Nucleolus](https://www.genome.gov/genetics-glossary/Nucleolus).
- OpenStax, *Anatomy and Physiology 2e*: [Hormones](https://openstax.org/books/anatomy-and-physiology-2e/pages/17-2-hormones).
