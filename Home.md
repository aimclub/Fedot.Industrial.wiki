![logo](https://github.com/aimclub/Fedot.Industrial/blob/a473df9942a8fe8a010fca5c6caefb659d3dc616/docs/img/fedot-industrial.png)


**FEDOT.Industrial framework** provides a set of tools for industrial type of tasks, such as time series forecasting, classification, and regression, as well as anomaly detection. The project is based on the [FEDOT AutoML framework](https://fedot.readthedocs.io/) using its algorithmic kernel in terms of evolutionary optimization and obtaining graph-like pipelines.

It is a versatile tool for the time-series engineer. The software is designed to minimize user involvement in the programming while maximizing the quality of the results obtained for tasks such as: time series classification and forecasting, anomaly detection, and regression tasks.

We developed a unified automated machine learning approach for univariate and multivariate time series that can solve tasks of classification, extrinsic regression, forecasting in a unified way. It is achieved by the implemented kernel-based approach that allows one to design the adaptive feature space (that includes statistical-based, frequency-based, and topology-based representation) for each modeling task.

![image](https://github.com/aimclub/Fedot.Industrial/assets/44948116/1e7d4bc5-261e-4bb9-9d6c-04e06a81a29e)

The interface of the framework is standard for modern AutoML solutions. It accepts dataset, task type and timeout for optimisation. Raw data series (that can include different properties - e.g. high frequency and pulses) are preprocessed to regular form with unified time step using interpolation. AutoML setup (hyperparameters, search space) is configured according to the modeling task. Then, feature space transformation step is conducted (framework generate sets of the features that can be used for trainig of the models). The full modelling pipeline is optimised using evolutionary algorithm. Finally, the best obtained pipeline (or several pipelines in multi-objective case) is using to generate the prediction.

## Kernel Learning And Benchmark Documentation

- [Kernel Learning and benchmark.industrial documentation](Fedot-Industrial-KL-Documentation)
- [Benchmark infrastructure](Benchmark-Infrastructure)
- [Kernel Learning benchmark runbook](Kernel-Learning-Benchmark-Runbook)
- [Kernel Learning API and configs](Kernel-Learning-MVP-API)
- [Benchmark industrial migration](Benchmark-Industrial-Migration)
- [Kernel Learning system design review](Kernel-Learning-System-Design-Review)
- [Kernel Learning experiment failure log](Kernel-Learning-Experiment-Failure-Log)
- [Fedot Industrial development guide](Fedot-Industrial-Development-Guide)
- [Fedot Industrial functional flow rules](Fedot-Industrial-Functional-Flow-Rules)
- [Fedot Industrial functional refactor plan](Fedot-Industrial-Functional-Refactor-Plan)
- [Forecasting prerelease 270426 overview](Forecasting-Prerelease-270426-Overview)
- [Future multimodal integration plan](Future-Multimodal-Integration-Plan)


## Forecasting Refactor Plans

- [Forecasting refactor plan 080426](Forecasting-Refactor-Plan-080426)
- [Forecasting PR plans 140426-190426](Forecasting-PR-Plans-140426-190426)
- [Forecasting phase 2 roadmap](Forecasting-Phase-2-Roadmap)
- [Radical forecasting refactor plan](Radical-Forecasting-Refactor-Plan)
- [Forecasting module refactor development track](Forecasting-Module-Refactor-Development-Track)


