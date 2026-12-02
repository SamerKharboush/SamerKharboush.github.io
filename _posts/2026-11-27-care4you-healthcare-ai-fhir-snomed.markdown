---
layout: post
title: "CARE4YOU: Healthcare AI with FHIR, SNOMED CT and Biomedical Telemetry"
date: 2026-11-27 10:00:00 +01:00
image: /assets/images/portfolio/item-13.jpg
author: Samer Kharboush
tags: [Healthcare, FHIR, IoT]
description: "CARE4YOU home-care platform: FHIR R4/R5, SNOMED CT/Snowstorm, LLM synonym expansion, calibrated evaluation on MedNorm, biomedical telemetry and fall detection."
---

CARE4YOU is a healthcare project at Digimat for home-care monitoring and autonomous living, where I own the clinical AI and data integration work.

### Overview

CARE4YOU ("Smart monitoring for home care") is an integrated home-care solution for older people in small municipalities. It combines devices given to the patient with a bespoke IT platform connected to each home, providing 24/7 real-time monitoring and, with the PLUS option, a 24/7 operations centre that dispatches social-health operators on alert.

### Goals

The goals are social as much as technical: help small, depopulating municipalities with ageing populations run social-care policy; limit over-medicalisation and inappropriate hospital admissions; preserve autonomy at home; and reduce loneliness. The platform monitors biomedical signals (body temperature, heart rate), movement (geolocation, distance, route mapping, fall alarm, entering unauthorised areas) and the home environment (room temperature, humidity, pressure, air quality, smoke, gas). The PLUS option adds a 24/7 operations centre receiving sensor alerts, on-call social-health operators (OSS) dispatched on alert, weekly visits and in-person activities.

### My role

I own the clinical AI and data integration layer: the FHIR service architecture, terminology integration, LLM-based synonym expansion, and the calibrated evaluation of decision models.

### Architecture

The platform has two layers. The home-care layer connects devices in the home to the IT platform and, with PLUS, to the operations centre and on-call operators. The clinical-AI layer I built is a FHIR service for clinical notes: a client (a device, a mobile app or a hospital system) submits a note a practitioner wrote about a user; the service turns it into validated FHIR and stores it, with the user as Patient and the practitioner as Practitioner. The service is asynchronous — a submission is answered at once with a job reference, and the client follows the job until it is done. Jobs wait in a queue so one busy client cannot block others; workers run the FHIR pipeline, validate the result against the R4 specification, and store it; resending the same note never creates a second copy. User and practitioner names never reach the store, logs or error messages, and note text is deleted after a retention period. The API is version-neutral: it knows nothing about FHIR, so a future R6 pipeline is a new adapter behind the same contract. Clinical terminology uses SNOMED CT with Snowstorm as the terminology server, and LLM synonym expansion improves clinical text matching. Biomedical telemetry from the home-care devices feeds the same pipeline.

### Tech stack

FHIR R4/R5, SNOMED CT, Snowstorm terminology server, LLM synonym expansion, calibrated decision-model evaluation on MedNorm (27,979 descriptions), a queue-backed asynchronous job service with per-model workers, and biomedical telemetry and fall detection from the home-care devices. Internal deployment details are private.

### Results & achievements

No public metrics are published for the clinical-AI layer, so results are stated as delivered capabilities. The delivered capabilities are: validated, version-neutral FHIR storage of clinical notes with exactly-once submission; terminology integration via SNOMED CT/Snowstorm; improved clinical text matching through LLM synonym expansion; and calibrated decision-model evaluation on MedNorm (27,979 descriptions), so model behaviour is measured properly rather than assumed. The home-care platform itself delivers 24/7 monitoring, fall detection and alerting, and the PLUS operations-centre service. This work is ongoing.

### Links

Case study: [digimat.it/case_study/care4you](https://www.digimat.it/case_study/care4you/). The FHIR service and related repositories are private.