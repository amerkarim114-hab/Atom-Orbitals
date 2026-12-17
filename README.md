<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# ATOM — hydrogen orbitals in 3D

Eight hydrogen orbitals rendered as point clouds sampled from the real wavefunctions:
1s, 2s, 2p, 3s, 3p, 3d z², 3d xy and 4f. Up to 150,000 points, orbit and zoom, a
cut-away view, PNG export, and a bilingual English / Arabic interface.

**Live:** https://amerkarim114-hab.github.io/Atom-Orbitals/

## How it works

- The radius of each point is drawn from the radial probability density, built as a
  1024-bin cumulative table from `P(r) ∝ r²|R(r)|²` and inverted per point.
- The direction is uniform on the sphere, then accepted with probability `|Y|²/|Y|max²`
  against the angular part of the orbital.
- Colour is the sign of the wavefunction, so a colour boundary is a node surface.
- Radial functions are the exact non-relativistic hydrogen solutions in Bohr radii; the
  angular parts are written in Cartesian form.

## Stack

JavaScript (ES modules, no build step), Three.js r160, `THREE.Points` with additive
blending, plain CSS custom properties for the two themes.

## Run it

Open `index.html`. The only network request is the Three.js module from unpkg.

---

Built by Amer Karim.
