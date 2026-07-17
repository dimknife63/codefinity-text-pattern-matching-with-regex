-e This file is a merged representation of the entire codebase, combined into a single document

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block or first three lines for files with .csv extensions

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- This file includes only .ipynb and .csv file contents in full or partial form
- All other file types are represented only through the directory structure
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files

# Directory Structure

````
./
fs_report.md
.gitkeep
notebook.ipynb
````
-e 
# Files
-e 
## File: notebook.ipynb
````
{"nbformat":4,"nbformat_minor":5,"metadata":{"kernelspec":{"display_name":"Python 3 (ipykernel)","language":"python","name":"python3"},"language_info":{"name":"python","version":"3.8.10","mimetype":"text/x-python","codemirror_mode":{"name":"ipython","version":3},"pygments_lexer":"ipython3","nbconvert_exporter":"python","file_extension":".py"}},"cells":[{"source":"## Search Function","metadata":{},"id":"10a48017-61db-47fe-a931-6a32c842dd67","cell_type":"markdown"},{"source":"## Advanced Search Function","metadata":{},"id":"c78a2109-21f6-4188-8020-d325d0e69dcf","cell_type":"markdown"},{"source":"## Number Search Function","metadata":{},"id":"009a4ffe-6a43-4bda-8bc6-5468bfa79c0e","cell_type":"markdown"},{"source":"## Group Function","metadata":{},"id":"42f69be6-4c71-492b-85f5-3211f189fc47","cell_type":"markdown"},{"source":"## Split Method","metadata":{},"id":"ab980494-3a8f-4a86-a946-990db185081c","cell_type":"markdown"},{"source":"text = \"Contact us at contact@example.com or support@domain.org.\"\n\npattern = r\"[ @]\"\nresult = re.split(pattern, text)\nprint(result)","metadata":{},"id":"3d8da6f7-9b7f-4064-b487-79d7fc046f7c","cell_type":"code","execution_count":1,"outputs":[{"output_type":"stream","name":"stdout","text":"['Contact', 'us', 'at', 'contact', 'example.com', 'or', 'support', 'domain.org.']\n"}]}]}````
