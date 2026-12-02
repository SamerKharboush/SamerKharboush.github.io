---
layout: post
title: "Disease-Diagnosing Prediction"
date: 2017-05-26 10:05:55 +03:00
image: /assets/images/blog/disease.png
author: Samer Kharboush
tags: [ML, Healthcare]
redirect_from:
  - "/2022/09/26/amazon-increase-income-1.5-million-copy-3/"
  - "/2017/05/26/Disease-diagnosing-Prediction/"
---

A clinical decision-support app that predicts disease with three different machine-learning algorithms, deployed as a Tkinter desktop application.

### Overview

This project uses machine learning with different algorithms to predict disease. The app is deployed in a Tkinter app and provides three different high-accuracy clinical-diagnosis algorithms to generate a clinical decision-helping layer. The idea is that a patient's measurable inputs can be fed to the model and the output used as one signal in diagnosis, not as a replacement for the clinician's judgement. The source material states the accuracy qualitatively; no numeric metric tables are published for this project.

### Goals

The goal is a simple clinical decision-support tool: given a set of inputs, predict disease using one of three machine-learning algorithms, and expose those predictions through a desktop interface the user can run locally. Three algorithms rather than one let the user compare outputs instead of trusting a single model.

### My role

I built the prediction models, trained and compared the algorithms, and built the Tkinter application that exposes them. I also packaged the project for local use with a requirements file and run instructions.

### Architecture

Three different machine-learning algorithms are implemented as classifiers, each producing a disease prediction from the same kind of input. The application layer is a Tkinter desktop app: it takes user input, runs the selected algorithm and displays the prediction. The project is a self-contained Python package with a requirements file; the user creates a virtual environment, installs the requirements, and launches the Tkinter app. A separate demo video, labelled as a web-app demo, walks through the project; the video is titled with a Flask web-app label, while the app itself is documented as a Tkinter app.

### Tech stack

Python, Tkinter. Exact library versions are in the repository requirements; the README lists a `requirements.txt` for the app itself.

### Results & achievements

No measured accuracy figures are stated in the source, so results are stated as delivered capabilities. The delivered app provides three different clinical-diagnosis algorithms behind a Tkinter interface, as a clinical decision-helping layer, with a reproducible local setup (virtual environment, install, run). The source describes the three algorithms as high-accuracy; this is reported, not re-measured here. A demo video walks through the app, and more projects are linked from the author's profile.

### Links

Source code: [github.com/SamerKharboush/Disease-diagnosing-Prediction](https://github.com/SamerKharboush/Disease-diagnosing-Prediction). Demo video: [Clinical Disease diagnosing App, web app demo](https://youtu.be/MpERGmE2z4s). More projects: [github.com/SamerKharboush](https://github.com/SamerKharboush/).