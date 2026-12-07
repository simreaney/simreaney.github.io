---
title: "Rivelo: river flow from video"
excerpt: "River surface velocity and discharge from drone or iPhone video, by STIV, LS-PIV and particle tracking, in Python, a notebook, a desktop app or an iPhone app."
collection: portfolio
---

**[Source on GitHub](https://github.com/simreaney/Rivelo)** · [Open the notebook wizard in Google Colab](https://colab.research.google.com/github/simreaney/Rivelo/blob/main/notebooks/Rivelo_Interactive.ipynb)

Rivelo measures how fast the surface of a river is flowing from a video of it. Mark a cross-section on the footage, and Rivelo returns the surface velocity at evenly spaced stations across it and, given the depths, the discharge. It was built for drone footage, and also runs on an iPhone, where the LiDAR scanner supplies the scale.

```
rivelo demo                                  # analyse a synthetic river with a known answer
rivelo pick flight.mp4 -o survey.yaml        # click the cross-section on a frame
rivelo run survey.yaml                       # analyse, plot, tabulate
```

## The velocity methods

Every method follows the texture on the water surface (ripples, boils, foam and debris) and measures how far it moves in a known time. Each can run on its own, or beside the others on the same video, so you can see which suits your river.

- **STIV (space-time image velocimetry)**, the default, follows Fujita, Watanabe and Tsubaki (2007), extended for drone footage. At each station a search line is laid along the flow. The brightness along that line is read from every frame and stacked into a space-time image, in which texture drifting along the line draws slanted streaks. The slope of the streaks gives the velocity. STIV copes well with sparse or patchy texture and with oblique views. It can read the streak angle in three ways: the paper's coherency-weighted histogram, the histogram's highest peak (which holds on to the flow when wind waves or glare add a second streak direction), or FFT-STIV, which suits faint, noisy space-time images.
- **LS-PIV (large-scale particle image velocimetry)** cross-correlates a patch of water surface with the same patch a few frames later. It gives a two-dimensional vector, so an eddy shows up directly, but it needs dense texture that lasts from frame to frame.
- **Particle tracking** follows distinct features such as foam, leaves and debris from frame to frame by Lucas–Kanade optical flow, checking each step by tracking backwards. It also gives a two-dimensional vector.

Running the methods together, with `rivelo run survey.yaml --compare lspiv,ptv`, still reads the video only once, and tabulates and plots the results side by side. Where the methods agree the answer is safe; where they differ, the quality flags and diagnostic figures show why.

`rivelo demo` renders a synthetic river with a known velocity profile, including simulated drone drift, sway and yaw. Against a centre velocity of 1.2 m/s, the RMS errors are 0.004 m/s for STIV, 0.011 for FFT-STIV, 0.019 for LS-PIV and 0.022 for particle tracking.

## Adapting STIV for drones

The 2007 method was developed for fixed cameras on towers and bridges. Rivelo adds what is needed for a hovering drone, and shares it with every method:

- **Camera-motion compensation**, because a drifting aircraft writes its own motion into every frame. Rivelo outlines the water automatically and tracks the static banks to remove the camera's motion.
- **Search lines sampled evenly in world metres** rather than image pixels, so the scale stays constant in oblique views.
- **Static-background removal**, so that a rock or a fixed glint does not count as a vote for zero velocity.
- **Quality flags for every station**, with failed stations filled from their neighbours, and discharge in m³/s by the mid-section method of standard current-meter gauging.

It also takes the streak orientation from the minor eigenvector of the structure tensor. Taken literally, Eq. 6 of the paper selects the image gradient, which runs across the streaks, and gives the wrong sign in half of cases. A test in the repository pins the correct behaviour.

## Four ways to run it

- **Python package and command line**, for scripted and batch surveys, oblique views with ground control points, multiple cross-sections and research.
- **A notebook wizard** for students setting up their first survey. It runs in Google Colab with nothing to install, and can generate a synthetic river to practise on. It fills in the camera field of view for common DJI drones and reads the drone's flight log for the altitude.
- **A desktop app** for Windows, macOS and Linux, with the same step-by-step wizard as a standalone application.
- **A native iPhone app**, in which the LiDAR scanner ranges the waterline to set the scale, so no altitude, ground control points or tape measure are needed. It runs STIV, and its surveys can be re-analysed on a computer with any of the methods.

The notebook, the desktop app and the command line all run the same Python analysis and write the same results: a table per station, a summary, figures and a PDF report.

For an application of the STIV method, see our [EGU 2026 poster on flow through full-scale leaky dams](/talks/2026-05-07-EGU-STIV).

The code is released under the MIT licence.
