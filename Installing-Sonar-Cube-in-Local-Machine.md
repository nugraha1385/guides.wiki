Installing Sonarcube Server
1. Download sonarcube

Go to this link: https://www.sonarqube.org/downloads/ . Choose version 7 if you're using java 8, or version 8 if you're using java 11 or later
2. Extract the file
Extract the file in specific folder, example : F:\SonarQube
3. Go to the extracted folder, search for bin folder
4. Inside bin folder, choose the os that match with yours. example windows-x86-64
5. Double click the "StartSonar.bat"
6. Open http://localhost:9000 to check if the sonarcube ui is showing the sonar dashboard
7. Next we're going to install sonar scanner to analyze the project

Installing Sonarcube Scanner
Note: this step is required if you're plan to analyze non java project, example javascript project etc
1. Download Sonarcube Scanner
Go to this link: https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/
2. Extract the file
Extract the file in specific folder, example F:\SonarScanner
3. Edit you window system environment
We need to call sonarcube scanner in any folder location, so we should put the sonarscanner path into system environment path.
4. On Environment Variable, add new variable called "SONAR_SCANNER" with the value of sonars scanner. example F:\SonarScanner
5. On Environment Variable, edit the "path". Add new line entry with key %SONAR_SCANNER%\bin
6. Save all changes
7. To test, go to cmd then type sonar-scanner.bat. it will show some text.
8. Next we're going to link the sonar-scanner with our project


Running the Sonarcube Scanner on Java Project using Maven
1. Go to http://localhost:9000
2. Login as default user admin with pass admin
3. On top right corner, click "+" to add new sonar project
4. Follow the workflow
   a. Set the project name
   b. Set the token
   c. Choose the programming language and build technology. example java & maven
   d. Copy the maven generated script
5. Go to your root folder of your project
6. Go to cmd
7. Paste the script and enter
8. Wait until the process done
9. Check the result in sonarqube ui
10. Done


Running the Sonarcube Scanner on Javascript Project
1. Go to http://localhost:9000
2. Login as default user admin with pass admin
3. On top right corner, click "+" to add new sonar project
4. Follow the workflow
   a. Set the project name
   b. Set the token
   c. Choose the programming language and build technology. example js
   d. Copy the sonar-scanner generated script
5. Go to your root folder of your project
6. Go to cmd
7. Paste the script and enter
8. Wait until the process done
9. Check the result in sonarqube ui
10. Done

Troubleshooting
1. Sonarcube require certain version of java, example sonarcube 8 server is require to have java 11 installed on your machine
2. I try to run docker version of sonarcube, but failed because of memory usage. Seems need to alter the sonarcube image jvm memory size.

