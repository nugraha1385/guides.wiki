Installing Sonarcube Server
1. Download sonarcube
Go to this link: https://www.sonarqube.org/downloads/ . Choose version 7 if you're using java 8, or version 8 if you're using java 11 or later
2. Extract the file
Extract the file in specific folder, example : F:\SonarQube
3. Go to the extracted folder, search for bin folder
4. Inside bin folder, choose the os that match with yours. example windows-x86-64
5. Double click the "StartSonar.bat"
6. Open http:\\localhost:9000 to check if the sonarcube ui is showing the sonar dashboard
7. Done

Installing Sonarcube Scanner
1. Download Sonarcube Scanner
Go to this link: https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/
2. Extract the file
Extract the file in specific folder, example F:\SonarScanner
3. Edit you window system environment
We need to call sonarcube scanner in any folder location, so we should put the sonarscanner path into system environment path.
4. On Environment Variable, add new variable called "SONAR_SCANNER" with the value of sonars scanner. example F:\SonarScanner
5. On Environment Variable, edit the "path". Add new line entry with key %SONAR_SCANNER%\bin
6. Save all cahanges



Running the Sonarcube Scanner on Java Project using Maven
Running the Sonarcube Scanner on Javascript Project

Troubleshooting
1. Sonarcube require certain version of java, example sonarcube 8 server is require to have java 11 installed on your machine
2. I try to run docker version of sonarcube, but failed because of memory usage. Seems need to alter the sonarcube image jvm memory size.

