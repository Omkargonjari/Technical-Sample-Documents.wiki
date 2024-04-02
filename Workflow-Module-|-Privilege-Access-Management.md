# Overview
Introducing our cutting-edge workflow application designed to streamline your business processes and improve productivity. This application provides an intuitive and easy-to-use interface that allows you to create, manage, and monitor your workflows with ease. With this application, you can automate repetitive tasks, reduce errors, and ensure that your team members are working efficiently. You can create custom workflows that reflect your unique business processes and this is going to be integrated with all of our ARCON products and ensure seamless auditing of every request made by the end user. 

This application also offers a powerful rule engine through which workflow administrators can create complex rules to define the flow of every configured events. You can track the progress of your workflows in real-time and receive alerts when tasks are completed or require attention. The Workflow application is designed to be flexible and scalable, making it suitable for businesses of all sizes and industries. Whether you are a small startup or a large corporation, this application can help you streamline the processes and drive business growth.

This workflow has an application layer which helps integrate with any applications based on the events and parameters that are required to perform the completed of very action or request post all the levels of workflow is completed. 

Now lets have a view of the ARCON plug and play Workflow Application in depth. 

*_NOTE:_* Admin having the Workflow configuration privilege can access the workflow application. 

Below is the path for Work flow configuration: 

**ACMO → Manager → Workflow**

![image-20230508-072512](https://github.com/Omkargonjari/Technical-Sample-Documents/assets/159907038/775bcda7-46a8-4cf6-b2ff-f5bab4f5eeb0)


# Application Configuration
The application configuration screen is a crucial part of setting up any workflow. This helps to segregate different applications which have different events and parameters required for workflow configuration.

For example, applications such has Privilege Access Management. Endpoint Privilege Management, and Identity Hub etc.

As Application has to be configured at an company level. This helps us to solve the (Managed Security Service Provider) MSSP use case. So an organizations which has many underlying companies can create applications at company level and segregate all the workflows accordingly.

To view the Application configuration section, click on the Application configuration icon from the left pane of the main screen as shown below:
![image-20230508-095438](https://github.com/Omkargonjari/Technical-Sample-Documents/assets/159907038/da7c65e3-d048-4cff-a7a1-5a60ba5e2400)

Refer to the below table to understand the columns that are present in Application Configuration:

**Field Name** | **Description** 
:---|:---
Application Name | Specify the name of the application configured
Application URL | Specify the URL of the application.
Company Name | Specify the name of the company
Action | Admin can modify or delete the application configuration under this section.

# Configure New Application

Follow the below steps to configure new application:
1. Click on + icon at the bottom right corner of the screen:
![image-20230508-095954](https://github.com/Omkargonjari/Technical-Sample-Documents/assets/159907038/87cc2ff2-fd2a-440b-9660-cd75b9533543)

2. Application Registration popup is displayed on the screen:

![image-20230508-073010](https://github.com/Omkargonjari/Technical-Sample-Documents/assets/159907038/68492c5b-1755-4d5b-b040-02b125818707)

3. Refer to the below table to understand the fields present in Application Registration:

Field Name | Description
:---|:---
Company Name | This field is where the user enters the name of the organization they are configuring the application for. *_NOTE:_* This information is important because it helps to differentiate between multiple applications or instances within the same company.
