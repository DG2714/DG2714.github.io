---
layout: single
title: "Computational Nanobody Decoys for Myasthenia Gravis"
permalink: /mg-research/
classes: wide
---

Myasthenia Gravis (MG) is an autoimmune neuromuscular disorder affecting roughly 150–250 people per million globally. In 80–85% of patients, pathogenic IgG1 and IgG3 autoantibodies bind to the &alpha;1-subunit of the skeletal muscle nicotinic acetylcholine receptor (nAChR), driving progressive skeletal muscle weakness, ptosis, diplopia, bulbar impairment, and life-threatening myasthenic crises. Working independently through the **Moxie Scientist** research program, I computationally engineered soluble nanobody peptide decoys ("pepenzymes") designed to intercept circulating anti-AChR IgG1 autoantibodies before they damage the neuromuscular junction—achieving a **~2.25-fold** predicted increase in antibody binding affinity over the native receptor without causing systemic immunosuppression.

<div class="stat-strip">
  <div class="stat-card">
    <strong>~2.25× Affinity Gain</strong>
    <span>Prime MM-GBSA &Delta;G<sub>bind</sub> improved from &minus;29.36 kcal/mol (WT) to &minus;67.38 kcal/mol (Decoy Molecule 2)</span>
  </div>
  <div class="stat-card">
    <strong>AAN Oral &amp; ANC Poster</strong>
    <span>Platform presentation at the 2026 AAN Annual Meeting (Chicago, S14.001) &amp; AAN Autoimmune Neurology Conference</span>
  </div>
  <div class="stat-card">
    <strong>Peer-Reviewed &amp; Press</strong>
    <span>Published in <em>Neurology</em> (106 Suppl 1) and featured in <em>Springer Medizin</em>, <em>In Vivo</em> (Citeline), &amp; <em>Capsul News</em></span>
  </div>
</div>

---

<h2 class="section-title">Origin &amp; Moxie Scientist Journey</h2>
<hr class="section-divider">

Motivated by a relative living with Myasthenia Gravis, I set out to explore whether an antigen-specific therapeutic candidate could neutralize disease-causing autoantibodies rather than suppressing a patient's broader immune system. At the outset, my formal training consisted of advanced high school biology and chemistry, with no access to wet-lab facilities.

Through the **Moxie Scientist** research program, I worked over six months under mentor **Dr. Divya Ramamoorthy (PhD, University of South Florida)**, self-teaching neuromuscular junction immunopathology, structural crystallography from the RCSB Protein Data Bank, and physics-based molecular modeling in **Schrödinger Suite 2024-3 (Maestro &amp; BioLuminate)**. What began as an exploratory *in silico* design study matured into a selected oral presentation at the American Academy of Neurology Annual Meeting, an expanded poster at the AAN Autoimmune Neurology Conference, and a 20-page Regeneron STS research manuscript.

---

<h2 class="section-title">Disease Gap &amp; Decoy Therapeutic Rationale</h2>
<hr class="section-divider">

At the postsynaptic membrane, anti-AChR IgG1/IgG3 autoantibodies degrade synaptic transmission via three distinct mechanisms:
1. **Antigenic Modulation:** Bivalent antibodies cross-link adjacent nAChR pentamers, accelerating receptor endocytosis and lysosomal degradation.
2. **Complement-Mediated Lysis:** Clustered Fc domains recruit C1q and activate the classical complement cascade, assembling C5b-9 Membrane Attack Complex (MAC) pores that lyse postsynaptic folds.
3. **Direct Steric Blockade:** Antibodies binding near the acetylcholine pocket physically block neurotransmitter gating.

Current standard-of-care therapies address these pathways only partially or non-selectively. Acetylcholinesterase inhibitors (pyridostigmine) manage symptoms without halting antibody binding; corticosteroids and broad immunosuppressants globally suppress leukocytes; complement C5 inhibitors (eculizumab, ravulizumab, zilucoplan) prevent MAC lysis downstream while leaving receptor cross-linking intact and carrying meningitis risk; and FcRn blockers (efgartigimod, rozanolixizumab) deplete 50–75% of all protective serum IgG antibodies.

Because **60–65% of MG patient autoantibodies** target a single extracellular epitope on the nAChR α1-subunit—the **Main Immunogenic Region (MIR)** defined by reference monoclonal antibody mAb35 (Fab35)—a soluble, non-membrane-anchored decoy mimicking the MIR can act as an intravascular **"antibody trap."** Binding pathogenic Fab arms directly in circulation halts cross-linking, complement activation, and steric blockade simultaneously while preserving normal protective immunity.

---

<h2 class="section-title">Computational Modeling &amp; Rational Optimization</h2>
<hr class="section-divider">

<div class="feature-section">
  <div class="feature-image">
    <img src="/images/mg_research_cover.jpg" alt="Molecular surface visualization of Decoy Molecule 2 bound to autoantibody Fab35">
    <div class="media-caption">Maestro visualization of engineered Decoy Molecule 2 bound in the Fab35 paratope (from PDB: 5HBT)</div>
  </div>
  <div class="feature-text">
    <h3>Isolating &amp; Stabilizing the MIR Epitope</h3>
    <p>Using the 2.61 &Aring; human nAChR &alpha;1&ndash;Fab35 crystal structure (<strong>PDB ID: 5HBT</strong>), the complex was prepared at physiological blood pH (7.40, 298 K) with pocket waters retained within 5.0 &Aring; and minimized under the <strong>OPLS4</strong> force field (0.30 &Aring; RMSD).</p>
    <p>BioLuminate Protein Interaction Analysis mapped ~40 interface residues (~300 atoms), isolating the 15-residue Chain B MIR loop (residues 62&ndash;76; core <code>67&ndash;76 WNPDDYGGVK</code> motif, 118 heavy atoms). Baseline <strong>Prime MM-GBSA</strong> (OPLS4 / VSGB 2.1 continuum solvent) revealed that native affinity (<strong>&minus;29.36 kcal/mol</strong>) was severely constrained by <strong>+20.78 kcal/mol</strong> of internal ligand folding strain (wiping out 41.4% of its &minus;50.14 kcal/mol non-strain affinity) and a <strong>+60.54 kcal/mol</strong> polar desolvation penalty from burying adjacent Asp70 and Asp71.</p>
  </div>
</div>

To overcome both thermodynamic barriers, design progressed across three sequential phases:
* **Phase I — Canonical Hotspot Scanning:** Screened over 20 mutated MIR segments across six stability metrics before evaluating interface affinity. Replacing the penalized Asp70–Asp71 apex yielded top single mutants **70T** (-46.55 kcal/mol, eliminating charge repulsion and adding a hydroxyl hydrogen bond) and **71F** (-50.36 kcal/mol, filling the pocket via aromatic π–π and cation–π contacts).
* **Phase II — Combinatorial Double Mutants:** Combining electrostatic rim stabilization with hydrophobic pocket packing produced **70R-71V** (**-51.36 kcal/mol**, 1.75× wild-type), where Val71 displaces trapped pocket water and Arg70 forms rim hydrogen bonds—hitting the flexible-backbone entropy ceiling near -50.14 kcal/mol.
* **Phase III — Non-Canonical AIB Clamping (Decoy Molecule 2):** Deleted floppy overhang residues (Δ62–63), clamped both stems into a rigid 3<sub>10</sub>-helical turn using non-natural **2-aminoisobutyric acid (`65PAIB`, `75AIB`)**—which also sterically shields the backbone from blood proteases—and locked the apex turn with **`70P` / `71R`** salt-bridge anchoring. The final construct achieved **-67.38 kcal/mol** (ΔΔG<sub>bind</sub> = -38.02 kcal/mol, **~2.25-fold** wild-type affinity).

<div class="research-table-wrap">
  <table class="research-table">
    <thead>
      <tr>
        <th>Optimization Tier</th>
        <th>Construct / Variant</th>
        <th>Refined &Delta;G<sub>bind</sub> (kcal/mol)</th>
        <th>&Delta;&Delta;G<sub>bind</sub> vs. WT</th>
        <th>Affinity Ratio</th>
        <th>Primary Biophysical Mechanism</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Baseline</td>
        <td>Wild-Type MIR (62–76)</td>
        <td>-29.36</td>
        <td>0.00</td>
        <td>1.00×</td>
        <td>Native Asp71&ndash;Arg50 bridge offset by +20.78 strain &amp; +60.54 GB desolvation</td>
      </tr>
      <tr>
        <td>Phase I</td>
        <td>Single Mutant — 70T</td>
        <td>-46.55</td>
        <td>-17.19</td>
        <td>1.59×</td>
        <td>Relieves Asp70–Asp71 repulsion; introduces hydroxyl H-bond</td>
      </tr>
      <tr>
        <td>Phase I</td>
        <td>Single Mutant — 71F</td>
        <td>-50.36</td>
        <td>-21.00</td>
        <td>1.72×</td>
        <td>Planar aromatic ring forms &pi;&ndash;&pi; and cation&ndash;&pi; pocket interactions</td>
      </tr>
      <tr>
        <td>Phase II</td>
        <td>Double Mutant — 70R-71V</td>
        <td>-51.36</td>
        <td>-22.00</td>
        <td>1.75×</td>
        <td>Combines Arg70 rim electrostatics with Val71 pocket water displacement</td>
      </tr>
      <tr>
        <td>Phase III</td>
        <td>Decoy Molecule 1 (Partial AIB)</td>
        <td>-63.27</td>
        <td>-33.91</td>
        <td>2.15×</td>
        <td>Partial AIB clamping lowers conformational folding penalty</td>
      </tr>
      <tr class="highlight-row">
        <td>Phase III</td>
        <td>Decoy Molecule 2 (Final)</td>
        <td>-67.38</td>
        <td>-38.02</td>
        <td>~2.25× (2.30×)</td>
        <td>&Delta;62&ndash;63 + <code>65PAIB</code>/<code>75AIB</code> + <code>70P</code>/<code>71R</code> pre-organized lock-and-key fit</td>
      </tr>
    </tbody>
  </table>
</div>

### Future Validation Pipeline
Advancing *Decoy Molecule 2* beyond *in silico* proof-of-concept follows a four-stage roadmap: (1) 200–500 ns Desmond Molecular Dynamics (MD) and BioLuminate linker docking onto a ~15 kDa nanobody scaffold to prevent rapid renal clearance; (2) automated microwave-assisted Solid-Phase Peptide Synthesis (SPPS) with Circular Dichroism (CD) confirmation of helical folding; (3) Surface Plasmon Resonance (SPR) kinetics (k<sub>on</sub>, k<sub>off</sub>, K<sub>D</sub>) against mAb35 and MG patient sera alongside cell-based MAC protection assays; and (4) *in vivo* grip-strength and CMAP recovery testing in Experimental Autoimmune Myasthenia Gravis (EAMG) models.

---

<h2 class="section-title">AAN Annual Meeting Oral Presentation (Chicago)</h2>
<hr class="section-divider">

In April 2026, I presented the initial findings as the opening speaker in the *Updates on Myasthenia Gravis* scientific platform session (`S14.001`) at the **American Academy of Neurology (AAN) Annual Meeting** in Chicago, addressing a packed hall of roughly **300 neurologists, researchers, and biopharma developers**.

<div class="media-full">
  <img src="/images/aan_oral_hall.jpg" alt="Dev Gavande presenting A New Approach to MG Treatment to a full lecture hall at AAN 2026">
  <div class="media-caption">Delivering the opening oral presentation (S14.001) at the 2026 AAN Annual Meeting in Chicago</div>
</div>

<div class="media-gallery media-gallery--square2">
  <div class="media-item">
    <img src="/images/dev_aan_present.jpeg" alt="Dev Gavande at the AAN Annual Meeting podium">
    <div class="media-caption">At the podium during the Myasthenia Gravis scientific session</div>
  </div>
  <div class="media-item">
    <img src="/images/aan_sign.jpg" alt="Dev Gavande in front of the AAN Annual Meeting sign">
    <div class="media-caption">At the #AANAM Annual Meeting convention hall</div>
  </div>
</div>

---

<h2 class="section-title">AAN Autoimmune Neurology Conference (ANC) Poster</h2>
<hr class="section-divider">

Following the Annual Meeting, I presented the expanded thermodynamic decomposition, residue-scanning profile, and non-canonical AIB decoy engineering at the **AAN Autoimmune Neurology Conference (ANC)**. The conference also provided the opportunity to discuss the antibody-trap concept directly with **Dr. James Howard**, one of the leading investigators in clinical Myasthenia Gravis research.

<div class="poster-callout">
  <div>
    <h3>AAN Autoimmune Neurology Conference — Full Research Poster</h3>
    <p>Includes the PDB 5HBT structural breakdown, Prime MM-GBSA mutant comparison table, AIB clamping chemistry, and therapeutic rationale.</p>
  </div>
  <a href="/assets/docs/aan_anc_poster.pdf" class="poster-btn" target="_blank" rel="noopener">View Poster (PDF)</a>
</div>

<div class="media-gallery media-gallery--portrait">
  <div class="media-item">
    <img src="/images/aan_anc_poster_1.jpg" alt="Poster presentation session at the AAN Autoimmune Neurology Conference">
    <div class="media-caption">Poster session walkthrough at the AAN Autoimmune Neurology Conference</div>
  </div>
  <div class="media-item">
    <img src="/images/aan_anc_poster_2.jpg" alt="Explaining Prime MM-GBSA results and AIB decoy design at Poster 56">
    <div class="media-caption">Reviewing Prime MM-GBSA binding affinity data with attendees</div>
  </div>
  <div class="media-item">
    <img src="/images/aan_anc_dr_howard.jpg" alt="Dev Gavande speaking with Dr. James Howard at the AAN Autoimmune Neurology Conference">
    <div class="media-caption">Discussing the decoy approach with Dr. James Howard at the AAN Autoimmune Neurology Conference</div>
  </div>
</div>

---

<h2 class="section-title">Publications &amp; Industry Coverage</h2>
<hr class="section-divider">

<div class="press-grid">

  <div class="press-card">
    <div class="press-header">
      <strong>Neurology (AAN Supplement)</strong>
      <span>June 9, 2026</span>
    </div>
    <div class="press-media">
      <img src="/images/press_neurology.jpg" alt="Neurology Journal Abstract S14.001">
    </div>
    <div class="press-footer">
      Published abstract <em>S14.001</em> (Vol. 106, Issue 11_Supplement_1, 3113) with Dr. Divya Ramamoorthy. <a href="https://doi.org/10.1212/WNL.0000000000216264" target="_blank" rel="noopener">DOI: 10.1212/WNL.0000000000216264</a>
    </div>
  </div>

  <div class="press-card">
    <div class="press-header">
      <strong>Springer Medizin</strong>
      <span>April 28, 2026</span>
    </div>
    <div class="press-media">
      <img src="/images/press_springer.jpg" alt="Springer Medizin AAN Congress Report">
    </div>
    <div class="press-footer">
      AAN Annual Conference 2026 Congress Report by Dr. med. Thomas M. Heim: <em>"Myasthenia gravis: In silico designed baits for autoantibodies."</em>
    </div>
  </div>

  <div class="press-card">
    <div class="press-header">
      <strong>In Vivo by Citeline</strong>
      <span>June 22, 2026</span>
    </div>
    <div class="press-media">
      <img src="/images/press_invivo.jpg" alt="In Vivo by Citeline feature article">
    </div>
    <div class="press-footer">
      Feature by David Wild examining computational drug discovery accessibility alongside leaders from Schrödinger and Recursion. <a href="https://insights.citeline.com/in-vivo/innovation/how-computational-tools-are-opening-drug-discovery-to-outsiders-R54E2PHPORHYLNJTQFOWWVZ6HQ/" target="_blank" rel="noopener">Read Article</a>
    </div>
  </div>

  <div class="press-card">
    <div class="press-header">
      <strong>Capsul News</strong>
      <span>Biopharma's Daily Dose</span>
    </div>
    <div class="press-media">
      <img src="/images/press_capsul_logo.jpg" alt="Capsul News Logo" class="capsul-logo">
      <img src="/images/press_capsul_text.jpg" alt="Capsul News coverage highlighting AAN presentation">
    </div>
    <div class="press-footer">
      Highlighted completing structure-guided AChR decoy engineering independently using public PDB structures and Schrödinger BioLuminate.
    </div>
  </div>

</div>
