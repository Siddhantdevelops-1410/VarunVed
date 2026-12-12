
<p align="center">
  <img src="banner.png" alt="Varun Ved Banner" width="100%">
</p>

<h1 align="center">VARUN VED</h1>
<h3 align="center">Every Drop. Look Closer.</h3>

# VARUN VED

### Every drop deserves a closer look.

**An experimental computer-vision project for preliminary visual screening of water-surface images.**

[Project Website](https://varunved.netlify.app/)

---

## About the Project

Varun Ved is an experimental computer-vision project designed to make preliminary visual inspection of water-surface photographs more accessible.

Using image-processing techniques, the prototype identifies visually distinctive regions, marks candidate areas, generates magnified crops and provides a summary to support closer human inspection.

The project's central idea is simple:

**Look closer. Claim carefully.**

Varun Ved is a visual-screening tool, not a laboratory instrument or a system for confirming microplastic composition.

## How It Works

The current prototype follows seven stages:

1. **Image Input** – Select a water-surface photograph.
2. **Image Preparation** – Prepare the image for visual analysis.
3. **Visual Screening** – Examine the image for distinctive visual regions.
4. **Candidate Detection** – Locate regions for further inspection.
5. **Image Annotation** – Mark candidate regions on the original image.
6. **Magnified Inspection** – Generate closer views of candidate regions.
7. **Summary** – Present candidate counts and boxed image-area coverage.

## Current Capabilities

- Water-surface image input.
- Preliminary visual screening.
- Candidate-region marking.
- Annotated image generation.
- Magnified candidate crops.
- Candidate-count summaries.
- Geometric measurement of boxed image area.

## Technology Stack

- Python
- OpenCV
- NumPy

## Scientific Limitations

Varun Ved identifies visual candidates, not confirmed microplastics.

A visually distinctive region could represent sediment, dust, fibres, organic matter, air bubbles or imaging artifacts.

Important limitations:

- Ordinary photographs cannot establish polymer composition.
- Candidate counts do not establish particle concentration.
- Boxed image-area coverage is not a contamination measurement.
- A negative screening result does not establish that water is safe to drink.

Laboratory methods such as FTIR and Raman spectroscopy are needed for material identification.

## Research Roadmap

- [x] Develop an initial image-screening prototype.
- [x] Generate annotated review images.
- [x] Generate magnified candidate crops.
- [x] Calculate boxed image-area coverage.
- [x] Develop a labelled dataset.
- [x] Measure false-positive and false-negative rates.
- [x] Evaluate precision and recall.
- [x] Compare screening results with laboratory-confirmed observations.
- [x] Explore model-assisted visual screening after dataset validation.

## Project Website

Explore the project and its methodology:

[https://varunved.netlify.app/](https://varunved.netlify.app/)

## Project Status

**Experimental / In Progress**

Varun Ved is an independent experimental project. Its outputs are intended to support preliminary visual review and should not be interpreted as scientific confirmation of microplastics or water contamination.

---

Developed by **Siddhant Upadhyay** and **Rishit Verma**.

*Every drop. Look closer.*

