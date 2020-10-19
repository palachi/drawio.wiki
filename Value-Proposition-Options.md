Possible Value propositions

1) Cloud simulation
* Option 1: Deployment simulation
    * Simulate could deployment and its parameters before actual deployment
    * Validate the configuration vs expected load: users amount, data transfer,  etc
* Option 2: Cloud application simulation
    * Validate application behaviour before actual deployment
    * Can be used for testing applications before updating deployment
    * How do users test Cloud applications? - need to investigate
        * Integration with BTC for model-based testing of cloud applications

2) Design and Create cloud deployment - Smart deployment 
1. Allow simple drawing for general definition of the system (boxes and connections)
2. Gradually resolve each of them with the real cloud provider (AWS) services
    1. Highlighting not resolved parts
    2. Use “smart” mapping from general definition to the concrete services
        1. DB => RSD, DynamoDB
        2. AppServer => EC2
    3. Provide “automatic” resolution with different optional results
3. Configuration and parameters
    1. Calculate potential maintenance cost
4. Create deployment scrips with AWS CloudFormation

[Introduction to AWS Services](https://www.youtube.com/watch?v=Z3SYDTMP3ME)

3) Multi-views/discipline design of  cloud application
* Provide dedicated views and services for developing cloud application
    * Hardware, Software, Networking, Security, Safety, Cost assessment
* Smart services: Check model, Recommendations, Completeness analysis
* Maintaining IP mapping in networking is a hard work - modeling can do this automatically

[Introduction to AWS Networking](https://www.youtube.com/watch?v=XZbvQWkpJTI)


4) Compliance readiness
* Provide capabilities that are required for compliance audits/approvals
    * Security: encryption, 
* Traceability to requirements?
* What is required from cloud applications?
* Create a model from the existing system to prove compliance criterias

5) Digital twin of a cloud application
* Collect real-time data from the running production application to the design model
    * For assessment and tuning parameters
* Status monitoring
    * Report about problems - configurable definition of error/warning/info as part of the design
    * Performance analisys
    * Analyse logs - by patterns

6) Visualization as a Service
* Can AWS include third party services? - AWS Service Catalog Delivery Partners 
* Provide modeling capabilities as a service that users can buy
* Our services can have inside access for all the needed data
* Provide visual representation of the applications
    * and smart assistance

7) Connection with AI services
* Model can be reviewed and analysed with IBM Watson,etc

8) Architecture & Design Review and Approval process
* Review and approval deployment changes
