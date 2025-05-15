# Introduction
Hello!! This is @**AuxGrep**, Welcome to the **TzCyberNinja-C2** wiki!
<hr>

**TzCyberNinja** is a modular Command and Control (C2) infrastructure built to support ethical security researchers and penetration testers in conducting controlled and efficient penetration testing engagements. Designed with flexibility and stealth in mind, TzCyberNinja enables operators to deploy payloads, manage compromised systems, and automate post-exploitation activities in a secure and customizable environment. Whether used for red teaming or lab testing, TzCyberNinja provides a robust framework to simulate real-world attack scenarios and evaluate the resilience of systems and networks.

# Configuration
1. Run pip3 install -r requirements.txt to install all requirements
2. Edit cmdshell-spwaned-silent(FUD).c and add your server(vps) IP and PORT on line **314** and **315**
<img width="733" alt="image" src="https://github.com/user-attachments/assets/d91a25ae-ab43-4ec6-9069-461a2887ddfc" /><br>
3. Edit cmdshell-With-CMD-POPUP.c and add your server(vps) IP and PORT on line **85** and **86** <br>
<img width="733" alt="image" src="https://github.com/user-attachments/assets/5205ed3d-05fa-49e4-80c1-06e7ffa6f26e" />


# Build Client
3. python3 buildPayload.py
<img width="686" alt="image" src="https://github.com/user-attachments/assets/78690fd3-eaad-454a-af33-c03b41d99827" />
<br>
Press **'y'** to continue!!!!

# Payloads
1. choose option 1 to see and build payload
<img width="702" alt="image" src="https://github.com/user-attachments/assets/747458c2-cc58-4066-9dd6-21be00464975" /><br>

<img width="1061" alt="image" src="https://github.com/user-attachments/assets/62db0bb5-3bfd-4ef1-bf57-c1a6e63412a0" />

you can choose based on description as your choice to build and send to your target.

2. How to delivery your Payload ?
The C2 have a built-in FUD engine to silent download and execute payload from the Direct URL (eg: https://example.com/payload.exe<br>




