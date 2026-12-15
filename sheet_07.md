# Instrumentation and Analysis Methods – Exercise Sheet 7

**Handout:** 16th Dec 2026 **Due:** 20th Jan 2027

## Geant4 exercises: track fit and momentum resolution

We continue with the silicon strip tracker of [sheet 6](sheet_06.md) in the Codespace or the local setup of [sheet 5](sheet_05.md). The files in **geant4** have been updated for this sheet. To get the updates without losing your own changes:

1. Commit your changes in VS Code: *Source Control*, enter a message, *Commit*. Do this in the Codespace as well as in your local clone, wherever you have worked.
2. Update your fork with *Sync fork* on its GitHub page. If GitHub offers to *Discard commits*, do **not** do this: it deletes your work.
3. Pull the updates into your Codespace or local clone: *Source Control* → *Pull* (or `git pull` in the terminal).

If *Sync fork* reports a conflict, skip step 2 and pull directly from the course repository instead: `git pull https://github.com/stadie/IAM26.git main`. If git then reports a conflict in **geant4/macros.ipynb**, take the new version of the notebook and commit:

```bash
git checkout --theirs geant4/macros.ipynb
git add geant4/macros.ipynb
git commit
```

For conflicts in **tracking2.C**, keep your code and the new code (VS Code shows both versions with *Accept Both Changes*).

Start from your **tracking2.C** of sheet 6, which already finds the clusters and reconstructs the hit positions with their uncertainties. The line numbers below refer to the original **tracking2.C**; in your version they are shifted by the code you added.

As before, run the macro in [**geant4/macros.ipynb**](geant4/macros.ipynb) with `run_macro('tracking2.C+')` and restart the kernel (run the setup cell again) after every change of **tracking2.C**. For the studies with many settings in Exercise 3 the terminal is faster: there `root -l -b -q run_g4.C tracking2.C+` runs the macro in batch mode, and you can save the canvases with `SaveAs` at the end of `tracking2`.

Please upload your solutions (text/plots) to Moodle. Do not forget to write the names of all team members on the solution.

## Exercise 1: Fitting a circular track (8 points)

The next step is to fit the hits to a circular trajectory. For our geometry, we get

$$
\begin{aligned}
x(\lambda) &= x_0 + Q R \sin(Q\lambda + \phi_0)\\
y(\lambda) &= 0\\
z(\lambda) &= z_0 - Q R \cos(Q\lambda + \phi_0),
\end{aligned}
$$

where $R$ is the radius, $Q$ the charge of the particle, $\phi_0$ a constant phase, $x_0$ and $z_0$ the coordinates of the center of the circle, and $\lambda$ describes how far the particle has travelled. The class `Track` holds the parametrization of the track and useful functions for the track fit.

Now we have to fit the track parameters ($r = QR$, $x_0$ and $z_0$) to the $z$ positions $z_i$ of the hits $i$, each belonging to a silicon layer at a known $x_i$. Hence, we have to minimize

$$
\chi^2 = \sum_{i=1}^{3} \left(\frac{z(\lambda_i) - z_i}{\sigma_i}\right)^2,
$$

where we can compute the $\lambda_i$ from $x_i$ by solving $x_i = x(\lambda_i)$.

The function `fitTrack` (originally lines 337 to 366) minimizes this $\chi^2$ with Minuit to estimate the best track parameters. The $\chi^2$ is computed in the function `fcn` (originally lines 314 to 334) and needs the functions `x(lambda)`, `z(lambda)` and `lambdaFromX(x)` of `Track`, which you have to complete (originally lines 93 to 99). Please always use the accessor functions instead of the member variables in your code, i.e. use `r() * charge()` for $QR$ and not `fR`: we will change the member variables in Exercise 2, and this will save you time.

Please disable the noise in the function `getSignal`: comment out the line below `//add noise` (originally line 143).

a) (3 points) Add the missing code for these three functions to the class `Track` and switch on the track fit by setting `doFit` to `true` in `tracking2()` (originally line 397). For a single event (`nevt = 1`), the fitted trajectory is drawn into the event display (cyan) together with the simulated muon; zoom in with `show3d(center=crossing(x=45), size=0.3, deposits=True)` to compare it with the hit strips. Check also in the output of the fit (Minuit's MIGRAD) in **tracking2.log** that the fit converges.

b) (3 points) Add the missing code for the functions `pt()` and `ptErr()`, which compute the transverse momentum and its uncertainty. The function `Track::B()` returns the strength of the magnetic field in Tesla. Simulate 500 events and determine the relative transverse momentum resolution $\sigma(p_T)/p_T$ for 5 GeV $\mu^+$.

   Hint: Use $\sigma_{68}$, half the width of the central interval containing 68 % of the entries, as the resolution. It is less affected by outliers than the standard deviation and equals $\sigma$ for a Gaussian. You can compute it from the quantiles of a histogram `h`:

   ```cpp
   double prob[2] = {0.1585, 0.8415}, q[2];
   h->GetQuantiles(2, q, prob);
   double sigma68 = 0.5 * (q[1] - q[0]);
   ```

   The binning of `hpt` (originally line 26) is too coarse for this and its range too small. Fill the relative deviation $(p_T - p_T^\text{true})/p_T^\text{true}$ into a new histogram with fine bins instead, e.g. 1000 bins from −0.5 to 0.5. This works for all settings in Exercise 3.

   Hint: in some events a δ-electron produces an additional cluster next to the muon hit. These events give tracks with a completely wrong momentum or even the wrong charge. Use only events with exactly three clusters, one per layer: change the condition `clusters->GetEntriesFast() >= 3` (originally line 428) to `== 3`. How many events do you lose?

c) (2 points) Have a look at the pull distribution for $p_T$, i.e. $\frac{p_T - 5\ \text{GeV}}{\sigma_{p_T}}$ (histogram `hptpull`), for the events of b) and determine its $\sigma_{68}$.

   The uncertainty $\sigma_{p_T}$ comes from the covariance matrix of the fit. For many tracks, MIGRAD cannot compute an accurate covariance matrix and forces it to be positive definite (`MATRIX FORCED POS-DEF` and `ERR MATRIX NOT POS-DEF` in **tracking2.log**). The uncertainties of these tracks are wrong, and their pulls lie mostly outside the range of `hptpull`. `fitTrack` stores the status of the covariance matrix in the track: `Track::covStatus()` returns 3 for an accurate matrix, 2 if it was forced positive definite and 1 if it is only approximate. Fill `hptpull` only for tracks with `covStatus() == 3`. How many tracks pass this cut, and how does the pull distribution change? Is its width compatible with 1?

## Exercise 2: Using a different track parametrization (bonus, 2 points)

We now change the internal parametrization of `Track` to reduce the large correlations between the parameters and to get a stable behaviour when the charge changes. The latter is easily achieved by replacing the radius $R$ by the curvature $C = 1/R$. The strong correlation between $R$ and $z_0$ can be avoided by introducing the minimal distance $d_0$ of the track to the origin $O = (-50, 0, 0)$ and the direction $\phi_0$ of the track at this point. At this point of closest approach $P$, the vectors from the center of the circle $CC$ to $O$ and from $O$ to $P$ are collinear, and one can compute the coordinates of the center of the circle $CC$ as

$$
\begin{aligned}
x_0 &= -(d_0 + QR) \sin\phi_0 - 50\\
z_0 &= (d_0 + QR) \cos\phi_0 .
\end{aligned}
$$

a) (2 points) Change the member variables of `Track` to `fC`, `fD0` and `fPhi0` and update the getters for $R$, $x_0$ and $z_0$ so that the other functions still work. Modify the track fit to work with the new parameters (see the lines commented out in `fitTrack`). Does the fit behave better now, and does it work for positive and negative charges?

## Exercise 3: Track momentum resolution (8 points)

We now use the simulation of the track reconstruction to understand how the precision of the momentum measurement depends on the detector and on the momentum of the particle.

a) (2 points) Repeat your momentum resolution study of Exercise 1 b) and move the middle layer by changing the variable `pos2` in `tracking2()` (originally line 383). Find the optimal position of the second layer for the momentum measurement. If you see no difference, try reducing the thickness of the support structures, `materialLength` (originally line 386).

b) (2 points) Determine the resolution of the transverse momentum for momenta between 1 GeV and 10 GeV and at 25 GeV and 50 GeV. How does the resolution depend on the transverse momentum? Produce a graph that shows the transverse momentum resolution versus the transverse momentum.

c) (2 points) You can change the strength of the magnetic field with the variable `Bfield` in `tracking2()` (originally line 387). Determine the momentum resolution for 5 GeV muons for 1 T, 2 T, 3 T, 4 T, 5 T and 6 T. How does the resolution depend on the field strength?

d) (2 points) Now move the second and the third layer (`pos2` and `pos3`) closer to the first one and simulate trackers with a quarter, half and three quarters of the original length $L$. Determine the resolution for 5 GeV muons for the different setups and explain its dependence on $L$.
