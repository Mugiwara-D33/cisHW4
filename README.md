# Project Summary
## Scrapper Selection
Beautiful Soup was chosen for the non-AI web scraping approach because of its compatibility with Python and its capabilities for parsing and navigating HTML documents. The workflow involved sending a request to retrieve the webpage, locating and iterating through relevant table elements, extracting key data fields, cleaning and normalizing the data, and finally converting it into a structured format for further processing and analysis.
## Review of Prompts
The prompt was designed to guide the language model in extracting structured data from unstructured table text while enforcing strict output formatting. It combines role definition, output constraints, filtering rules, and explicit column mappings to improve reliability and consistency.
### 1. Task Definition
“You are reading plain text rows from a Falcon 9 booster table.”
This establishes context for the model, ensuring it interprets the input as tabular data rather than free-form text.
### 2. Output Constraints
“Return ONLY CSV”
“No markdown. No explanation. No backticks.”
These constraints are critical because large language models tend to include additional formatting or explanations. By restricting the output, the prompt ensures the result can be directly parsed as a CSV file without additional cleaning ideally.
### 3. Schema Definition
engine_number,block_type,flight_number,flight_type,launch_date,launch_pad,landing_location,engine_status
This explicitly defines the structure of the output dataset and ensures consistency across all generated rows.
### 4. Filtering Logic
“Extract rows ONLY if they contain a flight number like F9-001 or FH-001.”
acts as a validation rule. It prevents the model from including irrelevant rows such as manufacturing entries or test records, improving data quality by sacrificing incomplete rows.
### 5. Column Mapping
"engine_number - booster serial (e.g., B0003)
block_type - version classification
flight_number - mission identifier (F9-### / FH-###)
flight_type - Falcon 9 (F9) or Falcon Heavy (FH)
launch_date - date of launch
launch_pad - launch site (e.g., SLC-40, LC-39A)
landing_location - recovery location
engine_status - outcome or fate"
This mapping reduces ambiguity and helps the model correctly interpret semi-structured input text.
### 6. Limitaions
Despite careful design, some issues may still occured: inconsistent formatting in source text can leading to misaligned fields, the model may ignored instructions under complex inputs and post-processing is still required to clean and validate result
## Python Tools
Several Python development tools were used to support this project. Visual Studio Code (VS Code) served as the primary coding environment, offering an integrated terminal and debugging features. Python 3.12 and 3.15 was used to run all scripts.
Jupyter Notebook was utilized for testing and exploratory data analysis, allowing step-by-step code execution. Pandas was used for data cleaning and manipulation of CSV files. Additionally, Ollama enabled the use of local AI models for the AI-based web scraping component.
