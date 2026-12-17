Data-Driven Neutrosophic Graph Neural Network for Contact-Based Disease Transmission Risk Assessment Using SocioPatterns High-School Networks

1. Overview

This repository contains four Python scripts implementing a data-driven Neutrosophic Graph Neural Network (NGNN) for contact-based disease transmission risk assessment using the SocioPatterns high-school proximity network dataset collected in Marseille, France, in December 2013.
The implementation covers contact-network construction, node- and edge-level feature extraction, data-driven neutrosophic initialization, and iterative NGNN node representation updates.
Each Python script corresponds to a specific figure or table presented in the associated manuscript.

2. Python Scripts

The repository contains four Python scripts implementing the computational workflow:
Script 01: 01_graph_construction.py
Loads and preprocesses contact records and constructs the individual-level SocioPatterns contact network. The resulting network visualization corresponds to Figure 1 in the manuscript.
Script 02: 02_node_neutrosophic_initialization.py
Extracts node-level contact features, including degree, contact frequency, and contact duration; normalizes features and assesses risk; applies K-Means clustering; extracts cluster centroids and standard deviations (sigma); and initializes data-driven neutrosophic node representations. The resulting computations correspond to Table 1 in the manuscript.
Script 03: 03_edge_neutrosophic_initialization.py
Extracts edge-level contact features, including contact frequency and contact duration; normalizes features and assesses risk; applies K-Means clustering; extracts cluster centroids and standard deviations (sigma); and initializes data-driven neutrosophic edge representations. The resulting computations correspond to Table 2 in the manuscript.
Script 04: 04_ngnn_node_updates_and_results.py
Performs iterative NGNN node representation updates using maximum-neighbor aggregation and sigmoid activation until the convergence criterion is satisfied or the maximum number of iterations is reached. It subsequently determines individual-level risk categories and exports the updated node representations and final risk assessment results. The resulting computations correspond to Table 3 in the manuscript.

3. Dataset and Input Data Preparation

This implementation uses the SocioPatterns high-school contact dataset collected in Marseille, France, in December 2013.
Official dataset website:
https://sociopatterns.org/datasets/high-school-contact-and-friendship-networks/
Download the high-school dynamic contact dataset from the official website.
Required Input Format
Before running the Python scripts, prepare the downloaded contact dataset as a CSV file containing the following five columns in the specified order:
t: Timestamp of the contact event. 
i: Identifier of the first individual. 
j: Identifier of the second individual. 
C_i: Class identifier of the first individual. 
C_j: Class identifier of the second individual
The original downloaded dataset may not contain these column headings. Therefore, users should add or adjust the five column headings to match the names and order specified above. Ensure that the data in each column corresponds to the correct heading.
Save the prepared CSV file using the following filename and directory structure:
data/raw/high_school_contacts.csv
The Python scripts use this repository-relative input path. Therefore, users do not need to specify a computer-specific file path, provided that the dataset is saved in the specified location.
Contact Duration Estimation
The SocioPatterns dataset records active proximity contacts at 20-second sampling intervals. Accordingly, this implementation uses a 20-second sampling interval to estimate contact duration from the recorded contact-event frequency.

4. Repository Structure

The repository is organized as follows:
Data-Driven-NGNN-SocioPatterns/
a.	data/ raw/ high_school_contacts.csv
b.	outputs
•	fig1
•	table1
•	 table2
•	table3
c.	01_graph_construction.py
d.	02_node_neutrosophic_initialization.py
e.	03_edge_neutrosophic_initialization.py
f.	04_ngnn_node_updates_and_results.py
g.	README.md and requirements.txt
The output directories are created automatically by the Python scripts when they are executed.
Note: The dataset is not necessarily included in this repository. Users should download it from the official SocioPatterns website and prepare it as described in Section 3.

5. Software and Library Requirements

The implementation is developed in Python and uses the following libraries:
•	NumPy: Numerical computations and array operations.
•	Pandas: Data loading, processing, and CSV/Excel file operations.
•	NetworkX: Graph construction and network representation.
•	Scikit-learn: K-Means clustering and feature normalization.
•	Matplotlib: Network visualization and plotting.
•	OpenPyXL: Excel file generation and export.
The os module is also used for file and directory management. It is included in Python's standard library and does not require separate installation.
Install the required dependencies from the repository's root directory using:
pip install -r requirements.txt

6. Execution

After preparing the dataset and installing the required libraries, run the four Python scripts from the repository's root directory in the following order:
python 01_graph_construction.py
python 02_node_neutrosophic_initialization.py
python 03_edge_neutrosophic_initialization.py
python 04_ngnn_node_updates_and_results.py
Before execution, ensure that:
1.	The dataset contains the five required columns in the correct order.
2.	The prepared CSV file is saved at data/raw/high_school_contacts.csv.
3.	All required Python libraries have been installed.
4.	The scripts are executed from the repository's root directory.
Note: Script 04 independently performs node- and edge-level initialization using the raw contact dataset under its default configuration (PREFER_EXTERNAL_EDGE_CSV = False). Therefore, it does not require the edge-level CSV output generated by Script 03 for its default execution.

7. Generated Results

The implementation generates the following intermediate and final results:
•	Figure 1: Visualization of the constructed individual-level contact network.
•	Table 1: Initial data-driven neutrosophic node representations.
•	Table 2: Initial data-driven neutrosophic edge representations.
•	Table 3: Updated node representations obtained through iterative NGNN computations, together with final individual-level disease transmission risk classifications.
The results are exported in CSV and Excel formats according to the output settings specified in the Python scripts.
The generated files are organized into the following directories:
Output	Directory
Figure 1	outputs/fig1/
Table 1	outputs/table1/
Table 2	outputs/table2/
Table 3	outputs/table3/
