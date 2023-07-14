# # # Welcome to the SWeVA Wiki!

The Social Web Environment for Visual Analytics is a collaborative framework for design and execution of reusable data processing components in the domain of visual analytics. It consists of:
* An interactive collaborative editor to design where to get data and what to do with it. ([link](https://github.com/rwth-acis/sweva-editor))
* An execution engine that handles the data processing using web services and local computation. ([link](https://github.com/rwth-acis/SWeVA-Core))
* A configurable presenter that allows visualization and interaction with the data. ([link](https://github.com/rwth-acis/sweva-visualization-container))

You can run SWeVA either locally cloning this repository, running the docker images, or using our online Kubernetes-hosted SWeVA deployment.

First, you have to set the execution and offloading thresholds using the sliders in (3) and (4). The inputs are saved when clicking on the (5) button.
<img width="556" alt="sweva-new" src="https://github.com/rwth-acis/SWeVA-Editor-Page/assets/50700583/a6080b69-4b9c-4b68-8127-3013b93fe57d">

The main SWeVA page is composed of the sweva-editor and sweva-visualisation.

<img width="1120" alt="sweva-editor-page-old" src="https://github.com/rwth-acis/SWeVA-Editor-Page/assets/50700583/46b1774d-d584-4763-8cde-b3e0fe0efcc9">

In the SWeVA editor, you can build a new pipeline using the modules catalog, accessible by clicking on the puzzle button in the sidebar menu.
And you can execute the pipeline by clicking on the orange button.

This video showcases the local execution of a SWeVA pipeline.

https://github.com/rwth-acis/SWeVA-Editor-Page/assets/50700583/bde3abac-fba6-480f-a8d9-6e5abf1d1f64



This video showcases an offloading scenario with an IoT device (on the left) and a stronger device (on the right).

https://github.com/rwth-acis/SWeVA-Editor-Page/assets/50700583/682d8492-7e47-490b-9ece-53545d1eed11


