\# 🚀 Jenkins – Day 01



\## 📌 What is Jenkins?



Jenkins is an open-source automation tool used for:



\- Continuous Integration (CI)

\- Continuous Delivery (CD)



It automates:

✔ Build  

✔ Test  

✔ Deploy  



Written in Java and works on:

\- Linux

\- Windows

\- macOS



---



\## 📌 Why Jenkins?



Before Jenkins:

Manual build ❌  

Manual testing ❌  

Manual deployment ❌  



After Jenkins:

Automatic build ✅  

Automatic testing ✅  

Automatic deployment ✅  



---



\## 📌 What is CI (Continuous Integration)?



CI means automatically integrating code changes into a shared repository.



\### 🔁 CI Flow Diagram



Developer → Git Push → Jenkins → Build → Test → Feedback





Developer

↓

Git (Code Push)

↓

Jenkins

↓

Build + Test

↓

Result





Goal:

\- Detect bugs early

\- Faster development



---



\## 📌 What is CD (Continuous Delivery)?



CD means application is always ready for deployment.



Jenkins:

\- Creates artifacts (JAR / WAR / Docker Image)

\- Deploys to staging

\- Production may require approval



\### 🚀 CD Flow Diagram





Build Success

↓

Create Artifact

↓

Deploy to Staging

↓

Manual Approval

↓

Deploy to Production





---



\## 📌 How Jenkins Works in Real-Time



1\. Developer pushes code to Git

2\. Jenkins detects change (Webhook / Poll SCM)

3\. Jenkins triggers build

4\. Runs test cases

5\. Generates artifact

6\. Deploys application



---



\## 📌 Jenkins Key Features



\- Open-source

\- 1000+ Plugins

\- Supports Distributed Builds

\- Pipeline as Code (Jenkinsfile)

\- Easy integration with:

&nbsp; - Git

&nbsp; - Maven

&nbsp; - Docker

&nbsp; - Kubernetes



---



\## 🎯 Interview Point



Q: Is Jenkins a CI or CD tool?  

Answer:  

Jenkins is primarily a CI tool but widely used for CD as well.



---



\## 🧠 Simple Definition



Jenkins is an automation server that helps developers build, test, and deploy applications automaticall

