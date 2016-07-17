# Welcome to the ManageIQ wiki!

## Installation Instructions
1. Download the repo [ManageIQ Repository](https://github.com/hoizi/ManageIQ/archive/master.zip).
2. Extract the zip file.

### Import the hoizi Domain
1. Withing the zip file find the zip of the hoizi directory and all of its contents.
2. Log into your CloudForms/ManageIQ appliance and navigate to Automate / Import/Export.
3. Upload the hoizi.zip file. This may take a few seconds.
4. When complete navigate to Automate / Explorer and you should see the hoizi Domain.
5. You will need to edit the domain and check the "enable" box or copy the parts you need to your domain.
6. The code is ready to use!

### Import the Add Custom Attribute Service Dialog
1. In the directory Service_Dialog find the AddCustomAttribute.yml file.
2. Log into your CloudForms/ManageIQ appliance and navigate to Automate / Customization / Import/Export.
3. Upload the AddCustomAttribute.yml. This may take a few seconds.
4. Create and configure the button under Buttons / VM and Instance.
