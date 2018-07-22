**8. Detection of Exoplanets via RV curves**

The goal of this project is to let you get familiar with the observation, data and detection of planets
around stars using radial velocity techniques.

1) First, we shall use the observations of 51Peg to see how the data can be analyzed to identify periodic
patterns suggesting the presence of planets orbiting the star. For this, we first perform a Fourier
transform to the RV data. Fourier transforming the RV data should show frequency modes that are
associated with the presence of a planet.
(Have a look at Numerical Recipes (Chapters 10 and 11) to get more information about what FT is and
how one can use it to ind periodic patterns in data)

2) The periodogram should show a set of dominant peaks, we assume that the dominant peak is the one
associated with the dominant frequency of the planet orbiting the star. Use it to build a phase-folded
(phased) radial velocity curve. In the phase-folded radial velocity curve it can be seen more clearly that
there is something in the data.
What are you doing when passing from the radial velocity data to the phase folded diagram?
How do you build this diagram?

3) Fit the parameters (Period, mass, mean anomaly, eccentricity, longitude of periastron) of the planet
that best describes the phase-folded diagram. What do you see when you modify each orbital
parameter? What is the role of every parameter in the description of the data?
Fitting this data should produce the model orbit that describes such data. The optimal values of the
parameters provide the best approximation to the properties of the planet.
Try to identify the formalism (the equations!) that are being used to fit the data.

4) Once you identify a plane that describes the RV data, you can go and see the residuals, once again in
the periodogram. If there are more peaks in the residual it could be that there are more planets in the
system, or something else going on...
Note that now the residual periodogram from 51Peg shows a new peak at ~365 days. This may suggest
the presence of another extra planet in the system, however it is actually a resonance in the RV curve
with the translational period of the earth around the sun. Take care with those resonances!
The nice thing about this project is that you don’t have to write the tools to do all this work. The idea is
that you should use the tool systemic (http://www.stefanom.org/systemic/). Systemic is a tool specially
designed for the analysis of RV data of extrasolar planets. You can actually use the web-live version of
the code if you don’t want to install the full software.

5) Once you get familiar with the software, you have to proceed with the analysis of the data of a few
stars:

HD115617 : http://www.stefanom.org/systemic-online/?sys=HD115617.sys&np=3&P1=38.03395&M1=0.05744582&MA1=207.4915&E1=0.2191318&L1=310.1592&P2=4.214889&M2=0.01697463&MA2=168.6206&E2=0.1588352&L2=96.98034&P3=121.5405&M3=0.06259715&MA3=39.43445&E3=0.3471835&L3=312.1904&o0=0.2338654&o1=0.9886367&im=0  
(three exoplanets)

HD4208: http://www.stefanom.org/systemic-online/?sys=HD4208.sys&np=1&P1=827.2363&M1=0.8153254&MA1=117.8658&E1=0.04257069&L1=291.2043&o0=-3.503185&o1=-1074.751&im=0 (just one planet- with ~845days, xhi_2=2.16)

upsilon andromeda: http://www.stefanom.org/systemic-online/?sys=upsand.sys&np=3&P1=4.617096&M1=0.6896304&MA1=36.5806&E1=0.0075106&L1=17.66584&P2=241.3247&M2=1.900743&MA2=36.52155&E2=0.2670773&L2=246.6964&P3=1274.366&M3=3.747593&MA3=231.4644&E3=0.2595119&L3=252.7825&o0=1.98023&im=0
(three exoplanets-xhi=2.49)

GJ876: http://www.stefanom.org/systemic-online/?sys=gj876.sys&np=5&P1=61.0407&M1=1.939782&MA1=114.1898&E1=0.02644862&L1=222.549&P2=30.1978&M2=0.6799298&MA2=231.9704&E2=0.04450978&L2=256.4485&P3=15.0346&M3=0.1035832&MA3=342.8008&E3=0.0578234&L3=140.2935&P4=1.9379&M4=0.0198558&MA4=103.6006&E4=0.1418254&L4=128.1126&P5=30.0165&M5=0.08577089&MA5=121.8837&o1=13.70442&im=0

(in this last star we fit or we found five exoplanets, but to made a better fit we had to delete the licks data(observations) because they have more dispersion and the other data looks like have a better precision in the measurement. and we obtain the period of 60d,30d, 15d, 1,9d, 30d. we compare this data with the data of NASA EXPL and there was a difference in our results.

Keep in mind that these systems may have more than one planet, then the RV curve may have more
anomalies (specially in the residuals). For these many anomalies you could try to model the data
including several planets.
Readings and links
http://www.stefanom.org/systemic/



-
