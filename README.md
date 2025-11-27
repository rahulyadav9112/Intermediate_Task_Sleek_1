========== UI Automation Process - Pre-Run Checklist Guide ==========



\*\*\* BEFORE YOU START THE PROCESS PLEASE COMPLETE THESE STEPS \*\*\*



1\. \*\*Configure Windows Credential (Generic Type)\*\*

&nbsp;  - Open Windows Credential Manager.

&nbsp;  - Create a \*\*Generic Credential\*\* for your application.

&nbsp;  - Configure the \*\*credential name inside the Config.xlsx file\*\* under the appropriate setting.



2\. \*\*Set Your UiPath OCR API Key\*\*

&nbsp;  - Open the \*\*Config.xlsx\*\* file.

&nbsp;  - Add your \*\*UiPath OCR API Key\*\* to the correct field.

&nbsp;  - The automation uses Generative AI-based OCR for PDF digitization, so this key is mandatory.



3\. \*\*Install the Microsoft Edge UiPath Extension\*\*

&nbsp;  - Make sure Microsoft Edge has the \*\*UiPath Browser Extension installed\*\*.

&nbsp;  - If the extension is missing, install it from UiPath Studio:

&nbsp;    - Tools → UiPath Extensions → Edge → Install



4\. \*\*Generated Reports Location\*\*

&nbsp;  - All generated output reports will be added to the:

&nbsp;    - `Data` folder inside the \*\*REFramework project\*\*.

&nbsp;  - The filename formatting follows business requirements.



5\. \*\*Running Fresh Execution\*\*

&nbsp;  - If you need to run a clean execution:

&nbsp;    - Delete the existing report data \*\*except the header\*\*.

&nbsp;    - Headers must NOT be removed.



=========================================================

&nbsp;           READY TO RUN THE PROCESS!

=========================================================



