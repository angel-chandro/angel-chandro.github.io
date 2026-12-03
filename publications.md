---
layout: default
title: Research & Publications | Ángel Chandro-Gómez
---

<script type="text/javascript" async
  src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/MathJax.js?config=TeX-MML-AM_CHTML">
</script>
<script type="text/x-mathjax-config">
  MathJax.Hub.Config({
    tex2jax: {
      inlineMath: [['$','$'], ['\\(','\\)']],
      processEscapes: true
    }
  });
</script>

<nav style="display: flex; justify-content: flex-end; gap: 20px; margin-bottom: 20px; padding-bottom: 10px; border-bottom: 1px solid #eaecef; font-size: 0.95em;">
  <a href="./" style="text-decoration: none; color: #555;">Home</a>
  <a href="./publications.html" style="font-weight: 600; text-decoration: none; color: #0366d6;">Publications &amp; Research</a>
</nav>

# Detailed Research & Publications

<div style="text-align: justify; text-justify: inter-word; -webkit-hyphens: auto; -ms-hyphens: auto; hyphens: auto;">
Below are detailed summaries and key results from my lead-author publications investigating the emergence of early massive quenched galaxies ($z \ge 2$) and the numerical foundations of cosmological galaxy formation models.
</div>

<br>

---

<br>

### 3. Unveiling the population of massive quenched galaxies at $z \ge 2$ in the COLIBRE simulations — II. The role of AGN feedback and environment on their emergence
<p style="color: #555; margin-top: -5px;">
  <em>Á. Chandro-Gómez et al.</em> (2026b), <em>MNRAS</em>, 552, stag1632 &nbsp;|&nbsp;
  <a href="https://academic.oup.com/mnras/article/552/1/stag1632/8834099" target="_blank" rel="noopener noreferrer">MNRAS Article</a> &nbsp;|&nbsp;
  <a href="https://ui.adsabs.harvard.edu/abs/2026MNRAS.552g1632C/abstract" target="_blank" rel="noopener noreferrer">NASA ADS</a>
</p>

<div style="text-align: justify; text-justify: inter-word; -webkit-hyphens: auto; -ms-hyphens: auto; hyphens: auto;">
<p>
  Building on Paper 2, we explore the physical mechanisms driving early massive quenched galaxies ($z \ge 2$) in <strong>COLIBRE</strong>, identifying Active Galactic Nucleus (AGN) feedback as the primary quenching driver across both the thermal and hybrid (thermal + jet) implementations. However, the thermal model quenches galaxies more efficiently at $z > 3$ due to faster black hole growth and a more rapid impact on the host galaxy. Compared to star-forming counterparts, these systems host more massive black holes and exhibit higher star formation efficiencies, driven by overdense pre-quenching environments that fuel enhanced gas inflows and black hole accretion, highlighting the important role of environment in their emergence. Finally, while many high-redshift quenched galaxies survive as main progenitors to $z = 0$, a substantial fraction undergo later star-formation rejuvenation episodes.
</p>
</div>

<div style="text-align: center; margin-top: 20px; margin-bottom: 20px;">
  <img src="./paper3_result.png" alt="Impact of AGN feedback on massive quenched galaxy number densities in COLIBRE" style="width: 100%; max-width: 700px; height: auto; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); display: block; margin: 0 auto;">
  <p style="font-size: 0.85em; color: #666; margin-top: 8px; text-align: center; margin-left: auto; margin-right: auto; width: 100%;"><em>Redshift evolution of the comoving number density of all (left panel) and central (right panel) massive quenched galaxies ($M_\star > 10^{10}\,\mathrm{M}_\odot$, $\mathrm{sSFR} < 0.2/t_{\mathrm{age}}$) across <strong>COLIBRE</strong> physics variations compared with <strong>JWST</strong> photometric and spectroscopic measurements. Without AGN feedback (<code>noAGN</code>; black-green dashed lines), early massive quenched galaxies fail to form at $z \ge 2$, in contrast to the fiducial thermal AGN feedback model (solid lines) and the hybrid thermal+jet AGN feedback model (dotted lines).</em></p>
</div>

<br>

---

<br>

### 2. Unveiling the population of massive quenched galaxies at $z \ge 2$ in the COLIBRE simulations — I. Galaxy demographics
<p style="color: #555; margin-top: -5px;">
  <em>Á. Chandro-Gómez et al.</em> (2026a), <em>MNRAS</em>, 552, stag1481 &nbsp;|&nbsp;
  <a href="https://academic.oup.com/mnras/article/552/1/stag1481/8752937" target="_blank" rel="noopener noreferrer">MNRAS Article</a> &nbsp;|&nbsp;
  <a href="https://ui.adsabs.harvard.edu/abs/2026MNRAS.552g1481C/abstract" target="_blank" rel="noopener noreferrer">NASA ADS</a>
</p>

<div style="text-align: justify; text-justify: inter-word; -webkit-hyphens: auto; -ms-hyphens: auto; hyphens: auto;">
<p>
  Using the new <strong>COLIBRE</strong> cosmological hydrodynamical simulations, we investigate the surprisingly abundant population of early massive quenched galaxies ($z \ge 2$) uncovered by <strong>JWST</strong>. Accounting for observational uncertainties, <strong>COLIBRE</strong> reproduces the observed number densities and stellar mass functions. Other galaxy properties also closely match the latest <strong>JWST</strong> observations: star formation histories, characterized by a relatively extended assembly followed by intense starbursts and rapid quenching; strongly depleted dust and $\mathrm{H_2}$ reservoirs; as well as stellar sizes and kinematics similar to those of star-forming counterparts, suggesting that morphological transformation largely occurs after quenching.
</p>
</div>

<div style="text-align: center; margin-top: 20px; margin-bottom: 20px;">
  <img src="./paper2_result.png" alt="Comoving number density of massive quenched galaxies in COLIBRE vs JWST" style="width: 100%; max-width: 700px; height: auto; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); display: block; margin: 0 auto;">
  <p style="font-size: 0.85em; color: #666; margin-top: 8px; text-align: center; margin-left: auto; margin-right: auto; width: 100%;"><em>Redshift evolution of the comoving number density of massive quenched galaxies ($M_\star > 10^{10}\,\mathrm{M}_\odot$, $\mathrm{sSFR} < 0.2/t_{\mathrm{age}}$, applying a Gaussian convolution to the simulation values) in <strong>COLIBRE</strong> (<code>L200m6</code>, light blue) compared with earlier cosmological models (other lines) and <strong>JWST</strong> photometric and spectroscopic surveys (data points, where red and maroon mark the most robust observations covering larger areas and sample sizes). <strong>COLIBRE</strong> predicts a higher number density than earlier models thanks to its improved modelling of black hole physics and the cold interstellar medium.</em></p>
</div>

<br>

---

<br>

### 1. On the accuracy of halo merger trees and the consequences on semi-analytic models of galaxy formation and evolution
<p style="color: #555; margin-top: -5px;">
  <em>Á. Chandro-Gómez et al.</em> (2025), <em>MNRAS</em>, 539, 776 &nbsp;|&nbsp;
  <a href="https://academic.oup.com/mnras/article/539/2/776/8101536" target="_blank" rel="noopener noreferrer">MNRAS Article</a> &nbsp;|&nbsp;
  <a href="https://ui.adsabs.harvard.edu/abs/2025MNRAS.539..776C/abstract" target="_blank" rel="noopener noreferrer">NASA ADS</a>
</p>

<div style="text-align: justify; text-justify: inter-word; -webkit-hyphens: auto; -ms-hyphens: auto; hyphens: auto;">
<p>
  Semi-analytic galaxy formation models rely on dark matter halo merger trees, yet standard halo finders and tree builders frequently produce artefacts in dense environments, specifically non-physical mass swapping between subhaloes and the sudden late-time appearance of already massive subhaloes. We show that while most massive subhaloes suffer from these pathologies in standard pipelines, history-based particle tracking (<strong>HBT-HERONS</strong>) suppresses them dramatically. Finally, using the <strong>SHARK</strong> and <strong>GALFORM</strong> semi-analytic models, we demonstrate how these tree errors induce unphysical galaxy predictions and implement post-processing fixes at the semi-analytic level that substantially improve results at the high-mass end.
</p>
</div>

<div style="text-align: center; margin-top: 20px; margin-bottom: 20px;">
  <img src="./paper1_result.png" alt="Fraction of main branches affected by halo merger tree artefacts" style="width: 100%; max-width: 700px; height: auto; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); display: block; margin: 0 auto;">
  <p style="font-size: 0.85em; color: #666; margin-top: 8px; text-align: center; margin-left: auto; margin-right: auto; width: 100%;"><em>Fraction of subhalo main branches affected by central–satellite swapping (left), transient mass fluctuations (middle), and either artefact (right) as a function of peak subhalo particle count, comparing configuration- and velocity-space halo finders with tree builders operating on an adjacent-snapshot basis (blue, light blue, green, and red) against the particle-tracking algorithm <strong>HBT-HERONS</strong> (purple and pink), which is markedly less affected by these numerical artefacts.</em></p>
</div>
