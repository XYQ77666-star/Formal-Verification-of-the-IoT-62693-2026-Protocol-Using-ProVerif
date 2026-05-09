IoT-62693-2026 Protocol Formal Verification with ProVerif

Project Overview
This project conducts formal verification of the security properties of the IoT-62693-2026 protocol proposed in our paper using the ProVerif tool. The goal is to rigorously validate the security guarantees (e.g., confidentiality, authentication) of the protocol.

File Description
- Compressed Archive: Contains the ProVerif tool used in the project.
- .pv Files: ProVerif code files for the IoT-62693-2026 protocol, which define the protocol process, cryptographic primitives, and security properties to be verified.
- .txt Files: Verification reports generated after running ProVerif, including key results of security property verification (pass/fail) and attack paths (if any).

How to Run ProVerif
Follow these simple steps to run the formal verification. Ensure all files are prepared correctly before starting.
1. Prerequisites
- Extract the ProVerif tool from the compressed archive.
- Place your .pv protocol code file(s) in the same folder as the ProVerif tool (critical for smooth running).
2. Run Steps
  
  1). Open Command Line/Terminal: 
        
  - Windows: Open CMD or PowerShell.
  - Linux/macOS: Open Terminal.
  
  2). Navigate to the File Folder: Use the cd command to enter the folder where the ProVerif tool and .pv file are located. For example (Windows):cd D:\IoT-62693-2026-Verification
    
  3). Execute the Verification Command: Assume your .pv file is named protocol.pv (replace with your actual file name). Enter the following command:
        proverif protocol.pv
  
  4). View Results: Wait for the tool to finish running. The final output will contain RESULT lines, which indicate the verification results.
  
3. Alternative (No Command Line Required)
For easier operation, directly drag your .pv file onto theproverif.exe (Windows) or ProVerif executable file (Linux/macOS). The tool will run automatically and pop up a window with the verification results.

Interpretation of Verification Results
The key information is in the RESULT lines of the output:
- RESULT attacker(secret) is false.: Confidentiality holds; the attacker cannot obtain the secret information of the protocol.
- RESULT inj-event(A_accepted(B)) ==> inj-event(B_sent(A)) is true.: Authentication holds; the protocol can correctly authenticate the identities of communicating parties.
- If the result is true (for confidentiality) or false (for authentication), it indicates a security vulnerability, and the tool will output the corresponding attack path.
  
Notes
- Ensure the ProVerif tool and .pv file are in the same folder to avoid path errors.
- If you have any questions regarding the operation of this project, please feel free to contact me at any time. My email address is: XYQ77666@outlook.com
