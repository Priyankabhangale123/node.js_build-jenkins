
## 1. Node.js Installation

Installed Node.js and npm on the target server.

<img width="1920" height="1020" alt="ubuntu@ip-172-31-42-186_ ~_mynodeapp 24-12-2025 11_15_44" src="https://github.com/user-attachments/assets/6d2f54c6-25c1-4db8-bc9c-657271eaf45e" />

## 2. Project Files Creation and installation npm

Verified installation using node -v and npm -v.

<img width="1920" height="1020" alt="ubuntu@ip-172-31-42-186_ ~_mynodeapp 24-12-2025 11_16_41" src="https://github.com/user-attachments/assets/f22956db-c094-4d99-9e17-ab005ac3bf20" />

Created app.js file containing the Node.js application code.

<img width="1920" height="1020" alt="ubuntu@ip-172-31-42-186_ ~_mynodeapp 24-12-2025 11_10_26" src="https://github.com/user-attachments/assets/4434d7d5-1273-46e3-9cb9-e877f5ee8403" />

Created package.json file to manage project dependencies and scripts.

<img width="1920" height="1020" alt="ubuntu@ip-172-31-42-186_ ~_mynodeapp 24-12-2025 11_10_06" src="https://github.com/user-attachments/assets/753a3e8a-1782-4aa4-b9d4-d141e1ee60a1" />

## 3. Application Execution

Confirmed the app runs successfully on the server.

<img width="1920" height="1020" alt="Mozilla Firefox 24-12-2025 11_08_52" src="https://github.com/user-attachments/assets/497499bd-97e7-4088-a89e-987ca4f1b1e8" />

## 4. GitHub Repository

Initialized Git repository.

Added project files (app.js, package.json).

Committed changes and pushed code to GitHub repository.

<img width="1920" height="1020" alt="ubuntu@ip-172-31-42-186_ ~_mynodeapp 24-12-2025 11_40_21" src="https://github.com/user-attachments/assets/469e8527-776b-40b4-8112-5def545fff0b" />

<img width="1920" height="1020" alt="ubuntu@ip-172-31-42-186_ ~_mynodeapp 24-12-2025 11_53_31" src="https://github.com/user-attachments/assets/82e1cba3-2eb4-4c80-876c-f2ceca5f06f1" />

## 5. Jenkins Configuration

Created a new Jenkins job.

Connected Jenkins with GitHub repository using repository URL.

Configured build steps to install dependencies and run the Node.js app.

<img width="1920" height="1020" alt="nodeapp-build Config - Jenkins — Mozilla Firefox 24-12-2025 11_34_33" src="https://github.com/user-attachments/assets/41cd8fb9-818d-429c-9ab9-ac56386f8fa0" />
<img width="1920" height="1020" alt="nodeapp-build Config - Jenkins — Mozilla Firefox 24-12-2025 11_35_29" src="https://github.com/user-attachments/assets/65c6fb62-76ec-4f82-b4ec-72fe6018a400" />

## 6. Jenkins Plugin Installation

Plugins were installed from Manage Jenkins → Manage Plugins.

<img width="1920" height="1020" alt="Installed plugins - Plugins - Jenkins — Mozilla Firefox 24-12-2025 21_43_11" src="https://github.com/user-attachments/assets/4638febd-71f5-419a-bdcc-94cb50bd5a25" />

Restarted Jenkins after plugin installation.

<img width="1920" height="1020" alt="Restarting Jenkins — Mozilla Firefox 24-12-2025 11_27_07" src="https://github.com/user-attachments/assets/78404cdf-d268-4c85-9460-39cf262d75cb" /> 

## 7. Webhook Configuration
   
Enabled GitHub hook trigger for GITScm polling.

Configured a GitHub Webhook in the repository settings.

Added the Jenkins server URL as the webhook payload URL.

<img width="1920" height="1020" alt="Priyankabhangale123_node js_build-jenkins - Google Chrome 24-12-2025 14_37_41" src="https://github.com/user-attachments/assets/eed5eca6-de66-4435-9c95-86fc700aa337" />

Enabled push events to trigger Jenkins automatically.

## 8. Build & Deployment
   
When code is pushed to GitHub, the webhook triggers the Jenkins build.

Jenkins pulls the latest code from the repository.

The application is built and executed successfully.

<img width="1920" height="1020" alt="javaproject-build - Jenkins — Mozilla Firefox 24-12-2025 14_40_01" src="https://github.com/user-attachments/assets/84375541-8ad0-417a-a965-42c45f290583" />










