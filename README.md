# DynamOnto: Ontology-Based Malware Classification System

## Table of Contents
1. [Project Overview](#project-overview)
2. [Background](#background)
3. [Key Features](#key-features)
4. [Directory Structure](#directory-structure)
5. [Usage](#usage)
6. [Ontology Design](#ontology-design)
7. [Dynamic Rule Generation](#dynamic-rule-generation)
8. [Validation and Testing](#validation-and-testing)
9. [Knowledge Reasoning](#knowledge-reasoning)
10. [Results](#results)
11. [Conclusions](#conclusions)
12. [License](#license)

## Project Overview
This project implements a dynamic ontology-based system for classifying executable files as either benign or malware. The focus is on creating a robust ontology that not only captures essential features of executable files but also incorporates dynamic rule-based classification derived from decision trees. It also addresses the problem of limited reasoning capability and lack of understanding by incorporating semantic feature and inference relations like inverses for bi-directional querying and clearer insights, as well as the problem of complexity by reducing classification depth. The methodology groups various features into classes to ensure visible relations, and derives hidden relations using correlation factors between features of different classes, implementing them along side the derived rules. It also reduces load by reducing depth and increasing feature classifications. The work focuses on building a structured ontology that captures the main feature classes, encodes visible relations and incorporates hidden relations derived from feature correlations. The resulting ontology is intended to support reasoning, improve interpretability and retain the classification logic in a form that can be inspected and validated.

The system aims to enhance traditional ontology approaches by integrating dynamic reasoning capabilities, detailed semantic relations between features, deriving and incorporating hidden realtionships, and adding influence relations between data points and features, allowing for more adaptable and scalable malware classification. It also includes explainability-oriented analysis to help interpret how the model reaches its decisions.

## Background
In the cybersecurity domain, effective malware detection is crucial for protecting systems from malicious threats. Traditional approaches often rely on static definitions and manual rule creation, which can be inadequate in adapting to evolving threats. They are also quite unintuitive and hard to understand owing to a lack of semantic relationships, and can also be quite resource intensive to work with. This project addresses these challenges by leveraging ontologies and machine learning techniques to create a more dynamic classification system.

## Key Features
- **Dynamic Ontology**: Incorporates features, relationships, and classifications of executable files, allowing for real-time updates based on new data.
- **Flexible Reasoning**: Implements dynamic rule updates and semantic relationships to improve classification accuracy and adaptability.
- **Correlation Analysis**: Identifies hidden relationships between features based on correlation metrics, enhancing the interpretability of the ontology.
- **Semantic and Extended Relations**: Establishes detailed semantic and extended relationships between features, allowing for improved inference and better understanding of feature interactions. This enhances classification decisions and insights into malware behavior.
- **Visible and Hidden Relations**: Organizes and displays clear relationships between features of same class while also deriving hidden relationships using correlation factors, enhancing the ontology's interpretability and depth.

## Directory Structure
- **`experimentation`**: Legacy exploratory files from the earlier stages of the project, including data snapshots and ontology experiments. These files are from the inception stage of the project, organized across 2 directories - `rules and ontologies` and `data`
    + **`rules and ontologies`**: Files related to experimentation with ontologies and rule extraction, contains 2 directories - `owl files` and `outputs`, having various files created using sample and actual datasets to visualise the effects of hierarchy, properties and rules in ontologies, using [Protege](https://protege.stanford.edu/software.php#desktop-protege) and [WebProtege](https://webprotege.stanford.edu).
    + **`data`**: The compilation of all datasets collected for the topic's purpose. The source links to the datsets are:
        - data, data_modified - [Source](https://raw.githubusercontent.com/Kiinitix/Malware-Detection-using-Machine-learning/refs/heads/main/Dataset/data.csv)
        - ClaMP dataset - [Source](https://raw.githubusercontent.com/urwithajit9/ClaMP/refs/heads/master/dataset/ClaMP_Integrated-5184.csv)
        - sample_analysis_data, mal-api-2019 - [Source](https://github.com/ocatak/malware_api_class)
        - df_m - [Source](https://raw.githubusercontent.com/HudaLughbi/CybAttT/refs/heads/main/df_m.csv)
- **`references`**: A collection of some of the key referred research papers for the project, in PDF format.
- **`main`**: The main project folder containing the final workflow, supporting reports, generated outputs, and the repository's progress notebooks. It consists of the following:
    + [Final notebook](main/DynamOnto_Final.ipynb)
    + [Dataset used](main/datasets/ClaMP_Integrated-5184.csv)
    + [Detailed analysis report of improvements](main/Analysis%20Report.docx)
    + [Flow Chart](main/Flow%20Chart.png)
    + Methodology report [DOCX](main/Methodology.docx) and [PDF](main/Methodology.pdf)
    + Results report [DOCX](main/Results.docx) and [PDF](main/Results.pdf)
    + **Progress and exploratory notebooks**:
        - [Initial compilation notebook](main/progress/initial_compilation.ipynb)
        - [Explainability and comparison notebook](main/progress/explanation_and_comparision.ipynb)
        - [Graphing and exploratory notebook](main/progress/grapher.ipynb)
        - [Data structure notes](main/progress/data%20structure.txt)
    + **Ontology OWLs and output files**:
        - [Ontology having hidden relations](main/outputs/ontology_with_hidden.owl)
        - [Ontology without hidden relations](main/outputs/ontology_wo_hidden.owl)
        - [Decision tree visualisation, PDF format](main/outputs/decision_tree_graph.pdf)
        - [Knowledge graph of ontology showing hierarchy](main/outputs/protege_kg.png)
        - [Knowledge graph of ontology having legend of relations](main/outputs/protege_kg_with_relations_explained.png)
    + **OntoMetric reports**:
        - Ontology having hidden relations [PDF](main/OntoMetrics%20reports/Ontology%20Metrics%20(with%20hidden).pdf) and [XML](main/OntoMetrics%20reports/Ontology%20Metrics%20(with%20hidden).xml)
        - Ontology without hidden relations [PDF](main/OntoMetrics%20reports/Ontology%20Metrics%20(without%20hidden).pdf) and [XML](main/OntoMetrics%20reports/Ontology%20Metrics%20(without%20hidden).xml)

## Usage
1. Clone the repository to your local machine.
2. Install the required Python libraries and modules, including `owlready2`, `shap`, `scikit-learn`, `pandas`, `numpy`, and `matplotlib`.
3. The notebooks under [main/progress](main/progress) capture intermediate steps and exploratory work; they are useful for traceability, but they are not required to run the final workflow. When needed, execute the cells in order and follow the notebook comments, especially where setup notes or Graphviz instructions are included.
4. Use [main/DynamOnto_Final.ipynb](main/DynamOnto_Final.ipynb) as the primary notebook for the current research workflow. The final workflow follows this overall sequence:
   - Load and preprocess the modified **ClaMP** dataset.
   - Perform EDA and generate relevant plots for visualisation.
   - Train a decision tree classifier on the data.
   - Extract classification rules from the trained model and convert them to SWRL format for interfacing with the ontology.
   - Create and populate an ontology to represent the executable files and their features, implementing classes, relations and properties.
   - Integrate dynamic rule generation based on the decision tree, as well as hidden inferences based on feature correlations (Pearson correlation coefficient).
   - Verify completeness & correctness, validate inferences and check consistency of the ontology using the Pellet reasoner.
   - Perform knowledge reasoning on the ontology to extract information based on custom SPARQL queries.
   - Conduct SHAP analysis on the model to facilitate its interpretability and explainability.

## Ontology Design
The ontology defines various classes representing executable files, header fields, sections, packer information, file size, and malware classifications. Relationships between these classes are also established, allowing for a structured representation of the data. Properties are defined for each class, and visible rules are inferred by the decision tree and added to ontology in SWRL format. Hidden inferences between the features are obtained using correlation values and appended to the ontology. 

### Key Classes
- **`ExecutableFile`**: Represents individual executable files.
- **`HeaderFields`**: Captures metadata related to the file's header.
- **`Sections`**: Contains information about the different sections within an executable file.
- **`PackerInformation`**: Details about the packer used for the executable.
- **`FileSize`**: Represents size-related attributes of the executable.
- **`MalwareClassification`**: Differentiates between `Benign` and `Malware` classifications.

## Dynamic Rule Generation
The project implements a function to extract rules from the decision tree classifier. These rules are then converted into **SWRL** (Semantic Web Rule Language) format to be integrated into the ontology. The dynamic nature of the rule generation allows for real-time updates based on the current state of the data.

## Validation and Testing
After the ontology is constructed and populated with instances from the dataset, the **Pellet** reasoner is used to validate the ontology. The reasoner checks for completeness, correctness and consistency of the ontology, and derives any implicit relationships or classifications based on the defined rules and axioms.

### Validation Code instance
The following snippet is executed to check the consistency of the ontology:
```python
# Check ontology consistency
if not list(onto.inconsistent_classes()):
    print("The ontology is consistent!")
else:
    print("The ontology is inconsistent!")
```

The following check is performed to validate the classification of files:
```python
misclassified = 0
for i in range(len(df)):
    classification = str(onto["File_" + str(i)].isClassifiedAs[0]).split('_')[1].split('.')[1]
    if classification != df['class'][i]:
        misclassified += 1
        print(f"File {i} misclassified as {classification}.")

if not misclassified:
    print("No file has been misclassified, hence ontology is correct and complete!")
```

## Knowledge Reasoning
Knowledge reasoning is further performed on the ontology by the means of **SPARQL** queries. Some example queries have been specified in the notebook, the relevant code snippet for which is the following:
```python
# Knowledge reasoning using SPARQL queries as well
print("\nExample information extracted using knowledge reasoning:-")
## 1) SPARQL query to get count of Benign instances
query = f"""
    PREFIX onto: <executable_ontology.owl#>
    
    SELECT (COUNT(?file) AS ?benignCount) WHERE {{
        ?file rdf:type onto:ExecutableFile .
        ?file onto:isClassifiedAs ?classification .
        ?classification rdf:type onto:Benign .
    }}
"""
result = default_world.sparql(query)
for row in result:
    print(f"1) Count of total products classified as Benign: {row[0]}")

## 2) SPARQL query to get count of Malware instances where packer type = 18
query = f"""
    PREFIX onto: <executable_ontology.owl#>
    
    SELECT (COUNT(?file) AS ?malwareCount) WHERE {{
        ?file rdf:type onto:ExecutableFile .
        ?file onto:hasPackerInfo ?packerInfo .
        ?packerInfo onto:packer_type 18 .
        ?file onto:isClassifiedAs ?classification .
        ?classification rdf:type onto:Malware .
    }}
"""
result = default_world.sparql(query)
for row in result:
    print(f"2) Count of Malware instances with Packer type = 18: {row[0]}")

## 3) SPARQL query to get count of Malware instances where E_file = 7
query = f"""
    PREFIX onto: <executable_ontology.owl#>
    
    SELECT (COUNT(?file) AS ?malwareCount) WHERE {{
        ?file rdf:type onto:ExecutableFile .  # Get all ExecutableFile instances
        ?file onto:isClassifiedAs ?classification .  # Get the classification of the file
        ?classification rdf:type onto:Malware .  # Only consider files classified as Malware
        ?file onto:E_file ?eFile .  # Get the E_file property of the file
        FILTER(?eFile > 7.5)  # Check the condition that E_file > 7.5
    }}
"""
result = default_world.sparql(query)
for row in result:
    print(f"3) Count of Malware instances with E_file > 7.5: {row[0]}\n")
```

## Results
The accuracy of the decision tree classifier is about `97.8%`. The output provides insights into the effectiveness of the classification model, and any misclassifications are also flagged for further analysis. The decision tree is available in both PDF and PNG formats for visualisation. Validated ontology of both types are present - with and without considering hidden relations.
A detailed analysis report of the work done and results yielded is specified in the document [here](main/Analysis%20Report.docx). The performance of the ontology is graded based on five key benchmarks:-
1) **Discovery of hidden relationships & extra knowledge gathered**: Hidden correlations are derived based on feature correlations and appended to ontology. The effect is visible in the results.
2) **Improvment in results with the new methodology**: Compared to various ontologies for reference, our methodology surpasses all of them in almost every attribute measured, using the standard tool [OntoMetrics](https://ontometrics.informatik.uni-rostock.de/ontologymetrics/). The results are as follows:-

    | Metric | Chowdhury & Bhowmik | MALOnt | Swimmer’s Ontology | *Our Ontology (w/o hidden correlations)* | *Our Ontology (with hidden correlations)* |
    | --- | --- | --- | --- | --- | --- |
    | Attribute richness | 0.206897 | 0.191176 | 0.0 | **7.555556** | **7.555556** |
    | Class richness | 0.310345 | **0.970588** | 0.0 | 0.777778 | 0.777778 |
    | Inheritance richness | 0.965517 | 0.676471 | 0.941176 | 0.888889 | **1.111111** |
    | Relationship richness | 0.333333 | 0.402597 | 0.0 | **0.6** | 0.545455 |
    | Average population | 4.896552 | 3.897059 | 0.0 | **3473.555556** | **3473.555556** |
    
3) **Ontology verification and validation**: This was achieved using the [Pellet](https://github.com/stardog-union/pellet) reasoner. The successful run and no adjustments to the ontology components signified completeness, correctness and consistency of the ontology.
4) **Comparison of accuracy with other machine learning techniques**: `Decision Tree Classifier` was adapted as the base model because of its high accuracy (98.27%), the ease of exporting the decision tree branches as a tree of rules, and ability to convert them recursively into valid and logical atomic rules to be fed to the ontology.
5) **Model explainability using SHAP**: SHAP (SHapley Additive exPlanations) was used to explain the output of the decision tree model used. Using various plots, we analysed not just the magnitude of impact of a specific feature on the model, which was validated by observing feature importances of the decision tree model, but also the direction, both row-wise and for the entire dataset as a whole.

## Conclusions
The dynamic ontology-based system developed for classifying executable files significantly enhances malware detection. Key outcomes include:
- **Improved Interpretability**: Clear visibility of both visible and hidden relationships enhances understanding of feature interactions.
- **Dynamic Rule Generation**: Enables real-time updates to classification rules, allowing for adaptability to evolving threats.
- **Robust Ontology Design**: Well-defined classes and properties support effective data representation and relationship capturing.
- **Benchmark Performance**: Outperformed existing ontologies in key metrics, validating its effectiveness.
- **Validation Success**: Pellet reasoner confirmed the ontology's completeness, correctness and consistency.
- **Model explainability**: SHAP plots provided additional insights about the model predictions visualised through various plots, and validated via feature importances.

This project marks a significant advancement in adaptable and scalable malware classification, paving the way for future enhancements and broader applications.

## License
The original source code and software developed for DynamOnto © 2026 by Ishan Surana is licensed under the terms of the MIT License. To view a copy of this license, see the [LICENSE](LICENSE) file or visit https://opensource.org/licenses/MIT.

Research documentation, figures, reports, and other original non-software materials in this repository are licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

Third-party datasets and other third-party materials are not covered by these licenses and remain subject to their respective original licenses and attribution requirements. In particular, the datasets presented like ClaMP and Mal-API-2019 are distributed under CC BY 4.0 and sourced directly from their original repositories. Third-party material should not be assumed to be covered by the licenses of this repository.