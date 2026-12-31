---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Profile
======

Experimental condensed matter physicist (Ph.D. expected spring 2027, Purdue University) specializing in single-crystal growth and low-temperature studies of frustrated magnets and correlated metals. Experienced in flux, chemical vapor transport, and Bridgman growth, supported by structural characterization, magnetic and thermodynamic measurements, high-field experiments, and neutron scattering. Interested in discovering new magnetic quantum materials and developing further expertise in electrical and thermal transport.

Education
======

* **2021–present**: Ph.D. in Physics (experimental condensed matter physics), expected early spring 2027  
  Purdue University, West Lafayette, Indiana, USA

* **2016–2021**: Master of Science in Physics  
  Central Department of Physics, Tribhuvan University, Kirtipur, Nepal

* **2012–2016**: Bachelor of Science in Physics  
  Butwal Multiple Campus, Tribhuvan University, Butwal, Nepal

Research Experience
======

**Ph.D. Student and Graduate Research Assistant** (2021–present)  
Department of Physics and Astronomy, Purdue University, West Lafayette, Indiana, USA  
Advisor: Prof. Arnab Banerjee

* Grew single crystals of more than a dozen quantum materials using molten-flux, chemical vapor transport, and Bridgman methods, complemented by polycrystalline solid-state synthesis and air-sensitive sample handling.
* Conducted structural and compositional characterization using powder and single-crystal X-ray diffraction and SEM/EDS.
* Investigated frustrated magnets, quantum spin-liquid candidates, kagome metals, and heavy-fermion systems using magnetization, AC susceptibility, heat capacity, electrical transport, neutron scattering, and high magnetic fields.
* Performed neutron experiments at Oak Ridge National Laboratory to study magnetic structures, crystal-field excitations, spin dynamics, fractionalization, and field-induced phases.
* Performed high-field measurements at the National High Magnetic Field Laboratory, Florida.
* Performed low-temperature magnetic and thermodynamic measurements using Quantum Design PPMS and MPMS.
* Analyzed and interpreted experimental results using Python and specialized neutron-scattering and crystallographic software, contributing to peer-reviewed publications and manuscripts.

**Junior Research Fellow** (2017–2021)  
Central Department of Physics, Tribhuvan University, Kirtipur, Nepal  
Advisor: Prof. Madhav Prasad Ghimire

* Performed density functional theory calculations of electronic, magnetic, optical, and topological properties of quantum materials.
* Investigated transition-metal compounds, perovskites, Heusler alloys, kagome materials, and Weyl systems using FPLO, WIEN2k, and Quantum ESPRESSO.

Selected Synthesis and Crystal-Growth Projects
======

* Rare-earth triangular-lattice chalcogenides: TlYbS₂, TlYbSe₂, KYbSe₂
* Kagome and intermetallic systems: YbCr₆Ge₆, TbCr₆Ge₆, YCr₆Ge₆, LuCr₆Ge₆, YMn₆Sn₆, TbMn₆Sn₆, FeSb
* Air-sensitive magnetic halides: ErI₃, α-RuCl₃
* Other low-dimensional materials: Ca₃Co₂O₆, α-CoV₂O₆, GdTe₃, Bi₂Te₃, BaCo₂(AsO₄)₂

Selected Research Projects
======

**Frustrated quantum magnets**

* Grew and characterized triangular-lattice delafossites TlYbS₂ and TlYbSe₂ using magnetization, AC susceptibility, heat capacity, high-field measurements, and neutron scattering.
* Investigated field-induced magnetic phases and low-energy excitations in α-RuCl₃ using triple-axis neutron spectroscopy.
* Studied magnetic ordering and anisotropy in the two-dimensional honeycomb magnet ErI₃.

**Kagome and correlated metallic systems**

* Grew and characterized the kagome heavy-fermion candidate YbCr₆Ge₆ using magnetization, heat capacity, and electrical transport.
* Contributed to electrical and thermal transport studies of TbCr₆Ge₆, including Wiedemann–Franz law violation and the thermal Hall effect.

Technical Expertise
======

**Materials synthesis and sample preparation**

* Molten-flux, chemical vapor transport, Bridgman, and solid-state synthesis
* Stoichiometry control, precursor preparation, thermal-profile optimization, crystal extraction, cutting, polishing, orientation, and co-alignment
* Handling and preparation of air- and moisture-sensitive materials, including glove box operation
* Quartz tube sealing using a blowtorch
* Two-dimensional sample exfoliation

**Structural and compositional characterization**

* Powder and single-crystal X-ray diffraction, including Laue diffraction
* Phase identification and structural refinement
* SEM/EDS compositional and morphological analysis
* Powder X-ray and neutron diffraction refinement using GSAS-II and FullProf

**Low-temperature characterization**

* DC magnetization and AC susceptibility using Quantum Design MPMS; heat capacity and electrical transport using Quantum Design PPMS
* High-field measurements up to 35 T and ultralow-temperature measurements down to 20 mK at the National High Magnetic Field Laboratory (NHMFL)

**Neutron scattering**

* Extensive experience planning and conducting neutron diffraction and spectroscopy experiments at the Spallation Neutron Source and High Flux Isotope Reactor at Oak Ridge National Laboratory
* Time-of-flight inelastic neutron scattering at CNCS and SEQUOIA; cold- and thermal-neutron triple-axis spectroscopy at CTAX and HB-3; single-crystal neutron diffraction at DEMAND/HB-3A and WAND²/HB-2C; and neutron powder diffraction at HB-2A
* Experience preparing beamtime proposals, planning experiments, operating low-temperature and high-field sample environments, and reducing and interpreting neutron-scattering data
* Neutron investigations of α-RuCl₃, TlYbS₂, TlYbSe₂, YbCr₆Ge₆, Cr₇Te₁₂, Sr₃CoTa₂O₉, and Yb₂Si₂O₇

**Data analysis and computational methods**

* Python for scientific data processing, nonlinear fitting, numerical analysis, and visualization
* Mantid, DAVE, FullProf, GSAS-II, SARAh, and PyCrystalField
* FPLO, WIEN2k, and Quantum ESPRESSO (DFT codes)
* Fortran, LaTeX, Origin, Gnuplot, and XMGrace
* Windows and Linux

Publications
======

**Published**

<ol>{% for post in site.publications reversed %}{% if post.category == "manuscripts" and post.cv_section != "preprint" %}
  {% include cv-publication.html %}
{% endif %}{% endfor %}</ol>

**Submitted articles and preprints**

<ol>{% for post in site.publications reversed %}{% if post.cv_section == "preprint" %}
  {% include cv-publication.html %}
{% endif %}{% endfor %}</ol>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======

Teaching Assistant, Purdue University, 2021–2024

  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Collaborations
======

* **Oak Ridge National Laboratory (2022–present):** Collaboration with Dr. Tao Hong, Dr. Danielle Yahne, Dr. Matthew Stone, and other ORNL neutron-scattering scientists on neutron diffraction and spectroscopy studies of frustrated and strongly correlated quantum magnets, including α-RuCl₃, TlYbSe₂, TlYbS₂, Sr₃CoTa₂O₉, Cr₇Te₁₂, and related materials.
* **Los Alamos National Laboratory (2025–present):** Collaboration with Dr. Yuji Matsuda and colleagues on confinement–deconfinement transitions and spin fractionalization in the triangular-lattice antiferromagnet TlYbS₂.
* **National High Magnetic Field Laboratory (2024–present):** Collaboration with Dr. Eun Sang Choi on high-field and ultralow-temperature AC magnetization measurements in triangular-lattice quantum magnets.
* **Technical University of Munich, Germany (2025–present):** Collaboration with Dr. Johannes Knolle and Dr. Shi Feng on *Finite spinon density of states in triangular-lattice delafossite TlYbSe₂*, focusing on theoretical interpretation and modeling.
* **Massachusetts Institute of Technology (2022):** Collaboration with Dr. Linda Ye and collaborators on anomalous Hall effect measurements in the kagome Weyl ferromagnet Fe₃Sn.
* **Rutgers University (2020):** Collaboration with Dr. Sobhit Singh on pressure-induced Weyl physics in transition-metal dichalcogenides.
* **University of Texas at El Paso (2018):** Collaboration with Dr. Harikrishnan S. Nair and collaborators on signatures of low-dimensional magnetism and short-range magnetic order in Co-based trirutiles.

Fellowships and Awards
======

* **Bilsland Dissertation Fellowship**, Purdue University, 2026. University-wide dissertation fellowship recognizing outstanding doctoral researchers.
* Group on Magnetism and Its Applications (GMAG) **Student Travel Award**, American Physical Society, March 2025.
* Certificate of participation and paper presentation, 1st International e-Conference on Recent Advances in Physics and Material Science (IC-RAPMS 2020), Kurseong College, India, July 2020.
* **Best Poster Presentation Award**, International Conference on Nanoscience and High Energy Physics (ICNHEP 2019), Central Department of Physics, Kirtipur, Nepal, February 2019.
* **Research grant** from Sainamaina Municipality, Rupandehi, Nepal, for the project “Signatures of Low-Dimensional Magnetism and Short-Range Magnetic Order in Co-Based Trirutiles,” 2019.

Professional Development
======

* 13th International Conference on Highly Frustrated Magnetism, Victoria College, University of Toronto, May 25–30, 2025.
* 25th Annual National School on Neutron and X-ray Scattering, Oak Ridge National Laboratory and Argonne National Laboratory, August 6–18, 2023.
* Workshop on Magnetic Structure Determination from Neutron Diffraction Data (MagStr), Oak Ridge National Laboratory, Oak Ridge, TN, USA, October 3–7, 2022.
* Workshop on Polarized Neutron Diffraction and Spectroscopy: Applications to Quantum Materials, Oak Ridge National Laboratory, Oak Ridge, TN, USA, September 26–29, 2022.
* Fundamentals of Quantum Materials Winter School, University of Maryland, College Park, MD, USA, January 16–19, 2022.

Membership
======

* Condensed Matter Physics Research Center (CMPRC), Butwal, Nepal (2016–present)
* Treasurer, Nepali Society at Purdue, Purdue University, West Lafayette, USA (2022–2023)

Language Proficiency
======

* English
* Nepali
* Hindi
